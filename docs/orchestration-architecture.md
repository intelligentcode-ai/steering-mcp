# Orchestration MCP Architecture

## System Overview

The Orchestration MCP server acts as a behavioral enforcement and coordination layer between Claude Code and its agents, ensuring proper work patterns and preventing common anti-patterns.

## Core Architecture

### Component Layers

```
┌─────────────────────────────────────┐
│         Claude Code UI              │
├─────────────────────────────────────┤
│      MCP Protocol (stdin/stdout)    │
├─────────────────────────────────────┤
│    Orchestration MCP Container      │
│  ┌─────────────────────────────┐   │
│  │  Behavioral Enforcement     │   │
│  ├─────────────────────────────┤   │
│  │  AI Decision Engine         │   │
│  ├─────────────────────────────┤   │
│  │  Pattern Detection          │   │
│  ├─────────────────────────────┤   │
│  │  PRB Generation             │   │
│  ├─────────────────────────────┤   │
│  │  State Management           │   │
│  └─────────────────────────────┘   │
└─────────────────────────────────────┘
```

### Communication Flow

1. **Input**: Claude Code sends work requests via MCP protocol
2. **Analysis**: Orchestration server analyzes intent and context
3. **Decision**: AI-powered decision on proper execution pattern
4. **Enforcement**: Returns rules that Claude must follow
5. **Execution**: Claude executes work following enforced patterns

## Behavioral Enforcement Patterns

### Anti-Pattern Detection

```python
class AntiPatternDetector:
    patterns = {
        "main_scope_work": {
            "detect": ["I'll implement", "Let me fix", "Going to create"],
            "enforce": "MUST use subagent with PRB"
        },
        "missing_prb": {
            "detect": ["direct file edits", "no documentation"],
            "enforce": "REQUIRES PRB generation first"
        },
        "false_completion": {
            "detect": ["work complete", "finished", "done"],
            "enforce": "MUST validate with checklist"
        }
    }
```

### Enforcement Rules

The MCP returns structured rules that Claude MUST follow:

```python
{
    "enforcement": {
        "mandatory": [
            "USE_SUBAGENT",
            "GENERATE_PRB",
            "INVOLVE_SPECIALISTS"
        ],
        "forbidden": [
            "MAIN_SCOPE_EXECUTION",
            "DIRECT_FILE_MODIFICATION",
            "SKIP_VALIDATION"
        ],
        "validation": {
            "completion_checklist": [...],
            "required_specialists": ["@Developer", "@QA-Engineer"]
        }
    }
}
```

## AI Integration Architecture

### Mode 1: Host AI Leverage

```python
class HostAIOrchestrator:
    """Returns enforcement rules for Claude to execute"""
    
    def orchestrate(self, request):
        # Analyze request
        intent = self.detect_intent(request)
        
        # Generate enforcement
        return {
            "instruction": "ANALYZE_AND_EXECUTE",
            "prompt": self.build_analysis_prompt(request),
            "enforce_structure": True,
            "required_actions": self.get_required_actions(intent)
        }
```

### Mode 2: External AI Services

```python
class ExternalAIOrchestrator:
    """Uses external AI for decision making"""
    
    def __init__(self):
        self.ai = OpenAI(api_key=os.getenv("OPENAI_API_KEY"))
        
    async def orchestrate(self, request):
        # Get AI decision
        response = await self.ai.chat.completions.create(
            model="gpt-4-turbo",
            messages=[
                {"role": "system", "content": self.get_system_prompt()},
                {"role": "user", "content": request}
            ],
            response_format={"type": "json_object"}
        )
        
        return self.enforce_decision(response)
```

### Mode 3: Hybrid Approach

```python
class HybridOrchestrator:
    """Combines host leverage with optional external AI"""
    
    def orchestrate(self, request):
        # Try host AI first
        if self.can_leverage_host(request):
            return self.host_enforcement(request)
        
        # Fall back to external if available
        if self.has_external_ai():
            return self.external_decision(request)
        
        # Final fallback to patterns
        return self.pattern_based_rules(request)
```

## State Management

### PostgreSQL for State (Docker Compose)

```python
class StateManager:
    def __init__(self):
        # Connect to PostgreSQL running in docker-compose
        self.db = psycopg2.connect(
            host="host.docker.internal",  # or service name in compose
            port=5432,
            database="orchestration",
            user="orchestrator",
            password=os.getenv("POSTGRES_PASSWORD")
        )
    
    def track_work(self, work_id, description, status):
        cursor = self.db.cursor()
        cursor.execute("""
            INSERT INTO work_items (id, description, status, created_at)
            VALUES (%s, %s, %s, NOW())
        """, (work_id, description, status))
        self.db.commit()
```

### Qdrant for Vector Search (Docker Compose)

```python
class ContextManager:
    def __init__(self):
        # Connect to Qdrant running in docker-compose
        self.vectors = QdrantClient(
            host="host.docker.internal",  # or service name
            port=6333
        )
        self.embedder = SentenceTransformer('all-MiniLM-L6-v2')
    
    def index_project(self, project_path):
        # Index project files for context-aware decisions
        vectors = []
        for file in Path(project_path).rglob("*.py"):
            content = file.read_text()
            embedding = self.embedder.encode(content)
            vectors.append({
                "id": str(file),
                "vector": embedding,
                "payload": {"content": content}
            })
        
        self.vectors.upsert(
            collection_name="orchestration",
            points=vectors
        )
```

## PRB Generation System

### Template-Based Generation

```python
class PRBGenerator:
    def generate(self, work_description, context):
        # Select template based on complexity
        complexity = self.assess_complexity(work_description)
        template = self.get_template(complexity)
        
        # Fill template with context
        prb = self.fill_template(template, {
            "description": work_description,
            "context": context,
            "specialists": self.identify_specialists(work_description),
            "validation": self.generate_validation_checklist()
        })
        
        return prb
```

### Specialist Assignment

```python
class SpecialistAssigner:
    def assign_roles(self, work_type, project_context):
        # Two-factor analysis
        factor1 = self.analyze_project_scope(project_context)
        factor2 = self.analyze_work_type(work_type)
        
        # Matrix-based assignment
        return self.role_matrix[factor1][factor2]
```

## Deployment Architectures

### Cloud Services Deployment

```yaml
services:
  orchestration-mcp:
    image: orchestration-mcp:cloud
    environment:
      - AI_PROVIDER=openai
      - OPENAI_API_KEY=${OPENAI_API_KEY}
      - VECTOR_DB=pinecone
      - PINECONE_KEY=${PINECONE_KEY}
      - DATABASE=supabase
      - SUPABASE_URL=${SUPABASE_URL}
      - CACHE=upstash
      - UPSTASH_URL=${UPSTASH_URL}
```

### Local Power User Deployment

```yaml
# Pre-running services (docker-compose)
services:
  postgres:
    image: postgres:15-alpine
    ports: ["5432:5432"]
  
  redis:
    image: redis:7-alpine
    ports: ["6379:6379"]
  
  qdrant:
    image: qdrant/qdrant
    ports: ["6333:6333"]

# Lightweight MCP client connects to services
orchestration-client:
  image: orchestration-mcp:client
  extra_hosts:
    - "host.docker.internal:host-gateway"
```


## Security Considerations

### API Key Management
- Environment variable injection
- Never hardcoded in images
- Support for multiple providers
- Secure token refresh for CLI tools

### Data Isolation
- Read-only project mounting
- Isolated data volumes
- No credential storage in state
- Encrypted communication where applicable

## Performance Characteristics

| Deployment Mode | Container Size | Response Time | AI Latency | Cost/Month |
|----------------|---------------|---------------|------------|------------|
| Host Leverage | ~100MB | <100ms | 0ms | $0 |
| Cloud Services | ~150MB | 1-3s | 1-2s | $50-500 |
| Docker Compose | ~100MB | 200-500ms | 1-2s | API only |

## Integration Points

### MCP Protocol
- Standard stdin/stdout communication
- JSON-RPC 2.0 messages
- Tool registration and discovery
- Async response handling

### REST API (Optional)
- HTTP endpoints for network access
- WebSocket for real-time events
- Same core orchestration logic
- Authentication via API keys

## Monitoring and Observability

### Metrics
- Work pattern detection rates
- Anti-pattern prevention success
- PRB generation quality
- Specialist involvement rates
- Completion validation accuracy

### Logging
- Structured JSON logs
- Decision audit trail
- Pattern learning events
- Error tracking and recovery

## Future Enhancements

### Planned
- Pattern learning and adaptation
- Multi-agent coordination
- Advanced context understanding
- Custom enforcement rules

### Experimental
- Local LLM integration (when feasible)
- Federated learning across instances
- Real-time collaboration features
- Visual workflow designer

---

*This architecture document represents the consolidated, production-ready design for the Orchestration MCP server.*