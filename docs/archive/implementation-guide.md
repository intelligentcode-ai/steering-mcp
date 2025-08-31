# Orchestration MCP Server Implementation Guide

## Overview

This guide provides step-by-step instructions for implementing the Orchestration MCP Server without requiring external AI API dependencies. The implementation uses deterministic rule-based logic for behavioral enforcement.

## Technology Stack

### Core Technologies
- **Language**: TypeScript (recommended) or Python
- **Framework**: Express.js (TypeScript) or FastAPI (Python)
- **Database**: PostgreSQL for state persistence
- **Cache**: Redis for pattern caching and queues
- **Protocol**: MCP (Model Context Protocol)
- **Container**: Docker for deployment

### Development Dependencies
```json
{
  "dependencies": {
    "@modelcontextprotocol/sdk": "^1.0.0",
    "express": "^4.18.0",
    "pg": "^8.11.0",
    "redis": "^4.6.0",
    "winston": "^3.11.0",
    "joi": "^17.11.0",
    "uuid": "^9.0.0"
  },
  "devDependencies": {
    "@types/node": "^20.0.0",
    "typescript": "^5.0.0",
    "jest": "^29.0.0",
    "eslint": "^8.0.0"
  }
}
```

## Project Structure

```
orchestration-mcp/
├── src/
│   ├── core/
│   │   ├── detection/
│   │   │   ├── WorkDetector.ts
│   │   │   ├── PatternMatcher.ts
│   │   │   └── ComplexityCalculator.ts
│   │   ├── generation/
│   │   │   ├── PRBGenerator.ts
│   │   │   ├── TemplateLoader.ts
│   │   │   └── PlaceholderResolver.ts
│   │   ├── enforcement/
│   │   │   ├── ScopeEnforcer.ts
│   │   │   ├── ToolInterceptor.ts
│   │   │   └── BlockingEngine.ts
│   │   ├── roles/
│   │   │   ├── RoleAssigner.ts
│   │   │   ├── SpecialistMapper.ts
│   │   │   └── RoleMatrix.ts
│   │   ├── verification/
│   │   │   ├── CompletionVerifier.ts
│   │   │   ├── EvidenceCollector.ts
│   │   │   └── ProofValidator.ts
│   │   └── state/
│   │       ├── StateManager.ts
│   │       ├── QueueManager.ts
│   │       └── AuditLogger.ts
│   ├── mcp/
│   │   ├── MCPServer.ts
│   │   ├── ToolRegistry.ts
│   │   └── ProtocolHandler.ts
│   ├── database/
│   │   ├── migrations/
│   │   ├── models/
│   │   └── repositories/
│   ├── config/
│   │   ├── patterns.yaml
│   │   ├── templates/
│   │   └── roles.yaml
│   └── index.ts
├── tests/
├── docker/
├── docs/
└── package.json
```

## Implementation Steps

## Step 1: Core Detection Engine

### Work Pattern Detector

```typescript
// src/core/detection/WorkDetector.ts
export class WorkDetector {
  private patterns: Map<string, WorkPattern>;
  
  constructor() {
    this.loadPatterns();
  }
  
  private loadPatterns(): void {
    this.patterns = new Map([
      ['implementation', {
        regex: /\b(implement|create|build|develop|code|write)\b/i,
        type: 'implementation',
        requiresPRB: true,
        complexity: this.calculateComplexity
      }],
      ['modification', {
        regex: /\b(fix|update|modify|change|refactor|optimize)\b/i,
        type: 'modification',
        requiresPRB: true,
        complexity: this.calculateComplexity
      }],
      ['operation', {
        regex: /\b(deploy|install|configure|setup|migrate)\b/i,
        type: 'operation',
        requiresPRB: true,
        complexity: this.calculateComplexity
      }]
    ]);
  }
  
  public detectWork(input: string): WorkDetection {
    for (const [key, pattern] of this.patterns) {
      if (pattern.regex.test(input)) {
        return {
          detected: true,
          type: pattern.type,
          requiresPRB: pattern.requiresPRB,
          complexity: pattern.complexity(input),
          confidence: this.calculateConfidence(input, pattern)
        };
      }
    }
    
    return { detected: false };
  }
  
  private calculateComplexity(input: string): ComplexityScore {
    // Implement complexity calculation logic
    const factors = {
      fileCount: this.estimateFileCount(input),
      lineCount: this.estimateLineCount(input),
      hasExternalAPIs: this.detectExternalAPIs(input),
      hasDatabase: this.detectDatabase(input),
      hasSecurity: this.detectSecurity(input)
    };
    
    let score = 0;
    score += factors.fileCount <= 1 ? 1 : factors.fileCount <= 5 ? 3 : 5;
    score += factors.lineCount < 50 ? 1 : factors.lineCount < 200 ? 3 : 5;
    score += factors.hasExternalAPIs ? 3 : 0;
    score += factors.hasDatabase ? 4 : 0;
    score += factors.hasSecurity ? 5 : 0;
    
    return {
      total: score,
      category: this.getComplexityCategory(score),
      factors
    };
  }
}
```

### Pattern Configuration

```yaml
# src/config/patterns.yaml
work_patterns:
  implementation:
    keywords:
      - implement
      - create
      - build
      - develop
      - code
      - write
    requires_prb: true
    default_roles:
      - "@Developer"
    
  modification:
    keywords:
      - fix
      - update
      - modify
      - change
      - refactor
      - optimize
    requires_prb: true
    default_roles:
      - "@Developer"
      - "@QA-Engineer"
    
  operation:
    keywords:
      - deploy
      - install
      - configure
      - setup
      - migrate
    requires_prb: true
    default_roles:
      - "@DevOps-Engineer"
      - "@System-Engineer"

scope_patterns:
  main_scope_indicators:
    - "let me"
    - "I'll"
    - "going to"
    - "quick"
    - "simple"
  
  subagent_indicators:
    - "PRB context"
    - "within subagent"
    - "agent execution"
```

## Step 2: PRB Generation Service

### Template-Based Generator

```typescript
// src/core/generation/PRBGenerator.ts
export class PRBGenerator {
  private templateLoader: TemplateLoader;
  private placeholderResolver: PlaceholderResolver;
  
  constructor() {
    this.templateLoader = new TemplateLoader();
    this.placeholderResolver = new PlaceholderResolver();
  }
  
  public async generatePRB(work: WorkItem): Promise<PRB> {
    // 1. Select template based on complexity
    const template = await this.selectTemplate(work.complexity);
    
    // 2. Prepare context for placeholder resolution
    const context = await this.prepareContext(work);
    
    // 3. Resolve all placeholders
    const resolved = await this.placeholderResolver.resolve(template, context);
    
    // 4. Validate no placeholders remain
    this.validateResolution(resolved);
    
    // 5. Generate unique ID and metadata
    const prb: PRB = {
      id: uuid(),
      ...resolved,
      metadata: {
        generatedAt: new Date(),
        complexity: work.complexity,
        templateUsed: template.name,
        workItemId: work.id
      }
    };
    
    return prb;
  }
  
  private async selectTemplate(complexity: ComplexityScore): Promise<Template> {
    const templateMap = {
      'nano': 'nano-prb-template.yaml',
      'tiny': 'tiny-prb-template.yaml',
      'medium': 'medium-prb-template.yaml',
      'large': 'large-prb-template.yaml',
      'mega': 'mega-prb-template.yaml'
    };
    
    const templateFile = templateMap[complexity.category];
    return this.templateLoader.load(templateFile);
  }
  
  private async prepareContext(work: WorkItem): Promise<Context> {
    return {
      projectRoot: process.cwd(),
      systemNature: await this.detectSystemNature(),
      currentDate: new Date().toISOString().split('T')[0],
      userRequirements: work.description,
      criticalFiles: await this.identifyCriticalFiles(work),
      configuration: await this.loadConfiguration(),
      roles: await this.determineRoles(work)
    };
  }
}
```

### Placeholder Resolution

```typescript
// src/core/generation/PlaceholderResolver.ts
export class PlaceholderResolver {
  private placeholderPatterns = [
    { pattern: /\[PROJECT_ROOT\]/g, resolver: (ctx) => ctx.projectRoot },
    { pattern: /\[SYSTEM_NATURE\]/g, resolver: (ctx) => ctx.systemNature },
    { pattern: /\[CURRENT_DATE\]/g, resolver: (ctx) => ctx.currentDate },
    { pattern: /\[USER_REQUIREMENTS\]/g, resolver: (ctx) => ctx.userRequirements },
    { pattern: /\[CRITICAL_FILES\]/g, resolver: (ctx) => this.formatFiles(ctx.criticalFiles) },
    { pattern: /\[ROLES\]/g, resolver: (ctx) => ctx.roles.join(', ') },
    { pattern: /\[FROM_CONFIG:([^\]]+)\]/g, resolver: (ctx, key) => ctx.configuration[key] }
  ];
  
  public async resolve(template: string, context: Context): Promise<string> {
    let resolved = template;
    
    for (const { pattern, resolver } of this.placeholderPatterns) {
      resolved = resolved.replace(pattern, (match, ...args) => {
        return resolver(context, ...args);
      });
    }
    
    return resolved;
  }
  
  public validate(content: string): boolean {
    // Check for any remaining placeholders
    const placeholderRegex = /\[[^\]]+\]/g;
    const matches = content.match(placeholderRegex);
    
    if (matches && matches.length > 0) {
      throw new Error(`Unresolved placeholders found: ${matches.join(', ')}`);
    }
    
    return true;
  }
}
```

## Step 3: Scope Enforcement

### Tool Interceptor

```typescript
// src/core/enforcement/ToolInterceptor.ts
export class ToolInterceptor {
  private scopeEnforcer: ScopeEnforcer;
  private blockingEngine: BlockingEngine;
  
  constructor() {
    this.scopeEnforcer = new ScopeEnforcer();
    this.blockingEngine = new BlockingEngine();
  }
  
  public async intercept(toolCall: ToolCall): Promise<ToolResponse> {
    // 1. Determine if this is work intent
    const isWork = await this.isWorkIntent(toolCall);
    
    if (!isWork) {
      // Allow non-work operations through
      return this.passthrough(toolCall);
    }
    
    // 2. Check scope context
    const scopeCheck = await this.scopeEnforcer.checkScope(toolCall.context);
    
    if (scopeCheck.isMainScope) {
      return this.blockingEngine.blockMainScope(toolCall);
    }
    
    // 3. Check for active PRB
    if (!scopeCheck.hasActivePRB) {
      return this.blockingEngine.requirePRB(toolCall);
    }
    
    // 4. Check role assignments
    if (!scopeCheck.hasRequiredRoles) {
      return this.blockingEngine.requireRoles(toolCall);
    }
    
    // 5. Allow execution and track
    const result = await this.execute(toolCall);
    await this.trackExecution(toolCall, result);
    
    return result;
  }
  
  private async isWorkIntent(toolCall: ToolCall): Promise<boolean> {
    const workTools = ['Edit', 'Write', 'MultiEdit', 'Bash'];
    const workCommands = ['npm install', 'git commit', 'docker build'];
    
    if (!workTools.includes(toolCall.tool)) {
      return false;
    }
    
    if (toolCall.tool === 'Bash') {
      return workCommands.some(cmd => toolCall.parameters.command.includes(cmd));
    }
    
    return true;
  }
}
```

### Blocking Engine

```typescript
// src/core/enforcement/BlockingEngine.ts
export class BlockingEngine {
  public blockMainScope(toolCall: ToolCall): BlockedResponse {
    return {
      blocked: true,
      reason: 'MAIN_SCOPE_EXECUTION',
      message: `
🚫 MAIN SCOPE EXECUTION BLOCKED 🚫
DETECTED: Work execution attempt in main scope
TOOL: ${toolCall.tool}
ACTION: ${toolCall.parameters.command || toolCall.parameters.action}

MANDATORY PROCESS:
1. Generate PRB for this work
2. Create subagent with PRB context
3. Execute within subagent scope

Use orchestrate_work() to generate appropriate PRB.
      `,
      suggestedAction: {
        tool: 'orchestrate_work',
        parameters: {
          description: toolCall.parameters.command || toolCall.parameters.action,
          type: 'auto-detect'
        }
      }
    };
  }
  
  public requirePRB(toolCall: ToolCall): BlockedResponse {
    return {
      blocked: true,
      reason: 'NO_ACTIVE_PRB',
      message: 'Work execution requires active PRB context',
      suggestedAction: {
        tool: 'generate_prb',
        parameters: {
          work: toolCall.parameters
        }
      }
    };
  }
  
  public requireRoles(toolCall: ToolCall): BlockedResponse {
    return {
      blocked: true,
      reason: 'MISSING_ROLES',
      message: 'Specialist role consultation required',
      suggestedAction: {
        tool: 'assign_roles',
        parameters: {
          work: toolCall.parameters
        }
      }
    };
  }
}
```

## Step 4: Role Assignment

### Role Matrix Implementation

```typescript
// src/core/roles/RoleAssigner.ts
export class RoleAssigner {
  private roleMatrix: RoleMatrix;
  private specialistMapper: SpecialistMapper;
  
  constructor() {
    this.roleMatrix = new RoleMatrix();
    this.specialistMapper = new SpecialistMapper();
  }
  
  public async assignRoles(work: WorkItem): Promise<RoleAssignment> {
    // 1. Analyze project scope
    const projectScope = await this.analyzeProjectScope();
    
    // 2. Analyze work type
    const workType = this.analyzeWorkType(work);
    
    // 3. Apply two-factor analysis
    const baseRoles = this.roleMatrix.getRoles(projectScope, workType);
    
    // 4. Determine if specialists needed
    const specialists = await this.specialistMapper.getSpecialists(work);
    
    // 5. Combine and validate
    const assignment: RoleAssignment = {
      primary: baseRoles[0],
      secondary: baseRoles.slice(1),
      specialists: specialists,
      rationale: this.generateRationale(projectScope, workType, baseRoles, specialists)
    };
    
    return assignment;
  }
  
  private async analyzeProjectScope(): Promise<ProjectScope> {
    // Scan project files to determine nature
    const files = await this.scanProjectFiles();
    const codeFiles = files.filter(f => /\.(ts|js|py|java|go)$/.test(f));
    const markdownFiles = files.filter(f => /\.(md|yaml)$/.test(f));
    
    if (markdownFiles.length > codeFiles.length * 2) {
      return 'AI_AGENTIC';
    } else if (codeFiles.length > markdownFiles.length * 2) {
      return 'CODE_BASED';
    } else {
      return 'HYBRID';
    }
  }
}
```

### Role Configuration

```yaml
# src/config/roles.yaml
role_matrix:
  AI_AGENTIC:
    behavioral: "@AI-Engineer"
    memory: "@AI-Engineer"
    prb_framework: "@AI-Engineer"
    
  CODE_BASED:
    implementation: "@Developer"
    database: "@Database-Engineer"
    api: "@Backend-Developer"
    frontend: "@Web-Designer"
    
  HYBRID:
    complex: ["@PM", "@Architect"]
    
specialist_triggers:
  react: "@React-Developer"
  vue: "@Vue-Developer"
  aws: "@AWS-Engineer"
  kubernetes: "@Kubernetes-Engineer"
  security: "@Security-Engineer"
  ml: "@ML-Specialist"
```

## Step 5: Completion Verification

### Verification Engine

```typescript
// src/core/verification/CompletionVerifier.ts
export class CompletionVerifier {
  private evidenceCollector: EvidenceCollector;
  private proofValidator: ProofValidator;
  
  constructor() {
    this.evidenceCollector = new EvidenceCollector();
    this.proofValidator = new ProofValidator();
  }
  
  public async verifyCompletion(claim: CompletionClaim): Promise<VerificationResult> {
    // 1. Collect evidence
    const evidence = await this.evidenceCollector.collect(claim);
    
    // 2. Validate against PRB requirements
    const validation = await this.proofValidator.validate(evidence, claim.prbRequirements);
    
    // 3. Generate verification result
    const result: VerificationResult = {
      claimed: claim.items,
      verified: validation.verifiedItems,
      missing: validation.missingItems,
      discrepancies: validation.discrepancies,
      verificationScore: this.calculateScore(validation),
      evidence: evidence,
      timestamp: new Date()
    };
    
    // 4. Store audit log
    await this.storeAudit(result);
    
    return result;
  }
  
  private calculateScore(validation: ValidationResult): number {
    const total = validation.verifiedItems.length + validation.missingItems.length;
    if (total === 0) return 0;
    
    return (validation.verifiedItems.length / total) * 100;
  }
}
```

### Evidence Collection

```typescript
// src/core/verification/EvidenceCollector.ts
export class EvidenceCollector {
  public async collect(claim: CompletionClaim): Promise<Evidence> {
    const evidence: Evidence = {
      files: await this.collectFileEvidence(claim),
      commits: await this.collectGitEvidence(claim),
      tests: await this.collectTestEvidence(claim),
      artifacts: await this.collectArtifactEvidence(claim)
    };
    
    return evidence;
  }
  
  private async collectFileEvidence(claim: CompletionClaim): Promise<FileEvidence[]> {
    const fileEvidence: FileEvidence[] = [];
    
    for (const file of claim.affectedFiles || []) {
      const exists = await fs.existsSync(file);
      const stats = exists ? await fs.statSync(file) : null;
      
      fileEvidence.push({
        path: file,
        exists,
        modified: stats?.mtime,
        size: stats?.size,
        checksum: exists ? await this.calculateChecksum(file) : null
      });
    }
    
    return fileEvidence;
  }
  
  private async collectGitEvidence(claim: CompletionClaim): Promise<GitEvidence[]> {
    // Execute git commands to verify commits
    const gitLog = await exec('git log --oneline -n 10');
    const gitStatus = await exec('git status --porcelain');
    
    return [{
      recentCommits: gitLog.stdout,
      uncommittedChanges: gitStatus.stdout,
      hasCommits: gitLog.stdout.includes(claim.workItemId)
    }];
  }
}
```

## Step 6: MCP Server Setup

### MCP Tool Registration

```typescript
// src/mcp/MCPServer.ts
import { Server } from '@modelcontextprotocol/sdk';

export class OrchestrationMCPServer {
  private server: Server;
  private workDetector: WorkDetector;
  private prbGenerator: PRBGenerator;
  private toolInterceptor: ToolInterceptor;
  private roleAssigner: RoleAssigner;
  private completionVerifier: CompletionVerifier;
  
  constructor() {
    this.initializeComponents();
    this.registerTools();
  }
  
  private initializeComponents(): void {
    this.workDetector = new WorkDetector();
    this.prbGenerator = new PRBGenerator();
    this.toolInterceptor = new ToolInterceptor();
    this.roleAssigner = new RoleAssigner();
    this.completionVerifier = new CompletionVerifier();
  }
  
  private registerTools(): void {
    this.server = new Server({
      name: 'orchestration-mcp',
      version: '1.0.0'
    });
    
    // Work orchestration tools
    this.server.registerTool({
      name: 'orchestrate_work',
      description: 'Orchestrate work with proper PRB generation and role assignment',
      parameters: {
        type: 'object',
        properties: {
          description: { type: 'string' },
          context: { type: 'object' }
        }
      },
      handler: async (params) => {
        const detection = await this.workDetector.detectWork(params.description);
        if (!detection.detected) {
          return { requiresPRB: false };
        }
        
        const prb = await this.prbGenerator.generatePRB({
          description: params.description,
          complexity: detection.complexity,
          context: params.context
        });
        
        const roles = await this.roleAssigner.assignRoles({
          description: params.description,
          type: detection.type
        });
        
        return {
          requiresPRB: true,
          prb: prb,
          roles: roles,
          instructions: 'Create subagent with this PRB context'
        };
      }
    });
    
    // Scope enforcement tool
    this.server.registerTool({
      name: 'check_execution_scope',
      description: 'Check if execution is allowed in current scope',
      parameters: {
        type: 'object',
        properties: {
          tool: { type: 'string' },
          parameters: { type: 'object' },
          context: { type: 'object' }
        }
      },
      handler: async (params) => {
        return await this.toolInterceptor.intercept(params);
      }
    });
    
    // Completion verification tool
    this.server.registerTool({
      name: 'verify_completion',
      description: 'Verify claimed work completion with evidence',
      parameters: {
        type: 'object',
        properties: {
          workItemId: { type: 'string' },
          claimedItems: { type: 'array' },
          affectedFiles: { type: 'array' }
        }
      },
      handler: async (params) => {
        return await this.completionVerifier.verifyCompletion(params);
      }
    });
  }
  
  public async start(port: number = 3000): Promise<void> {
    await this.server.listen(port);
    console.log(`Orchestration MCP Server listening on port ${port}`);
  }
}
```

## Step 7: State Management

### Database Schema

```sql
-- migrations/001_initial_schema.sql

CREATE TABLE work_items (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  type VARCHAR(50) NOT NULL,
  description TEXT NOT NULL,
  status VARCHAR(50) NOT NULL DEFAULT 'pending',
  complexity_score INTEGER,
  complexity_category VARCHAR(20),
  prb_id UUID,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  completed_at TIMESTAMP
);

CREATE TABLE prbs (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  work_item_id UUID REFERENCES work_items(id),
  template_size VARCHAR(20) NOT NULL,
  complexity_score INTEGER NOT NULL,
  content TEXT NOT NULL,
  context JSONB NOT NULL,
  status VARCHAR(50) NOT NULL DEFAULT 'created',
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  executed_at TIMESTAMP,
  completed_at TIMESTAMP
);

CREATE TABLE role_assignments (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  work_item_id UUID REFERENCES work_items(id),
  primary_role VARCHAR(100) NOT NULL,
  secondary_roles TEXT[],
  specialists TEXT[],
  rationale TEXT,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE completions (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  work_item_id UUID REFERENCES work_items(id),
  claimed_items JSONB NOT NULL,
  verified_items JSONB,
  missing_items JSONB,
  discrepancies JSONB,
  verification_score DECIMAL(5,2),
  evidence JSONB,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE audit_log (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  event_type VARCHAR(100) NOT NULL,
  work_item_id UUID,
  details JSONB NOT NULL,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Indexes
CREATE INDEX idx_work_items_status ON work_items(status);
CREATE INDEX idx_prbs_status ON prbs(status);
CREATE INDEX idx_audit_log_event ON audit_log(event_type);
CREATE INDEX idx_audit_log_created ON audit_log(created_at);
```

### State Manager

```typescript
// src/core/state/StateManager.ts
export class StateManager {
  private db: Pool;
  private cache: Redis;
  
  constructor() {
    this.db = new Pool({
      connectionString: process.env.DATABASE_URL
    });
    
    this.cache = new Redis({
      url: process.env.REDIS_URL
    });
  }
  
  public async createWorkItem(work: WorkItem): Promise<string> {
    const result = await this.db.query(
      `INSERT INTO work_items (type, description, complexity_score, complexity_category)
       VALUES ($1, $2, $3, $4)
       RETURNING id`,
      [work.type, work.description, work.complexity.total, work.complexity.category]
    );
    
    const id = result.rows[0].id;
    
    // Cache for quick access
    await this.cache.set(`work:${id}`, JSON.stringify(work), 'EX', 3600);
    
    return id;
  }
  
  public async updateWorkItemStatus(id: string, status: string): Promise<void> {
    await this.db.query(
      `UPDATE work_items 
       SET status = $1, updated_at = CURRENT_TIMESTAMP
       WHERE id = $2`,
      [status, id]
    );
    
    // Invalidate cache
    await this.cache.del(`work:${id}`);
  }
  
  public async getWorkQueue(): Promise<WorkItem[]> {
    const result = await this.db.query(
      `SELECT * FROM work_items 
       WHERE status IN ('pending', 'in_progress')
       ORDER BY created_at ASC`
    );
    
    return result.rows;
  }
}
```

## Step 8: Configuration Management

### Environment Configuration

```env
# .env
NODE_ENV=production
PORT=3000

# Database
DATABASE_URL=postgresql://user:password@localhost:5432/orchestration

# Redis
REDIS_URL=redis://localhost:6379

# MCP Settings
MCP_MODE=enforcement  # enforcement | guidance | monitoring
MCP_LOG_LEVEL=info

# Paths
TEMPLATE_PATH=./templates
PATTERN_CONFIG=./config/patterns.yaml
ROLE_CONFIG=./config/roles.yaml
```

### Docker Deployment

```dockerfile
# Dockerfile
FROM node:20-alpine AS builder

WORKDIR /app
COPY package*.json ./
RUN npm ci

COPY tsconfig.json ./
COPY src ./src
RUN npm run build

FROM node:20-alpine

WORKDIR /app
COPY package*.json ./
RUN npm ci --only=production

COPY --from=builder /app/dist ./dist
COPY config ./config
COPY templates ./templates

EXPOSE 3000

CMD ["node", "dist/index.js"]
```

### Docker Compose

```yaml
# docker-compose.yaml
version: '3.8'

services:
  orchestration-mcp:
    build: .
    ports:
      - "3000:3000"
    environment:
      - DATABASE_URL=postgresql://orchestration:password@postgres:5432/orchestration
      - REDIS_URL=redis://redis:6379
      - MCP_MODE=enforcement
    depends_on:
      - postgres
      - redis
    volumes:
      - ./config:/app/config
      - ./templates:/app/templates
    restart: unless-stopped

  postgres:
    image: postgres:15-alpine
    environment:
      POSTGRES_DB: orchestration
      POSTGRES_USER: orchestration
      POSTGRES_PASSWORD: password
    volumes:
      - postgres_data:/var/lib/postgresql/data
      - ./migrations:/docker-entrypoint-initdb.d
    ports:
      - "5432:5432"

  redis:
    image: redis:7-alpine
    ports:
      - "6379:6379"
    volumes:
      - redis_data:/data

volumes:
  postgres_data:
  redis_data:
```

## Step 9: Testing Strategy

### Unit Tests

```typescript
// tests/WorkDetector.test.ts
describe('WorkDetector', () => {
  let detector: WorkDetector;
  
  beforeEach(() => {
    detector = new WorkDetector();
  });
  
  test('detects implementation work', () => {
    const result = detector.detectWork('implement user authentication');
    expect(result.detected).toBe(true);
    expect(result.type).toBe('implementation');
    expect(result.requiresPRB).toBe(true);
  });
  
  test('does not detect information queries', () => {
    const result = detector.detectWork('what is the status?');
    expect(result.detected).toBe(false);
  });
  
  test('calculates complexity correctly', () => {
    const result = detector.detectWork('fix database connection issue');
    expect(result.complexity.total).toBeGreaterThanOrEqual(4);
    expect(result.complexity.category).toBe('tiny');
  });
});
```

### Integration Tests

```typescript
// tests/integration/orchestration.test.ts
describe('Orchestration Flow', () => {
  test('full orchestration workflow', async () => {
    const server = new OrchestrationMCPServer();
    
    // 1. Detect work
    const workResponse = await server.orchestrateWork({
      description: 'implement user authentication feature'
    });
    
    expect(workResponse.requiresPRB).toBe(true);
    expect(workResponse.prb).toBeDefined();
    expect(workResponse.roles).toContain('@Developer');
    
    // 2. Attempt main scope execution (should block)
    const scopeCheck = await server.checkExecutionScope({
      tool: 'Edit',
      parameters: { file: 'auth.ts' },
      context: { scope: 'main' }
    });
    
    expect(scopeCheck.blocked).toBe(true);
    expect(scopeCheck.reason).toBe('MAIN_SCOPE_EXECUTION');
    
    // 3. Verify completion
    const verification = await server.verifyCompletion({
      workItemId: workResponse.prb.id,
      claimedItems: ['authentication implemented'],
      affectedFiles: ['src/auth.ts']
    });
    
    expect(verification.verificationScore).toBeDefined();
  });
});
```

## Step 10: Deployment & Operations

### Installation Script

```bash
#!/bin/bash
# install.sh

echo "Installing Orchestration MCP Server..."

# Check prerequisites
command -v docker >/dev/null 2>&1 || { echo "Docker required but not installed."; exit 1; }
command -v docker-compose >/dev/null 2>&1 || { echo "Docker Compose required but not installed."; exit 1; }

# Create necessary directories
mkdir -p config templates logs

# Copy default configurations
cp -n config.default/* config/ 2>/dev/null || true

# Build and start services
docker-compose build
docker-compose up -d

# Wait for services to be ready
echo "Waiting for services to start..."
sleep 10

# Run migrations
docker-compose exec postgres psql -U orchestration -d orchestration -f /docker-entrypoint-initdb.d/001_initial_schema.sql

echo "Orchestration MCP Server installed successfully!"
echo "Access at: http://localhost:3000"
echo "View logs: docker-compose logs -f orchestration-mcp"
```

### Health Check Endpoint

```typescript
// src/mcp/health.ts
export function setupHealthCheck(app: Express): void {
  app.get('/health', async (req, res) => {
    const health = {
      status: 'healthy',
      timestamp: new Date(),
      checks: {
        database: await checkDatabase(),
        redis: await checkRedis(),
        patterns: await checkPatternEngine()
      }
    };
    
    const isHealthy = Object.values(health.checks).every(check => check === 'ok');
    
    res.status(isHealthy ? 200 : 503).json(health);
  });
}
```

## Conclusion

This implementation guide provides a complete, practical approach to building the Orchestration MCP Server without external AI dependencies. The system uses deterministic rule-based logic to enforce behavioral patterns, making it immediately implementable while effectively addressing the core orchestration challenges.