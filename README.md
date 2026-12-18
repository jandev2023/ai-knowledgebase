---
title: Applied AI Engineering Glossary
version: 1.0
purpose: Canonical terminology reference for AI agents, prompt systems, and engineering workflows.
categories:
  - Prompt & Context Engineering
  - Model Architecture & Training
  - Agents & Orchestration
  - Evaluation & Observability (LLMOps)
  - Safety, Alignment & Governance
---

# Applied AI Engineering Glossary

> **Agent Usage Instructions:** Use this document as the canonical vocabulary reference when interpreting, generating, or auditing AI engineering specifications, prompts, and system designs. Match terms strictly to their domain category and definition below.

## Overview: How LLM, Agent Harness and Tools Work Together

![Agent harness architecture: the user gives a goal to the agent harness; the harness runs the agentic loop, manages context and permissions, calls the LLM and executes tools.](images/agent-harness-architecture.svg)

## 1. Prompt & Context Engineering

| Term | Definition |
| :--- | :--- |
| **Prompt engineering** | Design clear, structured instructions to guide AI outputs reliably. |
| **Context engineering** | Curate and supply the exact background data, memory, and tools an AI needs. |
| **System prompt** | Set persistent background rules defining the AI's role, tone, and boundaries. |
| **User prompt** | Provide the immediate task, question, or input for the AI to act on. |
| **Zero-shot prompting** | Ask the AI to perform a task directly without providing any examples. |
| **Few-shot prompting** | Include input-output examples in the prompt to demonstrate format or logic. |
| **Chain-of-thought (CoT)** | Instruct the model to reason step-by-step before giving a final answer. |
| **Meta-prompting** | Use an AI to write, critique, or optimize prompts for another AI task. |
| **Prompt chaining** | Break a complex task into sequential prompts where each output feeds the next. |
| **Structured outputs** | Enforce strict schemas (like JSON or tables) so responses are machine-readable. |
| **RAG (Retrieval-Augmented Generation)** | Fetch external documents at runtime so answers rely on real data. |
| **Context window** | The maximum amount of text (tokens) an AI can hold in active memory at once. |
| **Context rot** | Gradual drop in output quality as the context grows long, so the model overlooks, confuses, or misweighs earlier information. |
| **Context compression** | Summarize or prune conversation history to fit key facts inside token limits. |
| **Prompt template** | Build reusable prompt skeletons with dynamic placeholders for variable inputs. |
| **Symptom-patching** | Add band-aid rules ("avoid saying X") instead of fixing root prompt flaws. |

## 2. Model Architecture & Training

| Term | Definition |
| :--- | :--- |
| **Tokens** | The smallest text chunks (words, subwords, or characters) a model reads and generates. |
| **Embeddings** | Numerical vectors that represent the semantic meaning of text in math space. |
| **Parameters (Weights)** | Internal learned values adjusted during training that store model knowledge. |
| **Transformer** | The core neural network architecture powering modern large language models. |
| **Attention mechanism** | Weigh the relevance of each token against every other token in the context. |
| **Pre-training** | Train a base model on massive raw text datasets to learn language and general patterns. |
| **Post-training** | Refine a base model so it follows instructions, reasons, and communicates helpfully. |
| **Fine-tuning** | Train an existing model further on targeted data to adapt its style or domain skills. |
| **LoRA (Low-Rank Adaptation)** | Fine-tune efficiently by updating small adapter layers instead of all model weights. |
| **RLHF (Reinforcement Learning from Human Feedback)** | Align model behavior using human preference rankings to reward better replies. |
| **Mixture of Experts (MoE)** | Route each token through only a subset of specialized sub-networks to boost speed. |
| **Distillation** | Train a smaller, faster student model to mimic a larger teacher model's outputs. |
| **Quantization** | Compress model weights to lower precision so it runs faster using less memory. |
| **Inference** | Run a trained model on new input to generate predictions or text responses. |
| **Temperature** | Control output randomness: low values stay deterministic; high values add variety. |

## 3. Agents & Orchestration

| Term | Definition |
| :--- | :--- |
| **AI Agent** | Autonomous system that uses an LLM to plan, use tools, and iterate toward a goal. |
| **Agentic loop (ReAct)** | Iterative cycle where the model reasons, takes an action, observes results, and repeats. |
| **Agent harness** | Runtime software around the model that runs the agentic loop, supplies tools and context, enforces permissions, and executes actions. |
| **Tool use (Function calling)** | Enable the model to invoke external APIs, databases, or code to fetch data or act. |
| **MCP (Model Context Protocol)** | Standardized interface for plugging external data sources and tools into AI apps. |
| **Orchestration** | Coordinate prompts, models, memory, and business logic across an end-to-end workflow. |
| **Routing** | Classify an incoming request and direct it to the right model, prompt, or specialist agent. |
| **Task decomposition (Planning)** | Break a complex objective into smaller, ordered subtasks before executing them. |
| **Multi-agent system** | Group of specialized agents collaborating or delegating work to solve broader problems. |
| **Handoff** | Transfer active control and conversation context from one agent to another. |
| **State management** | Track variables, step progress, and intermediate results across multi-step runs. |
| **Short- vs. long-term memory** | Retain context within a live session or store facts and preferences across sessions. |
| **Reflection (Self-critique)** | Prompt the model to inspect, critique, and improve its own output before finalizing. |
| **Human-in-the-loop (HITL)** | Pause an automated workflow to require human approval before high-stakes actions. |
| **Sandboxed execution** | Run AI-generated code or shell commands inside an isolated environment for safety. |
| **Workflow vs. Agent** | Contrast fixed, developer-coded step sequences against dynamic, model-driven paths. |

## 4. Evaluation & Observability (LLMOps)

| Term | Definition |
| :--- | :--- |
| **Evals (Evaluations)** | Run automated test suites to measure prompt, model, or system accuracy. |
| **Golden dataset** | Curate verified input-output pairs to serve as an evaluation baseline. |
| **LLM-as-a-judge** | Use a strong model to score or grade another model's outputs against a rubric. |
| **Benchmarks** | Run standardized tests comparing model reasoning, coding, and knowledge capabilities. |
| **Tracing** | Log every step, prompt, tool call, and latency spike inside an AI run. |
| **Observability** | Monitor live production metrics, logs, and traces to diagnose system failures. |
| **Latency (TTFT)** | Measure response delay, including Time to First Token before streaming begins. |
| **Token throughput** | Track how many tokens per second a model generates under live load. |
| **Prompt versioning** | Track, compare, and roll back prompt edits systematically like source code. |
| **A/B testing** | Split live traffic between prompt or model variants to compare real performance. |
| **Semantic caching** | Reuse cached replies for meaning-similar queries to reduce latency and cost. |
| **Regression testing** | Re-run evals after updates to confirm existing capabilities still work. |
| **Model drift** | Track output quality drops caused by shifting user inputs or provider updates. |
| **Feedback loops** | Collect user ratings and edits to expand eval datasets and refine prompts. |
| **Token economics (FinOps)** | Monitor and optimize input/output token costs across models and features. |

## 5. Safety, Alignment & Governance

| Term | Definition |
| :--- | :--- |
| **Alignment** | Train and tune models so their behavior follows human intent, helpfulness, and safety rules. |
| **Guardrails** | Apply runtime input and output filters to block unsafe, off-topic, or malformed responses. |
| **Prompt injection** | Craft untrusted user input aimed at tricking an AI into overriding its original instructions. |
| **Indirect prompt injection** | Hide malicious instructions inside external documents, emails, or web pages an AI retrieves. |
| **Jailbreaking** | Use adversarial framing or roleplay to bypass a model's built-in safety restrictions. |
| **Red-teaming** | Probe an AI system adversarially to uncover safety flaws, leaks, and failure modes early. |
| **Hallucination** | Generate confident, plausible-sounding claims that are false or unsupported by provided context. |
| **Grounding** | Anchor model responses strictly to verified source data to reduce fabricated answers. |
| **Constitutional AI** | Train models to critique and revise their own responses using a written set of principles. |
| **PII redaction** | Detect and mask sensitive personal details before sending data to external model APIs. |
| **Zero Data Retention (ZDR)** | Configure API terms so providers do not log, store, or train on your prompts. |
| **Data poisoning** | Corrupt training or fine-tuning datasets to inject hidden biases or backdoor triggers. |
| **Watermarking (Provenance)** | Embed subtle signals or metadata to help identify AI-generated text, images, or audio. |
| **Audit logging** | Record prompts, outputs, and tool actions to support compliance reviews and incident tracing. |
| **AI governance** | Define organizational policies, risk assessments, and approval rules for safe AI deployment. |