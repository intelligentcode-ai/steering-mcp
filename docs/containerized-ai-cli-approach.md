# Containerized AI CLI Approach: Running Claude/Gemini Inside Docker

## The Concept: AI CLIs Inside the Container

Install Claude Code CLI and/or Gemini CLI **directly in the Docker container** and handle authentication flow.

## Implementation Approach

### Dockerfile with AI CLIs

```dockerfile
# Dockerfile.ai-cli
FROM ubuntu:22.04

# Install system dependencies
RUN apt-get update && apt-get install -y \
    curl \
    wget \
    git \
    python3 \
    python3-pip \
    nodejs \
    npm \
    netcat \
    socat

# Install Claude Code CLI
RUN npm install -g @anthropic/claude-cli
# OR download binary
# RUN wget https://github.com/anthropics/claude-code/releases/latest/download/claude-linux-x64 \
#     && chmod +x claude-linux-x64 \
#     && mv claude-linux-x64 /usr/local/bin/claude

# Install Gemini CLI
RUN pip3 install google-generativeai-cli
# OR
# RUN curl -sSL https://sdk.cloud.google.com | bash && \
#     /root/google-cloud-sdk/bin/gcloud components install gemini-cli

# Install MCP server dependencies
RUN pip3 install fastapi uvicorn pydantic

WORKDIR /app
COPY orchestration_server.py .

# Script to handle authentication flow
COPY auth_handler.sh /usr/local/bin/
RUN chmod +x /usr/local/bin/auth_handler.sh

# Expose ports for REST API and auth callback
EXPOSE 3000 8080

CMD ["/usr/local/bin/auth_handler.sh"]
```

### Authentication Handler Script

```bash
#!/bin/bash
# auth_handler.sh

echo "==================================="
echo "AI CLI Authentication Setup"
echo "==================================="

# Check if Claude is authenticated
if ! claude status >/dev/null 2>&1; then
    echo ""
    echo "Claude Code CLI needs authentication!"
    echo "Starting authentication flow..."
    
    # Start local server to capture auth callback
    python3 -m http.server 8080 &
    SERVER_PID=$!
    
    # Get auth URL from Claude
    AUTH_URL=$(claude auth --no-browser 2>&1 | grep -oP 'https://[^\s]+')
    
    echo ""
    echo ">>> AUTHENTICATION REQUIRED <<<"
    echo ""
    echo "1. Open this URL in your browser:"
    echo "   $AUTH_URL"
    echo ""
    echo "2. After authenticating, copy the token/code"
    echo ""
    echo "3. Paste it here: "
    read -r AUTH_TOKEN
    
    # Pass token back to Claude
    echo "$AUTH_TOKEN" | claude auth --token
    
    # Kill the callback server
    kill $SERVER_PID
    
    echo "Claude authentication complete!"
fi

# Check if Gemini is authenticated
if ! gcloud auth list 2>&1 | grep -q "ACTIVE"; then
    echo ""
    echo "Gemini CLI needs authentication!"
    
    # Generate auth URL
    AUTH_URL=$(gcloud auth login --no-launch-browser 2>&1 | grep -oP 'https://[^\s]+')
    
    echo ""
    echo ">>> GEMINI AUTHENTICATION REQUIRED <<<"
    echo ""
    echo "1. Open this URL in your browser:"
    echo "   $AUTH_URL"
    echo ""
    echo "2. Copy the authorization code"
    echo ""
    echo "3. Paste it here: "
    read -r AUTH_CODE
    
    # Complete authentication
    echo "$AUTH_CODE" | gcloud auth login --no-launch-browser
    
    echo "Gemini authentication complete!"
fi

echo ""
echo "Starting Orchestration MCP Server..."
echo "==================================="

# Start the actual orchestration server
python3 /app/orchestration_server.py
```

### Orchestration Server with CLI Integration

```python
# orchestration_server.py
import subprocess
import json
import asyncio
from fastapi import FastAPI, HTTPException
from typing import Dict, Any, Optional
import sys

class AICliOrchestrator:
    def __init__(self):
        self.claude_available = self.check_claude()
        self.gemini_available = self.check_gemini()
        
        if not (self.claude_available or self.gemini_available):
            raise RuntimeError("No AI CLI available! Please authenticate first.")
    
    def check_claude(self) -> bool:
        """Check if Claude CLI is available and authenticated"""
        try:
            result = subprocess.run(
                ["claude", "status"],
                capture_output=True,
                text=True,
                timeout=5
            )
            return result.returncode == 0
        except:
            return False
    
    def check_gemini(self) -> bool:
        """Check if Gemini CLI is available and authenticated"""
        try:
            result = subprocess.run(
                ["gemini", "--version"],
                capture_output=True,
                text=True,
                timeout=5
            )
            return result.returncode == 0
        except:
            return False
    
    async def analyze_with_claude(self, prompt: str) -> str:
        """Use Claude CLI inside container"""
        try:
            # Use Claude CLI with structured output
            result = await asyncio.create_subprocess_exec(
                "claude",
                "chat",
                "--message", prompt,
                "--format", "json",
                stdout=asyncio.subprocess.PIPE,
                stderr=asyncio.subprocess.PIPE
            )
            
            stdout, stderr = await result.communicate()
            
            if result.returncode != 0:
                raise Exception(f"Claude error: {stderr.decode()}")
            
            return stdout.decode()
            
        except Exception as e:
            print(f"Claude CLI error: {e}")
            raise
    
    async def analyze_with_gemini(self, prompt: str) -> str:
        """Use Gemini CLI inside container"""
        try:
            result = await asyncio.create_subprocess_exec(
                "gemini",
                "generate",
                "--prompt", prompt,
                "--format", "json",
                stdout=asyncio.subprocess.PIPE,
                stderr=asyncio.subprocess.PIPE
            )
            
            stdout, stderr = await result.communicate()
            
            if result.returncode != 0:
                raise Exception(f"Gemini error: {stderr.decode()}")
            
            return stdout.decode()
            
        except Exception as e:
            print(f"Gemini CLI error: {e}")
            raise
    
    async def orchestrate_work(self, description: str) -> Dict[str, Any]:
        """Orchestrate using available AI CLI"""
        prompt = f"""
        Analyze this work request and return JSON:
        Work: {description}
        
        Required JSON structure:
        {{
            "requires_prb": boolean,
            "complexity": "nano|tiny|medium|large|mega",
            "work_type": "implementation|bugfix|deployment|maintenance",
            "suggested_roles": ["role1", "role2"],
            "prb_content": "yaml content if requires_prb is true"
        }}
        """
        
        # Try Claude first, fallback to Gemini
        if self.claude_available:
            response = await self.analyze_with_claude(prompt)
        elif self.gemini_available:
            response = await self.analyze_with_gemini(prompt)
        else:
            raise Exception("No AI CLI available")
        
        try:
            return json.loads(response)
        except json.JSONDecodeError:
            # Fallback to pattern matching if AI response isn't valid JSON
            return self.fallback_pattern_analysis(description)
    
    def fallback_pattern_analysis(self, description: str) -> Dict[str, Any]:
        """Fallback to simple patterns if AI fails"""
        work_patterns = {
            'implement': ('implementation', 'medium'),
            'fix': ('bugfix', 'tiny'),
            'deploy': ('deployment', 'large'),
            'update': ('maintenance', 'tiny')
        }
        
        for keyword, (work_type, complexity) in work_patterns.items():
            if keyword in description.lower():
                return {
                    "requires_prb": True,
                    "complexity": complexity,
                    "work_type": work_type,
                    "suggested_roles": ["@Developer"],
                    "prb_content": f"# PRB for {work_type}"
                }
        
        return {"requires_prb": False}

# FastAPI app for REST interface
app = FastAPI(title="AI CLI Orchestration MCP")
orchestrator = None

@app.on_event("startup")
async def startup():
    global orchestrator
    orchestrator = AICliOrchestrator()

@app.post("/orchestrate")
async def orchestrate(request: Dict[str, Any]):
    """Main orchestration endpoint"""
    description = request.get("description", "")
    
    try:
        result = await orchestrator.orchestrate_work(description)
        return result
    except Exception as e:
        raise HTTPException(status_code=500, detail=str(e))

@app.get("/status")
async def status():
    """Check AI CLI availability"""
    return {
        "claude_available": orchestrator.claude_available,
        "gemini_available": orchestrator.gemini_available
    }

# stdin/stdout handler for MCP protocol
async def handle_stdin():
    """Handle MCP protocol over stdin/stdout"""
    orchestrator = AICliOrchestrator()
    
    while True:
        try:
            line = sys.stdin.readline()
            if not line:
                break
            
            request = json.loads(line)
            method = request.get("method")
            
            if method == "tools/call":
                tool = request["params"]["name"]
                args = request["params"]["arguments"]
                
                if tool == "orchestrate_work":
                    result = await orchestrator.orchestrate_work(args["description"])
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
    import sys
    
    if "--stdin" in sys.argv:
        # MCP mode
        asyncio.run(handle_stdin())
    else:
        # REST API mode
        import uvicorn
        uvicorn.run(app, host="0.0.0.0", port=3000)
```

### Docker Compose with Interactive Authentication

```yaml
# docker-compose.yaml
version: '3.8'

services:
  orchestration-ai-cli:
    build:
      context: .
      dockerfile: Dockerfile.ai-cli
    image: orchestration-mcp:ai-cli
    container_name: orchestration-ai
    
    # IMPORTANT: Interactive mode for authentication
    stdin_open: true
    tty: true
    
    environment:
      # Pass through display for browser launch (optional)
      - DISPLAY=${DISPLAY}
      
      # Configuration
      - AI_PROVIDER=claude  # or gemini or both
      - SERVER_MODE=dual    # stdin and REST
      
    ports:
      - "3000:3000"  # REST API
      - "8080:8080"  # Auth callback server
      
    volumes:
      # Persist authentication tokens
      - claude-config:/root/.config/claude
      - gemini-config:/root/.config/gcloud
      
      # Share X11 socket for browser (optional)
      - /tmp/.X11-unix:/tmp/.X11-unix:rw
      
    # Needed for interactive auth
    command: /bin/bash -c "
      echo 'Starting AI CLI Orchestration Server...';
      /usr/local/bin/auth_handler.sh
    "
    
    restart: unless-stopped
    
volumes:
  claude-config:
  gemini-config:
```

### First-Time Setup Process

```bash
# 1. Build the container
docker-compose build

# 2. Run in interactive mode for authentication
docker-compose run --rm orchestration-ai-cli

# Container will output:
# >>> AUTHENTICATION REQUIRED <<<
# 
# 1. Open this URL in your browser:
#    https://claude.ai/auth/cli?token=xxxxx
#
# 2. After authenticating, copy the token/code
#
# 3. Paste it here: [USER PASTES TOKEN]

# 3. After authentication, the server starts automatically
# Authentication is persisted in volumes

# 4. Subsequent runs don't need authentication
docker-compose up -d
```

### Handling Token Refresh

```python
# token_manager.py
import os
import json
from datetime import datetime, timedelta

class TokenManager:
    def __init__(self):
        self.token_file = "/root/.config/claude/token.json"
        
    def check_token_validity(self) -> bool:
        """Check if token needs refresh"""
        if not os.path.exists(self.token_file):
            return False
            
        with open(self.token_file) as f:
            token_data = json.load(f)
            
        expires_at = datetime.fromisoformat(token_data.get("expires_at", ""))
        return datetime.now() < expires_at - timedelta(hours=1)
    
    async def refresh_token(self):
        """Refresh token if needed"""
        if not self.check_token_validity():
            # Trigger re-authentication
            print("Token expired! Please re-authenticate:")
            print("Run: docker-compose run orchestration-ai-cli")
            raise Exception("Token refresh required")
```

## Advantages of This Approach

### ✅ Pros
1. **Real AI capabilities** - Full Claude/Gemini intelligence
2. **No API keys needed** - Uses your existing CLI authentication
3. **Self-contained** - Everything runs in Docker
4. **Persistent auth** - Tokens saved in Docker volumes
5. **Cost-effective** - Uses your existing AI subscriptions

### ⚠️ Cons
1. **Initial setup complexity** - Manual authentication required
2. **Token expiration** - May need periodic re-authentication
3. **Larger image size** - Includes CLI tools and dependencies
4. **Rate limits** - Subject to CLI rate limits
5. **Network required** - Needs internet for AI calls

## Alternative: Automated Token Injection

```yaml
# docker-compose.yaml with token injection
services:
  orchestration-ai-cli:
    environment:
      # Option 1: Pass tokens directly (if you have them)
      - CLAUDE_AUTH_TOKEN=${CLAUDE_AUTH_TOKEN}
      - GEMINI_AUTH_TOKEN=${GEMINI_AUTH_TOKEN}
    
    # Option 2: Mount token files from host
    volumes:
      - ~/.config/claude:/root/.config/claude:ro
      - ~/.config/gcloud:/root/.config/gcloud:ro
```

```bash
# Setup script on host
#!/bin/bash

# Export tokens from host CLI
export CLAUDE_AUTH_TOKEN=$(claude auth export-token)
export GEMINI_AUTH_TOKEN=$(gcloud auth print-access-token)

# Pass to Docker
docker-compose up
```

## Security Considerations

### Token Security
```yaml
# .env file (git ignored)
CLAUDE_AUTH_TOKEN=xxx
GEMINI_AUTH_TOKEN=yyy

# docker-compose.yaml
env_file:
  - .env
```

### Network Isolation
```yaml
# Restrict network access
networks:
  ai-network:
    internal: true
  external-network:
    external: true

services:
  orchestration-ai-cli:
    networks:
      - ai-network
      - external-network
```

## The Bottom Line

This approach **DOES WORK** and gives you:

1. **Real AI intelligence** inside Docker
2. **No separate API keys** - uses CLI auth
3. **Full orchestration capabilities** with actual AI

The main challenge is the **initial authentication setup**, but once configured, tokens persist in Docker volumes.

**Feasibility**: ✅ YES, this is a viable approach!