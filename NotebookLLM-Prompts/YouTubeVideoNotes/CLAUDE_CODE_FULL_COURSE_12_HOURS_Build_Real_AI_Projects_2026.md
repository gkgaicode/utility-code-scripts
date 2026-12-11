Comprehensive Study Notes: Claude Code Masterclass (2026)

https://www.youtube.com/watch?v=05aY2LRIC3s&t=3989s

This document serves as an exhaustive, grounded masterclass study guide and technical reference for Claude Code, derived directly from Mayank Aggarwal's 2026 curriculum. It covers system architecture, multi-OS installation workflows, CLI slash commands, interactive permission security models, workspace memory configurations (.claude/ directories and CLAUDE.md), token economics, context rot mitigation, reusable skills, automation hooks, Model Context Protocol (MCP) integrations, sub-agents, parallel agent teams, scheduled background loops, and autonomous agentic workflows.

A. Video Overview

Executive Summary & Course Framing

The 2026 software engineering landscape is defined by an agentic divide: professionals leveraging autonomous CLI-native artificial intelligence agents to build applications and automate multi-week development workflows in hours, versus those bound to manual coding and traditional text-prompting interfaces. This course, delivered by Mayank Aggarwal—an AI educator who has trained over 100,000 professionals and led corporate training programs at Google, Swiggy, and TransUnion—provides a foundational to advanced technical breakdown of Claude Code.

Unlike superficial feature overviews, this curriculum investigates the operational internals, underlying language model mechanics, system setup across operating systems, context management strategies, and project configuration paradigms required to deploy terminal-based AI workflows effectively.

Core Learning Objectives

* Architectural Mastery: Understand the agentic perception-planning-action-evaluation loop that differentiates terminal agents from chat interfaces.
* Environment & Cross-Platform Deployment: Configure, install, and authenticate Claude Code natively across Mac OS, Linux, and Windows terminal environments.
* CLI Control & Cockpit Navigation: Master slash commands, runtime permission states, token usage diagnostics, status line customizations, and session lifecycle management.
* Workspace Memory Engineering: Design deterministic project memory structures using .claude/ folder hierarchies, CLAUDE.md instruction brains, git-ignored local overrides (CLAUDE.local.md), and modular governance rules.
* Context Budgeting & Token Economics: Quantify context window composition, identify symptoms of context rot, execute manual compaction, persist states across /clear resets using CHANGELOG.md, and optimize token spend.
* Agentic & Extension Patterns: Implement reusable skills (skill creator, skill.md), automation hooks, Model Context Protocol (MCP) tool integrations, isolated sub-agents, parallel agent teams, capability plugins, and background scheduling.
* Fullstack Execution: Build a production-grade fullstack web application (React frontend, FastAPI backend) directly from plain-English specifications using dynamic file inspection, execution loops, and automated self-correction.

Target Audience & Prerequisites

* Target Audience: Technical developers, software architects, engineering leads, product managers, and non-technical professionals seeking to automate end-to-end software development workflows.
* Prerequisites: No prior programming experience is strictly required. A foundational understanding of operating system file paths, command-line interfaces, and general software concepts is sufficient.

Course Module Structure

1. Module 1: Getting Started & Fundamentals
2. Module 2: Installation & OS Setup
3. Module 3: Slash Commands, Permissions & UI
4. Module 4: The .claude Folder & CLAUDE.md Brain
5. Module 5: Context Management & Token Budgeting
6. Module 6: Mastering Reusable Skills
7. Module 7: Automation Hooks & Background Scripts
8. Module 8: MCP (Model Context Protocol) & App Connections
9. Module 9: Isolated Sub-Agents
10. Module 10: Parallel Agent Teams
11. Module 11: Plugins & Capability Bundles
12. Module 12: Timers, Loops & Background Scheduling
13. Module 13: Fullstack Capstone Project (React + FastAPI)

Key Takeaways

Claude Code fundamentally shifts the software development paradigm from passive AI chat assistance to autonomous local agent execution. By combining Anthropic's reasoning models with shell access, local file manipulation, and iterative feedback loops, Claude Code acts as a "brain with hands"—reading workspace context, writing multi-file edits, running shell commands, parsing compiler outputs, and self-correcting errors in real time.

B. Chapter-Wise Notes

Chapter 1: Introduction to Claude Code & The Agentic Divide [00:00:00]

* Context & Operational Landscape: Industry workflows in 2026 are split by the agentic divide. Traditional developers copy-paste code snippets out of web chat windows, while agentic developers delegate end-to-end tasks to CLI tools that execute changes directly on local host environments.
* Foundational Concepts & Corporate Lineage:
  * Large Language Models (LLMs): Statistical engines trained on vast text and repository datasets to perform next-token prediction based on input context.
  * Anthropic Corporate Background: Founded by former OpenAI safety researchers to build safety-first, trustworthy AI systems. Anthropic developed the Claude family of language models as a robust alternative to OpenAI's GPT models.
  * Claude Model Hierarchy:
    * Haiku: Lightweight, ultra-fast engine optimized for minor script edits, file scanning, log checking, and context-light tasks.
    * Sonnet: Balanced engine providing high intelligence and rapid execution for everyday feature development, feature implementation, and refactoring.
    * Opus: Deep reasoning engine designed for complex system architecture, multi-file planning, structural blueprints, and difficult debugging.
  * Extended & Adaptive Thinking: Advanced internal reasoning modes where the model processes complex constraints in a dedicated tab or sub-buffer before generating final tool calls or code edits.
* The Core Differentiator (Claude Chat vs. Claude Code):
  * Claude Chat (claude.ai / Desktop App): A "brain without hands." It provides text suggestions, code blocks, and analysis, but relies entirely on the developer to manually create files, copy code, run scripts, and paste back error traces.
  * Claude Code: A "brain with hands." It operates natively within the host machine's CLI, equipped with execution tools that allow it to read local files, modify source code across directories, run bash scripts, inspect terminal outputs, and verify compilation results.
* The Agentic Loop Workflow:
  * Step 1 (Ask/Input): User provides a high-level plain-English objective or system prompt.
  * Step 2 (Think/Plan): Claude Code inspects repository files, reads system prompts and CLAUDE.md rules, and formulates an execution strategy.
  * Step 3 (Act/Execute): The agent invokes tool execution wrappers to write source files, execute bash scripts, or query external tools.
  * Step 4 (Check/Evaluate): The agent captures command exit codes and terminal output, analyzing failures to auto-remediate bugs without manual user interjection.
* Key Takeaways: Claude Code moves beyond conversational interfaces by marrying model reasoning with local terminal execution rights via an autonomous loop.

Chapter 2: Multi-OS Installation, Setup & Authentication [00:45:00]

* Context & Environment Setup: Deploying Claude Code across platforms requires setting up Node.js dependencies, establishing binary execution paths, resolving terminal privilege issues, and configuring authentication backends.
* System Requirements & Prerequisites:
  * Mac OS / Linux terminal environments (zsh, bash).
  * Windows PowerShell, Command Prompt (CMD), or Windows Terminal (recommended by Microsoft for multi-tab CLI management).
  * Node.js runtime environment (v18.0.0+ required for CLI auto-updates and native execution wrappers).
* Platform Installation Syntax:
  * Mac OS / Linux Shell Script:

curl -sSL https://claude.ai/install.sh | bash


  * Windows PowerShell Script:
iwr -useb https://claude.ai/install.ps1 | iex


  * System Verification Diagnostic:
claude doctor


* Windows Path Configuration Troubleshooting:
  * Symptom: Terminal returns 'claude' is not recognized as an internal or external command.
  * Resolution: Access Environment Variables within Windows System Properties, locate PATH under System or User variables, append the target directory containing the Claude binary, save settings, and launch a new terminal instance.
* Authentication Paradigms:
  1. Claude Subscription Account: Links directly to a Claude Pro ($20/month) or Claude Max ($100/month) plan. Subject to daily and weekly rolling session usage quotas.
  2. Anthropic Console API Key: Pay-as-you-go metering via console.anthropic.com. Users load credits ($5 minimum) and are billed precisely per input/output token consumed.
  3. Third-Party Cloud Platform: Integrates enterprise model infrastructure via Amazon Bedrock, Google Cloud Vertex AI, or local Ollama instances.
* IDE Extensions: Integrating the official anthropic.claude-code extension inside VS Code, Cursor, Anti-Gravity, or JetBrains provides embedded visual diff views, sidebars, and direct file access inside standard development environments.

Chapter 3: Slash Commands, UI Cockpit & Permission Modes [01:30:00]

* Context & Overview: Operating Claude Code effectively requires navigating CLI slash commands, monitoring token limits in real time, customizing status line UI indicators, and configuring system security models.
* Essential Slash Commands:
  * /model: Switches the active reasoning engine mid-session (Haiku, Sonnet, Opus).
  * /effort: Configures reasoning depth and thinking allocations (low, medium, high, max).
  * /cost / /usage: Displays detailed token consumption data, API cost estimations, or subscription limit percentages.
  * /context: Visualizes current RAM-like context window occupation across system tools, user messages, and model buffers.
  * /compact: Condenses active conversation history into a structured summary to reclaim context tokens.
  * /rewind (alias /checkpoint): Reverts both conversation context and local file system edits back to a specified prior state.
  * /fork: Branches the active chat session into an isolated experimental line.
  * /rename: Applies custom session titles for organizational tracking.
  * /init: Generates a baseline CLAUDE.md template by inspecting workspace files (should be audited manually to prevent bloated instructions).
  * /status: Configures and customizes the terminal status line UI (e.g., adding model indicators, diamond symbols, and live context load bars).
  * /exit / /clear / /resume: Lifecycle controls to terminate sessions, wipe working memory, or reload historical sessions.
  * /fast: Enables high-speed output mode for Opus models.
  * btw: Interrogates the agent off-the-record without injecting queries into the main context window.
* Permission Modes & Guardrails:
  * Standard / Ask Before Edits: Requires explicit interactive user approval for every file modification or terminal script execution.
  * Edit Automatically / Accept Edits: Automatically approves file edits while prompting for bash command execution.
  * Plan Mode: Locks the workspace into a read-only state, enabling codebase exploration and architectural blueprinting without making changes.
  * Auto Mode: Employs background safety classifiers to run standard operations autonomously while prompting only for high-risk actions.
  * Bypass Permission (--dangerously-skip-permissions): Disables all confirmation dialogs. Recommended strictly for ephemeral container sandboxes (e.g., Docker) or virtual machines.

Chapter 4: Workspace Architecture & The CLAUDE.md Brain [02:45:00]

* Context & Overview: Standardizing project knowledge across development teams is achieved via .claude/ directories, root CLAUDE.md files, uncommitted local overrides, and specialized rule modules.
* Hierarchy & Precedence Rules:
  * Priority 1 (Local Overrides): .claude/CLAUDE.local.md (uncommitted local developer configurations; takes highest precedence).
  * Priority 2 (Project Core): .claude/CLAUDE.md or root CLAUDE.md (version-controlled project guidelines shared by the team).
  * Priority 3 (User Global): ~/.claude/CLAUDE.md (cross-project personal developer configurations).
  * Priority 4 (Organization Policy): System-level corporate policies enforced across enterprise accounts.
* HumanLayer Research & Token Economics:
  * Empirical research shows LLMs experience severe degradation in instruction compliance beyond 150–200 active system rules.
  * Claude Code's native system prompt consumes ~50–70 instructions; remaining instruction headroom for CLAUDE.md is strictly ~100–120 rules.
  * Conciseness Rule: Focus files containing 50–60 lines outperform bloated 400-line instruction sets due to primacy and recency bias.
* Anatomy of an Effective CLAUDE.md:
  * Project Overview: Concise description of stack components, database dependencies, and architectural patterns.
  * Build & Test Commands: Standardized syntax for linting, testing, and building.
  * Code Style Guidelines: Enforced naming patterns (camelCase, snake_case, kebab-case) and formatting standards.
  * Verification Criteria: Steps required to confirm feature completion prior to exiting tasks.
  * Human Notes: Comments wrapped in <!-- human note --> syntax, which are stripped before sending the system prompt to avoid wasting context tokens.
* Modular Rule Decomposition:
  * Decompose large rule sets into dedicated markdown files within .claude/rules/ (e.g., .claude/rules/code-style.md, .claude/rules/testing.md, .claude/rules/security.md).

Chapter 5: Context Management, Token Budgeting & Rot Prevention [04:00:00]

* Context Window Limits: Standard 200,000-token active CLI window limit across Haiku, Sonnet, and Opus models.
* Context Window Components: System Prompt (~6.2k tokens), System Tools (~21.7k tokens), User Messages, Custom Skills, MCP Tool Schemas, and the Free Buffer.
* Symptoms of Context Rot: Agent ignoring CLAUDE.md instructions, repeating completed command sequences, generating generic outputs, or introducing bugs into stable functions.
* Optimization & Mitigation Strategies:
  * Execute /compact periodically during extended coding tasks.
  * Maintain a persistent project log (CHANGELOG.md) on disk to allow safe context wipes via /clear without losing architectural progress.
  * Disable unused MCP servers to instantly reclaim overhead (e.g., saving ~14,000 tokens).
  * Leverage extended thinking (runs in a separate buffer without polluting main history).
  * Pinpoint specific target files and line numbers in user prompts rather than issuing broad repository-wide requests.

Chapter 6: Mastering Reusable Skills [05:15:00]

* Context & Overview: Skills transform repetitive multi-step development workflows into custom, invocable slash commands. They provide structured playbooks stored inside .claude/skills/.
* Skill Structure & Anatomy:
  * Stored as directory bundles: .claude/skills/<skill-name>/skill.md alongside optional template or helper scripts.
  * Uses frontmatter header definitions to specify description, invocation triggers, and required arguments.
  * Acts as on-demand execution guides that are loaded into active context only when explicitly invoked, preventing system prompt bloat.
* Implementation Workflow:
  * Using skill creator: Instructing Claude Code to formalize a successful multi-step workflow into a skill directory automatically.
  * Manual Definition: Creating .claude/skills/code-review/skill.md to enforce custom architectural audits or security scans via a single CLI command like /code-review.
* Advantages & Trade-Offs:
  * Advantages: Zero system prompt token overhead until executed; enforces repeatable organizational processes across team members.
  * Trade-Offs: Poorly written skills with ambiguous triggers can invoke accidentally or introduce conflicting steps.

Chapter 7: Automation Hooks & Background Scripts [06:15:00]

* Context & Overview: Hooks execute non-interactive background scripts automatically on specific agent lifecycle events (e.g., before file writes, after tool execution, or upon session entry).
* Core Mechanics & Zero-Token Execution:
  * Hooks run directly on the host shell without calling the LLM or consuming context tokens.
  * Configured inside .claude/settings.json or .claude/hooks/.
  * Common Use Cases: Automatic code formatting (e.g., running Prettier or Black after every edit), security guardrails (blocking access to production secrets), automated test execution, and local compliance logging.
* Workflow Integration:
  * Pre-Tool Hooks: Intercept bash execution or file modifications to sanitize arguments or block forbidden operations.
  * Post-Tool Hooks: Automatically run linters or test suites after Claude Code completes a file modification, feeding exit codes back into the agentic loop.
* Key Takeaways: Hooks provide deterministic, zero-token guardrails that ensure code style and security compliance without relying on LLM prompt adherence.

Chapter 8: MCP (Model Context Protocol) & App Connections [07:15:00]

* Context & Overview: Model Context Protocol (MCP) is an open standard that connects Claude Code to external tools, software platforms, web APIs, local databases, and enterprise applications.
* Architecture & System Connections:
  * MCP servers expose structured tools and resources to Claude Code via standard JSON-RPC interfaces.
  * Connections include GitHub (pull request management), Slack/Telegram (team notifications), live web search engines, browser automation tools (Puppeteer/Playwright), and local PostgreSQL/MySQL databases.
  * Configured inside .claude/mcp.json or global user configurations (~/.claude/mcp.json).
* Context Management & Overhead Warning:
  * Every active MCP server injects its tool definitions and JSON schemas directly into Claude Code's active system prompt.
  * Loading multiple complex MCP servers can consume 14,000 to 30,000+ tokens of context before a user sends a single message.
  * Mitigation: Unused MCP servers should be disabled when not actively needed to immediately reclaim context capacity.

Chapter 9: Isolated Sub-Agents [08:15:00]

* Context & Overview: Sub-agents are specialized, isolated instances of Claude Code spun up to perform specific, bounded tasks without cluttering the primary developer session's context window.
* Operational Paradigm:
  * Main Agent delegates a discrete task (e.g., log parsing, dependency audit, unit test writing) to a sub-agent defined in .claude/agents/.
  * Sub-agents operate in a separate context environment, execute their designated task, write output files, and return a concise summary back to the main agent.
  * Sub-agents can be configured to use cheaper, faster models (such as Haiku) for context-heavy scanning tasks, saving money and preserving Sonnet/Opus context for the main thread.
* Advantages & Trade-Offs:
  * Advantages: Prevents main session context degradation; optimizes billing by routing lightweight tasks to low-cost models; maintains clean task isolation.
  * Trade-Offs: Overhead in spawning sub-processes; requires precise prompt boundary definitions to avoid incomplete task execution.

Chapter 10: Parallel Agent Teams [09:15:00]

* Context & Overview: Parallel agent teams involve running multiple concurrent instances of Claude Code on a single shared repository or codebase.
* Coordination & Synchronization Mechanics:
  * Multiple CLI terminal instances operate simultaneously, coordinated via Git branches, file locking mechanisms, or shared .claude/ state files.
  * Example Workflow: Agent 1 refactors backend FastAPI routes, Agent 2 constructs React UI components, and Agent 3 continuously runs unit tests in the background.
  * Prevents race conditions and merge conflicts by establishing clear directory or file ownership bounds in CLAUDE.md.
* Key Takeaways: Parallel agent teams scale throughput across large codebases, enabling multi-feature development loops that run simultaneously without manual intervention.

Chapter 11: Plugins & Capability Bundles [10:00:00]

* Context & Overview: Plugins are pre-packaged capability bundles that extend Claude Code with specialized toolsets, pre-built skills, hooks, and language support via single CLI installation commands.
* Plugin Management & Distribution:
  * Installed via CLI commands (e.g., installing LSP language plugins for type checking and inline error inspection).
  * Bundles include domain-specific workflows (such as cloud infrastructure management, security auditing, or database ORM generators).
* Practical Application:
  * LSP (Language Server Protocol) plugin integration allows Claude Code to access native compiler diagnostics, go-to-definition tracking, and real-time type checking directly within the CLI loop.

Chapter 12: Timers, Loops & Background Scheduling [10:45:00]

* Context & Overview: Automating Claude Code to execute recurring maintenance tasks, monitor server health, or run test suites on background timers without active human supervision.
* Execution Workflow & Autonomous Scheduling:
  * Using cron jobs, systemd timers, or daemonized background loops to launch headless Claude Code instances (claude --dangerously-skip-permissions -p "run nightly regression test suite").
  * Operates autonomously even when host hardware terminal sessions are detached or closed.
  * Session outputs, test logs, and automated git commits are persisted to disk and reported via MCP notification integrations (e.g., Slack or email).
* Safety Warnings: Background scheduled loops running in automated modes must be sandboxed inside isolated Docker containers or virtual machines to prevent unintended system modifications.

Chapter 13: Fullstack Capstone Project (React + FastAPI) [11:15:00]

* Context & Overview: End-to-end live demonstration building a production-grade fullstack Job Application Tracker and Kanban Board application from a plain-English specification document.
* System Architecture & Stack:
  * Frontend: React with TypeScript, Vite, Tailwind CSS, and drag-and-drop state management.
  * Backend: FastAPI (Python) with Pydantic schemas and local database persistence (SQLite / Prisma).
* Step-by-Step Execution Workflow:
  1. Specification & Planning: User provides plain-English spec. Claude Code enters Plan Mode using Opus, scans directory, writes .claude/CLAUDE.md, and drafts step-by-step implementation roadmap.
  2. Environment Setup: Claude Code initializes project structure, generates package.json and requirements.txt, and runs package installation scripts (npm install, pip install).
  3. Backend API Development: Claude Code writes FastAPI endpoints for task creation, status updates, salary tracking, and filtering.
  4. Frontend Component Assembly: Generates React UI layouts, drag-and-drop Kanban columns, modal forms, and local storage bindings.
  5. Iterative Refinement & Auto-Remediation: User provides feedback ("Fix column layout overflow", "Add dark mode toggle"). Claude Code inspects browser diffs, fixes component state bugs, runs test suites, and verifies compilation exit codes autonomously.
* Key Takeaways: Demonstrates the integration of all 12 prior modules—combining workspace memory, slash command controls, permission boundaries, context budgeting, skills, and execution loops into a single cohesive engineering workflow.

C. Conceptual and Technical Deep Dive

1. The Agentic Loop Mechanics

The agentic loop represents the foundational operational paradigm of Claude Code. Unlike conventional chat-based artificial intelligence tools that return text responses to a prompt, Claude Code implements an autonomous perception-planning-action-evaluation cycle:

1. Perception: Claude Code inspects the repository state, reads CLAUDE.md, scans terminal environment variables, and evaluates user directives.
2. Planning: The model generates an internal execution path, evaluating tool dependencies, potential side effects, and file modification boundaries.
3. Action Execution: Claude Code calls terminal tools (Bash, File Write, File Edit, Directory List, Grep Search).
4. Evaluation & Verification: The loop processes tool output (success metrics, stack traces, compiler errors). If an error occurs, the loop feeds the error trace back into the planning phase to attempt automated remediation without user intervention.

       +-------------------------------------------------------+
       |                  1. Perception Phase                  |
       |  - Read Repository State    - Parse CLAUDE.md Rules   |
       |  - Read Terminal Context    - Evaluate User Inputs    |
       +---------------------------+---------------------------+
                                   |
                                   v
       +-------------------------------------------------------+
       |                   2. Planning Phase                   |
       |  - Generate Execution Path  - Select Required Tools   |
       |  - Assess File Boundaries   - Evaluate Risks          |
       +---------------------------+---------------------------+
                                   |
                                   v
       +-------------------------------------------------------+
       |               3. Action Execution Phase               |
       |  - Run Bash Commands        - Write Source Files      |
       |  - Execute Diffs            - Directory Search        |
       +---------------------------+---------------------------+
                                   |
                                   v
       +-------------------------------------------------------+
       |            4. Evaluation & Verification Phase         |
       |  - Inspect Exit Codes       - Analyze Stack Traces    |
       |  - Verify Compilation       - Self-Correct on Failure |
       +---------------------------+---------------------------+
                                   |
                                   +---> (Loop retries automatically on error)


2. Token Budget Economics & Context Window Architecture

Token allocation within Claude Code is governed by strict system allocations. Within the standard 200,000-token context window, allocation follows a structured hierarchy:

* System Instructions: ~6,000 to 6,200 tokens reserved for core CLI agent directives.
* Tool Definitions & Schema: ~21,000 to 22,000 tokens allocated for native tools (file system access, bash execution wrappers, diff tools).
* Project Context (CLAUDE.md & Rules): Variable allocation dependent on file length (target: <2,000 tokens / 50–60 lines).
* Active Conversation History: Dynamic buffer containing user messages, assistant responses, executed tool calls, and command outputs.
* Auto-Compaction Buffer: ~33,000 tokens reserved to perform context condensation when limits are approached.

+-------------------------------------------------------------------+
| Total Context Window (200,000 Tokens)                             |
+-------------------+--------------------+--------------------------+
| System Prompt     | System Tools       | Active Workspace Buffer  |
| (~6.2k Tokens)    | (~21.7k Tokens)    | & Conversation History   |
+-------------------+--------------------+--------------------------+
| Project Rules     | Dynamic MCP Schema | Auto-Compact Buffer      |
| (`CLAUDE.md`)     | (Variable)         | (~33k Tokens)            |
+-------------------+--------------------+--------------------------+


3. Permission System Architecture & Command Gating

Safety controls operate via a multi-tiered filter system that intercepts execution commands prior to terminal submission:

* Deny-List Precedence: Commands specified in .claude/settings.json under permissions.denied (e.g., rm -rf, force push commands) are permanently blocked regardless of runtime permission flags.
* Allow-List Auto-Approval: Commands explicitly listed under permissions.allowed bypass interactive user prompts.
* Classification Engine: Evaluates risky file patterns (such as modification of hidden .env files or system binaries) and dynamically forces standard prompt dialogs even in automated execution modes.

D. Tools and Resources

Product / Tool	Purpose & Primary Features	Pricing / Access Model	Use Cases & Command Access
Claude Code	CLI-based autonomous AI software engineering agent	Pro ($20/mo), Max ($100/mo), or Pay-as-you-go API	File read/write, bash execution, context management; command claude
Anthropic Console	Developer platform for managing API keys and usage credits	Pay-as-you-go per million tokens ($5 min loading)	API key generation, usage tracking; console.anthropic.com
Claude Desktop	Desktop GUI wrapper for Claude models	Free tier / Included with Pro or Max plans	GUI interaction, screen capture analysis; claude.ai/download
Node.js	Server-side JavaScript runtime environment	Open Source / Free	CLI dependency for auto-updates and native runners; nodejs.org
VS Code Extension	Official extension (anthropic.claude-code)	Free extension	Visual diffs, embedded terminal agent execution, sidebar control
Windows Terminal	Multi-tab terminal application for Windows	Free (Microsoft Store)	Environment execution for PowerShell, CMD, WSL; aka.ms/windowsterminal
ReportLab	Python PDF generation library	Open Source / Free	Used in agentic loop demonstrations to build dynamic PDFs; pip install reportlab
FastAPI	High-performance Python web framework for APIs	Open Source / Free	Backend framework specified for course capstone project; pip install fastapi
React	Frontend UI component library	Open Source / Free	Single-page UI framework used in capstone job tracker; vite / create-react-app

E. Examples and Case Studies

1. Simple Script Generation & Self-Execution

* Problem Statement: Generate and test a Python script (greet.py) that prompts for a user name, prints a customized welcome message, and verifies error-free execution.
* Demonstrated Steps:
  1. User issues prompt: Look at what's currently in this folder and create a python script called greet.py that asks the user for their name and prints "Hello [name], welcome to Claude Code". After creating it, run it.
  2. Claude Code invokes Directory List and writes greet.py.
  3. Claude Code requests user permission to run python3 greet.py in the terminal.
  4. Execution output is evaluated directly within the terminal loop.
* Outcome: Fully functional python script created, executed, and validated in under 5 seconds with zero manual code copy-pasting.

2. Mathematical Property Evaluator (number_facts.py)

* Problem Statement: Build a Python CLI utility that evaluates an input integer to determine if it is a prime number, a perfect square, and a Fibonacci number, handling missing command-line arguments gracefully.
* Demonstrated Steps:
  1. Directive issued requesting argument processing, mathematical validation, and error messaging.
  2. Claude Code generates algorithm logic for primality, square root checking, and Fibonacci validation.
  3. Test Run 1: Claude Code runs python3 number_facts.py 144 -> Returns positive results for perfect square (12^2) and Fibonacci number.
  4. Test Run 2: Claude Code runs python3 number_facts.py without arguments -> Captures error state and validates that a helpful error message is displayed.
* Outcome: Complete mathematical utility written, tested under valid inputs, and verified against boundary edge cases.

3. ReportLab PDF Generation within the Agentic Loop

* Problem Statement: Generate a formatted PDF document explaining bubble sort directly from the CLI without manual document creation tools.
* Demonstrated Steps:
  1. User requests: Generate a quick small PDF explaining bubble sort.
  2. Claude Code enters Plan Mode, identifies missing dependencies, and runs pip install reportlab.
  3. Claude Code writes a Python script utilizing reportlab.lib to define document layouts, tables, and visual styling.
  4. Executes script locally, captures exit code, verifies PDF generation, and presents the output path to the user.
* Outcome: Dynamic PDF generated autonomously within 10 seconds via multi-step tool execution.

4. Dynamic Local Host Kanban Board & Job Tracker

* Problem Statement: Construct a single-page task manager and fullstack job application tracker with drag-and-drop capability, persistent local storage, and dark/light theme options.
* Demonstrated Steps:
  1. Initialization: User issues plain-English architectural spec.
  2. Planning Mode: Claude Code scans directory, creates .claude/CLAUDE.md, and drafts step-by-step implementation plan.
  3. Package Setup: Generates package.json, installs dependencies (npm install), sets up TypeScript and Vite configuration.
  4. Component Development: Writes React UI layout, CSS styles, state management scripts, and local database bindings.
  5. Live Refinement: User provides browser feedback ("Add drag and drop functionality", "Fix dark mode rendering"). Claude Code applies precise targeted diffs.
* Lessons Learned: Initial broad requests lead to massive file scans; pinpointing specific files and line numbers drastically reduces token usage and prevents compilation regressions.

F. Facts and Comparisons

1. Claude Model Family Specifications & Pricing

Model Family	Speed & Reasoning Capability	Input / Output Pricing (per 1M)	Primary Use Cases
Claude 3.5 / 4.5 Haiku	Ultra Fast / Standard Reasoning	$1.00 Input / $1.15 Output	Quick edits, bug scanning, simple scripts, log checking
Claude 3.6 / 4.6 Sonnet	Balanced Speed / High Reasoning	$3.00 Input / $15.00 Output	Everyday development, main feature implementation, refactoring
Claude 3 / 4.6 / 4.7 Opus	Deep Speed / Maximum Reasoning	Variable API Tier (Premium)	System architecture, structural planning, complex debugging

2. Permission Modes & Security Matrix

Permission Mode	Access Rights & Execution Behavior	Recommended Environment	Prompt Fatigue & Security Risk
Standard (Ask Edits)	Prompts for all file edits and bash commands	Initial exploration / Unknown repos	High Fatigue / High Security
Accept Edits (Auto)	Auto-approves file edits; prompts for bash	Active daily feature development	Low Fatigue / Moderate Security
Plan Mode	Read-only access; file editing blocked	Architectural planning & codebase audits	Zero Fatigue / Maximum Security
Auto Mode	Background safety checks filter execution	Trusted enterprise repositories	Minimal Fatigue / Balanced Security
Bypass Permission	Auto-approves all edits and terminal commands	Sandboxed Docker containers / VMs	Zero Fatigue / Extreme Security Risk

3. Workspace Configuration Hierarchy & Scope

Configuration File	File Location & Git Tracking	Scope & Precedence	Primary Technical Purpose
CLAUDE.local.md	.claude/CLAUDE.local.md (Git-ignored)	Highest Project Precedence	Machine-specific developer settings, paths, private overrides
CLAUDE.md	Root or .claude/CLAUDE.md (Tracked)	Standard Team Project Scope	Shared architectural rules, build commands, coding standards
User Global CLAUDE.md	~/.claude/CLAUDE.md (Not tracked)	Cross-Project Personal Scope	Developer personal preferences and coding habits across repos
settings.json	.claude/settings.json (Tracked)	Project Security & Hooks Scope	Explicit command permissions, allowlists, denylists, hooks

G. Practical Implementation

1. Step-by-Step Environment Setup Workflow

1. Verify Node.js Installation:

node -v


Ensure runtime returns v18.0.0 or higher.

1. Execute Installation Script:
  * Mac OS / Linux:

curl -sSL https://claude.ai/install.sh | bash


  * Windows PowerShell:
iwr -useb https://claude.ai/install.ps1 | iex


1. Run System Diagnostics:

claude doctor


1. Authenticate Account:
  * Launch Claude Code in terminal:

claude


  * Select login method: Claude Account with Subscription (Pro/Max) or enter Anthropic Console API Key.
  * Complete browser authorization prompt.
1. Initialize Workspace Configuration:
  * Navigate to target project directory:

cd /path/to/project


  * Create project structure and configuration files:
mkdir -p .claude/rules .claude/skills .claude/agents
touch .claude/CLAUDE.md .claude/settings.json


2. Hardening Security via .claude/settings.json

To prevent accidental command execution or data loss, configure strict permission bounds inside .claude/settings.json:

{
  "permissions": {
    "allow": [
      "npm test",
      "npm run build",
      "git status"
    ],
    "deny": [
      "rm -rf *",
      "git push --force",
      "drop database"
    ]
  }
}


3. Structuring a Concise .claude/CLAUDE.md

Write clear, high-priority project instructions into .claude/CLAUDE.md:

# Project Conventions & Core Commands

## Build & Test Commands
- Build: `npm run build`
- Test: `npm test`
- Lint: `npm run lint`

## Code Conventions
- Formatting: Use camelCase for variables/functions, PascalCase for React components.
- Python: Follow PEP 8 guidelines; enforce snake_case.
- Documentation: Include JSDoc or Python docstrings on all exported functions.

## Hard Guardrails
- Never commit credentials or API keys directly to code.
- Always write or update corresponding unit tests after modifying components.
- Format changes using `npm run format` prior to completing tasks.


4. Customizing Terminal Status UI & Context Bar

Customize the CLI terminal status line to display active reasoning models and context window consumption:

/status


Prompt directive to update status UI:

"Update my status line to display a diamond symbol, active model indicator, and a live context load bar."

H. Instructor Insights

* The Gym Membership Mental Model: Instructor Mayank Aggarwal compares a Claude Pro/Max subscription to a flat-rate gym membership (fixed daily access limits), whereas the Anthropic Console API key is like a pay-per-visit model. Beginners should start with API loading ($5 credit) or Pro subscriptions to avoid unexpected usage caps.
* Avoid Prompt Fatigue: Do not leave Claude Code in Standard Permission Mode on large projects. Prompting "Yes" for every minor file write causes fatigue and slows down execution. Use Accept Edits mode alongside a strict .claude/settings.json denylist.
* Treat CLAUDE.md as Technical Debt: Aggarwal warns against bloated CLAUDE.md files. A 400-line instruction file degrades model adherence due to recency/primacy bias. Regularly prune solved edge-case rules and maintain a file size under 60–100 lines.
* Never Terminate Sessions Abruptly: Closing terminal windows mid-execution can leave partial writes or lock files. Always issue the /exit command to ensure session states, checkpoints, and changelogs are written cleanly to disk.
* Pinpoint Edits to Save Costs: When fixing bugs, pass specific file names and line numbers to Claude Code rather than issuing broad instructions like "Fix errors in the project." Broad directives force full repository file scans, rapidly exhausting token quotas.

I. Quick Revision

* Claude Code Identity: CLI-native agent equipped with "hands" (file system and bash command execution tools).
* Core Loop: Ask -> Think/Plan -> Act (Execute Tools) -> Evaluate Output -> Self-Correct.
* Model Selection Rule of Thumb:
  * Opus: Architectural planning, initial project blueprints, complex bug hunting.
  * Sonnet: Daily feature development, code writing, refactoring.
  * Haiku: Fast linting, minor code edits, log scanning, context-light tasks.
* Diagnostic Command: Run claude doctor to diagnose environment, path, and Node.js installation issues.
* Key Navigation Shortcuts: Press Shift + Tab in CLI to toggle between Ask Edits, Edit Automatically, and Plan Mode.
* Configuration Precedence: .claude/CLAUDE.local.md > .claude/CLAUDE.md > ~/.claude/CLAUDE.md > Global Admin Settings.
* Token Capacity: 200,000 tokens active CLI context window across Haiku, Sonnet, and Opus models.
* Context Management Controls:
  * /compact: Condenses conversation history into a structured summary.
  * /clear: Resets context window for a clean task slate (use CHANGELOG.md to persist progress across wipes).
  * /rewind: Reverts conversation history and file changes to a prior state.
  * btw: Queries Claude without polluting conversation history.
  * Disabling unused MCP servers instantly reclaims up to 14,000+ context tokens.
* Human Note Syntax: Use <!-- human note --> comments in CLAUDE.md to keep internal developer notes from consuming token context.

J. Quiz and Answer Key

Questions

1. What is the fundamental operational difference between Claude Chat (claude.ai) and Claude Code?
2. Explain the four steps of the Claude Code Agentic Loop.
3. How do you resolve the 'claude' is not recognized as an internal or external command error on Windows?
4. What are the three primary authentication methods supported by Claude Code?
5. What occurs when you execute the /compact command during an active session?
6. Describe the difference between .claude/CLAUDE.md and .claude/CLAUDE.local.md.
7. What key finding from the HumanLayer research dictates the optimal length of a CLAUDE.md file?
8. How does Plan Mode protect a codebase during initial feature exploration?
9. Why does turning on Extended Thinking often preserve the primary context window buffer?
10. What is the purpose of adding a CHANGELOG.md rule to your project workflow?

Answer Key

1. What is the fundamental operational difference between Claude Chat (claude.ai) and Claude Code?
Answer: Claude Chat is a passive text generator ("brain without hands") requiring manual copying of code, whereas Claude Code is a CLI agent ("brain with hands") capable of directly reading, writing, editing files, and executing terminal commands.
2. Explain the four steps of the Claude Code Agentic Loop.
Answer: The loop consists of Ask/Input (receiving user directives), Think/Plan (inspecting environment and planning tool use), Act/Execute (running bash commands or writing files), and Check/Evaluate (parsing command outputs to verify success or trigger self-correction).
3. How do you resolve the 'claude' is not recognized as an internal or external command error on Windows?
Answer: This error is fixed by opening Windows System Properties, navigating to Environment Variables, selecting the user/system PATH variable, and adding the directory path where the Claude Code binary was installed before restarting the terminal.
4. What are the three primary authentication methods supported by Claude Code?
Answer: Claude Code supports authentication via a Claude Subscription Account (Pro or Max plans), an Anthropic Console API key (pay-as-you-go credit model), or a Third-Party Cloud Platform integration (such as AWS Bedrock, Google Vertex AI, or local Ollama).
5. What occurs when you execute the /compact command during an active session?
Answer: Executing /compact summarizes the active conversation history into a condensed structured memory block, clearing detailed past messages to free up token capacity within the 200k context window.
6. Describe the difference between .claude/CLAUDE.md and .claude/CLAUDE.local.md.
Answer: .claude/CLAUDE.md contains shared team instructions tracked in Git, while .claude/CLAUDE.local.md contains machine-specific developer overrides that are git-ignored and take higher precedence over the standard project file.
7. What key finding from the HumanLayer research dictates the optimal length of a CLAUDE.md file?
Answer: Research indicates that LLMs reliably adhere to only 150–200 instructions total. Since system prompts consume ~50–70 instructions, CLAUDE.md must stay under 50–100 lines to prevent instruction degradation and context rot.
8. How does Plan Mode protect a codebase during initial feature exploration?
Answer: Plan Mode sets file editing and execution permissions to read-only, allowing Claude Code to analyze repository architecture and output execution blueprints without accidentally altering source files or running destructive scripts.
9. Why does turning on Extended Thinking often preserve the primary context window buffer?
Answer: Extended Thinking performs complex step-by-step reasoning within a separate processing tab rather than appending intermediate thought trails directly into the main conversation history, keeping context unpolluted.
10. What is the purpose of adding a CHANGELOG.md rule to your project workflow?
Answer: Instructing Claude Code to maintain a CHANGELOG.md file ensures that project state and recent decisions are logged to disk, allowing developers to run /clear and resume work in a fresh context window without losing project history.

K. Essay Questions

1. Compare and contrast the token economics of running Claude Code using a flat-rate Claude Pro subscription versus an Anthropic Console API key. Analyze how session compaction and context degradation impact cost efficiency in both billing models.
2. Evaluate the architectural trade-offs between maintaining a single centralized CLAUDE.md file versus decomposing project guidelines into a modular .claude/rules/ directory structure. Discuss how this decision affects LLM primacy and recency bias.
3. Analyze the security implications of utilizing Auto Mode or Bypass Permission Mode in enterprise software repositories. Formulate a risk mitigation strategy using .claude/settings.json denylists and Docker containerization.
4. Explain the phenomenon of "context rot" in long agentic development sessions. Propose an operational workflow incorporating /compact, /rewind, btw, and CHANGELOG.md updates to sustain high code generation accuracy over multi-day projects.
5. Discuss how the integration of Model Context Protocol (MCP) servers transforms Claude Code from a local terminal tool into an enterprise orchestrator. Evaluate potential token overhead risks associated with loading multiple external MCP tool schemas simultaneously.

L. Comprehensive Glossary

* Agentic Loop: The autonomous circular operational flow (Ask -> Think -> Act -> Check) executed by Claude Code to plan, run commands, evaluate results, and self-correct without step-by-step human intervention.
* Anthropic: The AI safety and research company founded by former OpenAI researchers that built the Claude model family and Claude Code CLI agent.
* Auto Mode: An operational permission setting in Claude Code that uses automated background safety checks to run benign operations autonomously while prompting the user only for risky system actions.
* Automation Hooks: Event-driven background scripts configured in .claude/settings.json that execute deterministically on host shells (zero token overhead) during agent lifecycle events.
* Bypass Permission Mode: A permission flag (--dangerously-skip-permissions) that disables all interactive CLI confirmation prompts, allowing unrestricted file write and bash command execution; intended exclusively for sandboxed environments.
* Claude Code: Anthropic’s official CLI-native AI software engineering agent that integrates large language intelligence with local file system and shell execution capabilities.
* CLAUDE.md: The primary project memory file located in a repository root or .claude/ folder that supplies persistent guidelines, commands, coding standards, and architectural rules to Claude Code at the start of every session.
* claude doctor: A diagnostic command run in the terminal to verify Claude Code installation integrity, shell permissions, PATH environment variable bindings, and Node.js dependencies.
* CLAUDE.local.md: A git-ignored local workspace file used to store machine-specific overrides and personal developer environment settings without committing them to team source control.
* Context Rot: The gradual degradation of AI output quality, instruction compliance, and coding accuracy that occurs as the context window fills with lengthy conversation history and command outputs.
* Context Window: The RAM-like token buffer (200,000 tokens for CLI instances of Claude models) holding system prompts, tool schemas, project rules, and active session chat history.
* Extended Thinking: An internal reasoning capability in select Claude models allowing deep analysis and debugging to take place prior to emitting a final response, executed in a separate buffer to preserve main chat context.
* Haiku: The fastest, lightweight, and most cost-effective model family within Anthropic's Claude series; ideal for minor scripts, file scanning, log checking, and context-light tasks.
* MCP (Model Context Protocol): An open standard enabling Claude Code to connect securely to external services, web search engines, local databases, APIs, and applications like GitHub, Slack, and Telegram.
* Node.js: A server-side JavaScript execution environment required on the host system to run native Claude Code installation packages and automatic background updates.
* Opus: Anthropic's most powerful language model family, offering deep analytical reasoning and architectural planning capabilities for complex systems and difficult debugging tasks.
* Parallel Agent Teams: Coordinated deployment of multiple concurrent Claude Code instances operating on a single repository using branch isolation and file boundary locking.
* Plan Mode: A read-only operational mode in Claude Code designed to explore codebases, analyze dependencies, and generate step-by-step implementation plans without modifying files or running destructive commands.
* Plugins: Pre-packaged capability bundles installed via CLI commands that extend Claude Code with language server capabilities (LSP), domain workflows, and specialized tools.
* Reusable Skills: Custom, invocable slash commands defined in .claude/skills/<name>/skill.md that encapsulate repetitive workflows and load into context only when triggered.
* Slash Commands: CLI control directives beginning with a forward slash (such as /model, /compact, /cost, /rewind, /status, /init) that configure session properties, manage context, or alter settings without consuming LLM token context.
* Sonnet: Anthropic's balanced model family offering a mix of high intelligence, strong coding capabilities, and execution speed; serves as the default engine for general feature development in Claude Code.
* Sub-Agents: Isolated worker instances defined in .claude/agents/ that execute discrete sub-tasks in separate context buffers using targeted models before returning summaries to the main agent.
* Token: The basic unit of text processing used by language models, roughly equivalent to 3/4 of a word (75 words ≈ 100 tokens), serving as the baseline metric for context limits and billing calculations.
* Windows Terminal: A multi-tabbed terminal application developed by Microsoft for Windows 10/11, providing native support for PowerShell, Command Prompt, and Linux sub-shells required to run Claude Code smoothly.
