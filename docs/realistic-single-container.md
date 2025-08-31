# Realistic Single-Container MCP Implementation

## The Problem: MCP Integration Constraints

Claude Code starts MCPs like this:
```json
{
  "mcpServers": {
    "orchestration": {
      "command": "docker",
      "args": ["run", "-i", "orchestration-mcp:latest"]
    }
  }
}
```

**NOT** like this:
```json
// This WON'T work!
"command": "docker-compose",
"args": ["up"]
```

## Solution 1: All-in-One Container (Embedded Databases)

### Single Container with Embedded Components

```dockerfile
# Dockerfile.allinone
FROM python:3.11-slim

# Install embedded databases
RUN apt-get update && apt-get install -y \
    sqlite3 \
    git \
    curl \
    && rm -rf /var/lib/apt/lists/*

WORKDIR /app

# Python dependencies (lightweight alternatives)
RUN pip install --no-cache-dir \
    fastapi==0.109.0 \
    uvicorn==0.27.0 \
    # Embedded vector DB instead of Qdrant
    chromadb==0.4.22 \
    # SQLite instead of PostgreSQL
    sqlalchemy==2.0.23 \
    # File-based cache instead of Redis
    diskcache==5.6.3 \
    # Embeddings
    sentence-transformers==2.2.2 \
    # AI providers
    openai==1.12.0 \
    anthropic==0.18.0

COPY embedded_orchestrator.py .

# Single process startup
CMD ["python", "-u", "embedded_orchestrator.py"]
```

### Embedded Implementation

```python
# embedded_orchestrator.py
import os
import json
import sqlite3
from pathlib import Path
import chromadb
from chromadb.config import Settings
import diskcache
from sentence_transformers import SentenceTransformer
from sqlalchemy import create_engine
from fastapi import FastAPI
import sys

class EmbeddedOrchestrator:
    """Single-container orchestrator with embedded components"""
    
    def __init__(self):
        # Use /data directory inside container for persistence
        self.data_dir = Path("/data")
        self.data_dir.mkdir(exist_ok=True)
        
        # Embedded SQLite (instead of PostgreSQL)
        self.db = sqlite3.connect(
            str(self.data_dir / "orchestration.db"),
            check_same_thread=False
        )
        self._init_database()
        
        # Embedded ChromaDB (instead of Qdrant)
        self.vector_db = chromadb.PersistentClient(
            path=str(self.data_dir / "chroma"),
            settings=Settings(anonymized_telemetry=False)
        )
        self.collection = self.vector_db.get_or_create_collection("project_context")
        
        # File-based cache (instead of Redis)
        self.cache = diskcache.Cache(str(self.data_dir / "cache"))
        
        # Embeddings model (small, runs locally)
        self.embedder = SentenceTransformer('all-MiniLM-L6-v2')
        
        # AI provider (API-based)
        self.init_ai_provider()
    
    def _init_database(self):
        """Create tables in SQLite"""
        cursor = self.db.cursor()
        
        cursor.execute("""
            CREATE TABLE IF NOT EXISTS work_items (
                id TEXT PRIMARY KEY,
                description TEXT,
                complexity TEXT,
                status TEXT,
                created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
            )
        """)
        
        cursor.execute("""
            CREATE TABLE IF NOT EXISTS patterns (
                id TEXT PRIMARY KEY,
                pattern_type TEXT,
                pattern_data TEXT,
                success_count INTEGER DEFAULT 0,
                failure_count INTEGER DEFAULT 0
            )
        """)
        
        self.db.commit()
    
    def index_project_context(self, project_path: str):
        """Index project files into embedded vector DB"""
        documents = []
        metadatas = []
        ids = []
        
        # Scan project files
        for file_path in Path(project_path).rglob("*.py"):
            with open(file_path) as f:
                content = f.read()
                
            documents.append(content)
            metadatas.append({
                "path": str(file_path),
                "type": "source_code"
            })
            ids.append(str(file_path))
        
        # Generate embeddings
        embeddings = self.embedder.encode(documents)
        
        # Store in ChromaDB
        self.collection.add(
            embeddings=embeddings.tolist(),
            documents=documents,
            metadatas=metadatas,
            ids=ids
        )
    
    def retrieve_context(self, query: str, k: int = 5):
        """Retrieve relevant context from embedded vector DB"""
        
        # Check cache first
        cache_key = f"context:{query[:50]}"
        cached = self.cache.get(cache_key)
        if cached:
            return cached
        
        # Query vector DB
        query_embedding = self.embedder.encode([query])
        
        results = self.collection.query(
            query_embeddings=query_embedding.tolist(),
            n_results=k
        )
        
        context = {
            'documents': results['documents'][0] if results['documents'] else [],
            'metadatas': results['metadatas'][0] if results['metadatas'] else []
        }
        
        # Cache for 5 minutes
        self.cache.set(cache_key, context, expire=300)
        
        return context
    
    async def orchestrate_work(self, description: str):
        """Main orchestration logic"""
        
        # 1. Retrieve context from embedded vector DB
        context = self.retrieve_context(description)
        
        # 2. Check patterns in SQLite
        cursor = self.db.cursor()
        cursor.execute(
            "SELECT * FROM patterns WHERE pattern_type = 'work' ORDER BY success_count DESC LIMIT 5"
        )
        patterns = cursor.fetchall()
        
        # 3. Build prompt with context
        prompt = self.build_prompt(description, context, patterns)
        
        # 4. Get AI decision (using API)
        ai_response = await self.ai_provider.analyze(prompt)
        
        # 5. Store in SQLite
        cursor.execute(
            "INSERT INTO work_items (id, description, complexity, status) VALUES (?, ?, ?, ?)",
            (generate_id(), description, ai_response.get('complexity'), 'created')
        )
        self.db.commit()
        
        # 6. Update patterns
        self.update_patterns(description, ai_response)
        
        return ai_response
    
    def handle_stdin(self):
        """MCP protocol handler"""
        while True:
            try:
                line = sys.stdin.readline()
                if not line:
                    break
                
                request = json.loads(line)
                
                # Handle MCP protocol
                if request.get('method') == 'tools/call':
                    tool = request['params']['name']
                    args = request['params']['arguments']
                    
                    if tool == 'orchestrate_work':
                        result = asyncio.run(self.orchestrate_work(args['description']))
                        response = {"result": result}
                    else:
                        response = {"error": "Unknown tool"}
                else:
                    response = {"error": "Unknown method"}
                
                print(json.dumps(response))
                sys.stdout.flush()
                
            except Exception as e:
                print(json.dumps({"error": str(e)}))
                sys.stdout.flush()

if __name__ == "__main__":
    orchestrator = EmbeddedOrchestrator()
    
    # Index project on startup (if mounted)
    if os.path.exists("/project"):
        orchestrator.index_project_context("/project")
    
    orchestrator.handle_stdin()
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
        "-v", "${workspaceFolder}:/project:ro",
        "-v", "orchestration-data:/data",
        "-e", "OPENAI_API_KEY=${OPENAI_API_KEY}",
        "orchestration-mcp:embedded"
      ]
    }
  }
}
```

## Solution 2: Pre-Running Services + Lightweight Container

### Step 1: Pre-start services (once)

```bash
#!/bin/bash
# setup-orchestration-services.sh

# Start background services
docker run -d --name orch-postgres \
  -e POSTGRES_DB=orchestration \
  -e POSTGRES_PASSWORD=pass \
  -p 5432:5432 \
  postgres:15-alpine

docker run -d --name orch-redis \
  -p 6379:6379 \
  redis:7-alpine

docker run -d --name orch-qdrant \
  -p 6333:6333 \
  qdrant/qdrant:latest

echo "Services running. Configure MCP to use orchestration-mcp:client"
```

### Step 2: Lightweight MCP client container

```dockerfile
# Dockerfile.client
FROM python:3.11-alpine

# Minimal size - just client libraries
RUN pip install --no-cache-dir \
    httpx==0.25.2 \
    pydantic==2.5.0

COPY mcp_client.py .

CMD ["python", "-u", "mcp_client.py"]
```

```python
# mcp_client.py
import os
import sys
import json
import httpx

class OrchestrationClient:
    """Lightweight client connecting to pre-running services"""
    
    def __init__(self):
        # Connect to host services
        self.postgres_url = os.getenv("POSTGRES_URL", "host.docker.internal:5432")
        self.redis_url = os.getenv("REDIS_URL", "host.docker.internal:6379")
        self.qdrant_url = os.getenv("QDRANT_URL", "http://host.docker.internal:6333")
        
        # Or connect to named containers on same network
        # self.postgres_url = "orch-postgres:5432"
    
    async def orchestrate(self, description: str):
        # Make requests to services
        async with httpx.AsyncClient() as client:
            # Query Qdrant for context
            context = await client.post(
                f"{self.qdrant_url}/collections/context/points/search",
                json={"vector": embed(description), "limit": 5}
            )
            
            # Process and return
            return {"result": "orchestrated"}
```

### Claude Code config for client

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
        "orchestration-mcp:client"
      ]
    }
  }
}
```

## Solution 3: Cloud Services + Thin Client

### Use managed cloud services

```python
# cloud_orchestrator.py
import os
from supabase import create_client
from pinecone import Pinecone
import upstash_redis

class CloudOrchestrator:
    """Uses cloud services - no local dependencies"""
    
    def __init__(self):
        # Supabase for PostgreSQL + Vector
        self.supabase = create_client(
            os.getenv("SUPABASE_URL"),
            os.getenv("SUPABASE_KEY")
        )
        
        # Pinecone for vector search
        self.pinecone = Pinecone(api_key=os.getenv("PINECONE_KEY"))
        self.index = self.pinecone.Index("orchestration")
        
        # Upstash Redis for cache
        self.redis = upstash_redis.Redis(
            url=os.getenv("UPSTASH_URL"),
            token=os.getenv("UPSTASH_TOKEN")
        )
        
        # AI provider
        self.init_ai_provider()
    
    async def orchestrate(self, description: str):
        # Everything happens in the cloud
        context = self.index.query(vector=embed(description))
        state = self.supabase.table("work_items").select("*").execute()
        cached = self.redis.get(f"cache:{description[:50]}")
        
        # Process with AI
        return await self.process_with_ai(description, context, state)
```

### Minimal Docker for cloud client

```dockerfile
# Dockerfile.cloud
FROM python:3.11-alpine

# Just need client libraries
RUN pip install --no-cache-dir \
    supabase==2.3.0 \
    pinecone-client==3.0.0 \
    upstash-redis==0.1.0 \
    openai==1.12.0

COPY cloud_orchestrator.py .

CMD ["python", "-u", "cloud_orchestrator.py"]
```

## Solution 4: Hybrid - Essential Local + Optional Remote

```python
# hybrid_orchestrator.py
class HybridOrchestrator:
    """Minimal local with optional enhancements"""
    
    def __init__(self):
        # ALWAYS: Local SQLite for basic state
        self.db = sqlite3.connect("/data/orchestration.db")
        
        # OPTIONAL: Vector search
        if os.getenv("ENABLE_VECTOR_SEARCH"):
            try:
                # Try remote Qdrant
                self.vector_client = QdrantClient(url=os.getenv("QDRANT_URL"))
            except:
                # Fall back to in-memory
                self.vector_client = InMemoryVectorDB()
        else:
            self.vector_client = None
        
        # OPTIONAL: Cache
        if os.getenv("REDIS_URL"):
            self.cache = redis.from_url(os.getenv("REDIS_URL"))
        else:
            # Simple dict cache
            self.cache = {}
        
        # AI provider (required)
        self.init_ai_provider()
    
    async def orchestrate(self, description: str):
        # Works with whatever is available
        context = {}
        
        if self.vector_client:
            context = self.vector_client.search(description)
        
        if self.cache:
            cached = self.get_cached(description)
            if cached:
                return cached
        
        # Basic orchestration always works
        result = await self.basic_orchestrate(description, context)
        
        if self.cache:
            self.set_cached(description, result)
        
        return result
```

## Comparison of Approaches

| Approach | Container Size | Dependencies | Setup Complexity | Performance |
|----------|---------------|--------------|------------------|-------------|
| All-in-One Embedded | ~800MB | None | Simple | Good |
| Pre-Running Services | ~100MB | Services running | Medium | Excellent |
| Cloud Services | ~150MB | Cloud accounts | Simple | Good |
| Hybrid | ~400MB | Optional | Simple | Variable |

## Recommended Approach

### For Development: All-in-One Embedded
```bash
docker build -t orchestration-mcp:embedded .
# Just works - no external dependencies
```

### For Production: Cloud Services
```bash
# Set cloud credentials
export SUPABASE_URL=xxx
export PINECONE_KEY=yyy
docker run -i orchestration-mcp:cloud
```

### For Power Users: Pre-Running Services
```bash
# One-time setup
./setup-services.sh

# Then use lightweight client
docker run -i orchestration-mcp:client
```

## The Reality

**You CAN'T have a full microservices architecture in MCP** because:
1. MCP starts a single process
2. No docker-compose support
3. Must be self-contained or use external services

**Best approach**: Start with embedded SQLite + ChromaDB, then migrate to cloud services when needed.