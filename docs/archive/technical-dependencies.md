# Technical Dependencies for Orchestration MCP Server

## Core Functional Requirements & Dependencies

### 1. Context Awareness (RAG System)

The orchestration server MUST understand the project context to make intelligent decisions.

#### Required: Vector Database for RAG
```yaml
# docker-compose.yaml
services:
  orchestration-mcp:
    depends_on:
      - qdrant  # Vector database for RAG
      - postgres  # Metadata storage
      - redis  # Cache layer
    
  qdrant:
    image: qdrant/qdrant:latest
    ports:
      - "6333:6333"
    volumes:
      - qdrant_storage:/qdrant/storage
    environment:
      - QDRANT_LOG_LEVEL=INFO
    mem_limit: 2g
    
  postgres:
    image: pgvector/pgvector:pg15  # PostgreSQL with vector extension
    environment:
      - POSTGRES_DB=orchestration
      - POSTGRES_PASSWORD=secure_password
    volumes:
      - postgres_data:/var/lib/postgresql/data
      - ./init.sql:/docker-entrypoint-initdb.d/init.sql
    mem_limit: 1g
    
  redis:
    image: redis:7-alpine
    volumes:
      - redis_data:/data
    mem_limit: 512m
```

#### RAG Implementation Requirements
```python
# dependencies for RAG
"""
sentence-transformers==2.2.2  # For embeddings
qdrant-client==1.7.0          # Vector DB client
langchain==0.1.0              # RAG orchestration
pgvector==0.2.3               # PostgreSQL vector support
tiktoken==0.5.1               # Token counting
"""

class RAGSystem:
    def __init__(self):
        self.embedder = SentenceTransformer('all-MiniLM-L6-v2')
        self.qdrant = QdrantClient(host='qdrant', port=6333)
        self.collection = 'project_context'
        
    def index_project_context(self, project_root: str):
        """Index all project files, PRBs, and patterns"""
        documents = []
        
        # Index source code
        for file in glob.glob(f"{project_root}/**/*.py", recursive=True):
            with open(file) as f:
                content = f.read()
                documents.append({
                    'text': content,
                    'metadata': {
                        'type': 'source_code',
                        'path': file,
                        'language': 'python'
                    }
                })
        
        # Index PRBs
        for prb in glob.glob(f"{project_root}/prbs/**/*.yaml", recursive=True):
            documents.append({
                'text': yaml.safe_load(open(prb)),
                'metadata': {
                    'type': 'prb',
                    'complexity': self.extract_complexity(prb)
                }
            })
        
        # Index behavioral patterns
        for pattern in glob.glob(f"{project_root}/.claude/**/*.md", recursive=True):
            documents.append({
                'text': open(pattern).read(),
                'metadata': {
                    'type': 'behavioral_pattern',
                    'category': self.categorize_pattern(pattern)
                }
            })
        
        # Generate embeddings and store
        embeddings = self.embedder.encode([doc['text'] for doc in documents])
        
        self.qdrant.upsert(
            collection_name=self.collection,
            points=[
                PointStruct(
                    id=idx,
                    vector=embedding.tolist(),
                    payload=doc['metadata']
                )
                for idx, (embedding, doc) in enumerate(zip(embeddings, documents))
            ]
        )
    
    def retrieve_context(self, query: str, k: int = 5):
        """Retrieve relevant context for decision making"""
        query_embedding = self.embedder.encode(query)
        
        results = self.qdrant.search(
            collection_name=self.collection,
            query_vector=query_embedding.tolist(),
            limit=k
        )
        
        return [hit.payload for hit in results]
```

### 2. State Management & History

The orchestration server MUST maintain state across interactions.

#### Required: Event Sourcing + CQRS
```python
# Event store schema
"""
CREATE TABLE events (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    aggregate_id UUID NOT NULL,
    aggregate_type VARCHAR(100) NOT NULL,
    event_type VARCHAR(100) NOT NULL,
    event_data JSONB NOT NULL,
    metadata JSONB,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    version INTEGER NOT NULL
);

CREATE TABLE projections (
    id VARCHAR(200) PRIMARY KEY,
    projection_type VARCHAR(100) NOT NULL,
    state JSONB NOT NULL,
    last_event_id UUID,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE work_items_view (
    id UUID PRIMARY KEY,
    status VARCHAR(50),
    prb_id UUID,
    assigned_roles TEXT[],
    complexity_score INTEGER,
    created_at TIMESTAMP,
    completed_at TIMESTAMP
);
"""

class EventStore:
    def __init__(self, db_pool):
        self.db = db_pool
        
    async def append_event(self, aggregate_id: str, event_type: str, data: dict):
        """Append event to event store"""
        async with self.db.acquire() as conn:
            await conn.execute("""
                INSERT INTO events (aggregate_id, aggregate_type, event_type, event_data, version)
                VALUES ($1, $2, $3, $4, 
                    (SELECT COALESCE(MAX(version), 0) + 1 FROM events WHERE aggregate_id = $1))
            """, aggregate_id, 'WorkItem', event_type, json.dumps(data))
    
    async def get_events(self, aggregate_id: str):
        """Replay events for aggregate"""
        async with self.db.acquire() as conn:
            rows = await conn.fetch("""
                SELECT * FROM events 
                WHERE aggregate_id = $1 
                ORDER BY version
            """, aggregate_id)
            return [dict(row) for row in rows]

class StateProjector:
    """CQRS read model projector"""
    
    def __init__(self, event_store, db_pool):
        self.event_store = event_store
        self.db = db_pool
        
    async def project_work_item_state(self, work_item_id: str):
        """Build current state from events"""
        events = await self.event_store.get_events(work_item_id)
        
        state = {'id': work_item_id, 'status': 'created'}
        
        for event in events:
            if event['event_type'] == 'WorkItemCreated':
                state.update(event['event_data'])
            elif event['event_type'] == 'PRBGenerated':
                state['prb_id'] = event['event_data']['prb_id']
            elif event['event_type'] == 'RolesAssigned':
                state['assigned_roles'] = event['event_data']['roles']
            elif event['event_type'] == 'WorkCompleted':
                state['status'] = 'completed'
                state['completed_at'] = event['created_at']
        
        return state
```

### 3. Pattern Recognition & Learning

The orchestration server MUST learn from patterns and adapt.

#### Required: Pattern Storage & ML Pipeline
```python
# ML dependencies
"""
scikit-learn==1.3.0     # Pattern classification
numpy==1.24.0           # Numerical operations
pandas==2.0.0           # Data manipulation
joblib==1.3.0           # Model persistence
"""

class PatternLearning:
    def __init__(self):
        self.pattern_db = self.init_pattern_storage()
        self.classifier = self.load_or_create_classifier()
        
    def init_pattern_storage(self):
        """Initialize pattern storage in PostgreSQL"""
        return {
            'work_patterns': [],      # Successful work patterns
            'failure_patterns': [],   # Failed attempts
            'role_patterns': [],      # Role assignment patterns
            'completion_patterns': [] # Completion verification patterns
        }
    
    def load_or_create_classifier(self):
        """Load existing classifier or create new"""
        try:
            return joblib.load('/models/work_classifier.pkl')
        except:
            from sklearn.ensemble import RandomForestClassifier
            return RandomForestClassifier(n_estimators=100)
    
    def extract_features(self, work_description: str, context: dict):
        """Extract features for ML classification"""
        features = {
            'word_count': len(work_description.split()),
            'has_implementation': 'implement' in work_description.lower(),
            'has_fix': 'fix' in work_description.lower(),
            'has_deploy': 'deploy' in work_description.lower(),
            'file_count': len(context.get('files', [])),
            'has_database': 'database' in work_description.lower(),
            'has_api': 'api' in work_description.lower(),
            'project_type': self.encode_project_type(context.get('project_type')),
        }
        return features
    
    def learn_from_outcome(self, work_item: dict, outcome: dict):
        """Update patterns based on work outcome"""
        pattern = {
            'work_description': work_item['description'],
            'predicted_complexity': work_item['complexity'],
            'actual_complexity': outcome.get('actual_complexity'),
            'predicted_duration': work_item.get('estimated_duration'),
            'actual_duration': outcome.get('actual_duration'),
            'success': outcome.get('success', False),
            'roles_used': work_item.get('assigned_roles'),
            'roles_needed': outcome.get('actual_roles_needed')
        }
        
        if pattern['success']:
            self.pattern_db['work_patterns'].append(pattern)
        else:
            self.pattern_db['failure_patterns'].append(pattern)
        
        # Retrain classifier periodically
        if len(self.pattern_db['work_patterns']) % 100 == 0:
            self.retrain_classifier()
```

### 4. Workflow Engine

The orchestration server MUST manage complex workflows and dependencies.

#### Required: Temporal or Custom Workflow Engine
```yaml
# Temporal workflow engine
services:
  temporal:
    image: temporalio/auto-setup:latest
    ports:
      - "7233:7233"
    environment:
      - DB=postgresql
      - DB_PORT=5432
      - POSTGRES_USER=temporal
      - POSTGRES_PWD=temporal
      - POSTGRES_SEEDS=postgres
    depends_on:
      - postgres
  
  temporal-admin-tools:
    image: temporalio/admin-tools:latest
    depends_on:
      - temporal
    stdin_open: true
    tty: true
```

```python
# Workflow implementation
from temporalio import workflow, activity
from datetime import timedelta

@workflow.defn
class OrchestrationWorkflow:
    @workflow.run
    async def run(self, work_description: str):
        # Step 1: Analyze work
        work_analysis = await workflow.execute_activity(
            analyze_work_activity,
            work_description,
            start_to_close_timeout=timedelta(seconds=30)
        )
        
        # Step 2: Check if PRB required
        if work_analysis['requires_prb']:
            # Step 3: Generate PRB
            prb = await workflow.execute_activity(
                generate_prb_activity,
                work_analysis,
                start_to_close_timeout=timedelta(seconds=30)
            )
            
            # Step 4: Assign roles
            roles = await workflow.execute_activity(
                assign_roles_activity,
                work_analysis,
                start_to_close_timeout=timedelta(seconds=30)
            )
            
            # Step 5: Create subagent
            subagent = await workflow.execute_activity(
                create_subagent_activity,
                {'prb': prb, 'roles': roles},
                start_to_close_timeout=timedelta(minutes=5)
            )
            
            # Step 6: Monitor execution
            result = await workflow.execute_activity(
                monitor_execution_activity,
                subagent['id'],
                start_to_close_timeout=timedelta(minutes=30),
                heartbeat_timeout=timedelta(seconds=30)
            )
            
            # Step 7: Verify completion
            verification = await workflow.execute_activity(
                verify_completion_activity,
                result,
                start_to_close_timeout=timedelta(seconds=60)
            )
            
            return verification
        
        return {'action': 'direct_execution'}

@activity.defn
async def analyze_work_activity(work_description: str):
    # Use RAG to retrieve context
    context = rag_system.retrieve_context(work_description)
    
    # Use ML classifier to predict complexity
    features = pattern_learning.extract_features(work_description, context)
    complexity = pattern_learning.classifier.predict([features])[0]
    
    return {
        'requires_prb': complexity > 'tiny',
        'complexity': complexity,
        'context': context
    }
```

### 5. Message Queue for Async Processing

The orchestration server MUST handle async operations and scaling.

#### Required: RabbitMQ or Redis Streams
```yaml
services:
  rabbitmq:
    image: rabbitmq:3-management-alpine
    ports:
      - "5672:5672"
      - "15672:15672"  # Management UI
    environment:
      - RABBITMQ_DEFAULT_USER=orchestration
      - RABBITMQ_DEFAULT_PASS=secure_password
    volumes:
      - rabbitmq_data:/var/lib/rabbitmq
```

```python
# Async task queue
import aio_pika
from celery import Celery

class AsyncOrchestrator:
    def __init__(self):
        self.celery = Celery('orchestration', broker='amqp://rabbitmq:5672')
        
    @celery.task
    def process_work_item(work_id: str):
        """Process work item asynchronously"""
        # Long-running orchestration logic
        pass
    
    @celery.task
    def verify_completion_async(work_id: str):
        """Verify completion in background"""
        # Complex verification logic
        pass
```

### 6. Monitoring & Observability

The orchestration server MUST be observable and debuggable.

#### Required: Metrics + Tracing + Logging
```yaml
services:
  prometheus:
    image: prom/prometheus:latest
    volumes:
      - ./prometheus.yml:/etc/prometheus/prometheus.yml
      - prometheus_data:/prometheus
    ports:
      - "9090:9090"
  
  grafana:
    image: grafana/grafana:latest
    ports:
      - "3001:3000"
    volumes:
      - grafana_data:/var/lib/grafana
      - ./grafana-dashboards:/etc/grafana/provisioning/dashboards
  
  jaeger:
    image: jaegertracing/all-in-one:latest
    ports:
      - "16686:16686"  # Jaeger UI
      - "14268:14268"  # Receive traces
    environment:
      - COLLECTOR_OTLP_ENABLED=true
  
  loki:
    image: grafana/loki:latest
    ports:
      - "3100:3100"
    volumes:
      - loki_data:/loki
```

```python
# Observability implementation
from prometheus_client import Counter, Histogram, Gauge
from opentelemetry import trace
from opentelemetry.exporter.jaeger import JaegerExporter
import structlog

# Metrics
work_items_created = Counter('orchestration_work_items_created', 'Work items created')
prb_generation_duration = Histogram('orchestration_prb_generation_seconds', 'PRB generation duration')
active_work_items = Gauge('orchestration_active_work_items', 'Currently active work items')

# Tracing
tracer = trace.get_tracer(__name__)

# Structured logging
logger = structlog.get_logger()

class ObservableOrchestrator:
    @tracer.start_as_current_span("orchestrate_work")
    def orchestrate_work(self, description: str):
        span = trace.get_current_span()
        span.set_attribute("work.description", description)
        
        work_items_created.inc()
        logger.info("work_item_created", description=description)
        
        with prb_generation_duration.time():
            prb = self.generate_prb(description)
        
        span.set_attribute("prb.id", prb['id'])
        return prb
```

## Complete Docker Infrastructure

```yaml
# docker-compose.complete.yaml
version: '3.8'

services:
  # Core Orchestration Server
  orchestration-mcp:
    build:
      context: .
      dockerfile: Dockerfile
    depends_on:
      - postgres
      - redis
      - qdrant
      - rabbitmq
      - temporal
    environment:
      - DATABASE_URL=postgresql://orchestration:pass@postgres:5432/orchestration
      - REDIS_URL=redis://redis:6379
      - QDRANT_URL=http://qdrant:6333
      - RABBITMQ_URL=amqp://orchestration:pass@rabbitmq:5672
      - TEMPORAL_URL=temporal:7233
      - JAEGER_AGENT_HOST=jaeger
      - JAEGER_AGENT_PORT=6831
    ports:
      - "3000:3000"
    volumes:
      - ./config:/app/config
      - ./models:/app/models
    mem_limit: 2g
    
  # Vector Database for RAG
  qdrant:
    image: qdrant/qdrant:latest
    ports:
      - "6333:6333"
    volumes:
      - qdrant_storage:/qdrant/storage
    mem_limit: 2g
    
  # PostgreSQL with Vector Support
  postgres:
    image: pgvector/pgvector:pg15
    environment:
      - POSTGRES_MULTIPLE_DATABASES=orchestration,temporal
      - POSTGRES_PASSWORD=secure_password
    volumes:
      - postgres_data:/var/lib/postgresql/data
      - ./init.sql:/docker-entrypoint-initdb.d/
    mem_limit: 2g
    
  # Redis for Caching
  redis:
    image: redis:7-alpine
    volumes:
      - redis_data:/data
    mem_limit: 512m
    
  # Message Queue
  rabbitmq:
    image: rabbitmq:3-management-alpine
    ports:
      - "5672:5672"
      - "15672:15672"
    volumes:
      - rabbitmq_data:/var/lib/rabbitmq
    mem_limit: 1g
    
  # Workflow Engine
  temporal:
    image: temporalio/auto-setup:latest
    ports:
      - "7233:7233"
    environment:
      - DB=postgresql
      - DB_PORT=5432
      - POSTGRES_USER=temporal
      - POSTGRES_PWD=temporal
      - POSTGRES_SEEDS=postgres
    depends_on:
      - postgres
    mem_limit: 1g
    
  # Monitoring Stack
  prometheus:
    image: prom/prometheus:latest
    volumes:
      - ./prometheus.yml:/etc/prometheus/prometheus.yml
      - prometheus_data:/prometheus
    ports:
      - "9090:9090"
    mem_limit: 512m
    
  grafana:
    image: grafana/grafana:latest
    ports:
      - "3001:3000"
    volumes:
      - grafana_data:/var/lib/grafana
    depends_on:
      - prometheus
      - loki
    mem_limit: 512m
    
  jaeger:
    image: jaegertracing/all-in-one:latest
    ports:
      - "16686:16686"
    mem_limit: 512m
    
  loki:
    image: grafana/loki:latest
    ports:
      - "3100:3100"
    volumes:
      - loki_data:/loki
    mem_limit: 512m

volumes:
  postgres_data:
  qdrant_storage:
  redis_data:
  rabbitmq_data:
  prometheus_data:
  grafana_data:
  loki_data:
  temporal_data:

networks:
  default:
    driver: bridge
```

## Python Dependencies

```txt
# requirements.txt
# Core
fastapi==0.109.0
uvicorn[standard]==0.27.0
pydantic==2.5.0

# AI/ML
sentence-transformers==2.2.2
scikit-learn==1.3.0
numpy==1.24.0
pandas==2.0.0
joblib==1.3.0
tiktoken==0.5.1

# Vector Database
qdrant-client==1.7.0
pgvector==0.2.3

# Database
asyncpg==0.29.0
redis==5.0.1
sqlalchemy==2.0.23

# Message Queue
aio-pika==9.3.0
celery==5.3.4

# Workflow
temporalio==1.4.0

# Observability
prometheus-client==0.19.0
opentelemetry-api==1.21.0
opentelemetry-sdk==1.21.0
opentelemetry-exporter-jaeger==1.21.0
structlog==23.2.0

# Utils
pyyaml==6.0.1
python-multipart==0.0.6
httpx==0.25.2
```

## System Requirements

### Minimum Production Deployment
- **CPU**: 4 cores
- **RAM**: 8GB
- **Storage**: 50GB SSD
- **Network**: 100 Mbps

### Recommended Production Deployment
- **CPU**: 8 cores
- **RAM**: 16GB
- **Storage**: 200GB SSD
- **Network**: 1 Gbps
- **GPU**: Optional for ML acceleration

### Docker Resource Allocation
```yaml
# Total resource requirements
# Minimum: 8GB RAM, 4 CPU cores
# Recommended: 16GB RAM, 8 CPU cores

Service          | Min RAM | Rec RAM | CPU
-----------------|---------|---------|-----
orchestration    | 1GB     | 2GB     | 1
postgres         | 1GB     | 2GB     | 1
qdrant           | 1GB     | 2GB     | 1
redis            | 256MB   | 512MB   | 0.5
rabbitmq         | 512MB   | 1GB     | 0.5
temporal         | 512MB   | 1GB     | 1
monitoring       | 1GB     | 2GB     | 1
-----------------|---------|---------|-----
TOTAL            | ~6GB    | ~12GB   | 6
```

## The Reality

This is what's ACTUALLY needed for a proper AI orchestration system:
1. **RAG system** for context awareness (Qdrant + embeddings)
2. **Event sourcing** for state management
3. **Pattern learning** for adaptation
4. **Workflow engine** for complex orchestration
5. **Message queue** for async processing
6. **Full observability** stack

Without these, you're not building an orchestration system - you're building a simple rule engine.