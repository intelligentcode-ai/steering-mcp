# STORY-002: FOSS Infrastructure Stack Setup

## Story
As a developer, I want to use foundation-backed FOSS components for all infrastructure so that we avoid vendor lock-in and maintain full control over our stack.

## Parent
EPIC-001-orchestration-mcp-development

## Acceptance Criteria

- [ ] Milvus vector database integration (LF AI & Data Foundation)
- [ ] Apache Cassandra for state and cache (Apache Foundation)
- [ ] Docker Compose configuration for local development
- [ ] Schema definitions for all data stores
- [ ] Connection pooling and error handling
- [ ] Performance optimization
- [ ] Data migration scripts
- [ ] Backup and restore procedures

## Technical Requirements

### Milvus Setup
- Vector search for project context
- Embedding storage and retrieval
- Collection management
- Index optimization

### Cassandra Setup
- Keyspace and table definitions
- State storage tables
- Cache tables with TTL
- Prepared statements for performance
- Cluster configuration for production

### Docker Compose Stack
```yaml
services:
  milvus:
    image: milvusdb/milvus:latest
    ports: ["19530:19530", "9091:9091"]
    
  cassandra:
    image: cassandra:4.1
    ports: ["9042:9042"]
```

## Tasks

1. Create Docker Compose configuration
2. Implement Milvus connection manager
3. Define Milvus collections and indexes
4. Implement Cassandra connection manager
5. Create Cassandra schemas
6. Add data access layer
7. Implement caching with TTL
8. Create setup and teardown scripts
9. Performance testing
10. Documentation

## Dependencies
- pymilvus for vector database
- cassandra-driver for state/cache
- Docker and Docker Compose

## Definition of Done
- [ ] All services running in Docker Compose
- [ ] Connection managers implemented
- [ ] Schemas defined and tested
- [ ] Data operations working
- [ ] Performance benchmarks met
- [ ] Setup documentation complete

## Estimation
**Complexity**: Large (13 points)  
**Time**: 4-5 days

---

*Status*: PLANNED  
*Created*: 2025-08-31