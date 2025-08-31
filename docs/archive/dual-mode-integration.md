# Dual-Mode MCP Server: stdin + REST API Integration

## Architecture Overview

The Orchestration MCP Server operates in two modes simultaneously:
1. **stdin/stdout mode**: Direct integration with Claude Code and other CLI tools
2. **REST API mode**: Network-accessible HTTP endpoints for distributed systems

```
┌─────────────────────────────────────────────────┐
│           Orchestration MCP Server              │
├─────────────────────────────────────────────────┤
│                                                 │
│  ┌──────────────┐        ┌──────────────┐     │
│  │  stdin/stdout │        │   REST API   │     │
│  │   Handler    │        │   Handler    │     │
│  └──────┬───────┘        └──────┬───────┘     │
│         │                       │              │
│         └───────┬───────────────┘              │
│                 ▼                              │
│       ┌─────────────────────┐                 │
│       │   Core Orchestrator  │                 │
│       └─────────────────────┘                 │
│                 │                              │
│    ┌────────────┼────────────────┐            │
│    ▼            ▼                ▼            │
│ ┌──────┐  ┌──────────┐  ┌─────────────┐     │
│ │ PRB  │  │  Scope   │  │ Completion  │     │
│ │ Gen  │  │ Enforcer │  │  Verifier   │     │
│ └──────┘  └──────────┘  └─────────────┘     │
└─────────────────────────────────────────────────┘
```

## Implementation Design

### Core Server Architecture (Python)

```python
# orchestration_server.py
import asyncio
import json
import sys
from typing import Any, Dict, Optional
from fastapi import FastAPI, WebSocket
from fastapi.responses import JSONResponse
import uvicorn
from concurrent.futures import ThreadPoolExecutor
from enum import Enum

class ServerMode(Enum):
    STDIN = "stdin"
    REST = "rest"
    DUAL = "dual"

class OrchestrationServer:
    def __init__(self, mode: ServerMode = ServerMode.DUAL):
        self.mode = mode
        self.core = CoreOrchestrator()
        self.stdin_handler = StdinHandler(self.core)
        self.rest_app = self._create_rest_app()
        
    def _create_rest_app(self) -> FastAPI:
        """Create FastAPI application for REST mode"""
        app = FastAPI(title="Orchestration MCP Server")
        
        # Register REST endpoints
        @app.post("/tools/{tool_name}")
        async def execute_tool(tool_name: str, params: Dict[str, Any]):
            return await self.core.execute_tool(tool_name, params)
        
        @app.websocket("/ws")
        async def websocket_endpoint(websocket: WebSocket):
            await websocket.accept()
            await self.handle_websocket(websocket)
        
        @app.get("/health")
        async def health_check():
            return {"status": "healthy", "mode": self.mode.value}
        
        return app
    
    async def start(self):
        """Start server in configured mode"""
        if self.mode == ServerMode.STDIN:
            await self.stdin_handler.start()
        elif self.mode == ServerMode.REST:
            await self.start_rest_server()
        else:  # DUAL mode
            await self.start_dual_mode()
    
    async def start_dual_mode(self):
        """Run both stdin and REST handlers concurrently"""
        # Create tasks for both modes
        stdin_task = asyncio.create_task(self.stdin_handler.start())
        rest_task = asyncio.create_task(self.start_rest_server())
        
        # Run both concurrently
        await asyncio.gather(stdin_task, rest_task)
    
    async def start_rest_server(self):
        """Start REST API server"""
        config = uvicorn.Config(
            app=self.rest_app,
            host="0.0.0.0",
            port=3000,
            log_level="info"
        )
        server = uvicorn.Server(config)
        await server.serve()
```

### stdin/stdout Handler

```python
# stdin_handler.py
import sys
import json
import asyncio
from typing import Dict, Any, Optional

class StdinHandler:
    """Handles MCP protocol over stdin/stdout"""
    
    def __init__(self, core_orchestrator):
        self.core = core_orchestrator
        self.running = False
        
    async def start(self):
        """Start listening on stdin"""
        self.running = True
        
        # Send initialization message
        await self.send_message({
            "jsonrpc": "2.0",
            "method": "initialize",
            "params": {
                "protocolVersion": "1.0",
                "capabilities": {
                    "tools": True,
                    "resources": False,
                    "prompts": False
                }
            }
        })
        
        # Start reading stdin
        await self.read_stdin_loop()
    
    async def read_stdin_loop(self):
        """Main loop for reading stdin"""
        loop = asyncio.get_event_loop()
        reader = asyncio.StreamReader()
        protocol = asyncio.StreamReaderProtocol(reader)
        await loop.connect_read_pipe(lambda: protocol, sys.stdin)
        
        while self.running:
            try:
                # Read line from stdin
                line = await reader.readline()
                if not line:
                    break
                    
                # Parse JSON-RPC message
                message = json.loads(line.decode())
                
                # Handle message
                response = await self.handle_message(message)
                
                # Send response
                if response:
                    await self.send_message(response)
                    
            except json.JSONDecodeError as e:
                await self.send_error(None, f"Invalid JSON: {e}")
            except Exception as e:
                await self.send_error(None, f"Internal error: {e}")
    
    async def handle_message(self, message: Dict[str, Any]) -> Optional[Dict[str, Any]]:
        """Handle incoming JSON-RPC message"""
        method = message.get("method")
        params = message.get("params", {})
        msg_id = message.get("id")
        
        if method == "tools/list":
            # Return available tools
            tools = await self.core.get_tool_definitions()
            return {
                "jsonrpc": "2.0",
                "id": msg_id,
                "result": {"tools": tools}
            }
            
        elif method == "tools/call":
            # Execute tool
            tool_name = params.get("name")
            tool_params = params.get("arguments", {})
            
            try:
                result = await self.core.execute_tool(tool_name, tool_params)
                return {
                    "jsonrpc": "2.0",
                    "id": msg_id,
                    "result": result
                }
            except Exception as e:
                return {
                    "jsonrpc": "2.0",
                    "id": msg_id,
                    "error": {
                        "code": -32603,
                        "message": str(e)
                    }
                }
        
        return None
    
    async def send_message(self, message: Dict[str, Any]):
        """Send message to stdout"""
        json_str = json.dumps(message)
        sys.stdout.write(json_str + "\n")
        sys.stdout.flush()
    
    async def send_error(self, msg_id: Optional[str], error_message: str):
        """Send error response"""
        await self.send_message({
            "jsonrpc": "2.0",
            "id": msg_id,
            "error": {
                "code": -32603,
                "message": error_message
            }
        })
```

### REST API Handler

```python
# rest_handler.py
from fastapi import FastAPI, HTTPException, Request
from fastapi.middleware.cors import CORSMiddleware
from pydantic import BaseModel
from typing import Dict, Any, List, Optional
import logging

class ToolRequest(BaseModel):
    name: str
    arguments: Dict[str, Any]
    context: Optional[Dict[str, Any]] = None

class ToolResponse(BaseModel):
    result: Optional[Any] = None
    error: Optional[str] = None
    metadata: Optional[Dict[str, Any]] = None

def create_rest_app(core_orchestrator) -> FastAPI:
    """Create FastAPI app with all REST endpoints"""
    
    app = FastAPI(
        title="Orchestration MCP Server",
        version="1.0.0",
        description="Behavioral enforcement and orchestration for AI agents"
    )
    
    # Add CORS middleware for browser access
    app.add_middleware(
        CORSMiddleware,
        allow_origins=["*"],
        allow_credentials=True,
        allow_methods=["*"],
        allow_headers=["*"],
    )
    
    # Tool execution endpoint
    @app.post("/tools/{tool_name}", response_model=ToolResponse)
    async def execute_tool(tool_name: str, request: ToolRequest):
        """Execute a specific tool"""
        try:
            result = await core_orchestrator.execute_tool(
                tool_name, 
                request.arguments,
                request.context
            )
            return ToolResponse(result=result)
        except Exception as e:
            raise HTTPException(status_code=400, detail=str(e))
    
    # Batch tool execution
    @app.post("/tools/batch")
    async def execute_batch(requests: List[ToolRequest]):
        """Execute multiple tools in parallel"""
        tasks = [
            core_orchestrator.execute_tool(req.name, req.arguments, req.context)
            for req in requests
        ]
        results = await asyncio.gather(*tasks, return_exceptions=True)
        
        return [
            ToolResponse(result=r) if not isinstance(r, Exception) 
            else ToolResponse(error=str(r))
            for r in results
        ]
    
    # List available tools
    @app.get("/tools")
    async def list_tools():
        """Get list of available tools"""
        return await core_orchestrator.get_tool_definitions()
    
    # Work orchestration endpoint
    @app.post("/orchestrate")
    async def orchestrate_work(request: Request):
        """Main orchestration endpoint"""
        data = await request.json()
        
        # Detect work and generate PRB if needed
        detection = await core_orchestrator.detect_work(data.get("description"))
        
        if detection["requires_prb"]:
            prb = await core_orchestrator.generate_prb(detection)
            roles = await core_orchestrator.assign_roles(detection)
            
            return {
                "action": "create_subagent",
                "prb": prb,
                "roles": roles,
                "instructions": "Execute PRB in subagent context"
            }
        
        return {
            "action": "direct_execution",
            "reason": "No work detected"
        }
    
    # Scope checking endpoint
    @app.post("/check-scope")
    async def check_scope(request: Request):
        """Check if execution is allowed in current scope"""
        data = await request.json()
        
        result = await core_orchestrator.check_execution_scope(
            tool=data.get("tool"),
            params=data.get("parameters"),
            context=data.get("context")
        )
        
        if result.get("blocked"):
            raise HTTPException(
                status_code=403,
                detail=result["blocked"]["message"]
            )
        
        return result
    
    # Completion verification endpoint
    @app.post("/verify-completion")
    async def verify_completion(request: Request):
        """Verify work completion claims"""
        data = await request.json()
        
        verification = await core_orchestrator.verify_completion(
            work_item_id=data.get("workItemId"),
            claims=data.get("claims"),
            evidence=data.get("evidence")
        )
        
        return verification
    
    # Configuration endpoints
    @app.get("/config")
    async def get_config():
        """Get current configuration"""
        return core_orchestrator.get_configuration()
    
    @app.put("/config")
    async def update_config(request: Request):
        """Update configuration"""
        config = await request.json()
        return core_orchestrator.update_configuration(config)
    
    # Health and metrics
    @app.get("/health")
    async def health():
        """Health check endpoint"""
        return {
            "status": "healthy",
            "mode": "rest",
            "version": "1.0.0",
            "uptime": core_orchestrator.get_uptime()
        }
    
    @app.get("/metrics")
    async def metrics():
        """Get server metrics"""
        return core_orchestrator.get_metrics()
    
    return app
```

### Unified Core Orchestrator

```python
# core_orchestrator.py
from typing import Dict, Any, Optional, List
import asyncio
from datetime import datetime
import redis
import asyncpg

class CoreOrchestrator:
    """Core orchestration logic used by both stdin and REST handlers"""
    
    def __init__(self):
        self.tools = self._register_tools()
        self.work_detector = WorkDetector()
        self.prb_generator = PRBGenerator()
        self.scope_enforcer = ScopeEnforcer()
        self.role_assigner = RoleAssigner()
        self.completion_verifier = CompletionVerifier()
        self.start_time = datetime.now()
        self.metrics = MetricsCollector()
        
        # Initialize connections
        asyncio.create_task(self._init_connections())
    
    async def _init_connections(self):
        """Initialize database and cache connections"""
        self.db = await asyncpg.create_pool(
            'postgresql://user:password@localhost/orchestration'
        )
        self.cache = redis.Redis(host='localhost', port=6379, decode_responses=True)
    
    def _register_tools(self) -> Dict[str, callable]:
        """Register all available tools"""
        return {
            "orchestrate_work": self.orchestrate_work,
            "check_execution_scope": self.check_execution_scope,
            "generate_prb": self.generate_prb,
            "assign_roles": self.assign_roles,
            "verify_completion": self.verify_completion,
            "enforce_pattern": self.enforce_pattern,
            "get_work_queue": self.get_work_queue,
            "get_prb_status": self.get_prb_status,
            "request_evidence": self.request_evidence,
            "update_configuration": self.update_configuration
        }
    
    async def execute_tool(
        self, 
        tool_name: str, 
        params: Dict[str, Any],
        context: Optional[Dict[str, Any]] = None
    ) -> Any:
        """Execute a tool by name"""
        if tool_name not in self.tools:
            raise ValueError(f"Unknown tool: {tool_name}")
        
        # Track metrics
        self.metrics.record_tool_call(tool_name)
        
        # Execute tool
        tool_func = self.tools[tool_name]
        
        # Add context if provided
        if context:
            params["_context"] = context
        
        try:
            result = await tool_func(**params)
            self.metrics.record_success(tool_name)
            return result
        except Exception as e:
            self.metrics.record_failure(tool_name)
            raise
    
    async def get_tool_definitions(self) -> List[Dict[str, Any]]:
        """Get definitions for all available tools"""
        definitions = []
        
        for name, func in self.tools.items():
            definitions.append({
                "name": name,
                "description": func.__doc__ or "",
                "inputSchema": self._get_tool_schema(name)
            })
        
        return definitions
    
    def _get_tool_schema(self, tool_name: str) -> Dict[str, Any]:
        """Get JSON schema for tool parameters"""
        # Tool schemas
        schemas = {
            "orchestrate_work": {
                "type": "object",
                "properties": {
                    "description": {"type": "string"},
                    "context": {"type": "object"}
                },
                "required": ["description"]
            },
            "check_execution_scope": {
                "type": "object",
                "properties": {
                    "tool": {"type": "string"},
                    "parameters": {"type": "object"},
                    "context": {"type": "object"}
                },
                "required": ["tool", "parameters"]
            },
            # ... more schemas
        }
        
        return schemas.get(tool_name, {"type": "object"})
    
    # Core orchestration methods
    async def orchestrate_work(self, description: str, context: Optional[Dict] = None) -> Dict:
        """Orchestrate work with PRB generation and role assignment"""
        # Detect work
        detection = await self.work_detector.detect(description)
        
        if not detection["detected"]:
            return {"requires_prb": False, "reason": "No work detected"}
        
        # Generate PRB
        prb = await self.prb_generator.generate(
            description=description,
            complexity=detection["complexity"],
            context=context
        )
        
        # Assign roles
        roles = await self.role_assigner.assign(
            work_type=detection["type"],
            technical_domains=detection.get("domains", [])
        )
        
        # Store in database
        await self._store_work_item(description, prb, roles)
        
        return {
            "requires_prb": True,
            "detection": detection,
            "prb": prb,
            "roles": roles,
            "instructions": "Create subagent with PRB context"
        }
    
    async def check_execution_scope(
        self, 
        tool: str, 
        parameters: Dict,
        context: Dict
    ) -> Dict:
        """Check if execution is allowed in current scope"""
        
        # Check for work intent
        is_work = self.scope_enforcer.is_work_intent(tool, parameters)
        
        if not is_work:
            return {"allowed": True}
        
        # Check scope
        scope_check = self.scope_enforcer.check_scope(context)
        
        if scope_check["is_main_scope"]:
            return {
                "allowed": False,
                "blocked": {
                    "reason": "MAIN_SCOPE_EXECUTION",
                    "message": self._get_blocking_message("main_scope", tool),
                    "suggested_action": {
                        "tool": "orchestrate_work",
                        "parameters": {"description": parameters}
                    }
                }
            }
        
        if not scope_check.get("has_active_prb"):
            return {
                "allowed": False,
                "blocked": {
                    "reason": "NO_ACTIVE_PRB",
                    "message": self._get_blocking_message("no_prb", tool),
                    "suggested_action": {
                        "tool": "generate_prb",
                        "parameters": {"work": parameters}
                    }
                }
            }
        
        return {"allowed": True}
    
    def get_configuration(self) -> Dict:
        """Get current configuration"""
        return {
            "mode": self.config.get("mode", "enforcement"),
            "settings": {
                "block_main_scope": self.config.get("block_main_scope", True),
                "require_prb": self.config.get("require_prb", True),
                "require_roles": self.config.get("require_roles", True),
                "verify_completion": self.config.get("verify_completion", True)
            }
        }
    
    def get_uptime(self) -> int:
        """Get server uptime in seconds"""
        return int((datetime.now() - self.start_time).total_seconds())
    
    def get_metrics(self) -> Dict:
        """Get server metrics"""
        return self.metrics.get_all()
```

### Docker Configuration for Dual Mode

```dockerfile
# Dockerfile
FROM python:3.11-slim

WORKDIR /app

# Install dependencies
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# Copy application code
COPY . .

# Expose REST API port
EXPOSE 3000

# Default to dual mode
ENV SERVER_MODE=dual

# Start script that handles both modes
ENTRYPOINT ["python", "-u", "main.py"]
```

### Entry Point Script

```python
# main.py
import os
import sys
import asyncio
import argparse
from typing import Optional

from orchestration_server import OrchestrationServer, ServerMode

def parse_args():
    """Parse command line arguments"""
    parser = argparse.ArgumentParser(description='Orchestration MCP Server')
    
    parser.add_argument(
        '--mode',
        choices=['stdin', 'rest', 'dual'],
        default=os.environ.get('SERVER_MODE', 'dual'),
        help='Server mode: stdin (CLI), rest (HTTP), or dual (both)'
    )
    
    parser.add_argument(
        '--port',
        type=int,
        default=int(os.environ.get('PORT', 3000)),
        help='REST API port (default: 3000)'
    )
    
    parser.add_argument(
        '--host',
        default=os.environ.get('HOST', '0.0.0.0'),
        help='REST API host (default: 0.0.0.0)'
    )
    
    parser.add_argument(
        '--config',
        default=os.environ.get('CONFIG_FILE', 'config.yaml'),
        help='Configuration file path'
    )
    
    return parser.parse_args()

async def main():
    """Main entry point"""
    args = parse_args()
    
    # Determine server mode
    if args.mode == 'stdin':
        mode = ServerMode.STDIN
    elif args.mode == 'rest':
        mode = ServerMode.REST
    else:
        mode = ServerMode.DUAL
    
    # Create and start server
    server = OrchestrationServer(mode=mode)
    
    # Configure if REST mode is enabled
    if mode in [ServerMode.REST, ServerMode.DUAL]:
        server.rest_app.state.port = args.port
        server.rest_app.state.host = args.host
    
    try:
        await server.start()
    except KeyboardInterrupt:
        print("\nShutting down orchestration server...")
    except Exception as e:
        print(f"Server error: {e}", file=sys.stderr)
        sys.exit(1)

if __name__ == "__main__":
    asyncio.run(main())
```

## Usage Examples

### 1. stdin Mode (Direct CLI Integration)

```bash
# Start server in stdin mode
python main.py --mode stdin

# Or via Docker
docker run -i orchestration-mcp --mode stdin

# Claude Code configuration
{
  "mcpServers": {
    "orchestration": {
      "command": "python",
      "args": ["/path/to/main.py", "--mode", "stdin"],
      "env": {
        "SERVER_MODE": "stdin"
      }
    }
  }
}
```

### 2. REST API Mode (Network Access)

```bash
# Start server in REST mode
python main.py --mode rest --port 3000

# Or via Docker
docker run -p 3000:3000 orchestration-mcp --mode rest

# Access via HTTP
curl -X POST http://localhost:3000/orchestrate \
  -H "Content-Type: application/json" \
  -d '{"description": "implement user authentication"}'
```

### 3. Dual Mode (Both Simultaneously)

```bash
# Start server in dual mode
python main.py --mode dual

# Or via Docker with both stdin and REST
docker run -it -p 3000:3000 orchestration-mcp --mode dual

# Now accessible via both:
# - stdin/stdout for direct CLI integration
# - HTTP REST API on port 3000
```

## Client Integration Examples

### Python Client for REST API

```python
# client.py
import httpx
import asyncio

class OrchestrationClient:
    def __init__(self, base_url="http://localhost:3000"):
        self.base_url = base_url
        self.client = httpx.AsyncClient()
    
    async def orchestrate_work(self, description: str):
        response = await self.client.post(
            f"{self.base_url}/orchestrate",
            json={"description": description}
        )
        return response.json()
    
    async def check_scope(self, tool: str, params: dict, context: dict):
        response = await self.client.post(
            f"{self.base_url}/check-scope",
            json={
                "tool": tool,
                "parameters": params,
                "context": context
            }
        )
        
        if response.status_code == 403:
            return {"blocked": response.json()}
        
        return response.json()
    
    async def execute_tool(self, tool_name: str, arguments: dict):
        response = await self.client.post(
            f"{self.base_url}/tools/{tool_name}",
            json={
                "name": tool_name,
                "arguments": arguments
            }
        )
        return response.json()
```

### JavaScript/TypeScript Client for REST API

```typescript
// client.ts
class OrchestrationClient {
  constructor(private baseUrl: string = 'http://localhost:3000') {}
  
  async orchestrateWork(description: string) {
    const response = await fetch(`${this.baseUrl}/orchestrate`, {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({ description })
    });
    return response.json();
  }
  
  async checkScope(tool: string, parameters: any, context: any) {
    const response = await fetch(`${this.baseUrl}/check-scope`, {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({ tool, parameters, context })
    });
    
    if (response.status === 403) {
      throw new Error('Execution blocked');
    }
    
    return response.json();
  }
}
```

### stdin Client Integration

```python
# stdin_client.py
import json
import subprocess
import asyncio

class StdinOrchestrationClient:
    def __init__(self, server_path: str):
        self.process = subprocess.Popen(
            ['python', server_path, '--mode', 'stdin'],
            stdin=subprocess.PIPE,
            stdout=subprocess.PIPE,
            stderr=subprocess.PIPE,
            text=True
        )
    
    async def call_tool(self, tool_name: str, arguments: dict):
        message = {
            "jsonrpc": "2.0",
            "id": 1,
            "method": "tools/call",
            "params": {
                "name": tool_name,
                "arguments": arguments
            }
        }
        
        # Send to stdin
        self.process.stdin.write(json.dumps(message) + '\n')
        self.process.stdin.flush()
        
        # Read response from stdout
        response_line = self.process.stdout.readline()
        return json.loads(response_line)
```

## Docker Compose for Full Deployment

```yaml
# docker-compose.yaml
version: '3.8'

services:
  orchestration-dual:
    build: .
    environment:
      - SERVER_MODE=dual
      - PORT=3000
      - DATABASE_URL=postgresql://orchestration:password@postgres:5432/orchestration
      - REDIS_URL=redis://redis:6379
    ports:
      - "3000:3000"  # REST API port
    stdin_open: true   # Keep stdin open for CLI mode
    tty: true          # Allocate pseudo-TTY for CLI mode
    depends_on:
      - postgres
      - redis
    volumes:
      - ./config:/app/config
      - ./templates:/app/templates
    
  postgres:
    image: postgres:15-alpine
    environment:
      POSTGRES_DB: orchestration
      POSTGRES_USER: orchestration
      POSTGRES_PASSWORD: password
    volumes:
      - postgres_data:/var/lib/postgresql/data
    
  redis:
    image: redis:7-alpine
    volumes:
      - redis_data:/data

volumes:
  postgres_data:
  redis_data:
```

## Configuration File

```yaml
# config.yaml
server:
  mode: dual
  stdin:
    buffer_size: 65536
    timeout: 30
  rest:
    host: 0.0.0.0
    port: 3000
    cors:
      enabled: true
      origins: ["*"]
    rate_limit:
      enabled: true
      requests_per_minute: 100

orchestration:
  mode: enforcement  # enforcement | guidance | monitoring
  settings:
    block_main_scope: true
    require_prb: true
    require_roles: true
    verify_completion: true
    auto_generate_prb: true

database:
  url: ${DATABASE_URL}
  pool_size: 20
  
redis:
  url: ${REDIS_URL}
  ttl: 300

logging:
  level: info
  format: json
  output: stdout
```

## Advantages of Dual Mode

### Flexibility
- **Local Integration**: stdin mode for direct CLI tools
- **Remote Access**: REST API for distributed systems
- **Container-Friendly**: Works in Docker/Kubernetes
- **Language Agnostic**: Any language can use REST API

### Performance
- **Low Latency**: stdin for local, REST for network
- **Parallel Processing**: Handle multiple REST requests
- **Caching**: Shared cache between both modes
- **Connection Pooling**: Efficient resource usage

### Deployment Options
1. **Local Development**: stdin mode only
2. **Server Deployment**: REST mode only
3. **Hybrid Deployment**: Both modes for maximum flexibility
4. **Kubernetes**: REST mode with service mesh

## Testing Strategy

```python
# test_dual_mode.py
import pytest
import asyncio

@pytest.mark.asyncio
async def test_stdin_mode():
    """Test stdin/stdout communication"""
    server = OrchestrationServer(mode=ServerMode.STDIN)
    # Test stdin handling
    
@pytest.mark.asyncio
async def test_rest_mode():
    """Test REST API endpoints"""
    server = OrchestrationServer(mode=ServerMode.REST)
    # Test REST endpoints
    
@pytest.mark.asyncio
async def test_dual_mode():
    """Test both modes running simultaneously"""
    server = OrchestrationServer(mode=ServerMode.DUAL)
    # Test concurrent access via both modes
```

This dual-mode design provides maximum flexibility for integration while maintaining a single core orchestration engine that handles all the behavioral enforcement logic.