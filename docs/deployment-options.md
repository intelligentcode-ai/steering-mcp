# Orchestration MCP Deployment Options

## Primary Deployment Models

This document details the two recommended deployment approaches for the Orchestration MCP server, both designed to work within MCP's single-container constraints while providing full AI capabilities.

## Option 2: Cloud Services Deployment (SaaS Model)

### Overview
Leverage managed cloud services for all infrastructure needs, resulting in a lightweight container that connects to external services.

### Architecture

```
┌──────────────────────────────┐
│   Lightweight MCP Container  │
│      (~150MB, stateless)     │
└──────────┬───────────────────┘
           │
    ┌──────┴──────┬──────────┬─────────┐
    ▼             ▼          ▼         ▼
┌─────────┐ ┌──────────┐ ┌─────────────────┐
│ OpenAI  │ │  Milvus  │ │    Cassandra    │
│   API   │ │ Vector DB│ │  (State+Cache)  │
└─────────┘ └──────────┘ └─────────────────┘
  (AI)      (LF AI)      (Apache Foundation)
            Foundation
```

### Implementation

```python
# cloud_orchestrator.py
import os
import subprocess
from typing import Optional
from openai import OpenAI
from anthropic import Anthropic
import google.generativeai as genai
from pymilvus import connections, Collection
from cassandra.cluster import Cluster
from cassandra.auth import PlainTextAuthProvider

class MultiAIProvider:
    """Flexible AI provider supporting multiple backends"""
    
    def __init__(self):
        self.provider = os.getenv("AI_PROVIDER", "multi")
        self.providers = {}
        
        # Initialize available providers
        if os.getenv("OPENAI_API_KEY"):
            self.providers["openai"] = OpenAI(api_key=os.getenv("OPENAI_API_KEY"))
        
        if os.getenv("ANTHROPIC_API_KEY"):
            self.providers["anthropic"] = Anthropic(api_key=os.getenv("ANTHROPIC_API_KEY"))
        
        if os.getenv("GEMINI_API_KEY"):
            genai.configure(api_key=os.getenv("GEMINI_API_KEY"))
            self.providers["gemini"] = genai.GenerativeModel("gemini-pro")
        
        if os.getenv("OLLAMA_HOST"):
            self.providers["ollama"] = {"host": os.getenv("OLLAMA_HOST")}
        
        if os.path.exists(os.getenv("CLAUDE_CLI_PATH", "")):
            self.providers["claude-cli"] = {"path": os.getenv("CLAUDE_CLI_PATH")}
        
        if os.path.exists(os.getenv("GEMINI_CLI_PATH", "")):
            self.providers["gemini-cli"] = {"path": os.getenv("GEMINI_CLI_PATH")}
    
    async def get_completion(self, prompt: str, provider: Optional[str] = None):
        """Get completion from specified or best available provider"""
        
        # Use specified provider or find first available
        if provider and provider in self.providers:
            use_provider = provider
        else:
            use_provider = next(iter(self.providers.keys()))
        
        if use_provider == "openai":
            response = await self.providers["openai"].chat.completions.create(
                model="gpt-4-turbo",
                messages=[{"role": "user", "content": prompt}]
            )
            return response.choices[0].message.content
        
        elif use_provider == "anthropic":
            response = self.providers["anthropic"].messages.create(
                model="claude-3-opus-20240229",
                messages=[{"role": "user", "content": prompt}]
            )
            return response.content[0].text
        
        elif use_provider == "gemini":
            response = self.providers["gemini"].generate_content(prompt)
            return response.text
        
        elif use_provider == "ollama":
            # Call Ollama API
            import httpx
            async with httpx.AsyncClient() as client:
                response = await client.post(
                    f"{self.providers['ollama']['host']}/api/generate",
                    json={"model": "llama2", "prompt": prompt}
                )
                return response.json()["response"]
        
        elif use_provider == "claude-cli":
            # Use Claude CLI
            result = subprocess.run(
                [self.providers["claude-cli"]["path"], "chat", "--message", prompt],
                capture_output=True, text=True
            )
            return result.stdout
        
        elif use_provider == "gemini-cli":
            # Use Gemini CLI  
            result = subprocess.run(
                [self.providers["gemini-cli"]["path"], "generate", "--prompt", prompt],
                capture_output=True, text=True
            )
            return result.stdout

class CloudOrchestrationServer:
    def __init__(self):
        # Multi-AI provider support
        self.ai = MultiAIProvider()
        
        # Milvus for vector search (FOSS, LF AI Foundation)
        connections.connect(
            host=os.getenv("MILVUS_HOST"),
            port=os.getenv("MILVUS_PORT", "19530")
        )
        self.collection = Collection("orchestration")
        
        # Cassandra for state AND cache (Apache Foundation)
        auth = PlainTextAuthProvider(
            username=os.getenv("CASSANDRA_USER"),
            password=os.getenv("CASSANDRA_PASSWORD")
        )
        self.cluster = Cluster(
            [os.getenv("CASSANDRA_HOST")],
            auth_provider=auth
        )
        self.session = self.cluster.connect()
        self.session.set_keyspace("orchestration")
    
    async def orchestrate_work(self, description: str):
        # Check cache in Cassandra
        cache_query = "SELECT response FROM cache WHERE key = ? AND ttl > toTimestamp(now())"
        cached = self.session.execute(cache_query, [f"work:{description[:50]}"])
        if cached:
            return cached[0].response
        
        # Get context from Milvus
        search_params = {"metric_type": "L2", "params": {"nprobe": 10}}
        results = self.collection.search(
            data=[self.embed(description)],
            anns_field="embedding",
            param=search_params,
            limit=5
        )
        
        # AI decision (using multi-provider)
        prompt = f"System: {self.system_prompt}\nContext: {results}\nWork: {description}"
        response = await self.ai.get_completion(prompt)
        
        # Store in Cassandra
        insert_query = """
            INSERT INTO work_items (id, description, response, created_at)
            VALUES (uuid(), ?, ?, toTimestamp(now()))
        """
        self.session.execute(insert_query, [description, response])
        
        # Cache with TTL in Cassandra
        cache_insert = """
            INSERT INTO cache (key, response)
            VALUES (?, ?)
            USING TTL 300
        """
        self.session.execute(cache_insert, [f"work:{description[:50]}", response])
        
        return response
```

### Dockerfile

```dockerfile
FROM python:3.11-alpine

WORKDIR /app

# Minimal dependencies - all services are external
RUN pip install --no-cache-dir \
    openai==1.12.0 \
    pymilvus==2.3.0 \
    cassandra-driver==3.28.0 \
    fastapi==0.109.0 \
    uvicorn==0.27.0

COPY cloud_orchestrator.py .
COPY mcp_handler.py .

CMD ["python", "-u", "mcp_handler.py"]
```

### Deployment Configuration

```yaml
# docker-compose.yaml (for local testing)
version: '3.8'

services:
  orchestration-cloud:
    build:
      context: .
      dockerfile: Dockerfile.cloud
    image: orchestration-mcp:cloud
    container_name: orchestration-cloud
    environment:
      # AI Provider (flexible - choose one or multiple)
      - AI_PROVIDER=${AI_PROVIDER:-multi}  # openai|anthropic|ollama|gemini|claude-cli|multi
      - OPENAI_API_KEY=${OPENAI_API_KEY}
      - ANTHROPIC_API_KEY=${ANTHROPIC_API_KEY}
      - GEMINI_API_KEY=${GEMINI_API_KEY}
      - OLLAMA_HOST=${OLLAMA_HOST:-http://localhost:11434}
      - CLAUDE_CLI_PATH=${CLAUDE_CLI_PATH:-/usr/local/bin/claude}
      - GEMINI_CLI_PATH=${GEMINI_CLI_PATH:-/usr/local/bin/gemini}
      
      # Milvus Vector Database (FOSS - LF AI Foundation)
      - MILVUS_HOST=${MILVUS_HOST}
      - MILVUS_PORT=${MILVUS_PORT:-19530}
      
      # Cassandra (FOSS - Apache Foundation)
      - CASSANDRA_HOST=${CASSANDRA_HOST}
      - CASSANDRA_USER=${CASSANDRA_USER}
      - CASSANDRA_PASSWORD=${CASSANDRA_PASSWORD}
    
    stdin_open: true
    tty: true
    
    # Optional REST API
    ports:
      - "3000:3000"
```

### Cost Analysis (Self-Hosted FOSS)

| Service | Software | Monthly Cost | Notes |
|---------|----------|--------------|-------|
| AI (Choose) | | | |
| - OpenAI API | GPT-4 | $50-300 | Commercial API |
| - Anthropic API | Claude | $50-300 | Commercial API |
| - Gemini API | Gemini | $50-200 | Commercial API |
| - Ollama | Llama/Mistral | $0 | Self-hosted FOSS |
| - Claude CLI | Via subscription | $0* | Uses existing sub |
| - Gemini CLI | Via subscription | $0* | Uses existing sub |
| Vector DB | Milvus (LF AI) | $0 | Self-hosted FOSS |
| Database+Cache | Cassandra (Apache) | $0 | Self-hosted FOSS |
| **Total** | | **$0-300+** | Depends on AI choice |

### Advantages
- **Full FOSS Stack**: Only AI API is proprietary
- **No Vendor Lock-in**: All components replaceable
- **Data Sovereignty**: Complete control over data
- **Cost Effective**: Only pay for AI API
- **Foundation-Backed**: Stable, community-driven projects

### Disadvantages
- **Self-Management Required**: You manage infrastructure
- **Scaling Complexity**: Manual scaling needed
- **Internet Required**: For AI API calls
- **Setup Complexity**: Initial configuration needed

## Option 3: Docker Compose Stack + Lightweight Client (Local Development)

### Overview
**PROPER INFRASTRUCTURE**: Run real database services via docker-compose (PostgreSQL, Redis, Qdrant), then use a lightweight MCP client container that connects to them. This is the PRIMARY local development approach - NOT embedded databases.

### Architecture

```
Step 1: Start Infrastructure (once)
┌─────────────────────────────────────┐
│      docker-compose up -d           │
├──────────┬──────────┬───────────────┤
│PostgreSQL│  Redis   │   Qdrant      │
│  :5432   │  :6379   │   :6333       │
└──────────┴──────────┴───────────────┘

Step 2: Run MCP Client
┌─────────────────────────────────────┐
│    Lightweight MCP Client (~100MB)  │
│    Connects to host.docker.internal │
└─────────────────────────────────────┘
```

### Infrastructure Setup

```yaml
# docker-compose.services.yaml
version: '3.8'

services:
  postgres:
    image: postgres:15-alpine
    container_name: orch-postgres
    environment:
      POSTGRES_DB: orchestration
      POSTGRES_USER: orchestrator
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD:-secure_password}
    ports:
      - "5432:5432"
    volumes:
      - postgres-data:/var/lib/postgresql/data
    restart: unless-stopped
  
  redis:
    image: redis:7-alpine
    container_name: orch-redis
    ports:
      - "6379:6379"
    volumes:
      - redis-data:/data
    restart: unless-stopped
  
  qdrant:
    image: qdrant/qdrant:latest
    container_name: orch-qdrant
    ports:
      - "6333:6333"
      - "6334:6334"  # gRPC port
    volumes:
      - qdrant-data:/qdrant/storage
    restart: unless-stopped

volumes:
  postgres-data:
  redis-data:
  qdrant-data:
```

### Setup Script

```bash
#!/bin/bash
# setup-orchestration.sh

echo "Setting up Orchestration Infrastructure..."

# Check if services are already running
if docker ps | grep -q "orch-postgres"; then
    echo "Services already running!"
    exit 0
fi

# Start services
docker-compose -f docker-compose.services.yaml up -d

# Wait for services to be ready
echo "Waiting for services to start..."
sleep 5

# Check PostgreSQL
until docker exec orch-postgres pg_isready; do
    echo "Waiting for PostgreSQL..."
    sleep 2
done

# Check Redis
until docker exec orch-redis redis-cli ping | grep -q PONG; do
    echo "Waiting for Redis..."
    sleep 2
done

# Check Qdrant
until curl -s http://localhost:6333/health | grep -q "ok"; do
    echo "Waiting for Qdrant..."
    sleep 2
done

echo "✅ All services running!"
echo ""
echo "Services available at:"
echo "  PostgreSQL: localhost:5432"
echo "  Redis:      localhost:6379"
echo "  Qdrant:     localhost:6333"
echo ""
echo "Now run the MCP client with:"
echo "  docker run -i orchestration-mcp:client"
```

### Client Implementation

```python
# client_orchestrator.py
import os
import psycopg2
import redis
from qdrant_client import QdrantClient
from openai import OpenAI

class ClientOrchestrator:
    def __init__(self):
        # Connect to pre-running services
        # Use host.docker.internal when running in Docker
        host = "host.docker.internal" if self.in_docker() else "localhost"
        
        # PostgreSQL for state
        self.db = psycopg2.connect(
            host=f"{host}",
            port=5432,
            database="orchestration",
            user="orchestrator",
            password=os.getenv("POSTGRES_PASSWORD", "secure_password")
        )
        
        # Redis for cache
        self.cache = redis.Redis(
            host=host,
            port=6379,
            decode_responses=True
        )
        
        # Qdrant for vectors
        self.vectors = QdrantClient(
            host=host,
            port=6333
        )
        
        # AI provider
        self.ai = OpenAI(api_key=os.getenv("OPENAI_API_KEY"))
    
    def in_docker(self):
        """Check if running inside Docker"""
        return os.path.exists("/.dockerenv")
    
    async def orchestrate_work(self, description: str):
        # Check cache
        cached = self.cache.get(f"work:{description[:50]}")
        if cached:
            return json.loads(cached)
        
        # Search vectors for context
        search_result = self.vectors.search(
            collection_name="orchestration",
            query_vector=self.embed(description),
            limit=5
        )
        
        # Get AI decision
        response = await self.ai_decision(description, search_result)
        
        # Store in PostgreSQL
        cursor = self.db.cursor()
        cursor.execute("""
            INSERT INTO work_items (description, response, created_at)
            VALUES (%s, %s, NOW())
        """, (description, json.dumps(response)))
        self.db.commit()
        
        # Cache for 5 minutes
        self.cache.setex(
            f"work:{description[:50]}",
            300,
            json.dumps(response)
        )
        
        return response
```

### Client Dockerfile

```dockerfile
# Dockerfile.client
FROM python:3.11-alpine

WORKDIR /app

# Client libraries only - services run externally
RUN apk add --no-cache postgresql-dev gcc musl-dev && \
    pip install --no-cache-dir \
    psycopg2==2.9.9 \
    redis==5.0.1 \
    qdrant-client==1.7.0 \
    openai==1.12.0 \
    fastapi==0.109.0

COPY client_orchestrator.py .
COPY mcp_handler.py .

# Add host.docker.internal support
CMD ["python", "-u", "mcp_handler.py"]
```

### Claude Code Configuration

```json
{
  "mcpServers": {
    "orchestration": {
      "command": "docker",
      "args": [
        "run",
        "-i",
        "--rm",
        "--add-host", "host.docker.internal:host-gateway",
        "-e", "OPENAI_API_KEY=${OPENAI_API_KEY}",
        "-v", "${workspaceFolder}:/project:ro",
        "orchestration-mcp:client"
      ]
    }
  }
}
```

### Management Commands

```bash
# Start infrastructure
./setup-orchestration.sh

# Stop infrastructure
docker-compose -f docker-compose.services.yaml down

# View logs
docker-compose -f docker-compose.services.yaml logs -f

# Reset data
docker-compose -f docker-compose.services.yaml down -v
```

### Advantages
- **Full Local Control**: Everything runs locally
- **One-time Setup**: Services persist between sessions
- **Fast Response**: No internet latency for DB/cache
- **Cost Effective**: Only pay for AI API
- **Development Friendly**: Easy to debug and monitor

### Disadvantages
- **Manual Setup**: Requires initial configuration
- **Resource Usage**: Services consume memory/CPU
- **Maintenance**: User manages infrastructure
- **Local Only**: Not suitable for production

## Comparison Matrix

| Aspect | Cloud Services (Option 2) | Pre-Running Services (Option 3) |
|--------|--------------------------|----------------------------------|
| **Setup Complexity** | Simple (API keys only) | Medium (docker-compose) |
| **Container Size** | ~150MB | ~100MB |
| **Monthly Cost** | $155-405+ | API costs only (~$50) |
| **Response Time** | 1-3 seconds | 200-500ms |
| **Internet Required** | Yes (always) | Yes (AI only) |
| **Scalability** | Automatic | Manual |
| **Maintenance** | None | User managed |
| **Best For** | Production/SaaS | Local development |

## Deployment Recommendations

### For SaaS Product
**Use Option 2 (Cloud Services)**
- Professional infrastructure
- Automatic scaling
- Global availability
- No maintenance burden

### For Local Development
**Use Option 3 (Pre-Running Services)**
- Full control
- Fast iteration
- Cost effective
- Debuggable

### For Enterprise Deployment
**Hybrid Approach**
- Option 3 architecture
- Self-hosted services
- Private AI endpoints
- Full data control

## Migration Path

```
Development → Local Testing → Production
Option 3    → Option 3      → Option 2
(iterate)   → (validate)    → (deploy)
```

---

*These two deployment options provide flexible, practical solutions for different use cases while respecting MCP's single-container constraint.*