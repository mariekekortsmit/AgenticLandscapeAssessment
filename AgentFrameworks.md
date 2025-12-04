# Agent Frameworks

Last Updated: December 4, 2025

## Overview

This document provides an overview of **frameworks for building agent logic** that can be deployed to managed agent platforms or custom infrastructure. These frameworks serve as the development foundation - you build with them, then deploy to production platforms.

## What Are Agent Frameworks?

**Agent frameworks** are fundamentally different from managed platforms - they are **development toolkits for building agent logic**, not deployment platforms.

### What They Are (Nature / Characteristics)

- **SDKs and libraries** providing core agent primitives (prompts, tools, memory, orchestration)
- **Framework-only** - no built-in compute, hosting, or scaling
- **Backend-agnostic** - deploy anywhere (managed platforms, containers, cloud runtimes)
- **Language-specific** implementations (Python, JavaScript/TypeScript, C#, Java, etc.)

### What They Enable (Capabilities / Benefits)

- **Code portability** across environments
- **Model flexibility** (OpenAI, Azure, Anthropic, open-source models)
- **Agent orchestration** patterns and primitives
- **Extensibility** through plugins and custom tools
- **Workflow definition** before infrastructure commitment
- **Standard dev tooling** integration (IDEs, version control, testing frameworks)
- **DevOps and CI/CD** pipeline compatibility

### What They Should Be Used For (Use Cases / Scenarios)

- Building custom agent systems with full control
- Chaining workflows and creating reusable agent logic
- Keeping agent code portable and deployment-agnostic
- Local development and testing before production
- Complex architectures requiring flexibility and customization

### Typical Deployment Model

```mermaid
graph TD
    A[Agent Framework SDK for Development] --> B[Build & Test Locally] 
    B --> C[Version control]
    C --> D{Deploy To}
    D -->|Managed Platform| E[**Managed Agent Services**<br> for hosting with observability]
    D -->|Containers| F[**Container Platforms**<br> for lightweight deployment]
    D -->|Kubernetes| G[**Kubernetes Clusters**<br> for enterprise-scale orchestration]
    D -->|Custom| H[**Any Container/Cloud Runtime** <br> for maximum flexibility]
```

## Framework Landscape

### Microsoft Frameworks: Agent Framework, Semantic Kernel, AutoGen

- **Microsoft Agent Framework** is the Microsoft unified, strategic solution for agent development going forward. It consolidates learnings from both Semantic Kernel and AutoGen and provides:
  - Production-ready enterprise capabilities
  - Multi-language support (C#, Python, Java)
  - Native integration with Foundry Agent Service
  - Unified SDK for portable agent development across all Microsoft platforms
- Both **Semantic Kernel** and **AutoGen** will continue to be supported but are being positioned as specialized tools:
  - **Semantic Kernel**: Focused on lightweight AI integration into existing applications
  - **AutoGen**: Continues as a research framework for multi-agent experimentation

### Non-Microsoft Agent Frameworks

The broader ecosystem includes several established open-source frameworks for building agent solutions. This list represents some of the popular options, but many more frameworks exist:

- **LangChain / LangGraph** - Comprehensive Python/TypeScript framework with extensive tool integrations and stateful workflows
- **CrewAI** - Role-based agent collaboration with task delegation and orchestration
- **Haystack** - Production-focused framework for RAG and document-based applications
- **OpenAI Swarm** - Lightweight multi-agent orchestration (experimental)
- **Crew** - Simplified agent workflows and team coordination

**Note**: A detailed comparison between these frameworks would be valuable but is outside the scope of this landscape assessment, which focuses on Microsoft's agent platform ecosystem.

## Key Insights

1. **Framework First**: Build portable agent logic with frameworks before committing to infrastructure
2. **Deployment Flexibility**: All frameworks can deploy to managed platforms or self-managed infrastructure
3. **Best of Both Worlds**: Combine framework development with managed platform operations
4. **Choose Based on Need**: Select frameworks based on language preference and use case
5. **Enterprise Ready**: Microsoft Agent Framework offers the most complete enterprise story
6. **Community Driven**: LangChain has the largest community and tool ecosystem
