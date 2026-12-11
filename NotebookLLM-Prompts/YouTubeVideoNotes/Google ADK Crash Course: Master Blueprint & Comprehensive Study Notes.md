Google ADK Crash Course: Master Blueprint & Comprehensive Study Notes

This reference manual and exhaustive study guide provides a complete technical analysis of Google's Agent Development Kit (ADK), grounded in Mayank Aggarwal's step-by-step master course. ADK is designed to bridge traditional software engineering practices with modern agentic AI development. By formalizing agent creation through modular components, explicit interface definitions, structured input/output schemas, native state management, deterministic orchestration loops, and standardized tool protocols, ADK turns probabilistic model interactions into scalable, production-grade software applications. This document breaks down the entire framework architecture, operational CLI workflows, multi-model configurations, workflow primitives, system callbacks, and local/remote Model Context Protocol (MCP) integrations.

A. Video Overview

Mayank Aggarwal's comprehensive technical crash course, "Google ADK Crash Course: Build AI Agents Step-by-Step (From Scratch)", delivers a complete practical guide to building single and multi-agent AI applications using Google's Agent Development Kit (ADK). The course covers the complete lifecycle of agentic engineering, moving from foundational virtual environment setup to enterprise-grade session state management and custom Model Context Protocol (MCP) server deployment.

* Title & Metadata: Google ADK Crash Course: Build AI Agents Step-by-Step (From Scratch); Instructor: Mayank Aggarwal; Primary Ecosystems & Platforms: Google ADK, Gemini, Google Cloud Platform (GCP) / Vertex AI, OpenRouter, Ollama, CrewAI, and Model Context Protocol (MCP).
* Core Subject & Subject Matter: Hands-on developer guide to configuring, orchestrating, testing, and deploying modular agent systems from scratch in Python using Google ADK.
* Learning Objectives: Master ADK installation and CLI tooling (adk create, adk run, adk web, adk api_server); configure base and LLM-driven agents; enforce structured JSON outputs via Pydantic schemas; integrate model-agnostic LLMs (native Gemini, OpenAI GPT models, Anthropic Claude, DeepSeek Chat v3, and local Ollama models via LightLLM); implement custom function tools, built-in tools (GoogleSearch), agent-as-a-tool wrappers (AgentTool), and CrewAI third-party tool adapters (CrewAITool); manage conversation lifecycles and scope state variables across sessions using Runner and SessionService; orchestrate multi-agent delegation networks and non-LLM workflow agents (SequentialAgent, ParallelAgent, LoopAgent); implement all 6 lifecycle callback hooks; and construct remote and custom local stdio MCP servers using MCPToolSet and raw mcp SDK or FastMCP.
* Target Audience & Prerequisites: Software engineers, system architects, and AI developers transitioning to agentic workflows. Prerequisites include working knowledge of Python (Python 3.9+ required; 3.10–3.12 recommended), command-line environment navigation (macOS/Linux terminal or Windows PowerShell/CMD), virtual environment management (venv or uv), and an active Google account for acquiring Gemini API keys via Google AI Studio.
* Topical Roadmap: The course progresses through 11 sequential modules: Environment Setup and ADK Installation -> ADK Introduction & Comparative Analysis -> Agent Specification & Execution Modes -> Structured Output & Schema Binding -> Model Configuration & LightLLM Integration -> Tool Ecosystems & Workarounds -> Session, Runner, & State Architecture -> Hierarchical Multi-Agent Systems -> Deterministic Workflow Agents -> System Lifecycle Callbacks -> Model Context Protocol (MCP) Integration.
* Key Takeaways: Google ADK standardizes agent development into clean, testable software engineering patterns. By offering dedicated local developer UIs (adk web), headless REST API engines (adk api_server), explicit task handover semantics (transfer_to_agent), isolated state scoping (user:, app:, temporary session state), and open protocol extensibility (MCP), ADK enables developers to build resilient, enterprise-ready agent networks that move far beyond basic conversational scripts.

B. Chapter-Wise Notes

Chapter 1: Environment Setup and ADK Installation (Module 1)

Context & Overview

The foundational module focuses on setting up a clean Python runtime environment, securing Google AI Studio API keys, and verifying the installation of the core google-adk package and its command-line toolchain.

Prerequisites & API Setup

* API Key Acquisition: Developers must access Google AI Studio (aistudio.google.com) using a standard Gmail account to generate a Gemini API key (GOOGLE_API_KEY or GEMINI_API_KEY).
* Credential Storage: Keys are stored programmatically in a local .env environment file.
* Cloud Infrastructure (Optional): For enterprise deployment, developers can set up a Google Cloud Platform (GCP) account, which offers $300 in free credits over a 90-day trial period for running Vertex AI enterprise agent hosting infrastructure.

Framework Versioning & Language Ecosystem Cadence

* Python vs. Java SDK Discrepancy: Google ADK is actively maintained across Python and Java SDKs, but the release cadences diverge significantly. ADK for Python evolves rapidly with minor updates released approximately every 3 weeks (e.g., reaching version v1.13.0), while ADK for Java lags behind (at version v0.2.0). Software architects should prioritize Python for production agentic engineering to access the latest orchestration features, lifecycle hooks, and tool integrations.

Environment & Dependency Installation

* Python Version Requirements: Python 3.9+ is mandatory, with Python 3.10 through 3.12 recommended for optimal dependency compatibility.
* Virtual Environment Scaffolding: Isolating dependencies via venv or uv prevents system-level package conflicts:

python -m venv .venv
source .venv/bin/activate


* Package Installation: Install the core framework directly via pip or a structured requirements.txt file:

pip install google-adk


CLI Verification & Troubleshooting

* CLI Verification: Running adk in the terminal outputs available subcommands: api_server, create, deploy, run, web, and eval.
* Troubleshooting Environment Variables: If API key authentication fails across macOS, Linux, or Windows (PowerShell/CMD), confirm the .env variable naming convention (GOOGLE_API_KEY) and ensure the virtual environment is explicitly activated (source .venv/bin/activate).

Chapter 2: Introduction to ADK and Framework Ecosystem Comparisons (Module 2)

Context & Architectural Philosophy

Google ADK (google.github.io) is a flexible, modular programming framework designed to bring traditional software engineering principles—such as clear configurations, testable units, composable workflows, dynamic state management, and integrated developer interfaces—to agentic AI development.

Core Architectural Building Blocks

* Agents: Self-contained execution units (BaseAgent, LLMAgent) that pursue defined goals, reason over prompts, invoke tools, and delegate tasks to sub-agents.
* Tools: Modular logic units extending agent capabilities beyond static model knowledge (Custom Function Tools, Built-in Tools, Agent-as-a-Tool wrappers, and Third-party adapters).
* Workflows: Non-LLM orchestration constructs (SequentialAgent, ParallelAgent, LoopAgent) that control agent execution paths deterministically.
* Memory & Session State: Dynamic scratchpad architecture (SessionService, state dictionaries, prefix scoping) maintaining operational data across single turns or persistent multi-turn conversations.
* Callbacks & Guards: Lifecycle execution hooks (before_agent, after_agent, before_model, after_model, before_tool, after_tool) designed for security checks, parameter capping, latency tracking, PII masking, and data normalization.
* Developer Experience (DX): Built-in CLI toolchain coupled with an interactive web console (adk web) providing full trace visibility, event logging, state inspection, and test-set evaluation.

Comparative Framework Analysis

ADK distinguishes itself from contemporaries (CrewAI, Microsoft AutoGen, LangChain/LangGraph) through native Gemini optimization, software engineering modularity, interactive local web debugging, explicit task delegation primitives, and out-of-the-box GCP Vertex AI cloud deployment options.

Chapter 3: Defining and Executing Agents in ADK (Module 3)

Context & Agent Foundations

The foundation of functional agency in ADK relies on BaseAgent and its standard implementation, LLMAgent (aliased directly as Agent).

Agent Specification & Configuration Fields

When initializing an LLMAgent, developers configure the following primary properties:

* name (str): Unique identifier for the agent instance.
* model (str | LightLLM): Model backbone string (e.g., "gemini-2.0-flash", "gemini-2.5-flash") or wrapped adapter instance.
* description (str): Concise statement of the agent's identity and primary function.
* instructions (str): System prompt directing agent operational boundaries, output expectations, and tool use rules.
* tools (list): Python functions, AgentTool instances, or external wrappers accessible to the agent.
* output_schema (Type[BaseModel]): Pydantic data class enforcing programmatic structured output formats.
* output_key (str): Target key string under which final textual or structured response payloads automatically persist into the session state dictionary.

Application Scaffolding

ADK simplifies project setup through CLI scaffolding:

adk create my_agent_app


During CLI prompts, developers select root models (e.g., Gemini 2.0 / 2.5 Flash), configure authentication providers (Google AI Studio vs. Vertex AI), and input API credentials. The CLI automatically generates standard application structures containing __init__.py, agent.py, and .env.

Three Modes of Agent Interaction

1. Terminal CLI (adk run <agent_folder>): Launches an interactive command-line session directly inside the terminal for rapid manual chat testing and parameter verification.
2. Web Developer UI (adk web): Boots a local browser console at http://localhost:8000. Features include active session panels, interactive chat interfaces, complete trace logs, event payload inspectors (request/response JSONs), dynamic state scratchpad visualizations, generated artifact displays, and continuous evaluation set builders.
3. Fast API Server (adk api_server): Spawns a production-ready, headless Fast API web server on port 8000 exposing standardized REST API endpoints for downstream frontend or microservice integration.

Chapter 4: Structured Output Generation and Schema Enforcement (Module 4)

Context & Importance of Predictable Output

To integrate LLM responses safely into enterprise backend applications, unstructured conversational responses must be transformed into predictable, programmatically parsable JSON payloads.

Pydantic Integration

ADK uses Python's pydantic library (BaseModel, Field) to define strict schema contracts.

from pydantic import BaseModel, Field

class CapitalOutput(BaseModel):
    capital: str = Field(description="The capital city of the requested country.")


Schema Binding Mechanics

Binding data schemas to agents relies on output_schema and output_key:

* output_schema: Binds the Pydantic BaseModel class to the agent. ADK injects JSON schema constraints into the model prompt, validating raw outputs against the schema before returning data.
* output_key: Automatically writes the validated structured JSON payload directly into the active session state dictionary under the declared key name for consumption by downstream agents.
* input_schema: Optional configuration parameter defining expected input JSON string formats required for agent execution.

Prompt Engineering for Schemas

To ensure output consistency across diverse model families, instructions should explicitly guide the model to follow the target format:

instructions = (
    "You are a structured data extractor. Always respond using valid JSON "
    "matching the required output schema. Do not include markdown formatting or auxiliary text."
)


Chapter 5: Configuring Models and Model-Agnostic LLM Integration (Module 5)

Context & Model Agnosticism

While optimized natively for Google's Gemini family, ADK is fully model-agnostic. Developers can easily swap backend reasoning models without refactoring foundational agent code.

Native Gemini Configuration

Native Gemini models are configured using direct model identification strings (e.g., "gemini-2.0-flash", "gemini-2.5-flash") paired with a valid GOOGLE_API_KEY set in the local environment.

LightLLM Integration Wrapper

To integrate models outside the native Google ecosystem, ADK uses the LightLLM adapter library (lightllm). LightLLM acts as a translation layer, mapping standard OpenAI-style input/output parameter dictionaries into unifying provider-specific API completion calls across 100+ model endpoints.

Provider Walkthroughs & Implementation Steps

* OpenRouter Integration: Set OPENROUTER_API_KEY in environment, instantiate LightLLM, and pass open-source or commercial model strings (e.g., LightLLM(model="openrouter/deepseek/deepseek-chat", api_key=...)) into the agent's model property.
* OpenAI & Anthropic Integration: Set OPENAI_API_KEY or ANTHROPIC_API_KEY in .env, wrap model identifiers (e.g., LightLLM(model="openai/gpt-4o")), and pass the wrapped object to LLMAgent.
* Local Ollama Integration: Run local open-weights models (e.g., Llama 3.2) via an Ollama instance. Instantiate using ollama_chat prefixes (LightLLM(model="ollama_chat/llama3.2", api_base="http://localhost:11434")). Ensure the targeted local model natively supports function calling capabilities.
* LightLLM vs. OpenRouter Distinction: LightLLM is an open-source Python SDK translation library that normalizes model call parameters locally; OpenRouter is a cloud-hosted API gateway marketplace that provides unified API access keys to diverse model providers.

Chapter 6: Tool Ecosystems, Extensions, and Workarounds (Module 6)

Context & Action-Oriented Agents

Without tools, LLM agents remain isolated text generators restricted to pre-trained parametric memory. Tools provide operational agency, allowing agents to execute external standard Python code, perform internet searches, query databases, and call API endpoints.

Custom Function Tools

Custom tools are standard Python functions bound directly to an agent's tools parameter list.

* Schema Auto-Generation: ADK inspects function signatures, docstrings, and explicit Python type hints to build tool definition schemas passed directly to the LLM.
* Best-Practice Rules:
  1. Write detailed, clear docstrings describing the precise purpose, input parameters, and output expectations of the tool.
  2. Include explicit type hints for all parameters (city: str, amount: float).
  3. Never use default parameter values in function signatures (e.g., avoid def tool(val: int = 5)), as standard ADK schema parsing may fail.
  4. Return explicit Python dictionaries containing structured keys (status, result, error_message). Avoid returning raw primitives like integers or strings. ADK automatically wraps non-dictionary returns into a single-key {"result": value} dictionary.

Built-in Tools vs. Search Variants & Framework Limitations

* Supported Built-in Tools: GoogleSearch (native web search) and Code Execution (sandboxed execution).
* Search Tool Distinction: ADK distinguishes between native built-in search tools and cloud/third-party variants:
  * GoogleSearch: Built-in tool executing natively via Google AI Studio; strictly requires Gemini 2.0+ models.
  * VertexAISearchTool: Managed Google Cloud enterprise search tool operating against Vertex AI datastores.
  * SerperDevTool: Third-party Google Search wrapper accessible via CrewAI integrations (CrewAITool).
* Critical Architectural Rules & Constraints:
  1. Only 1 built-in tool is allowed per single agent instance.
  2. Built-in tools cannot co-exist with custom function tools on the same agent instance. Combining them raises an unhelpful runtime error (Tool used with function calling is unsupported).
  3. Built-in tools cannot be embedded directly inside sub-agents within multi-agent hierarchies.
  4. Built-in tools like GoogleSearch strictly require native Google Gemini models.

Agent as a Tool (AgentTool)

To bypass built-in tool restrictions and construct flexible multi-agent pipelines, developers can wrap an entire sub-agent instance inside an AgentTool:

from google.adk.tools import AgentTool

search_agent_tool = AgentTool(agent=search_agent)


Invoking a sub-agent through AgentTool allows synchronous tool calls with complete output and state propagation back to the parent manager agent, avoiding total context handover.

Third-Party Tool Wrappers (CrewAITool)

ADK extends tool capabilities through external third-party integration wrappers like CrewAITool (crewai-tools). This allows ADK agents to seamlessly execute established third-party tools (e.g., SerperDevTool, S3 integrations, Selenium scrapers, Snowflake connectors):

from crewai_tools import SerperDevTool
from google.adk.tools.crewai import CrewAITool

serper_tool = CrewAITool(tool=SerperDevTool())


Chapter 7: Deep Dive: Session, Runner, and State Architecture (Module 7)

Context & Architectural Mechanics

Building robust, enterprise-grade agent systems requires understanding ADK's core runtime engine: the interaction between SessionService, state management scopes, and the Runner orchestrator loop.

Session Service

SessionService manages the complete lifecycle of agent-user conversations.

* InMemorySessionService: Stores active conversation history, state data, and event logs strictly within ephemeral local application memory. Ideal for prototyping and unit tests; all session state is lost when the application process terminates.
* VertexAISessionService: Enterprise managed service utilizing Google Cloud Platform Vertex AI infrastructure for scalable, high-availability cloud storage.
* DatabaseSessionService: Relational database storage adapter persisting session histories, event logs, and dynamic state dictionaries to production databases (PostgreSQL, MySQL, SQLite).

Session Object Anatomy

A complete Session instance maintains the following core attributes:

* session_id (str): Unique UUID string identifying a distinct conversation thread.
* app_name (str): Name identifying the overall agent application boundaries.
* user_id (str): Unique string key associating sessions with specific application users.
* events (list): Chronological execution event log (queries, model responses, tool calls, callback traces).
* state (dict): Dynamic key-value scratchpad memory accessible during agent turns.
* last_updated (float): Timestamp marking the most recent session activity.

State Management & Scope Prefixes

State acts as the agent's dynamic scratchpad. Key prefixes dictate variable visibility and persistence boundaries across sessions:

* user:<key>: User-scoped state. Persists globally across all active and future sessions belonging to a specific user_id.
* app:<key>: Application-scoped state. Shared across all users, sessions, and agents within an app_name.
* Unprefixed State (<key>): Temporary session-scoped state. Persists strictly within the active individual session thread.

The Runner Engine

Runner is the central orchestrator engine in ADK. It connects agent definitions, tool configurations, callback definitions, session storage services, and user input streams. It executes the core event loop, routing inputs, invoking model capabilities, managing tool executions, firing callbacks, and writing state deltas (EventAction) back to SessionService.

Standalone Programmatic Execution

Developers can run ADK applications programmatically without relying on adk web by directly instantiating Runner and InMemorySessionService inside asynchronous Python code (asyncio).

Chapter 8: Multi-Agent Architectures and Hierarchical Systems (Module 8)

Context & Scaling Agent Systems

Complex enterprise workflows often exceed the capacity of a single agent. Multi-Agent Systems (MAS) break down complex tasks into networks of specialized sub-agents.

Parent-Child Agent Hierarchy

ADK builds multi-agent hierarchies using top-level root agents (coordinators or dispatchers) and assigned sub-agents. Sub-agents are configured using the parent_agent parameter or registered directly under parent tool/sub-agent structures.

Delegation & Handover Model

Unlike conversational frameworks like CrewAI or AutoGen—which rely on continuous turn-based collaboration and peer feedback loops—ADK defaults to an explicit task handover model (transfer_to_agent). When a root agent transfers control to a sub-agent, complete execution authority and context shift entirely to that sub-agent. The sub-agent processes the request, manages tools, and explicitly transfers control back up the hierarchy upon task completion.

Practical Application Walkthrough

In a travel support system, a root Customer Service Manager agent processes user inquiries. If the user requests booking updates, the manager executes transfer_to_agent, routing execution context to an OrderAgent. If the user asks about holiday destinations, context shifts to a ProductAgent. For general search inquiries, the manager uses AgentTool(search_agent) to run web searches synchronously without giving up top-level control.

Chapter 9: Workflow Agents: Deterministic Orchestration (Module 9)

Context & Non-LLM Orchestration

Workflow agents provide non-LLM orchestration. They manage sub-agent execution pipelines deterministically using explicit code logic, avoiding unnecessary LLM calls, reducing latency, and eliminating routing errors.

The Three Workflow Primitives

1. SequentialAgent: Executes a list of sub-agents in a strict linear order. Outputs and state deltas generated by step N seamlessly pass into step N+1.
2. ParallelAgent: Executes independent sub-agents concurrently (fan-out pattern). Sub-agents process tasks asynchronously without execution order dependencies, aggregating results in state upon completion.
3. LoopAgent: Iteratively executes sub-agents in a loop until reaching a defined max_iterations limit or triggering an explicit exit_loop tool call.

Composite Workflow Patterns

Primitives can be combined to build advanced workflows. For instance, a pipeline can run a ParallelAgent fan-out to collect multi-source research, pass those results into a SequentialAgent with a merger LLM agent, and finally run a Writer-Critique-Refiner LoopAgent to iteratively write code until the reviewer triggers an exit_loop tool.

Chapter 10: Lifecycle Callbacks and System Guardrails (Module 10)

Context & Execution Lifecycle Hooks

Lifecycle callbacks provide intercept points within the ADK execution loop. They allow developers to inspect, modify, log, block, or rewrite model prompts, tool arguments, and agent responses without altering underlying framework code.

The 6 Core Lifecycle Callback Points

1. before_agent: Fires prior to executing root or sub-agent logic.
2. after_agent: Fires immediately after agent logic completes.
3. before_model: Fires immediately prior to dispatching prompts to model APIs.
4. after_model: Fires immediately after receiving raw model response payloads.
5. before_tool: Fires immediately prior to executing selected tool functions.
6. after_tool: Fires immediately after tool function execution completes.

Callback Parameters & Context Objects

Callback functions inspect and alter system state via specific context parameters:

* CallbackContext: Passed to agent and model callbacks (before_agent, after_agent, before_model, after_model). Grants access to current session metadata, invocation IDs, agent names, and state dictionaries. Accepts Content or LlmResponse return overrides.
* ToolContext: Passed to tool callbacks (before_tool, after_tool). Provides tool identifiers, raw input parameter dictionaries, execution response payloads, and session state references. Accepts modified parameter/result dictionary returns.

Enterprise Guardrail & Operational Patterns

* Input/Output Guardrails: Sanitizing user input, detecting PII, blocking toxic prompts (before_model), and checking response quality before returning data (after_model).
* Dynamic State Tracking: Logging execution turn counts, calculating token usage, tracking request rates, and appending session metrics (before_agent, after_agent).
* Parameter Normalization & Capping: Intercepting raw tool parameters to enforce security rules (e.g., capping database query limits via before_tool).
* Response Caching: Checking cache keys inside before_model to return pre-computed LlmResponse objects, skipping model calls for repeated queries.
* Artifact Generation & Telemetry Logging: Formatting generated outputs, creating persistent log files, and sending telemetry metrics to dashboards.

Chapter 11: Model Context Protocol (MCP) Integration (Module 11)

Context & Standardized Integration

Model Context Protocol (MCP) is an open standard designed to decouple tool implementations from agent frameworks. Instead of hardcoding proprietary API wrappers, agents connect securely to standardized MCP servers exposing tool suites, database resources, and prompt templates over standard input/output (stdio) streams.

Remote MCP Connections

ADK connects agents to external stdio MCP servers using MCPToolSet and StdioServerParameters. For instance, an agent can connect to Tavly's remote stdio MCP server to access standardized search, web extraction, page crawling, and mapping tools without writing custom API adapters.

Custom Local MCP Server Implementation Options

Developers building local stdio MCP servers can choose from multiple framework paradigms based on implementation complexity:

1. Raw mcp SDK (server.py): Low-level implementation utilizing mcp.server.stdio, Server, and ADK tool conversion utilities (ADK to MCP), offering full programmatic control over JSON-RPC message handling.
2. High-Level FastMCP Framework: High-level framework (from mcp.server.fastmcp import FastMCP) providing decorator-based tool declarations (@mcp.tool()) similar to FastAPI, dramatically simplifying local stdio MCP server code.
3. Postman MCP Generator: Enterprise developer tool allowing automatic generation of stdio MCP servers directly from Postman API collection definitions.

C. Conceptual and Technical Deep Dive

1. BaseAgent vs. LLMAgent Architecture

                 +-----------------------------------+
                 |             BaseAgent             |
                 |  (Abstract Core Base Blueprint)   |
                 +-----------------+-----------------+
                                   |
                                   v
                 +-----------------+-----------------+
                 |             LLMAgent              |
                 |     (Aliased as: Agent)           |
                 +-----------------+-----------------+
                                   |
       +---------------------------+---------------------------+
       |                           |                           |
       v                           v                           v
+--------------+           +---------------+           +---------------+
| Prompts &    |           | Tools &       |           | Schema &      |
| Instructions |           | Declarations  |           | State Keys    |
+--------------+           +---------------+           +---------------+


The fundamental blueprint for all functional agent units in Google ADK is the abstract base class BaseAgent. To create operational, intelligence-driven agents, developers instantiate LLMAgent (which ADK exposes via the standard alias Agent).

While BaseAgent defines core interface requirements (such as event handling and lifecycle callbacks), LLMAgent provides complete reasoning capabilities. It formats system instruction prompts, manages user context, formats tool declarations into model-compatible schemas, evaluates response output definitions, handles tool call requests, and manages sub-agent delegation.

When instantiating an LLMAgent, developers configure the following exact initialization fields:

LLMAgent(
    name="AgentName",  # Required: str identifier
    model="gemini-2.0-flash",  # Required: str identifier or LightLLM adapter instance
    description="Agent purpose summary",  # Optional: str summary used by parent managers for delegation
    instructions="System prompt instructions",  # Optional: str directing LLM behavior and operational boundaries
    tools=[custom_tool, search_agent_tool],  # Optional: list of functions, AgentTools, or CrewAITools
    output_schema=MyPydanticModel,  # Optional: Type[BaseModel] enforcing structured JSON output formats
    output_key="state_result_key",  # Optional: str writing response payload directly to session state
    parent_agent=parent_agent_instance,  # Optional: BaseAgent reference establishing top-level hierarchy
    before_agent_callback=my_before_agent_fn,  # Optional: Callable hook executing before agent loop
    after_agent_callback=my_after_agent_fn  # Optional: Callable hook executing after agent loop
)


2. State Scoping, Delta Events, and Persistence Mechanics

State management in ADK operates as a dynamic, key-value scratchpad dictionary associated with active execution sessions. During agent runs, state updates are managed by the orchestrator engine (Runner), which converts execution deltas (EventAction) into concrete state mutations.

+-------------------------------------------------------------------------+
|                              Session State                              |
+-------------------------------------------------------------------------+
| user:favorite_player = "Kobe Bryant" --> Global to user_id across apps  |
| app:maintenance_mode = False        --> Shared across all app sessions  |
| current_code         = "SELECT..."  --> Ephemeral to active session_id  |
+-------------------------------------------------------------------------+


Dynamic data is isolated using three primary scope prefixes:

1. User Scope (user:<key>): Prefixed keys are written to global user state storage. They persist across all active and future session threads associated with a specific user_id within the application.
2. Application Scope (app:<key>): Prefixed keys write to global application state storage. They are accessible by all users, sessions, and agents running under a shared app_name.
3. Session Scope (Unprefixed <key>): Unprefixed state keys act as local scratchpad variables. They persist strictly within the active individual session thread.

When an LLMAgent completes execution with an output_key defined (e.g., output_key="final_summary"), the Runner intercepts the final textual or validated JSON output payload and generates an internal state delta event. This event commits the payload directly into the active session state dictionary under "final_summary". Downstream agents running within the same session can read this key immediately without re-parsing raw conversation histories.

3. The Runner Orchestration Loop Sequence

The execution loop managed by Runner orchestrates interactions across user inputs, agents, model backends, tools, lifecycle callbacks, and session persistence layers.

[ User Query Input ]
        |
        v
[ 1. Runner loads Session from SessionService ]
        |
        v
[ 2. Execute before_agent callback ]
        |
        v
[ 3. Root Agent constructs LLM Prompt Context ]
        |
        v
[ 4. Execute before_model callback ]
        |
        v
[ 5. Dispatch Prompt Payload to Model Backend ]
        |
        v
[ 6. Model returns raw response payload ]
        |
        v
[ 7. Execute after_model callback ]
        |
        +---> Evaluates Response Type?
        |
        +---> Tool Call Requested?
        |         |
        |         v
        |     [ Execute before_tool callback ] -> [ Execute Tool Logic ] -> [ Execute after_tool callback ]
        |         |
        |         +---> (Return dictionary result back to Step 3 LLM Prompt Loop)
        |
        +---> Agent Transfer Requested (transfer_to_agent)?
        |         |
        |         v
        |     [ Delegate control to Sub-Agent ] ---> (Sub-Agent enters execution loop)
        |
        +---> Final Response Rendered?
                  |
                  v
              [ 8. Execute after_agent callback ]
                  |
                  v
              [ 9. Commit State Deltas & Save Session to SessionService ]
                  |
                  v
              [ Emit Final Output to User ]


4. Model Context Protocol (MCP) Bridge Architecture

ADK integrates Model Context Protocol (MCP) capabilities using the MCPToolSet manager. This decouples custom tool implementations into independent, reusable local or remote stdio microservices.

+--------------------------+                         +--------------------------+
|      Google ADK App      |                         |     Local/Remote MCP     |
|   (Root LLMAgent App)    |                         |      Stdio Server        |
+------------+-------------+                         +------------+-------------+
             |                                                    |
             |  1. Spawns stdio process via StdioServerParameters |
             +--------------------------------------------------->|
             |                                                    |
             |  2. Discovers tools via JSON-RPC stdio protocol    |
             |<---------------------------------------------------+
             |                                                    |
             |  3. Sends tool execution request (JSON-RPC)        |
             +--------------------------------------------------->|
             |                                                    |
             |  4. Returns tool execution result (JSON-RPC)       |
             |<---------------------------------------------------+


1. Process Initialization: When MCPToolSet starts, it uses StdioServerParameters to spawn the configured server process (e.g., executing python3 server.py or launching an npx container) using standard input/output streams (stdio).
2. Environment Variable Injection: Environment keys (such as TAVLY_API_KEY) pass securely into the stdio subprocess environment dict.
3. Tool Discovery: MCPToolSet issues a JSON-RPC discovery request over stdio. The MCP server responds with schema descriptions for all exposed tools (e.g., add, subtract, Tavly search primitives). MCPToolSet converts these schemas into ADK-compatible tool declarations.
4. Execution & Error Handling: When an agent invokes an MCP tool, MCPToolSet serializes parameters into a standard JSON-RPC execution request sent over stdio. The MCP server processes the request, catches execution errors internally, and returns formatted JSON responses back to the ADK Runner loop.

D. Tools and Resources

Tool / Resource	Category & Provider	Core Purpose & Key Features	Use Case & Limitations
Google ADK (google-adk)	Framework (Google)	Flexible modular agentic programming framework	Core framework for building, testing, and deploying AI agents.
Gemini API / Google AI Studio	Developer API & IDE (Google)	Free/paid API keys and web interface for Gemini models	Primary LLM provider for ADK agents; required for native built-in tools.
Vertex AI	Cloud Platform (Google Cloud)	Enterprise-grade GCP AI infrastructure	Scaling ADK agents to production with managed session persistence and hosting.
LightLLM (lightllm)	Adapter Library (Open Source)	Unified Python wrapper for calling 100+ LLMs	Integrating non-Google LLMs (OpenAI, Claude, DeepSeek) into ADK agents.
OpenRouter	API Marketplace (OpenRouter)	Unified API gateway for multiple AI models	Model testing and access to hosted open-source LLMs like DeepSeek Chat v3.
Ollama	Local Runtime (Ollama)	Local LLM runner and model manager	Running models (Llama 3.2) locally for offline/private ADK development.
CrewAI / CrewAI Tools (crewai-tools)	Framework & Tool Library (CrewAI)	Role-based agent framework and pre-built tool suite	Providing third-party tools (SerperDevTool, S3, Selenium) to ADK agents via CrewAITool.
Pydantic	Data Validation Library (Open Source)	Python data validation and schema definitions	Enforcing structured JSON inputs and outputs on ADK agents.
Fast API	Web Framework (Open Source)	High-performance Python web framework	Powering ADK's adk api_server for REST API endpoint deployment.
Model Context Protocol (MCP)	Open Standard (Anthropic / Open Source)	Standardized protocol for agent-tool connectivity	Connecting ADK agents to standardized local or remote tool sets.
FastMCP (mcp.server.fastmcp)	High-Level Framework (Anthropic)	Decorator-based high-level SDK for MCP servers	Rapid local MCP server construction using @mcp.tool() syntax.
Postman MCP Generator	Developer Tool (Postman)	Automated stdio MCP server creation from API collections	Converting enterprise Postman API specifications directly into stdio MCP servers.
Tavly / Tavly MCP	Search API (Tavly)	AI-centric web search and data extraction engine	Providing search, extract, crawl, and map tools to ADK agents via stdio MCP.
Serper / SerperDevTool	Search API (Serper)	Google Search API wrapper	Web search tool integration via CrewAI third-party wrappers.
Streamlit	UI Framework (Snowflake / Open Source)	Rapid Python web application development	Building custom frontend interfaces connected to ADK Python backends.
UV	Package Manager (Astral)	Extremely fast Python package and environment manager	Alternative to pip and venv for rapid environment scaffolding.

E. Examples and Case Studies

Case Study 1: Simple Weather and Time Agent (adk run & adk web Validation)

* Problem: Validate environment setup, single-agent creation, custom function tool execution, and local debugging tools.
* Approach: Define two standard Python tools (get_weather returning temperature/conditions and get_current_time returning UTC timestamp) with explicit type hints and docstrings. Bind both tools to an LLMAgent.
* Demonstrated Steps:
  1. Create agent.py defining the tools and setting up LLMAgent with model="gemini-2.0-flash".
  2. Configure .env with a valid GOOGLE_API_KEY.
  3. Run terminal interactive chat via adk run . to query current New York weather.
  4. Launch adk web, navigate to http://localhost:8000, send a query, and inspect the trace logs and event payloads (city="New York").
* Outcome: The agent accurately selects get_weather, executes the function, receives the dictionary output, and formats a natural language response.
* Lessons Learned: ADK automatically compiles function tool schemas from docstrings and type hints. adk web provides clear execution tracing for debugging tool calls.

Case Study 2: Structured Output Email and Capital Generator

* Problem: Force an agent to output deterministically structured JSON containing capital city data or structured email contents rather than arbitrary conversational text.
* Approach: Define a Pydantic BaseModel schema class (CapitalOutput with a capital string field and clear description). Bind the schema to output_schema on LLMAgent and configure output_key="capital".
* Demonstrated Steps:
  1. Define schema inheriting from Pydantic BaseModel.
  2. Instantiate LLMAgent(..., output_schema=CapitalOutput, output_key="capital").
  3. Include system instructions guiding the agent to respond exclusively in JSON.
  4. Query the agent in adk web for India's capital.
* Outcome: The agent returns a validated JSON payload {"capital": "New Delhi"} and automatically saves "New Delhi" into the session state under the capital key.
* Lessons Learned: Combining Pydantic output schemas with output_key guarantees structured output parsing while automatically persisting results into session memory.

Case Study 3: Multi-Model Configuration (OpenRouter & Local Ollama)

* Problem: Run ADK agents using non-Google models, specifically DeepSeek Chat v3 via OpenRouter and Llama 3.2 via a local Ollama instance.
* Approach: Wrap non-Gemini models using LightLLM adapter instances and pass them directly to LLMAgent(model=...).
* Demonstrated Steps:
  1. Run an API validation script to confirm OpenRouter connectivity using OPENROUTER_API_KEY.
  2. Instantiate OpenRouter model: LightLLM(model="openrouter/deepseek/deepseek-chat", api_key=...).
  3. Start local Ollama instance running llama3.2.
  4. Instantiate local model: LightLLM(model="ollama_chat/llama3.2", api_base="http://localhost:11434").
  5. Test agents inside adk web.
* Outcome: Both OpenRouter and local Ollama successfully handle agent reasoning loops within ADK.
* Lessons Learned: LightLLM acts as a universal bridge for ADK. Local Ollama integration requires using ollama_chat/ prefixes and selecting models that natively support function calling.

Case Study 4: Multi-Agent Travel Customer Support System

* Problem: Build a customer support system capable of routing order tracking, product lookup, and web search inquiries across specialized agents while adhering to built-in vs. third-party tool constraints.
* Approach: Construct a hierarchical multi-agent system with a root Customer Service Manager agent delegating tasks to OrderAgent, ProductAgent, and a wrapped SearchAgent.
* Demonstrated Steps:
  1. Define check_order_status (verifying NYC booking statuses) and look_up_product_info (retrieving Bali/Paris travel package details).
  2. Instantiate sub-agents OrderAgent and ProductAgent.
  3. Create SearchAgent utilizing either built-in GoogleSearch (requiring native Gemini) or third-party SerperDevTool / VertexAISearchTool. Wrap SearchAgent into a tool wrapper via AgentTool(search_agent) to avoid single-agent built-in tool conflicts on the root manager.
  4. Instantiate root manager agent containing tools and sub-agent references.
  5. Execute queries in adk web testing order tracking, package lookups, and web searches.
* Outcome: The root manager delegates order inquiries to OrderAgent and package lookups to ProductAgent using explicit task handover (transfer_to_agent), returning control upon completion, while executing web searches synchronously via AgentTool.
* Lessons Learned: Root agents execute full task handovers (transfer_to_agent). Using AgentTool allows incorporating sub-agents as synchronous tool calls without relinquishing top-level control or triggering built-in tool conflict errors.

Case Study 5: Programmatic Headless Runner Execution (runner_practical.py)

* Problem: Execute ADK agent workflows programmatically in pure Python without launching the interactive adk web developer UI.
* Approach: Manually construct InMemorySessionService, Runner, session state dictionaries, and event loops using asyncio.
* Demonstrated Steps:
  1. Instantiate InMemorySessionService().
  2. Pre-populate user session state (name="Mayank", favorite_player="Kobe Bryant").
  3. Instantiate Runner(agent=answer_agent, session_service=session_service, app_name="answer_app").
  4. Build a types.Content message asking for the user's favorite player.
  5. Asynchronously iterate over runner.run() events and extract final textual responses.
* Outcome: The headless script runs successfully, reads pre-populated session state, executes the agent loop, and prints "The user's favorite player is Kobe Bryant".
* Lessons Learned: Combining Runner with explicit session services enables embedding ADK agents into custom web backends, CLI apps, and microservices.

Case Study 6: Iterative Code Review & Refinement Loop (LoopAgent)

* Problem: Automatically generate, review, and refactor SQL queries iteratively until passing quality checks.
* Approach: Build a SequentialAgent combining an initial CodeWriterAgent with a LoopAgent containing a CodeReviewerAgent (equipped with an exit_loop tool) and a CodeRefactorAgent.
* Demonstrated Steps:
  1. CodeWriterAgent generates initial SQL code and writes it to current_code in session state.
  2. LoopAgent begins its execution loop (max 5 iterations).
  3. CodeReviewerAgent evaluates current_code. If issues are found, it writes review notes to state. If the query is clean, it calls exit_loop().
  4. CodeRefactorAgent reads review notes and updates current_code in state.
* Outcome: Simple SQL queries trigger exit_loop() on iteration 1, while complex queries execute multiple review-refactor loops before completing.
* Lessons Learned: Shared session state variables (current_code) paired with explicit exit tools allow LoopAgent constructs to run deterministic refinement loops.

Case Study 7: Custom Local Calculator MCP Server (server.py)

* Problem: Expose local Python math functions as a standardized Model Context Protocol (MCP) server for ADK agents using stdio communication.
* Approach: Build an stdio MCP server using raw mcp SDK or FastMCP, convert ADK FunctionTool instances to MCP tools, and connect them to an agent via MCPToolSet.
* Demonstrated Steps:
  1. Implement local math routines (add, subtract, multiply, divide, power, modulus, square_root).
  2. Wrap functions using ADK FunctionTool and convert via ADK to MCP schema utilities (or annotate using @mcp.tool() in FastMCP).
  3. Launch stdio MCP server subprocess via mcp.server.stdio.
  4. Define root agent connecting to local MCP server using MCPToolSet(connection_params=StdioServerParameters(command="python3", args=["server.py"])).
  5. Query agent to evaluate complex math expressions.
* Outcome: The agent connects to the local MCP stdio server, discovers math tools, executes routines over standard input/output streams, and returns accurate answers.
* Lessons Learned: Local MCP servers decouple tool logic from agent orchestration frameworks, creating modular, reusable tool microservices.

F. Facts and Comparisons

Table 1a: Agent Framework Matrix — ADK vs. CrewAI & AutoGen

Feature / Axis	Google ADK	CrewAI	Microsoft AutoGen
Primary Focus	Modular agents; software engineering patterns	Role-based multi-agent teams; process flows	Event-driven conversational multi-agent systems
Native Ecosystem	Optimized for Gemini, Vertex AI, Google Cloud	Python-first; CrewAI Enterprise platform	Python/C# SDK; AutoGen Studio / Azure integrations
Orchestration Model	Hierarchical handover & deterministic workflows	Persona-driven crews; deterministic flows	Event-driven multi-agent conversations
Tooling & UI	Integrated CLI (adk) & Web UI (adk web)	CrewAI CLI & web dashboards	AutoGen Studio web UI & CLI

Table 1b: Agent Framework Matrix — ADK vs. LangChain / LangGraph

Feature / Axis	Google ADK	LangChain / LangGraph	Primary Production Target
Primary Focus	Modular agents; software engineering patterns	General LLM apps; graph-based controllable flows	Scalable multi-agent state management
Native Ecosystem	Optimized for Gemini, Vertex AI, Google Cloud	LangGraph Cloud; LangSmith tracing & evals	Managed GCP Cloud vs. LangGraph Cloud
Orchestration Model	Hierarchical handover & deterministic workflows	State-graph based node/edge workflows	Handover state graphs vs. cyclic graphs
Tooling & UI	Integrated CLI (adk) & Web UI (adk web)	LangGraph Studio & LangChain CLI	Local developer UI & cloud telemetry

Table 2: ADK Agent Workflow Primitives

Workflow Primitive	LLM Brain Required?	Execution Logic	Core Use Case
LLMAgent	Yes	LLM reasoning, tool selection, delegation	Autonomous goal-seeking, reasoning, and tool use
SequentialAgent	No	Deterministic step-by-step linear pipeline	Sequential pipelines (Writer -> Reviewer -> Publisher)
ParallelAgent	No	Concurrent fan-out execution across sub-agents	Independent concurrent tasks (Multi-source research)
LoopAgent	No	Iterative loop bounded by max iterations or exit tool	Quality refinement, validation, and editing loops

Table 3: Session Service Implementations

Session Service Type	Data Persistence	Storage Backend	Primary Target Environment
InMemorySessionService	Ephemeral (Lost on restart)	Local application memory	Prototyping, local testing, unit tests
VertexAISessionService	Persistent (Managed GCP)	Google Cloud Vertex AI infrastructure	Enterprise production on GCP cloud infra
DatabaseSessionService	Persistent (Database)	Relational DB (PostgreSQL, MySQL, SQLite)	On-premise, multi-cloud, or custom DB production

Table 4: ADK Lifecycle Callbacks Summary

Callback Name	Execution Trigger Point	Context Object Received	Expected Return Type
before_agent	Prior to agent logic execution	CallbackContext	Content (or None)
after_agent	Immediately following agent execution	CallbackContext	Content (or None)
before_model	Prior to dispatching prompt to LLM	CallbackContext	LlmResponse (or None)
after_model	Immediately following raw LLM response	CallbackContext	LlmResponse (or None)
before_tool	Prior to executing selected tool function	ToolContext	Dictionary / Map (or None)
after_tool	Immediately following tool execution	ToolContext	Dictionary / Map (or None)

G. Practical Implementation

1. Complete Project Setup and Environment Configuration

* Step 1: Verify Python 3.10+ installation and terminal environment access.
* Step 2: Acquire a Gemini API key from Google AI Studio and configure .env in your project root:

GOOGLE_API_KEY=your_gemini_api_key_here


* Step 3: Create and activate a virtual environment, then install dependencies:

python -m venv .venv
source .venv/bin/activate
pip install google-adk pydantic lightllm crewai-tools mcp


* Step 4: Verify CLI availability by checking command output:

adk --help


2. Scaffold and Run a Multi-Agent Application

* Step 1: Scaffold project structure via CLI:

adk create my_agent_app


* Step 2: Select Gemini 2.0 Flash and choose Google AI Studio credentials when prompted.
* Step 3: Define sub-agents, custom function tools, and root manager agents inside my_agent_app/agent.py.
* Step 4: Launch local interactive developer UI:

adk web


* Step 5: Navigate browser to http://localhost:8000, select target agent, execute queries, and inspect trace events.

3. Programmatic Production Deployment Template (main.py)

import asyncio
from google.adk.agents import LLMAgent
from google.adk.runners import Runner
from google.adk.services import InMemorySessionService
from google.adk.types import Content, Part

# Define custom function tool
def calculate_tax(amount: float) -> dict:
    """Calculates sales tax for a given base amount.

    Args:
        amount: The base financial amount.
    """
    return {"status": "success", "result": amount * 0.10}

# Instantiate root LLMAgent
tax_agent = LLMAgent(
    name="TaxAgent",
    model="gemini-2.0-flash",
    description="Calculates standard sales tax.",
    instructions="Use calculate_tax tool for financial tax queries.",
    tools=[calculate_tax]
)

async def run_headless_app():
    # Instantiate session service and create session
    session_service = InMemorySessionService()
    await session_service.create_session(
        app_name="tax_app",
        user_id="user_01",
        session_id="session_01"
    )

    # Initialize orchestrator runner engine
    runner = Runner(
        agent=tax_agent,
        session_service=session_service,
        app_name="tax_app"
    )

    # Construct user input message
    user_message = Content(
        role="user",
        parts=[Part(text="What is the tax on $250?")]
    )

    # Execute async event loop over runner
    async for event in runner.run(
        user_id="user_01",
        session_id="session_01",
        message=user_message
    ):
        if event.is_final_response and event.content:
            for part in event.content.parts:
                if part.text:
                    print("Agent Response:", part.text)

if __name__ == "__main__":
    asyncio.run(run_headless_app())


4. Common Mistakes & Troubleshooting Checklist

* Issue: Tool used with function calling is unsupported error.
  * Cause: Combining custom function tools with built-in tools (e.g., GoogleSearch) on the same agent instance, or placing built-in tools inside sub-agents.
  * Fix: Separate built-in tools onto dedicated agent instances and expose those agents to the root manager using AgentTool(search_agent). Alternatively, use third-party tools like SerperDevTool via CrewAITool.
* Issue: Non-Gemini model fails during tool execution.
  * Cause: Invoking a model via LightLLM or Ollama that lacks native function-calling capabilities.
  * Fix: Ensure the selected backend model (e.g., llama3.2, deepseek-chat) explicitly supports tool calling, or adjust provider configuration.
* Issue: Custom function tool returns None or fails schema parsing.
  * Cause: Using default parameter values in function signatures (e.g., def tool(val: int = 5)), omitting type hints, or missing docstrings.
  * Fix: Remove default parameter values, add explicit Python type hints (val: int), write detailed docstrings, and ensure functions return structured dictionaries ({"status": "success", "result": ...}).
* Issue: Session state changes lost across turns.
  * Cause: Using unprefixed temporary state keys expecting global persistence, or restarting an InMemorySessionService application.
  * Fix: Apply user: or app: prefixes for persisted state across sessions, or migrate storage to DatabaseSessionService / VertexAISessionService.

H. Instructor Insights

* Strategic Vision & Career Edge (Prediction): Mayank Aggarwal highlights that 2026 will be "the year of agents." Mastering structured agent development frameworks like Google ADK provides software engineers with a major competitive edge as enterprise systems transition toward autonomous workflows.
* Framework Versioning & Language Discrepancy (Lesson/Observation): Aggarwal emphasizes that ADK for Python evolves rapidly (releasing updates approximately every 3 weeks, e.g., reaching version v1.13.0), whereas ADK for Java lags behind significantly (at version v0.2.0). Software architects should prioritize Python for production agentic engineering to maintain access to cutting-edge features and tool integration libraries.
* Documentation Literacy (Recommendation): Given the rapid release cadence of agentic frameworks, developers must learn to read official documentation and GitHub repositories (google.github.io) directly rather than relying exclusively on static tutorials.
* Software Engineering Philosophy (Opinion): Agentic development should mirror standard software engineering. Developers should focus on modular design, clear configuration files, explicit interfaces, strong type validation, and testable units rather than relying solely on complex prompt engineering.
* Production Warning (Warning): Developer tooling like adk web and InMemorySessionService are designed strictly for rapid local prototyping. Deploying applications to production requires configuring persistent database session storage (DatabaseSessionService / Vertex AI), setting up custom API handlers, and implementing robust error handling.
* Documentation Quality Critical Review (Lesson/Observation): Aggarwal notes that while official ADK documentation provides precise technical definitions, its linear progression can be confusing. Topics like SessionService and Runner are often introduced after complex multi-agent concepts, requiring developers to navigate documentation non-linearly for complete understanding.

I. Quick Revision

* Framework Core Definition: Google ADK (google-adk) is a flexible, modular framework for building, testing, orchestrating, and deploying model-agnostic AI agents using standard software engineering principles.
* CLI Commands:
  * adk create <app_name>: Scaffolds a new agent application workspace.
  * adk run <app_folder>: Launches an interactive terminal chat session.
  * adk web: Boots the interactive developer UI at http://localhost:8000.
  * adk api_server: Starts a headless Fast API REST web server.
* Agent Initialization Syntax:
  * LLMAgent(name=..., model=..., description=..., instructions=..., tools=[...], output_schema=..., output_key=...).
* Model Integration Rules:
  * Native Gemini: Specify direct model string identifiers (e.g., "gemini-2.0-flash").
  * Non-Gemini LLMs: Wrap via LightLLM (LightLLM(model="openrouter/...", api_key=...)).
  * Local Ollama: Use "ollama_chat/<model_name>" prefixes and set OLLAMA_API_BASE.
* Custom Tool Rules:
  * Must include explicit Python type hints and detailed docstrings.
  * Do NOT use default parameter values in function signatures (avoid param: int = 5).
  * Always return structured dictionaries ({"status": "success", "result": ...}).
* Built-in Tool Constraints:
  * Maximum 1 built-in tool per agent instance.
  * Cannot combine built-in tools with custom function tools on the same agent instance.
  * Cannot place built-in tools inside sub-agents (Workaround: Use AgentTool).
  * Built-in search (GoogleSearch) requires Gemini 2.0+; cloud/third-party variants include VertexAISearchTool and SerperDevTool (CrewAITool).
* Session State Scoping:
  * user:<key>: Persists across all sessions for a specific user ID.
  * app:<key>: Shared across all users and sessions under an application name.
  * Unprefixed <key>: Ephemeral scratchpad state tied to the active session thread.
* Workflow Agent Primitives:
  * SequentialAgent: Executes sub-agents in a strict linear order.
  * ParallelAgent: Executes independent sub-agents concurrently (fan-out).
  * LoopAgent: Iteratively executes sub-agents bounded by max_iterations or an exit_loop tool.
* Lifecycle Callbacks: before_agent, after_agent, before_model, after_model, before_tool, after_tool.
* MCP Integration: Connect remote or custom local stdio MCP servers using MCPToolSet(connection_params=StdioServerParameters(...)). Construct local servers via raw mcp SDK, high-level FastMCP, or Postman MCP Generator.

J. Quiz and Answer Key

Questions

1. What is the foundational Python base class from which functional agents in Google ADK are derived, and what alias is commonly used for standard LLM-powered agents?
2. What are the three distinct interaction modes provided by the ADK CLI for testing and running agents?
3. What happens if a developer attempts to combine a built-in tool (such as GoogleSearch) with a custom function tool on the same LLMAgent instance? What is the recommended workaround?
4. How does Google ADK's multi-agent interaction model differ from the collaborative agent models found in frameworks like CrewAI or AutoGen?
5. How can a developer configure an ADK agent to use a non-Google LLM (such as Anthropic Claude or OpenAI GPT-4) or a local Ollama model?
6. Explain the practical operational difference between state keys prefixed with user:, state keys prefixed with app:, and unprefixed state keys in ADK session management.
7. What are the three non-LLM workflow agent primitives provided by ADK, and what are their primary execution behaviors?
8. Name the 6 lifecycle callbacks supported by Google ADK and identify which callback object is passed to tool callbacks versus agent/model callbacks.
9. What are the strict rules for writing custom Python function tools in ADK regarding parameter defaults, type hints, docstrings, and return types?
10. What is the role of Runner in ADK architecture, and how does it interact with SessionService during execution?

Answer Key

1. Answer: Functional agents derive from BaseAgent, with LLMAgent serving as the core class for LLM-driven reasoning. ADK provides Agent as a direct type alias for LLMAgent.
2. Answer: The three interaction modes are Terminal CLI (adk run), Interactive Web Developer UI (adk web at localhost:8000), and Headless REST API Server (adk api_server).
3. Answer: Combining built-in tools and custom function tools on a single agent raises an unhelpful runtime error (Tool used with function calling is unsupported). The workaround is to place the built-in tool on a dedicated agent instance and wrap that sub-agent as a tool using AgentTool(search_agent), or use third-party tools like SerperDevTool via CrewAITool.
4. Answer: ADK defaults to an explicit task handover model (transfer_to_agent), where execution authority and context shift completely to the sub-agent until completion. CrewAI and AutoGen rely primarily on turn-based, collaborative conversational loops between peer agents.
5. Answer: Non-Google models are integrated using the LightLLM adapter wrapper by passing provider-prefixed model strings (e.g., LightLLM(model="openrouter/...") or LightLLM(model="ollama_chat/llama3.2")) to the agent's model parameter.
6. Answer: user: prefixed keys persist across all sessions belonging to a specific user ID; app: prefixed keys are shared across all users and sessions within an application; unprefixed keys serve as temporary scratchpad variables isolated strictly to the active session thread.
7. Answer: The primitives are SequentialAgent (executes sub-agents linearly in order), ParallelAgent (executes independent sub-agents concurrently), and LoopAgent (iteratively executes sub-agents until reaching iteration limits or triggering an exit tool).
8. Answer: The 6 callbacks are before_agent, after_agent, before_model, after_model, before_tool, and after_tool. Tool callbacks receive a ToolContext object, whereas agent and model callbacks receive a CallbackContext object.
9. Answer: Custom function tools must include explicit Python type hints, detailed docstrings describing parameters, avoid default parameter values (e.g., avoid param: int = 5), and return structured dictionaries ({"status": "success", "result": ...}).
10. Answer: Runner is the central orchestrator engine that manages the execution loop. It routes user inputs to agents/models/tools, triggers callbacks, and commits state deltas and event updates back to SessionService.

K. Essay Questions

1. Architectural Evaluation of Delegation vs. Collaboration: Analyze the trade-offs of Google ADK's explicit delegation model (transfer_to_agent) compared to collaborative multi-agent frameworks (such as AutoGen). In what enterprise domain scenarios does explicit handover prevent failure modes, and where does it introduce friction?
2. State Management & Persistence Strategy: Imagine you are designing a high-scale customer portal processing millions of user interactions daily using ADK. Design a state management and session service architecture comparing InMemorySessionService, DatabaseSessionService, and VertexAISessionService. How would you structure user:, app:, and session-level state keys to enforce strict security boundaries and efficient dynamic context retrieval?
3. Enterprise Guardrail Architecture via Callbacks: Detail how a financial institution could leverage all 6 ADK lifecycle callbacks to construct a zero-trust security and auditing layer around an autonomous trading agent. Outline specific pre-checks, prompt transformations, database lookups, parameter caps, and post-response sanitization routines for each callback stage.
4. Model-Agnostic Resilience & LightLLM: Discuss the operational benefits and potential pitfalls of using LightLLM adapters to mix proprietary cloud LLMs (Gemini, Claude, GPT-4) and open-source local LLMs (Llama 3.2 via Ollama) within a single ADK multi-agent pipeline. How do variations in function-calling support across these models impact overall system reliability?
5. Standardizing Tool Ecosystems with Model Context Protocol (MCP): Evaluate how integrating local and remote MCP stdio servers transforms agent application maintenance compared to hardcoding custom API wrappers. What are the performance, security, and architectural implications of decoupling tool execution logic into dedicated MCP microservices built via raw mcp SDK, FastMCP, or Postman generator tools?

L. Comprehensive Glossary

1. ADK (Agent Development Kit): Google's open-source, modular framework designed for building, testing, orchestrating, and deploying model-agnostic AI agents using standard software engineering principles. Example: Scaffolding a new workspace using adk create my_app.
2. AgentTool: A specialized ADK tool wrapper (AgentTool(agent)) that encapsulates a sub-agent instance, allowing it to be invoked synchronously as a tool by a parent agent without triggering a complete delegation handover.
3. BaseAgent: The abstract base class in ADK from which all functional agents, workflow agents, and custom logic units inherit.
4. CallbackContext: A context object passed to agent and model lifecycle callbacks containing session metadata, invocation IDs, agent names, and read/write state access.
5. CrewAITool: A third-party adapter class in ADK allowing developers to import and execute tools from the CrewAI ecosystem (e.g., SerperDevTool).
6. DatabaseSessionService: An enterprise session service implementation that persists conversation histories, event logs, and state dictionaries directly to relational databases (PostgreSQL, MySQL, SQLite).
7. EventAction: Internal runtime event deltas generated during execution that specify state updates, tool calls, agent transfers, or content emissions.
8. FastMCP: A high-level Python framework (from mcp.server.fastmcp import FastMCP) providing decorator-based tool definitions (@mcp.tool()) for rapidly building stdio MCP servers.
9. InMemorySessionService: A lightweight, non-persistent session service implementation that stores session data in local application memory, ideal for rapid prototyping and unit testing.
10. LightLLM: An open-source unified adapter library used by ADK to wrap non-Gemini LLMs (OpenAI, Anthropic Claude, DeepSeek, Ollama) into a standardized call interface.
11. LLMAgent: The core goal-driven agent class in ADK (aliased as Agent) powered by an LLM backend that can reason, format prompts, execute tools, enforce output schemas, and delegate tasks.
12. LoopAgent: A non-LLM workflow agent primitive that repeatedly executes a sequence of sub-agents in a loop until reaching max iterations or triggering an explicit exit tool.
13. MCP (Model Context Protocol): An open standard for securely connecting AI models and agents to external tools, database resources, and prompt templates over standardized interfaces like stdio.
14. MCPToolSet: An ADK tool manager class used to connect agents to local or remote stdio MCP servers and automatically register exposed tools.
15. Ollama: An open-source local runtime framework allowing developers to run open-weights LLMs (such as Llama 3.2) locally on their own hardware.
16. OpenRouter: A unified API marketplace and proxy gateway allowing developers to access multiple commercial and open-source LLMs through a single API key.
17. Output Key (output_key): An optional configuration field on LLMAgent that automatically saves textual or validated structured JSON response payloads directly into the session state dictionary under the declared key name.
18. ParallelAgent: A non-LLM workflow agent primitive that executes multiple sub-agents concurrently (fan-out), aggregating results asynchronously upon completion.
19. Postman MCP Generator: A developer utility provided by Postman for converting API collections directly into executable stdio MCP server packages.
20. Runner: The central orchestrator engine in ADK runtime that manages the event loop, driving interactions between user inputs, agents, tools, callbacks, and session storage.
21. SequentialAgent: A non-LLM workflow agent primitive that executes sub-agents strictly in a step-by-step linear order.
22. Session State: The dynamic key-value scratchpad dictionary associated with an active session, used by agents to store operational context, extract variables, and pass data across turns.
23. ToolContext: A specialized context object passed to before_tool and after_tool lifecycle callbacks containing tool names, input parameter dictionaries, execution response payloads, and session state references.
24. Transfer to Agent (transfer_to_agent): The default multi-agent handover mechanism in ADK where a parent agent transfers complete execution authority and context to a sub-agent.
25. VertexAISessionService: A cloud-managed session service implementation leveraging Google Cloud Platform Vertex AI infrastructure for enterprise persistent agent session management.
