# STORY-004: Docker Compose Local Development

## Story
As a developer, I want a complete Docker Compose setup for local development so that I can run the full orchestration stack locally with proper FOSS services.

## Parent
EPIC-001-orchestration-mcp-development

## Acceptance Criteria

- [ ] Docker Compose file with all FOSS services
- [ ] Milvus vector database service configured
- [ ] Cassandra service with proper initialization
- [ ] Lightweight MCP client container
- [ ] Service health checks
- [ ] Volume persistence for data
- [ ] Network configuration
- [ ] Setup and teardown scripts
- [ ] Development environment variables
- [ ] Hot reload for development

## Technical Requirements

### Docker Compose Services
```yaml
version: '3.8'

services:
  milvus:
    image: milvusdb/milvus:latest
    container_name: orchestration-milvus
    ports:
      - "19530:19530"
      - "9091:9091"
    volumes:
      - milvus-data:/var/lib/milvus
    
  cassandra:
    image: cassandra:4.1
    container_name: orchestration-cassandra
    ports:
      - "9042:9042"
    volumes:
      - cassandra-data:/var/lib/cassandra
    environment:
      - CASSANDRA_CLUSTER_NAME=orchestration
    
  orchestration-client:
    build:
      context: .
      dockerfile: Dockerfile.client
    container_name: orchestration-mcp
    depends_on:
      - milvus
      - cassandra
    environment:
      - AI_PROVIDER=${AI_PROVIDER}
    extra_hosts:
      - "host.docker.internal:host-gateway"
```

## Tasks

1. Create docker-compose.yaml
2. Write Dockerfile.client for MCP
3. Add service health check scripts
4. Create initialization scripts
5. Setup volume management
6. Configure networking
7. Add environment file template
8. Create setup.sh script
9. Create teardown.sh script
10. Add development hot-reload
11. Documentation for local setup

## Dependencies
- Docker and Docker Compose
- Base Python image
- Service initialization scripts

## Definition of Done
- [ ] All services start successfully
- [ ] Services communicate properly
- [ ] Data persists across restarts
- [ ] Setup script works on fresh install
- [ ] Hot reload working for development
- [ ] Documentation complete with examples

## Estimation
**Complexity**: Medium (8 points)  
**Time**: 2-3 days

---

*Status*: PLANNED  
*Created*: 2025-08-31