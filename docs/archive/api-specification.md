# Orchestration MCP Server API Specification

## API Overview

The Orchestration MCP Server exposes tools through the Model Context Protocol (MCP) for behavioral enforcement and work coordination in AI agent systems.

## Base Configuration

### Server Information
```json
{
  "name": "orchestration-mcp",
  "version": "1.0.0",
  "protocol": "mcp/1.0",
  "capabilities": {
    "tools": true,
    "resources": false,
    "prompts": false
  }
}
```

### Connection Parameters
- **Protocol**: MCP over WebSocket/HTTP
- **Default Port**: 3000
- **Authentication**: API key-based
- **Timeout**: 30 seconds per tool call

## Tool Specifications

### 1. orchestrate_work

**Purpose**: Analyze work intent and generate appropriate PRB with role assignments

#### Request
```typescript
{
  tool: "orchestrate_work",
  parameters: {
    description: string;           // Work description
    context?: {                    // Optional context
      projectRoot?: string;
      systemNature?: "AI_AGENTIC" | "CODE_BASED" | "HYBRID";
      currentFiles?: string[];
      existingPRBs?: string[];
    };
    forceComplexity?: "nano" | "tiny" | "medium" | "large" | "mega";
  }
}
```

#### Response
```typescript
{
  requiresPRB: boolean;
  detection: {
    detected: boolean;
    type: "implementation" | "modification" | "operation" | "maintenance";
    confidence: number;  // 0-100
  };
  prb?: {
    id: string;
    content: string;     // Fully resolved PRB YAML
    template: string;     // Template used
    complexity: {
      score: number;
      category: string;
      factors: {
        fileCount: number;
        lineCount: number;
        hasExternalAPIs: boolean;
        hasDatabase: boolean;
        hasSecurity: boolean;
      };
    };
  };
  roles?: {
    primary: string;      // e.g., "@Developer"
    secondary: string[];  // e.g., ["@QA-Engineer", "@Backend-Tester"]
    specialists: string[]; // e.g., ["@React-Developer", "@AWS-Engineer"]
    rationale: string;
  };
  instructions: string;   // Next steps for the agent
}
```

#### Example
```json
{
  "tool": "orchestrate_work",
  "parameters": {
    "description": "implement user authentication with JWT tokens",
    "context": {
      "projectRoot": "/project",
      "systemNature": "CODE_BASED"
    }
  }
}
```

### 2. check_execution_scope

**Purpose**: Validate if tool execution is allowed in current scope

#### Request
```typescript
{
  tool: "check_execution_scope",
  parameters: {
    tool: string;           // Tool being called (Edit, Write, Bash, etc.)
    parameters: any;        // Tool parameters
    context: {
      scope: "main" | "subagent";
      activePRB?: string;   // PRB ID if in subagent
      assignedRoles?: string[];
    };
  }
}
```

#### Response
```typescript
{
  allowed: boolean;
  blocked?: {
    reason: "MAIN_SCOPE_EXECUTION" | "NO_ACTIVE_PRB" | "MISSING_ROLES" | "UNAUTHORIZED_TOOL";
    message: string;        // Human-readable blocking message
    suggestedAction: {
      tool: string;
      parameters: any;
    };
  };
  warnings?: string[];      // Non-blocking warnings
}
```

### 3. generate_prb

**Purpose**: Generate a PRB from work requirements

#### Request
```typescript
{
  tool: "generate_prb",
  parameters: {
    workType: "implementation" | "modification" | "operation" | "maintenance";
    description: string;
    requirements: string[];
    complexity?: {
      estimated: number;
      factors?: string[];
    };
    parentStory?: string;   // Parent story ID if applicable
  }
}
```

#### Response
```typescript
{
  prb: {
    id: string;
    filename: string;       // e.g., "STORY-001-PRB-001-implement-auth-2024-01-15.prb.yaml"
    content: string;        // Complete PRB YAML
    metadata: {
      template: string;
      complexity: string;
      generatedAt: string;
      estimatedDuration: number;  // minutes
    };
  };
  validation: {
    valid: boolean;
    placeholdersResolved: boolean;
    errors?: string[];
  };
}
```

### 4. assign_roles

**Purpose**: Determine required roles for work item

#### Request
```typescript
{
  tool: "assign_roles",
  parameters: {
    workDescription: string;
    workType: string;
    technicalDomains?: string[];  // e.g., ["react", "aws", "database"]
    projectScope?: "AI_AGENTIC" | "CODE_BASED" | "HYBRID";
  }
}
```

#### Response
```typescript
{
  assignment: {
    primary: string;
    secondary: string[];
    specialists: {
      role: string;
      reason: string;
    }[];
    collaborationRequired: boolean;
  };
  analysis: {
    projectScope: string;
    workType: string;
    domainExpertise: string[];
    rationale: string;
  };
}
```

### 5. verify_completion

**Purpose**: Verify claimed work completion with evidence

#### Request
```typescript
{
  tool: "verify_completion",
  parameters: {
    workItemId: string;
    prbId?: string;
    claims: {
      completed: string[];    // List of claimed completions
      modified: string[];     // Files claimed to be modified
      created: string[];      // Files claimed to be created
      tested: boolean;
      documented: boolean;
    };
  }
}
```

#### Response
```typescript
{
  verification: {
    score: number;            // 0-100
    status: "verified" | "partial" | "unverified";
  };
  evidence: {
    files: {
      path: string;
      exists: boolean;
      modified: string;       // ISO timestamp
      checksum?: string;
    }[];
    commits: {
      hash: string;
      message: string;
      files: string[];
      timestamp: string;
    }[];
    tests: {
      passed: number;
      failed: number;
      skipped: number;
    };
  };
  discrepancies: {
    missing: string[];
    unexpected: string[];
    failures: string[];
  };
  recommendation: "accept" | "review" | "reject";
}
```

### 6. enforce_pattern

**Purpose**: Enforce specific behavioral patterns

#### Request
```typescript
{
  tool: "enforce_pattern",
  parameters: {
    pattern: "PRB_REQUIRED" | "SUBAGENT_REQUIRED" | "ROLE_CONSULTATION" | "COMPLETION_VERIFICATION";
    context: any;
    override?: {
      allowed: boolean;
      reason?: string;
    };
  }
}
```

#### Response
```typescript
{
  enforced: boolean;
  pattern: string;
  action: "blocked" | "warned" | "allowed";
  message: string;
  remediation?: {
    steps: string[];
    tools: string[];
  };
}
```

### 7. get_work_queue

**Purpose**: Retrieve current work queue status

#### Request
```typescript
{
  tool: "get_work_queue",
  parameters: {
    status?: "pending" | "in_progress" | "blocked" | "completed";
    limit?: number;
    offset?: number;
  }
}
```

#### Response
```typescript
{
  queue: {
    total: number;
    items: {
      id: string;
      type: string;
      description: string;
      status: string;
      prbId?: string;
      assignedRoles: string[];
      createdAt: string;
      priority: number;
    }[];
  };
  statistics: {
    pending: number;
    inProgress: number;
    blocked: number;
    completed: number;
    averageCompletionTime: number;  // minutes
  };
}
```

### 8. get_prb_status

**Purpose**: Get status of specific PRB

#### Request
```typescript
{
  tool: "get_prb_status",
  parameters: {
    prbId: string;
    includeHistory?: boolean;
  }
}
```

#### Response
```typescript
{
  prb: {
    id: string;
    status: "created" | "assigned" | "executing" | "completed" | "failed";
    workItemId: string;
    complexity: string;
    createdAt: string;
    executionStarted?: string;
    executionCompleted?: string;
  };
  execution?: {
    agent: string;
    progress: number;  // 0-100
    currentStep: string;
    errors?: string[];
  };
  history?: {
    timestamp: string;
    event: string;
    details: any;
  }[];
}
```

### 9. request_evidence

**Purpose**: Request specific evidence for work completion

#### Request
```typescript
{
  tool: "request_evidence",
  parameters: {
    workItemId: string;
    evidenceTypes: ("files" | "commits" | "tests" | "artifacts" | "logs")[];
    specific?: {
      files?: string[];
      commitRange?: string;
      testSuites?: string[];
    };
  }
}
```

#### Response
```typescript
{
  evidence: {
    requested: string[];
    provided: {
      type: string;
      data: any;
      timestamp: string;
    }[];
    missing: string[];
  };
  instructions: string;  // How to provide missing evidence
}
```

### 10. update_configuration

**Purpose**: Update orchestration server configuration

#### Request
```typescript
{
  tool: "update_configuration",
  parameters: {
    mode?: "enforcement" | "guidance" | "monitoring";
    settings?: {
      blockMainScope?: boolean;
      requirePRB?: boolean;
      requireRoles?: boolean;
      verifyCompletion?: boolean;
      autoGeneratePRB?: boolean;
    };
    persist?: boolean;
  }
}
```

#### Response
```typescript
{
  configuration: {
    mode: string;
    settings: {
      blockMainScope: boolean;
      requirePRB: boolean;
      requireRoles: boolean;
      verifyCompletion: boolean;
      autoGeneratePRB: boolean;
    };
    updatedAt: string;
    persisted: boolean;
  };
  previousConfiguration?: any;  // If changed
}
```

## Error Responses

All tools may return error responses:

```typescript
{
  error: {
    code: string;           // Error code
    message: string;        // Human-readable message
    details?: any;          // Additional error details
    suggestion?: string;    // Suggested resolution
  };
}
```

### Error Codes

| Code | Description |
|------|-------------|
| `INVALID_PARAMETERS` | Missing or invalid parameters |
| `WORK_NOT_DETECTED` | No work intent detected |
| `PRB_GENERATION_FAILED` | Failed to generate PRB |
| `TEMPLATE_NOT_FOUND` | PRB template not available |
| `SCOPE_VIOLATION` | Execution scope violation |
| `ROLE_ASSIGNMENT_FAILED` | Cannot determine roles |
| `VERIFICATION_FAILED` | Completion verification failed |
| `DATABASE_ERROR` | Database operation failed |
| `TIMEOUT` | Operation timed out |
| `UNAUTHORIZED` | Authentication failed |

## WebSocket Events

For real-time updates, the server emits WebSocket events:

### Event Types

```typescript
// Work item created
{
  event: "work.created",
  data: {
    id: string;
    type: string;
    description: string;
  }
}

// PRB generated
{
  event: "prb.generated",
  data: {
    id: string;
    workItemId: string;
    complexity: string;
  }
}

// Scope violation detected
{
  event: "scope.violation",
  data: {
    tool: string;
    context: string;
    blocked: boolean;
  }
}

// Completion verified
{
  event: "completion.verified",
  data: {
    workItemId: string;
    score: number;
    status: string;
  }
}
```

## Rate Limiting

- **Default Rate Limit**: 100 requests per minute per API key
- **Burst Limit**: 20 requests per second
- **Headers Returned**:
  - `X-RateLimit-Limit`: Maximum requests allowed
  - `X-RateLimit-Remaining`: Requests remaining
  - `X-RateLimit-Reset`: Reset timestamp

## Integration Examples

### Claude Code Integration

```typescript
// In Claude Code's tool handler
async function handleToolCall(tool: string, params: any) {
  // Check with orchestration server first
  const scopeCheck = await orchestrationMCP.checkExecutionScope({
    tool,
    parameters: params,
    context: getCurrentContext()
  });
  
  if (scopeCheck.blocked) {
    // Show blocking message and suggested action
    console.log(scopeCheck.blocked.message);
    
    // Execute suggested action if available
    if (scopeCheck.blocked.suggestedAction) {
      return await handleToolCall(
        scopeCheck.blocked.suggestedAction.tool,
        scopeCheck.blocked.suggestedAction.parameters
      );
    }
    
    return null;
  }
  
  // Proceed with original tool call
  return await executeToolCall(tool, params);
}
```

### Work Orchestration Flow

```typescript
// Complete orchestration workflow
async function orchestrateWork(description: string) {
  // 1. Detect and orchestrate work
  const orchestration = await mcp.orchestrateWork({ description });
  
  if (!orchestration.requiresPRB) {
    // Not work, proceed normally
    return handleInformationRequest(description);
  }
  
  // 2. Create subagent with PRB
  const agent = await createSubagent({
    prb: orchestration.prb,
    roles: orchestration.roles
  });
  
  // 3. Execute work
  const result = await agent.execute();
  
  // 4. Verify completion
  const verification = await mcp.verifyCompletion({
    workItemId: orchestration.prb.id,
    claims: result.claims
  });
  
  if (verification.recommendation === 'accept') {
    return result;
  } else {
    // Handle verification failure
    throw new Error(`Completion verification failed: ${verification.discrepancies}`);
  }
}
```

## Monitoring Endpoints

### Health Check
```http
GET /health
```

Response:
```json
{
  "status": "healthy",
  "timestamp": "2024-01-15T10:30:00Z",
  "checks": {
    "database": "ok",
    "redis": "ok",
    "patterns": "ok"
  },
  "metrics": {
    "uptime": 86400,
    "requestsProcessed": 10000,
    "activeConnections": 5
  }
}
```

### Metrics
```http
GET /metrics
```

Returns Prometheus-compatible metrics:
```
# HELP orchestration_work_detected_total Total work items detected
# TYPE orchestration_work_detected_total counter
orchestration_work_detected_total 1500

# HELP orchestration_prb_generated_total Total PRBs generated
# TYPE orchestration_prb_generated_total counter
orchestration_prb_generated_total 1200

# HELP orchestration_scope_violations_total Total scope violations blocked
# TYPE orchestration_scope_violations_total counter
orchestration_scope_violations_total 300
```

## Security

### Authentication
```http
Authorization: Bearer <api-key>
```

### API Key Scopes
- `read`: Read-only access to queue and status
- `write`: Can generate PRBs and assign roles
- `admin`: Full access including configuration changes

### Encryption
- All traffic over TLS 1.3
- Database encryption at rest
- No storage of sensitive data in logs

## Versioning

The API follows semantic versioning:
- **Major**: Breaking changes
- **Minor**: New features, backward compatible
- **Patch**: Bug fixes

Current version available at:
```http
GET /version
```

Response:
```json
{
  "version": "1.0.0",
  "protocol": "mcp/1.0",
  "build": "2024.01.15.001"
}