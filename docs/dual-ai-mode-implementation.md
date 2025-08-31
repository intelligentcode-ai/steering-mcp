# Dual AI Mode: CLI Tools OR External APIs

## Flexible AI Integration with Runtime Switching

Choose between:
1. **CLI Mode**: Use Claude Code / Gemini CLI with browser authentication
2. **API Mode**: Use OpenAI / Anthropic APIs with API keys

## Complete Implementation

### Multi-Mode Dockerfile

```dockerfile
# Dockerfile.dual-ai
FROM ubuntu:22.04

# Install base dependencies
RUN apt-get update && apt-get install -y \
    curl \
    wget \
    git \
    python3 \
    python3-pip \
    nodejs \
    npm \
    jq \
    && rm -rf /var/lib/apt/lists/*

# Install Python dependencies
RUN pip3 install --no-cache-dir \
    fastapi==0.109.0 \
    uvicorn==0.27.0 \
    pydantic==2.5.0 \
    httpx==0.25.2 \
    python-dotenv==1.0.0

# OPTIONAL: Install AI SDKs for API mode
RUN pip3 install --no-cache-dir \
    openai==1.12.0 \
    anthropic==0.18.0 \
    google-generativeai==0.3.2

# OPTIONAL: Install CLI tools for CLI mode
# Claude CLI
RUN npm install -g @anthropic/claude-cli || echo "Claude CLI not available"

# Gemini CLI
RUN pip3 install google-generativeai-cli || echo "Gemini CLI not available"

WORKDIR /app

# Copy application files
COPY dual_mode_orchestrator.py .
COPY auth_handler.py .
COPY config_manager.py .

# Startup script that handles both modes
COPY startup.sh /usr/local/bin/
RUN chmod +x /usr/local/bin/startup.sh

EXPOSE 3000 8080

ENTRYPOINT ["/usr/local/bin/startup.sh"]
```

### Intelligent Startup Script

```bash
#!/bin/bash
# startup.sh - Detects and configures AI mode

echo "================================================"
echo "   Orchestration MCP - AI Mode Detection"
echo "================================================"

# Function to check CLI availability
check_cli_mode() {
    local cli_available=false
    
    # Check Claude CLI
    if command -v claude &> /dev/null; then
        echo "✓ Claude CLI found"
        if claude status &> /dev/null; then
            echo "  └─ Authenticated ✓"
            cli_available=true
        else
            echo "  └─ Not authenticated ✗"
        fi
    else
        echo "✗ Claude CLI not found"
    fi
    
    # Check Gemini CLI
    if command -v gemini &> /dev/null; then
        echo "✓ Gemini CLI found"
        if gcloud auth list 2>&1 | grep -q "ACTIVE"; then
            echo "  └─ Authenticated ✓"
            cli_available=true
        else
            echo "  └─ Not authenticated ✗"
        fi
    else
        echo "✗ Gemini CLI not found"
    fi
    
    echo $cli_available
}

# Function to check API keys
check_api_mode() {
    local api_available=false
    
    if [ -n "$OPENAI_API_KEY" ]; then
        echo "✓ OpenAI API key found"
        api_available=true
    else
        echo "✗ OpenAI API key not found"
    fi
    
    if [ -n "$ANTHROPIC_API_KEY" ]; then
        echo "✓ Anthropic API key found"
        api_available=true
    else
        echo "✗ Anthropic API key not found"
    fi
    
    if [ -n "$GOOGLE_API_KEY" ]; then
        echo "✓ Google API key found"
        api_available=true
    else
        echo "✗ Google API key not found"
    fi
    
    echo $api_available
}

echo ""
echo "Checking available AI modes..."
echo "--------------------------------"

CLI_AVAILABLE=$(check_cli_mode)
API_AVAILABLE=$(check_api_mode)

echo ""
echo "Configuration Detection:"
echo "------------------------"

# Determine AI mode based on environment variable or auto-detect
if [ "$AI_MODE" = "cli" ]; then
    echo "Mode: CLI (forced by AI_MODE env)"
    SELECTED_MODE="cli"
elif [ "$AI_MODE" = "api" ]; then
    echo "Mode: API (forced by AI_MODE env)"
    SELECTED_MODE="api"
elif [ "$API_AVAILABLE" = "true" ] && [ "$PREFER_API" = "true" ]; then
    echo "Mode: API (preferred and available)"
    SELECTED_MODE="api"
elif [ "$CLI_AVAILABLE" = "true" ]; then
    echo "Mode: CLI (available and authenticated)"
    SELECTED_MODE="cli"
elif [ "$API_AVAILABLE" = "true" ]; then
    echo "Mode: API (fallback, keys available)"
    SELECTED_MODE="api"
else
    echo "Mode: NONE - Need authentication or API keys!"
    SELECTED_MODE="none"
fi

export ACTIVE_AI_MODE=$SELECTED_MODE

# Handle authentication if needed
if [ "$SELECTED_MODE" = "none" ] || [ "$FORCE_AUTH" = "true" ]; then
    echo ""
    echo "================================================"
    echo "   Authentication Required"
    echo "================================================"
    echo ""
    echo "Choose authentication method:"
    echo "1) Authenticate CLI tools (Claude/Gemini)"
    echo "2) Use API keys (set in docker-compose.yaml)"
    echo "3) Continue without AI (pattern matching only)"
    echo ""
    echo -n "Enter choice [1-3]: "
    read -r choice
    
    case $choice in
        1)
            python3 /app/auth_handler.py --interactive
            SELECTED_MODE="cli"
            ;;
        2)
            echo ""
            echo "Please set API keys in docker-compose.yaml:"
            echo "  OPENAI_API_KEY=sk-..."
            echo "  ANTHROPIC_API_KEY=sk-ant-..."
            echo ""
            echo "Then restart the container."
            exit 1
            ;;
        3)
            echo "Continuing with pattern matching only..."
            SELECTED_MODE="none"
            ;;
    esac
fi

echo ""
echo "================================================"
echo "   Starting Orchestration Server"
echo "   Mode: $SELECTED_MODE"
echo "================================================"
echo ""

# Start the orchestration server with detected mode
exec python3 /app/dual_mode_orchestrator.py --mode $SELECTED_MODE "$@"
```

### Dual-Mode Orchestrator

```python
# dual_mode_orchestrator.py
import os
import sys
import json
import asyncio
import subprocess
from enum import Enum
from typing import Optional, Dict, Any
from abc import ABC, abstractmethod

import httpx
from fastapi import FastAPI, HTTPException
from pydantic import BaseModel

# AI Mode Enum
class AIMode(Enum):
    CLI = "cli"
    API = "api"
    NONE = "none"

# Abstract AI Provider
class AIProvider(ABC):
    @abstractmethod
    async def analyze(self, prompt: str) -> str:
        pass
    
    @abstractmethod
    def is_available(self) -> bool:
        pass

# CLI-based AI Provider
class CLIProvider(AIProvider):
    def __init__(self):
        self.claude_available = self._check_claude()
        self.gemini_available = self._check_gemini()
    
    def _check_claude(self) -> bool:
        try:
            result = subprocess.run(
                ["claude", "status"],
                capture_output=True,
                timeout=5
            )
            return result.returncode == 0
        except:
            return False
    
    def _check_gemini(self) -> bool:
        try:
            result = subprocess.run(
                ["gemini", "--version"],
                capture_output=True,
                timeout=5
            )
            return result.returncode == 0
        except:
            return False
    
    def is_available(self) -> bool:
        return self.claude_available or self.gemini_available
    
    async def analyze(self, prompt: str) -> str:
        if self.claude_available:
            return await self._claude_analyze(prompt)
        elif self.gemini_available:
            return await self._gemini_analyze(prompt)
        else:
            raise Exception("No CLI tool available")
    
    async def _claude_analyze(self, prompt: str) -> str:
        process = await asyncio.create_subprocess_exec(
            "claude", "chat",
            "--message", prompt,
            "--format", "json",
            stdout=asyncio.subprocess.PIPE,
            stderr=asyncio.subprocess.PIPE
        )
        stdout, stderr = await process.communicate()
        
        if process.returncode != 0:
            raise Exception(f"Claude CLI error: {stderr.decode()}")
        
        return stdout.decode()
    
    async def _gemini_analyze(self, prompt: str) -> str:
        process = await asyncio.create_subprocess_exec(
            "gemini", "generate",
            "--prompt", prompt,
            stdout=asyncio.subprocess.PIPE,
            stderr=asyncio.subprocess.PIPE
        )
        stdout, stderr = await process.communicate()
        
        if process.returncode != 0:
            raise Exception(f"Gemini CLI error: {stderr.decode()}")
        
        return stdout.decode()

# API-based AI Provider
class APIProvider(AIProvider):
    def __init__(self):
        self.openai_key = os.getenv("OPENAI_API_KEY")
        self.anthropic_key = os.getenv("ANTHROPIC_API_KEY")
        self.google_key = os.getenv("GOOGLE_API_KEY")
        
        # Lazy import based on available keys
        if self.openai_key:
            import openai
            self.openai_client = openai.OpenAI(api_key=self.openai_key)
        
        if self.anthropic_key:
            import anthropic
            self.anthropic_client = anthropic.Anthropic(api_key=self.anthropic_key)
        
        if self.google_key:
            import google.generativeai as genai
            genai.configure(api_key=self.google_key)
            self.gemini_model = genai.GenerativeModel('gemini-pro')
    
    def is_available(self) -> bool:
        return bool(self.openai_key or self.anthropic_key or self.google_key)
    
    async def analyze(self, prompt: str) -> str:
        # Priority: Anthropic > OpenAI > Google
        if self.anthropic_key:
            return await self._anthropic_analyze(prompt)
        elif self.openai_key:
            return await self._openai_analyze(prompt)
        elif self.google_key:
            return await self._google_analyze(prompt)
        else:
            raise Exception("No API key available")
    
    async def _anthropic_analyze(self, prompt: str) -> str:
        response = self.anthropic_client.messages.create(
            model="claude-3-opus-20240229",
            max_tokens=1000,
            messages=[{"role": "user", "content": prompt}]
        )
        return response.content[0].text
    
    async def _openai_analyze(self, prompt: str) -> str:
        response = self.openai_client.chat.completions.create(
            model="gpt-4-turbo-preview",
            messages=[
                {"role": "system", "content": "You are an orchestration analyst."},
                {"role": "user", "content": prompt}
            ],
            response_format={"type": "json_object"}
        )
        return response.choices[0].message.content
    
    async def _google_analyze(self, prompt: str) -> str:
        response = self.gemini_model.generate_content(prompt)
        return response.text

# Pattern-based Fallback Provider
class PatternProvider(AIProvider):
    def is_available(self) -> bool:
        return True  # Always available
    
    async def analyze(self, prompt: str) -> str:
        # Simple pattern matching
        patterns = {
            'implement': {'type': 'implementation', 'complexity': 'medium'},
            'fix': {'type': 'bugfix', 'complexity': 'tiny'},
            'deploy': {'type': 'deployment', 'complexity': 'large'},
            'update': {'type': 'maintenance', 'complexity': 'tiny'}
        }
        
        for keyword, result in patterns.items():
            if keyword in prompt.lower():
                return json.dumps({
                    "requires_prb": True,
                    "work_type": result['type'],
                    "complexity": result['complexity'],
                    "suggested_roles": ["@Developer"]
                })
        
        return json.dumps({"requires_prb": False})

# Main Orchestrator
class DualModeOrchestrator:
    def __init__(self, mode: AIMode):
        self.mode = mode
        self.provider = self._init_provider(mode)
        
        print(f"Orchestrator initialized in {mode.value} mode")
        print(f"Provider available: {self.provider.is_available()}")
    
    def _init_provider(self, mode: AIMode) -> AIProvider:
        if mode == AIMode.CLI:
            provider = CLIProvider()
            if not provider.is_available():
                print("Warning: CLI mode selected but no CLI tool available")
                print("Falling back to pattern matching")
                return PatternProvider()
            return provider
        
        elif mode == AIMode.API:
            provider = APIProvider()
            if not provider.is_available():
                print("Warning: API mode selected but no API keys available")
                print("Falling back to pattern matching")
                return PatternProvider()
            return provider
        
        else:  # AIMode.NONE
            print("Using pattern matching only (no AI)")
            return PatternProvider()
    
    async def orchestrate_work(self, description: str) -> Dict[str, Any]:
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
        
        try:
            response = await self.provider.analyze(prompt)
            return json.loads(response)
        except json.JSONDecodeError:
            # If response isn't valid JSON, try to extract it
            return self._extract_json(response)
        except Exception as e:
            print(f"AI analysis failed: {e}")
            # Fallback to pattern matching
            fallback = PatternProvider()
            response = await fallback.analyze(description)
            return json.loads(response)
    
    def _extract_json(self, text: str) -> Dict[str, Any]:
        """Try to extract JSON from text response"""
        import re
        json_match = re.search(r'\{.*\}', text, re.DOTALL)
        if json_match:
            try:
                return json.loads(json_match.group())
            except:
                pass
        
        # Return default if extraction fails
        return {"requires_prb": False, "error": "Could not parse AI response"}
    
    def get_status(self) -> Dict[str, Any]:
        return {
            "mode": self.mode.value,
            "provider_type": type(self.provider).__name__,
            "available": self.provider.is_available(),
            "details": self._get_provider_details()
        }
    
    def _get_provider_details(self) -> Dict[str, Any]:
        if isinstance(self.provider, CLIProvider):
            return {
                "claude_cli": self.provider.claude_available,
                "gemini_cli": self.provider.gemini_available
            }
        elif isinstance(self.provider, APIProvider):
            return {
                "openai_api": bool(self.provider.openai_key),
                "anthropic_api": bool(self.provider.anthropic_key),
                "google_api": bool(self.provider.google_key)
            }
        else:
            return {"type": "pattern_matching"}

# FastAPI Application
app = FastAPI(title="Dual-Mode AI Orchestration MCP")
orchestrator: Optional[DualModeOrchestrator] = None

@app.on_event("startup")
async def startup():
    global orchestrator
    
    # Get mode from environment or command line
    mode_str = os.getenv("ACTIVE_AI_MODE", "none")
    
    # Parse command line arguments
    if len(sys.argv) > 2 and sys.argv[1] == "--mode":
        mode_str = sys.argv[2]
    
    # Convert to enum
    try:
        mode = AIMode(mode_str)
    except ValueError:
        print(f"Invalid mode: {mode_str}, using NONE")
        mode = AIMode.NONE
    
    orchestrator = DualModeOrchestrator(mode)

@app.post("/orchestrate")
async def orchestrate(request: Dict[str, Any]):
    description = request.get("description", "")
    result = await orchestrator.orchestrate_work(description)
    return result

@app.get("/status")
async def status():
    return orchestrator.get_status()

@app.post("/switch-mode")
async def switch_mode(request: Dict[str, str]):
    """Dynamically switch AI mode"""
    global orchestrator
    
    new_mode_str = request.get("mode")
    try:
        new_mode = AIMode(new_mode_str)
        orchestrator = DualModeOrchestrator(new_mode)
        return {"success": True, "new_mode": new_mode.value}
    except ValueError:
        raise HTTPException(status_code=400, detail=f"Invalid mode: {new_mode_str}")

if __name__ == "__main__":
    import uvicorn
    uvicorn.run(app, host="0.0.0.0", port=3000)
```

### Docker Compose Configuration

```yaml
# docker-compose.yaml
version: '3.8'

services:
  orchestration-mcp:
    build:
      context: .
      dockerfile: Dockerfile.dual-ai
    image: orchestration-mcp:dual-mode
    container_name: orchestration-mcp
    
    # Interactive mode for CLI authentication
    stdin_open: true
    tty: true
    
    environment:
      # AI Mode Selection (cli, api, or auto)
      - AI_MODE=${AI_MODE:-auto}
      - PREFER_API=${PREFER_API:-false}
      
      # API Keys (for API mode)
      - OPENAI_API_KEY=${OPENAI_API_KEY}
      - ANTHROPIC_API_KEY=${ANTHROPIC_API_KEY}
      - GOOGLE_API_KEY=${GOOGLE_API_KEY}
      
      # Server Configuration
      - SERVER_MODE=dual  # stdin + REST
      - LOG_LEVEL=${LOG_LEVEL:-info}
      
    ports:
      - "3000:3000"  # REST API
      - "8080:8080"  # Auth callback
      
    volumes:
      # Persist CLI authentication
      - claude-config:/root/.config/claude
      - gemini-config:/root/.config/gcloud
      
      # Configuration files
      - ./config:/app/config
      
    restart: unless-stopped
    
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:3000/status"]
      interval: 30s
      timeout: 10s
      retries: 3

volumes:
  claude-config:
    driver: local
  gemini-config:
    driver: local
```

### Environment File Examples

```bash
# .env.cli - For CLI mode
AI_MODE=cli
PREFER_API=false
# No API keys needed
```

```bash
# .env.api - For API mode
AI_MODE=api
PREFER_API=true
OPENAI_API_KEY=sk-xxxxxxxxxxxxxxxx
ANTHROPIC_API_KEY=sk-ant-xxxxxxxxxx
GOOGLE_API_KEY=AIzaxxxxxxxxxx
```

```bash
# .env.auto - Auto-detect mode
AI_MODE=auto
PREFER_API=false  # Prefer CLI if both available
# Provide API keys as fallback
OPENAI_API_KEY=${OPENAI_API_KEY}
ANTHROPIC_API_KEY=${ANTHROPIC_API_KEY}
```

## Usage Scenarios

### Scenario 1: Developer with Claude CLI

```bash
# First time - authenticate CLI
docker-compose run --rm orchestration-mcp

# CLI authentication flow happens
# Tokens are saved in volumes

# Normal usage
docker-compose up -d
# Server auto-detects CLI mode
```

### Scenario 2: Production with API Keys

```bash
# Set API keys in .env
echo "OPENAI_API_KEY=sk-xxx" >> .env
echo "AI_MODE=api" >> .env

# Start server
docker-compose up -d
# Server uses API mode
```

### Scenario 3: Auto-Detection

```bash
# Provide both options
docker-compose up

# Server checks:
# 1. Are CLI tools authenticated? → Use CLI
# 2. Are API keys available? → Use API  
# 3. Neither? → Ask user or use patterns
```

### Scenario 4: Runtime Mode Switching

```bash
# Start with CLI mode
curl -X POST http://localhost:3000/switch-mode \
  -H "Content-Type: application/json" \
  -d '{"mode": "api"}'

# Server switches to API mode (if keys available)
```

## Cost Comparison

| Mode | Setup Cost | Per Request | Speed | Quality |
|------|------------|-------------|-------|---------|
| CLI Mode | $0 (uses subscription) | $0 | 2-5s | Excellent |
| API Mode (GPT-4) | $0 | $0.01-0.03 | 1-3s | Excellent |
| API Mode (Claude) | $0 | $0.015-0.045 | 1-3s | Excellent |
| Pattern Mode | $0 | $0 | <10ms | Basic |

## Decision Matrix

```python
# Auto-selection logic
def select_ai_mode():
    if env.AI_MODE == "cli":
        return use_cli()
    elif env.AI_MODE == "api":
        return use_api()
    else:  # auto mode
        if cli_authenticated and not prefer_api:
            return use_cli()
        elif api_keys_available:
            return use_api()
        elif cli_tools_installed:
            return prompt_for_cli_auth()
        else:
            return use_patterns()
```

## Benefits of Dual Mode

1. **Flexibility**: Choose based on your setup
2. **Fallback**: Automatic fallback chain
3. **Cost Control**: Use free CLI when possible
4. **No Lock-in**: Switch modes anytime
5. **Production Ready**: API mode for servers
6. **Developer Friendly**: CLI mode for local

This gives users complete control over their AI integration approach!