# Managed Agent Platforms

Last Updated: December 4, 2025

## Overview

This document provides a comprehensive comparison of a few of Microsoft's managed agent platforms, ordered from **least customizable** (Copilot) to **most customizable** (Foundry):

- **Copilot Agents** - M365-centric workflows and user interactions
- **Power Apps Agents** - In-app automation and fusion team enablement  
- **Logic Apps Agents** - Enterprise integration and workflow automation
- **Foundry Agents** - Advanced multi-agent orchestration and deep customization

## Customization Scale

```mermaid
graph LR
    A["**Copilot Agents**<br/>No-Code/Low-Code"] --> B["**Power Apps Agents**<br/>Fusion/Low-Code + Pro-Code"]
    B --> C["**Logic Apps Agents**<br/>Visual Workflows"]
    C --> D["**Foundry Agents**<br/>Pro-Code/Full Control"]
    
    subgraph "Less Customizable"
    A
    end
    
    subgraph "More Customizable"
    D
    end
```

## Platform Comparison Table

The table uses:

- ✅ for strengths
- ⚠️ for partial support/caveats
- ❌ for limitations

| Feature | Copilot Agents | Power Apps Agents | Logic Apps Agents | Foundry Agents |
|---------|----------------|-------------------|-------------------|-------------------------|
| **Primary Use Case** | M365-centric workflows, user interactions, task chaining | Intelligent automation inside business apps, fusion team enablement, rapid AI integration | Enterprise integration, event-driven workflows, API orchestration | Advanced multi-agent orchestration, deep customization, complex workflows |
| **Multi-Agent Patterns** | ⚠️ Basic task chaining supported<br>⚠️ Coordinated assistants within M365<br>❌ Limited agent-to-agent dialogue<br>❌ Not designed for complex multi-agent patterns | ✅ Can trigger actions & orchestrate workflows<br>✅ Call APIs & collaborate via connectors<br>✅ Delegate tasks to Logic Apps, Copilot, Foundry<br>⚠️ More versatile than Copilot alone<br>⚠️ Not as deep as Foundry for agentic planning | ⚠️ Event-driven workflow coordination<br>⚠️ Can coordinate agent-like services as steps<br>❌ No native agent-to-agent dialogue<br>❌ Not designed for complex planning | ✅ Purpose-built for advanced multi-agent orchestration<br>✅ Visual & code-first workflow builders<br>✅ Stateful, collaborative agent patterns<br>✅ Agent-to-agent dialogue & complex planning |
| **Monitoring & Governance** | ✅ M365 security & compliance backbone<br>✅ Telemetry, access policies, usage analytics<br>✅ Unified in Agent 365<br>✅ M365 identity controls<br>⚠️ User-centric governance focus | ✅ Power Platform admin center<br>✅ Environment-level governance<br>✅ Data loss prevention (DLP) policies<br>✅ Solution-based lifecycle management<br>✅ Integration with Azure Monitor<br>⚠️ App-centric monitoring | ✅ Mature monitoring via Azure Monitor<br>✅ Application Insights integration<br>✅ Native alerts & operational controls<br>⚠️ Less agent-centric visibility<br>⚠️ Classic approach to monitoring | ✅ Enterprise-grade observability<br>✅ Tracing, logging, monitoring, evaluation<br>✅ Integrated security/governance controls<br>✅ Support for experimentation & custom policies<br>✅ AgentOps included |
| **Network Connectivity** | ✅ Excellent M365 integration<br>✅ Cross-M365 ecosystem connectivity<br>✅ API support via plugins/toolkit<br>⚠️ Deep network integration may need broker<br>⚠️ Safe cross-channel access focus | ✅ Native Power Platform integration<br>✅ 600+ connectors (via Power Automate)<br>✅ Custom connectors for APIs<br>✅ Dataverse & external data sources<br>✅ Azure Functions integration<br>⚠️ App-context connectivity | ✅ Network integration powerhouse<br>✅ 1,400+ connectors (SaaS, cloud, on-prem)<br>✅ Event-based/scheduled workflows<br>✅ Broad enterprise system reach<br>❌ Not designed for stateful agent conversations | ✅ Most flexible<br>✅ Direct calls to internal/external APIs<br>✅ VNET integration<br>✅ Custom plugins & MCP tools<br>✅ Hybrid/secure enterprise networks<br>✅ Full protocol support |
| **MCP Server Connectivity** | ⚠️ Can integrate MCP tools<br>⚠️ Routes through Foundry or plugins<br>⚠️ Less direct than Foundry<br>✅ Works with M365 Agents Toolkit | ⚠️ Via custom connectors<br>⚠️ Can call MCP-enabled services<br>⚠️ Integration through Power Automate<br>⚠️ Not native MCP support | ⚠️ Taps MCP servers as endpoints<br>⚠️ Via connectors<br>⚠️ Tool configuration via Logic Apps designer<br>⚠️ Not catalog-driven | ✅ **Best-in-class**<br>✅ Native MCP tool discovery & management<br>✅ Unified catalog integration<br>✅ Secure & flexible configuration<br>✅ Can expose APIs as MCP tools |
| **Change Management** | ✅ Strong change controls in M365<br>✅ Versioning & audit trails<br>✅ Identity-backed deployment<br>✅ Tied to M365 governance<br>⚠️ Intuitive for business app owners | ✅ Solutions packaging for deployment<br>✅ Environment strategy (dev/test/prod)<br>✅ Version history & rollback<br>✅ ALM Accelerator for advanced scenarios<br>✅ Managed/unmanaged solutions<br>⚠️ Low-code focused | ✅ Azure change management stack<br>✅ Versioning & staged rollouts<br>✅ Alerts & automated deployment<br>⚠️ Event-focused (flows/triggers)<br>⚠️ Not agent-centric | ✅ Robust change management<br>✅ Visual & code-first workflow editors<br>✅ Built-in rollback/recovery<br>✅ Multi-agent lifetime governance<br>✅ CI/CD pipeline integration<br>✅ Modular upgrades |
| **CI/CD Support** | ⚠️ Versioning & audit trails<br>⚠️ Geared to business workflows<br>⚠️ Can automate via M365 Agents Toolkit<br>❌ Lighter pro-code automation vs Foundry/Logic Apps | ✅ Azure DevOps & GitHub integration<br>✅ Solutions exported as code<br>✅ Power Platform Build Tools<br>✅ ALM automation supported<br>⚠️ Requires setup for full CI/CD<br>⚠️ Best for fusion teams | ✅ **Built for modern CI/CD**<br>✅ Logic Apps as code<br>✅ Version, test, deploy via Azure DevOps/GitHub<br>✅ Rock-solid automation & rollback | ✅ **CI/CD-native**<br>✅ Git-based management<br>✅ Azure DevOps & GitHub Actions integration<br>✅ Automate build, test, deployment, rollback<br>✅ Modular upgrades<br>✅ Pipeline-triggered publishing |
| **External API Integration** | ✅ Via plugins & M365 Agents Toolkit<br>✅ Designed for M365 ecosystem<br>⚠️ External integration may need configuration | ✅ Custom connectors for any REST API<br>✅ Power Automate for complex flows<br>✅ Azure Functions integration<br>✅ Low-code API consumption<br>✅ Trigger external services from apps<br>⚠️ Enterprise features via premium connectors | ✅ **Best for enterprise API integration**<br>✅ Scalability, security, retry logic out-of-box<br>✅ Audit trails & access control<br>✅ Avoids credential embedding | ✅ Direct API calls supported<br>✅ Good for simple REST calls<br>✅ Low-latency integration<br>⚠️ Logic Apps recommended for enterprise scenarios |
| **Best For** | • Simple agents (e.g., signature checks)<br>• M365-integrated workflows<br>• User-facing interactions<br>• Business process automation | • Tailored app automation<br>• Fusion team enablement<br>• Rapid AI integration in apps<br>• Chat, forms, data summarization<br>• Guided user experiences<br>• Business maker + pro dev collaboration | • External system integration<br>• Workflow automation<br>• Triggering actions across systems<br>• Bridging cloud/on-prem<br>• SaaS connectivity | • Complex validation workflows<br>• Multi-agent collaboration<br>• Custom business logic<br>• Deep technical requirements<br>• Advanced orchestration |
| **Interchangeability** | ✅ Increasingly interoperable<br>⚠️ Optimized for M365 scenarios<br>⚠️ May not suit all use cases | ✅ Plug-and-play with Power Platform<br>✅ Can invoke Logic Apps, Copilot, Foundry<br>✅ Custom connectors for flexibility<br>⚠️ Best within app context | ✅ Can be called by other agents<br>⚠️ Best for specific integration scenarios<br>⚠️ Not ideal for complex agent patterns | ✅ Can call other agent types<br>✅ Mix & match capabilities<br>⚠️ Best-of-breed specialization recommended |
| **Unified Monitoring (Agent 365)** | ✅ **Primary platform**<br>✅ Unified telemetry & lifecycle management | ✅ Power Platform Admin Center<br>✅ App & flow analytics<br>⚠️ Can integrate with Agent 365<br>⚠️ Platform-specific monitoring | ✅ Supported via connectors<br>⚠️ Can be included in Agent 365 monitoring | ✅ Supported<br>✅ Deep observability + Agent 365 overlay |
| **Code & Version Control** | ⚠️ Basic version management<br>⚠️ Changes tracked in Studio<br>⚠️ Snapshots or export/import<br>❌ No full Git integration out-of-box<br>✅ Pro-code SDK agents can use GitHub<br>⚠️ Best for rapid iteration, not tight version control | ✅ **Robust for fusion teams**<br>✅ Azure DevOps & GitHub integration<br>✅ Solutions versioning<br>✅ Export as code (Canvas/Model-driven)<br>✅ Low-code tracked in platform<br>✅ Pro-code components use Git<br>⚠️ Mixed low-code/pro-code approach | ✅ ARM template versioning<br>✅ Export/import workflows<br>✅ Source control integration<br>✅ JSON file management<br>✅ CI/CD pipeline support<br>⚠️ Visual workflow changes in Portal<br>⚠️ Agent code not tightly versioned | ✅ **Best-in-class**<br>✅ Pro-code SDKs (Python, C#, JS)<br>✅ Full Git integration<br>✅ Versioned YAML/code in GitHub<br>✅ VS Code & Codespaces support<br>✅ Declarative agent configs<br>✅ Easy rollback<br>✅ Team collaboration |
| **Evaluation & Testing** | ⚠️ Interactive testing (preview flows)<br>⚠️ Live, click-through testing<br>⚠️ User-acceptance testing<br>⚠️ API tests for pro-code extensions<br>❌ Limited built-in test automation<br>❌ Minimal observability for evaluation | ✅ **Built-in Test Studio**<br>✅ Interactive previews<br>✅ Simulate user interactions<br>✅ Repeatable automated UI testing<br>✅ Test environments for validation<br>✅ Unit testing for formulas<br>⚠️ App-focused, not deep agent testing | ✅ Strong workflow-level testing<br>✅ Test mode with step-by-step traces<br>✅ Mock actions & branch validation<br>✅ End-to-end automation via CI/CD<br>✅ Synthetic data injection<br>⚠️ Mostly functional, not semantic/agentic | ✅ **Most advanced**<br>✅ AgentOps features for instrumentation<br>✅ End-to-end tracing & monitoring<br>✅ Automatic batch tests<br>✅ Log every interaction<br>✅ Shadow agents for experimentation<br>✅ Real-time observability dashboards<br>✅ OpenTelemetry support<br>✅ Multi-agent experimentation & rollback |
| **Platform Capabilities** | ✅ User-facing "skill" agents<br>✅ Conversational bots<br>✅ M365 workflow automation<br>✅ Custom code extensions<br>⚠️ Limited enterprise-scale orchestration<br>❌ Not designed to orchestrate other agents<br>❌ Cannot do deep reasoning<br>❌ Limited multi-step task planning | ✅ **In-app AI agents**<br>✅ Chat, form fill, summarization, Q&A<br>✅ Copilot for generative tasks<br>✅ Microsoft Graph integration<br>✅ Trigger actions & workflows<br>✅ Custom model plug-ins<br>⚠️ More versatile than Copilot<br>⚠️ Less deep than Foundry for planning | ✅ **True workflow automation**<br>✅ Process orchestration<br>✅ Chain systems together<br>✅ Triggers, approvals, API calls<br>⚠️ Not "intelligent agents"<br>❌ Cannot do deep reasoning<br>❌ Cannot plan multi-step tasks<br>❌ No agentic collaboration<br>⚠️ Best as "glue" for systems | ✅ **All-in-one solution**<br>✅ Works as agent, workflow engine, orchestrator<br>✅ Multi-agent scenarios (meta-agents)<br>✅ Complex workflow orchestration<br>✅ Multi-step task planning<br>✅ Delegate & coordinate sub-agents<br>✅ Native multi-agent communication<br>✅ Agent-to-agent protocols<br>✅ Ground into enterprise data<br>✅ Integrate any LLM or plugin |
| **Cost Profile** | 💚 **Lowest cost overall**<br>✅ Included in many M365 plans<br>✅ Minimal service fees<br>✅ Low-code = less time & lower skills needed<br>✅ Light-touch maintenance<br>⚠️ Costs increase with custom connectors<br>✅ **Best for minimal cost & speed** | 💚 **Very competitive**<br>✅ Bundled in many M365 plans<br>✅ Scalable infrastructure<br>✅ Simple agents have ~zero incremental cost<br>⚠️ Premium connectors add cost<br>⚠️ Per-app/per-user licensing models<br>✅ **Best for fusion teams & rapid build** | 💛 **Middle-tier pricing**<br>✅ Pay per run, per step<br>✅ Tiered pricing (standard vs premium connectors)<br>✅ Moderate dev effort<br>✅ Easy maintenance for simple flows<br>⚠️ Costs rise with workflow complexity<br>✅ **"Just enough" workflow & moderate price** | 💰 **Premium pricing**<br>✅ Pay for model inference (serverless/provisioned)<br>✅ Agent Service resources<br>⚠️ Higher dev effort (pro-code required)<br>⚠️ Bigger initial investment<br>✅ Cost management options (hourly/reserved)<br>✅ **Best ROI for enterprise workloads**<br>✅ Excellent maintenance via observability<br>⚠️ Requires skilled team |
| **AI Capabilities & Hyper Velocity** | ✅ Fast for low-code AI<br>✅ Conversational flows<br>✅ Basic Copilot capabilities<br>✅ Rapid for simple tasks<br>⚠️ Limited to M365 models<br>❌ Not built for custom model orchestration<br>❌ Limited deep AI integration<br>⚠️ Hyper velocity for business features only | ✅ **Great for rapid AI in apps**<br>✅ Copilot for chat, summarization<br>✅ Microsoft Graph contextual insights<br>✅ AI Builder for pre-built models<br>✅ Out-of-box AI (forms, Q&A, data actions)<br>✅ Can plug in Azure AI or Foundry<br>⚠️ Best for fusion teams<br>⚠️ Less advanced than Foundry | ✅ Automate & glue workflows<br>✅ Call Azure OpenAI<br>✅ Trigger agents<br>✅ 100s of connectors<br>✅ Quick process integration<br>❌ No native multi-agent planning<br>❌ No advanced AI reasoning<br>⚠️ Hits ceiling for next-level AI | ✅ **Powerhouse for AI & rapid dev**<br>✅ Unified SDKs<br>✅ Rapid prototyping (VS Code/Codespaces)<br>✅ Full model catalog (OpenAI, Phi, Claude, Gemini, etc.)<br>✅ Agent chaining & context management<br>✅ Traceable AgentOps<br>✅ Same code: local, containers, cloud<br>✅ CI/CD & GitHub Copilot integration<br>✅ Native agentic retrieval & planning<br>✅ Multi-agent chat |
| **Cross-Platform Integration** | ✅ Can call external APIs via custom connectors<br>✅ Can trigger Foundry agents/workflows<br>✅ Can be invoked by Foundry<br>✅ Return results to M365 interfaces<br>⚠️ Requires connector setup<br>✅ Seamless invocation supported both ways | ✅ **Native Power Platform integration**<br>✅ Call Logic Apps via connectors<br>✅ Trigger Azure Functions<br>✅ Invoke Foundry agents & workflows<br>✅ Custom API calls for any service<br>✅ Plug-and-play ecosystem<br>✅ Multi-agent orchestration across platforms | ✅ Can invoke Foundry API endpoints<br>✅ Pass input payloads & handle responses<br>✅ Can trigger external workflows<br>✅ Can be called by Foundry agents<br>✅ Can be called by Copilot agents<br>✅ Standard workflow integration | ✅ **Open orchestration design**<br>✅ Exposes agents as APIs<br>✅ Can be invoked by Logic Apps<br>✅ Can be invoked by Copilot Studio<br>✅ Can call Logic Apps workflows<br>✅ Can call Copilot agents<br>✅ OpenAPI & MCP connector support<br>✅ **Works as central orchestrator**<br>✅ Agent-to-agent protocols |

## Recommended Architecture Pattern

For complex scenarios requiring sophisticated agentic orchestration, the recommended approach is:

### Orchestration Layer

- **Foundry Agent Service**: Primary orchestration platform for complex multi-agent workflows
- Foundry acts as the central brain, routing tasks to appropriate agent types based on complexity

### Agent Selection by Complexity

The orchestration layer selects agent types based on task complexity - **the more complex the task, the more customizable the agent**:

- **Copilot Agents**: Least complex tasks (e.g., simple document checks, M365 workflows)
- **Power Apps Agents**: Moderate complexity (in-app automation, form filling, user guidance)
- **Logic Apps**: Integration complexity (bridging external systems, SaaS, enterprise APIs)
- **Foundry Custom Agents**: Highest complexity (deep knowledge requirements, custom logic, advanced reasoning)

**Note**: all four platforms support **open orchestration** and can technically interoperate through APIs, connectors, and bidirectional invocation. However, integrating all agent types within a single workflow is extremely rare in practice and suggests over-engineering. Most real-world scenarios follow simpler patterns: Foundry routing to one agent type per task, two-platform combinations (e.g., Foundry + Logic Apps), or specialized integrations (e.g., Power Apps calling Logic Apps). A well-designed architecture uses different workflows for different platforms, orchestrated by Foundry when needed, rather than combining everything into one complex flow.

### Integration Patterns

```mermaid
graph TD
    A[User Input] --> B{Foundry Orchestrator}
    B -->|Simple checks?| C[Copilot Agent]
    B -->|In-app guidance & forms?| D[Power Apps Agent]
    B -->|Complex logic?| E[Foundry Agent]
    B -->|External system?| F[Logic Apps]
    F --> G[External Systems/SaaS]
```

## Monitoring & Observability by Role

All agent types can be monitored across platforms - **the choice depends on who is monitoring**:

| Monitoring Platform | Target Audience | What They See |
|---------------------|-----------------|---------------|
| **Agent 365** | Business users, Management | Complete overview of all agents across all platforms, lifecycle management, usage analytics |
| **Azure Monitor + Application Insights** | Software engineers, DevOps | Technical metrics, performance, errors, logs, availability for all agent types |
| **Foundry AgentOps** | Data scientists, AI engineers | AI-specific metrics (groundedness, recall, precision, etc.), agent behavior, model performance |

**Key Insight**: The same agents can be made visible across all three monitoring solutions - the perspective changes based on the viewer's role and needs.

## Key Insights

1. **Modularity**: Each validation step should be its own agent for flexibility and maintainability
2. **Best-of-Breed**: Use the right agent type for each scenario rather than forcing interchangeability
3. **Unified Governance**: Agent 365 provides single pane of glass for lifecycle management
4. **Network Flexibility**: Foundry + Logic Apps combination provides broadest connectivity options
5. **Enterprise Readiness**: Pair Foundry's deep observability with Agent 365's unified oversight
6. **Open Orchestration**: All platforms support agent-to-agent protocols and can interoperate seamlessly
7. **Version Control**: Foundry is best for Git-based, enterprise version control; Copilot for rapid iteration
8. **Cost Optimization**: Choose Copilot for minimal cost/speed, Logic Apps for moderate pricing, Foundry for enterprise ROI
9. **Testing Maturity**: Foundry offers the most advanced evaluation and testing capabilities with AgentOps
10. **AI Power**: Foundry provides the most comprehensive AI capabilities and hyper velocity engineering options
11. **Fusion Teams**: Power Apps agents enable business makers to iterate fast with low-code while pro devs extend with Foundry/custom code
