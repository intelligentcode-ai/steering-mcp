# Integration Patterns for Orchestration MCP Server

## Overview

This document describes integration patterns for connecting the Orchestration MCP Server with Intelligent Claude Code and other AI agent systems.

## Integration Approaches

### Approach 1: Direct MCP Integration (Recommended)

The Orchestration MCP Server integrates directly with Claude Code through the MCP protocol, providing tools that enforce behavioral patterns.

```
┌──────────────┐      MCP Protocol      ┌──────────────────┐
│ Claude Code  │◄───────────────────────►│  Orchestration   │
│   (Client)   │    Tool Calls/Results   │   MCP Server     │
└──────────────┘                         └──────────────────┘
```

**Advantages**:
- Native MCP protocol support
- Seamless tool integration
- Real-time behavioral enforcement
- No modifications to Claude Code required

**Implementation**:
1. Configure Claude Code to connect to Orchestration MCP
2. MCP tools automatically available in Claude Code
3. All tool calls pass through orchestration layer
4. Behavioral patterns enforced transparently

### Approach 2: Proxy Pattern

Insert orchestration as a proxy between Claude Code and existing tools.

```
┌──────────────┐     ┌──────────────┐     ┌──────────────┐
│ Claude Code  │────►│ Orchestration│────►│   Original   │
│              │◄────│    Proxy     │◄────│    Tools     │
└──────────────┘     └──────────────┘     └──────────────┘
```

**Advantages**:
- Intercepts all tool calls
- Complete control over execution
- Works with existing tool infrastructure
- Can modify/block/redirect calls

**Implementation**:
```typescript
class OrchestrationProxy {
  async proxyToolCall(originalTool: string, params: any) {
    // Pre-execution checks
    const validation = await this.validateExecution(originalTool, params);
    
    if (validation.blocked) {
      return this.handleBlocked(validation);
    }
    
    // Execute original tool
    const result = await this.executeOriginal(originalTool, params);
    
    // Post-execution verification
    await this.verifyResult(result);
    
    return result;
  }
}
```

### Approach 3: Hybrid Integration

Combine direct MCP tools with behavioral interception.

```
┌──────────────┐
│ Claude Code  │
└──────┬───────┘
       │
   ┌───▼────────────────┐
   │ Orchestration Hub  │
   ├────────────────────┤
   │ • MCP Tools        │
   │ • Interceptors     │
   │ • State Manager    │
   └───┬────────────────┘
       │
   ┌───▼──────┬─────────┬──────────┐
   │  Tools   │  Agents │  Storage │
   └──────────┴─────────┴──────────┘
```

## Claude Code Integration Patterns

### Pattern 1: Behavioral Hook Integration

Integrate with Claude Code's hook system for automatic orchestration.

```yaml
# In Claude Code configuration
hooks:
  pre_tool_execution:
    - orchestration_check
  post_tool_execution:
    - completion_verification
  work_detection:
    - orchestrate_work
```

**Implementation Example**:
```typescript
// Hook implementation
export async function orchestration_check(context: HookContext) {
  const orchestration = await mcp.checkExecutionScope({
    tool: context.tool,
    parameters: context.parameters,
    context: context.executionContext
  });
  
  if (orchestration.blocked) {
    throw new BlockedExecutionError(orchestration.blocked.message);
  }
  
  return context;
}
```

### Pattern 2: @PM Role Override

Replace @PM role with orchestration-driven coordination.

```typescript
// Override @PM behavior
class OrchestrationPM {
  async handlePMRequest(request: string) {
    // Delegate to orchestration server
    const orchestration = await mcp.orchestrateWork({
      description: request,
      context: this.getCurrentContext()
    });
    
    if (orchestration.requiresPRB) {
      // Auto-generate PRB and assign roles
      return this.executePRB(orchestration.prb, orchestration.roles);
    }
    
    return this.handleInformation(request);
  }
}
```

### Pattern 3: Tool Wrapper Pattern

Wrap existing tools with orchestration checks.

```typescript
// Wrap existing tools
function wrapTool(originalTool: Tool): Tool {
  return {
    ...originalTool,
    execute: async (params) => {
      // Pre-execution orchestration
      const preCheck = await orchestration.preExecute({
        tool: originalTool.name,
        parameters: params
      });
      
      if (!preCheck.allowed) {
        return preCheck.response;
      }
      
      // Execute original
      const result = await originalTool.execute(params);
      
      // Post-execution verification
      await orchestration.postExecute({
        tool: originalTool.name,
        result: result
      });
      
      return result;
    }
  };
}
```

## Intelligent Claude Code Specific Integration

### Behavioral Pattern Enforcement

```typescript
// Integration with ICC behavioral patterns
class ICCOrchestrationAdapter {
  async enforceICCPatterns(action: string, context: any) {
    // Map ICC patterns to orchestration rules
    const patterns = {
      'main-scope-execution': 'MAIN_SCOPE_EXECUTION',
      'missing-prb': 'NO_ACTIVE_PRB',
      'no-role-assignment': 'MISSING_ROLES'
    };
    
    // Check against ICC behavioral rules
    for (const [iccPattern, orchPattern] of Object.entries(patterns)) {
      if (this.detectPattern(iccPattern, context)) {
        return await orchestration.enforcePattern({
          pattern: orchPattern,
          context: context
        });
      }
    }
    
    return { allowed: true };
  }
}
```

### PRB System Integration

```typescript
// Integrate with ICC PRB system
class PRBOrchestrator {
  async generateICCCompliantPRB(work: WorkItem) {
    // Generate PRB using ICC templates
    const template = await this.loadICCTemplate(work.complexity);
    
    // Apply ICC-specific placeholder resolution
    const resolved = await this.resolveICCPlaceholders(template, {
      systemNature: this.detectICCSystemNature(),
      projectRoot: this.getICCProjectRoot(),
      configuration: this.loadICCConfig()
    });
    
    // Validate ICC compliance
    this.validateICCCompliance(resolved);
    
    return resolved;
  }
}
```

### Memory System Integration

```typescript
// Integrate with ICC memory system
class MemoryOrchestrator {
  async integrateWithMemory(work: WorkItem) {
    // Search ICC memory for patterns
    const patterns = await this.searchICCMemory(work.description);
    
    // Apply learned patterns
    if (patterns.length > 0) {
      work.context.learnedPatterns = patterns;
      work.complexity.adjustment = this.adjustComplexityFromPatterns(patterns);
    }
    
    // Store new patterns after execution
    await this.storeICCPattern({
      work: work,
      outcome: work.result,
      timestamp: new Date()
    });
  }
}
```

## MCP Configuration for ICC

### MCP Server Configuration

```json
{
  "mcp_servers": {
    "orchestration": {
      "command": "docker",
      "args": ["run", "-p", "3000:3000", "orchestration-mcp:latest"],
      "env": {
        "MCP_MODE": "enforcement",
        "ICC_INTEGRATION": "true",
        "PROJECT_ROOT": "${workspaceFolder}"
      }
    }
  }
}
```

### Tool Registration in Claude Code

```typescript
// Register orchestration tools in Claude Code
async function registerOrchestrationTools() {
  const orchestration = await connectToMCP('orchestration');
  
  // Register tools globally
  globalTools.register({
    orchestrate_work: orchestration.orchestrateWork,
    check_execution_scope: orchestration.checkExecutionScope,
    verify_completion: orchestration.verifyCompletion,
    assign_roles: orchestration.assignRoles
  });
  
  // Set up automatic interception
  globalTools.setInterceptor(async (tool, params) => {
    return orchestration.checkExecutionScope({
      tool,
      parameters: params,
      context: getCurrentContext()
    });
  });
}
```

## Advanced Integration Patterns

### Pattern 4: Event-Driven Orchestration

```typescript
// Event-driven integration
class EventDrivenOrchestrator {
  constructor() {
    this.eventBus = new EventEmitter();
    this.setupEventHandlers();
  }
  
  setupEventHandlers() {
    // Work detection event
    this.eventBus.on('work.detected', async (event) => {
      const orchestration = await this.orchestrateWork(event.description);
      if (orchestration.requiresPRB) {
        this.eventBus.emit('prb.required', orchestration);
      }
    });
    
    // Scope violation event
    this.eventBus.on('scope.violation', async (event) => {
      const blocked = await this.blockExecution(event);
      this.eventBus.emit('execution.blocked', blocked);
    });
    
    // Completion claimed event
    this.eventBus.on('completion.claimed', async (event) => {
      const verification = await this.verifyCompletion(event);
      this.eventBus.emit('completion.verified', verification);
    });
  }
}
```

### Pattern 5: State Synchronization

```typescript
// Synchronize state between Claude Code and Orchestration
class StateSynchronizer {
  async syncState() {
    // Get Claude Code state
    const claudeState = {
      currentContext: getCurrentContext(),
      activePRBs: getActivePRBs(),
      assignedRoles: getAssignedRoles()
    };
    
    // Sync with orchestration server
    const orchestrationState = await mcp.syncState(claudeState);
    
    // Resolve conflicts
    const resolved = this.resolveStateConflicts(claudeState, orchestrationState);
    
    // Apply resolved state
    await this.applyState(resolved);
  }
  
  resolveStateConflicts(local: State, remote: State): State {
    // Orchestration server has authority for:
    // - PRB generation
    // - Role assignments
    // - Execution permissions
    
    return {
      ...local,
      prbs: remote.prbs,
      roles: remote.roles,
      permissions: remote.permissions
    };
  }
}
```

### Pattern 6: Fallback Mechanisms

```typescript
// Graceful degradation when orchestration unavailable
class OrchestrationFallback {
  async executeWithFallback(tool: string, params: any) {
    try {
      // Try orchestration first
      return await this.executeWithOrchestration(tool, params);
    } catch (error) {
      if (error.code === 'ORCHESTRATION_UNAVAILABLE') {
        // Fall back to local enforcement
        return await this.executeWithLocalRules(tool, params);
      }
      throw error;
    }
  }
  
  async executeWithLocalRules(tool: string, params: any) {
    // Apply basic local rules
    const rules = {
      blockMainScope: true,
      requirePRB: true,
      requireRoles: false  // Relaxed without orchestration
    };
    
    if (rules.blockMainScope && this.isMainScope()) {
      throw new Error('Main scope execution blocked (local rules)');
    }
    
    if (rules.requirePRB && !this.hasActivePRB()) {
      throw new Error('PRB required (local rules)');
    }
    
    // Execute with relaxed rules
    return await this.execute(tool, params);
  }
}
```

## Migration Strategy

### Phase 1: Monitoring Mode
```typescript
// Start with monitoring to understand patterns
{
  mode: "monitoring",
  settings: {
    blockMainScope: false,
    requirePRB: false,
    logViolations: true
  }
}
```

### Phase 2: Guidance Mode
```typescript
// Provide guidance without blocking
{
  mode: "guidance",
  settings: {
    blockMainScope: false,
    requirePRB: true,
    suggestCorrections: true
  }
}
```

### Phase 3: Enforcement Mode
```typescript
// Full enforcement of patterns
{
  mode: "enforcement",
  settings: {
    blockMainScope: true,
    requirePRB: true,
    requireRoles: true,
    verifyCompletion: true
  }
}
```

## Performance Optimization

### Caching Strategy
```typescript
class OrchestrationCache {
  async getCachedDecision(key: string) {
    // Cache orchestration decisions
    const cached = await redis.get(`orch:${key}`);
    if (cached && !this.isExpired(cached)) {
      return cached.decision;
    }
    
    // Make new decision
    const decision = await this.orchestrate(key);
    
    // Cache with TTL
    await redis.setex(`orch:${key}`, 300, decision);
    
    return decision;
  }
}
```

### Batch Processing
```typescript
class BatchOrchestrator {
  async batchProcess(items: WorkItem[]) {
    // Group similar items
    const grouped = this.groupByComplexity(items);
    
    // Process in parallel by group
    const results = await Promise.all(
      Object.entries(grouped).map(([complexity, items]) =>
        this.processGroup(complexity, items)
      )
    );
    
    return results.flat();
  }
}
```

## Troubleshooting Common Integration Issues

### Issue 1: Tool Call Loops
**Problem**: Orchestration and Claude Code enter infinite loop
**Solution**:
```typescript
class LoopPrevention {
  private callStack: string[] = [];
  
  async preventLoop(tool: string, params: any) {
    const signature = `${tool}:${JSON.stringify(params)}`;
    
    if (this.callStack.includes(signature)) {
      throw new Error('Recursive tool call detected');
    }
    
    this.callStack.push(signature);
    try {
      return await this.execute(tool, params);
    } finally {
      this.callStack.pop();
    }
  }
}
```

### Issue 2: State Desynchronization
**Problem**: Orchestration and Claude Code have different state
**Solution**:
```typescript
class StateReconciliation {
  async reconcile() {
    const checksum = await this.calculateStateChecksum();
    const remoteChecksum = await mcp.getStateChecksum();
    
    if (checksum !== remoteChecksum) {
      // Full state sync required
      const authoritative = await mcp.getAuthoritativeState();
      await this.applyState(authoritative);
    }
  }
}
```

### Issue 3: Performance Degradation
**Problem**: Orchestration checks slow down execution
**Solution**:
```typescript
class PerformanceOptimizer {
  async optimizeChecks(tool: string, params: any) {
    // Fast path for read-only operations
    if (this.isReadOnly(tool)) {
      return { allowed: true };
    }
    
    // Cached decisions for repeated calls
    const cacheKey = this.getCacheKey(tool, params);
    const cached = await this.cache.get(cacheKey);
    if (cached) {
      return cached;
    }
    
    // Full orchestration check
    const decision = await this.orchestrate(tool, params);
    await this.cache.set(cacheKey, decision, 60);
    
    return decision;
  }
}
```

## Best Practices

### 1. Gradual Adoption
- Start with monitoring mode
- Gradually increase enforcement
- Monitor metrics and adjust

### 2. Clear Error Messages
- Provide actionable error messages
- Include suggested corrections
- Link to documentation

### 3. Performance Monitoring
- Track orchestration latency
- Monitor cache hit rates
- Optimize hot paths

### 4. Fallback Strategies
- Implement graceful degradation
- Local rule fallbacks
- Manual override capabilities

### 5. Documentation
- Document integration points
- Provide troubleshooting guides
- Include migration paths

## Conclusion

The Orchestration MCP Server provides flexible integration patterns that can be adapted to different AI agent systems. The recommended approach is direct MCP integration with Claude Code, providing seamless behavioral enforcement without requiring modifications to the core system. The patterns described enable gradual adoption, performance optimization, and robust error handling while maintaining the integrity of the orchestration system.