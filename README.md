# AI Agent Architectures: Deep Research Report

This repository breaks down the core paradigms, architectures, and strategies for building effective AI agents that hallucinate less and perform reliably. 

## The Two Paradigms: Workflows vs. Autonomous Agents
* **Workflows:** LLMs and tools are orchestrated through predefined code paths. These are deterministic, auditable, and cheaper.
* **Agents:** LLMs dynamically direct their own processes and tool usage. These are flexible but harder to control.

---

## The 7 Core Architectures

### 1. Single-Threaded ReAct Agent Loop (★★★★★ Reliability)
* This is the gold standard for coding agents and is used by Claude Code and Codex CLI.
* A single agent operates in an iterative loop of **Thought → Action → Observation** until the task is complete.
* It minimizes hallucinations because all observed feedback is immediately incorporated into the next reasoning step.

### 2. ReAct + Reflection (Reflexion Pattern) (★★★★★ Accuracy)
* This is the highest accuracy architecture, adding a self-critique layer to the ReAct loop.
* It extends ReAct through five phases: reasoning, acting, observing results, reflecting on what worked or failed, and repeating with learned improvements.
* Role separation forces the agent to evaluate rather than defend its first answer, reducing confirmation bias.

### 3. Prompt Chaining Workflow (★★★★★ Control)
* This is the simplest reliable architecture, utilizing sequential steps with validation gates.
* It decomposes a complex task into a sequence of steps, where each LLM call processes the output of the previous one.
* Validation gates catch errors at each step, making it incredibly easy to debug.

### 4. Orchestrator–Workers (★★★★ Flexibility)
* A central LLM dynamically breaks down tasks, delegates to worker LLMs, and synthesizes the results.
* The orchestrator provides oversight and can verify worker outputs.
* Specialization means each worker sees only the narrow context it needs, reducing the chance of errors.

### 5. Routing Pattern (★★★★ Efficiency)
* This architecture classifies input and directs it to specialized handlers.
* A classifier LLM analyzes the incoming request and routes it to the most appropriate specialized agent or workflow.
* It is cheaper and faster than sending everything to the most powerful model.

### 6. Parallelization (Voting & Sectioning) (★★★★ Consensus)
* Multiple LLMs work simultaneously and their outputs are aggregated.
* Voting involves running the same task multiple times and letting the most common answer win.
* Multi-agent verification reduced factual hallucinations by 71% in cross-model studies.

### 7. Hierarchical Multi-Agent with Shared RAG (★★★★ Scale)
* This is the most sophisticated architecture, combining hierarchy, loops, parallel agents, and shared knowledge.
* A planning agent decomposes goals, middle-level agents manage sub-problems, and worker agents execute specific tasks.
* All agents share access to a RAG (Retrieval-Augmented Generation) knowledge base that grounds their reasoning in verified data.

---

## Anti-Hallucination Strategies
Regardless of architecture, the most effective hallucination-reduction strategies are:

* **RAG (Retrieval-Augmented Generation):** Grounds responses in retrieved, verified data.
* **Multi-Agent Verification:** Achieves statistical consensus to cancel out individual hallucinations.
* **Reflection/Self-Critique:** Uses a dedicated critique pass after generation to check facts, constraints, and logic.
* **Tool Grounding:** Forces the agent to verify claims by calling external tools like search or a database.

## The Role of MCP (Model Context Protocol)
MCP is the industry standard for agent-tool communication. Adopted by Anthropic, OpenAI, Google, Microsoft, and major IDE vendors, it provides a universal interface for reading files, executing functions, and handling contextual prompts. 

In multi-agent architectures, MCP's standardized interface enables agents to easily discover tools and allows developers to swap or upgrade agents independently without changing the orchestration code.
