# Agentic AI Roadmap: Zero to Production in 45 Days

**Stack:** C# / .NET 10, GitHub, Azure SQL Database, Microsoft Agent Framework, MCP
**Order:** all theory first, then implementation, then model training, then a deployed capstone
**Checked against live sources:** 30 December 2026

---

## Contents

1. [What you will be able to do](#1-what-you-will-be-able-to-do)
2. [Read this first: stack decisions](#2-read-this-first-stack-decisions)
3. [How to study](#3-how-to-study)
4. [The 45 days at a glance](#4-the-45-days-at-a-glance)
5. [Day 0: setup](#5-day-0-setup)
6. [Phase 1: theory (Days 1-18)](#6-phase-1-theory-days-1-18)
7. [Phase 2: implementation (Days 19-35)](#7-phase-2-implementation-days-19-35)
8. [Phase 3: model training (Days 36-41)](#8-phase-3-model-training-days-36-41)
9. [Phase 4: capstone (Days 42-45)](#9-phase-4-capstone-days-42-45)
10. [Capstone specification](#10-capstone-specification)
11. [Repository structure](#11-repository-structure)
12. [References](#12-references)
13. [Glossary](#13-glossary)
14. [After Day 45: the path to mastery](#14-after-day-45-the-path-to-mastery)
15. [Progress tracker](#15-progress-tracker)

---

## 1. What you will be able to do

By Day 45 you can:

- Explain how an LLM works, from tokens to attention to training, without hand-waving.
- Write an agent loop yourself in C#, with no framework.
- Build agents with tools, memory, RAG, MCP and multi-agent workflows in .NET.
- Store data, chat sessions and vectors in Azure SQL.
- Measure whether an agent is good, using evals that run in GitHub Actions.
- Defend an agent against prompt injection and tool misuse.
- Fine-tune a small open model and prove whether it beat the original.
- Deploy a working agent and explain every design decision in it.

**An honest note on "master level".** 45 days makes you a capable agent engineer with a real project. Mastery comes from running agents with real users and fixing what breaks, which usually takes 6 to 12 more months. Section 14 covers that part.

---

## 2. Read this first: stack decisions

Tutorials go stale quickly in this field. These are the points where older advice will mislead you.

| Topic | Decision | Why |
|---|---|---|
| .NET version | **Use .NET 10, not .NET 9** | .NET 9 reached end of support on 10 November 2026, so it gets no more security fixes. .NET 10 is LTS, supported until November 2028. EF Core's built-in vector support also starts at version 10. |
| Agent framework | **Microsoft Agent Framework (MAF)** | Version 1.0 shipped on 3 April 2026. It is the successor to Semantic Kernel and AutoGen. Skip tutorials that start new projects on those two. |
| Model access | **Ollama locally first**, Microsoft Foundry later | GitHub Models was retired on 30 July 2026. Many courses still tell you to use it. |
| Model abstraction | **Microsoft.Extensions.AI** (`IChatClient`) | You can change model provider without rewriting your app. |
| Tool protocol | **MCP C# SDK 2.x** | Version 2.0 implements the 2026-07-28 spec, which is stateless by default. Tutorials for 1.x differ. |
| Vector store | **Azure SQL `VECTOR` type** | No separate vector database is needed. Vector indexes (DiskANN) are generally available in Azure SQL Database. |
| Training language | **Python, in Google Colab** | Fine-tuning tools are Python-first. You need basic Python for 6 days only. Everything else is C#. |

**If you must stay on .NET 9:** the theory and most of the agent code still apply. For vectors, use raw T-SQL or the older `EFCore.SqlServer.VectorSearch` package in place of the EF Core 10 features.

### Expected cost

| Item | Cost |
|---|---|
| Ollama and local models | Free |
| Azure SQL Database free offer | Free: 100,000 vCore seconds, 32 GB data and 32 GB backup per database, per month |
| Google Colab with a T4 GPU | Free tier, with usage limits |
| Hosted model on Microsoft Foundry | Pay per token. Needed only for the deployed capstone. |
| Foundry fine-tuning | Optional. Training is billed, and a standard deployment also has hosting charges. |

Before you create any Azure resource, set a **budget alert**. For the free SQL database, choose **auto-pause** when the free limit is reached.

---

## 3. How to study

**Time needed:** about 2 hours on weekdays and 3 to 4 hours on weekend days, roughly 110 hours in total. If you can only do 1 hour a day, keep the order and take 90 days.

**Every day, follow the same loop:**

1. **Learn (50%).** Go through the day's topic, concept by concept.
2. **Do (35%).** Complete the exercise. In Phase 1 this is on paper or in a chat window. From Phase 2 it is code.
3. **Explain (15%).** Write `notes/day-XX.md` in your own words, then commit it.

**Rules**

- Do not move on until you can meet the day's **"Done when"** line without looking at notes.
- Take a checkpoint on Days 7, 14, 18, 35 and 41. If you score below 80%, use the next day to repair the gaps.
- When something fails, write down what you expected, what happened and why. These notes become your most valuable asset.
- Use one main resource per topic. Watching five videos on the same idea feels productive but is not.

**What to skip for now:** LangChain, CrewAI, no-code agent builders, writing CUDA code, training a large model from scratch, and new model launch news.

---

## 4. The 45 days at a glance

| Phase | Days | Focus | Output |
|---|---|---|---|
| 0 | 0 | Setup | Tools installed, repo pushed |
| 1A | 1-7 | How LLMs work | Notes, checkpoint 1 |
| 1B | 8-14 | How agents work | Agent designs on paper, checkpoint 2 |
| 1C | 15-18 | Protocols, multi-agent, evals, security | Threat model, theory exam |
| 2A | 19-23 | Chat, agent loop, tools, MAF | Two versions of one agent |
| 2B | 24-27 | Azure SQL, embeddings, RAG | A cited question-answering agent |
| 2C | 28-32 | MCP, memory, workflows, multi-agent | MCP server and a multi-step workflow |
| 2D | 33-35 | Tracing, evals, security | Quality gate in CI, checkpoint 4 |
| 3 | 36-41 | Model training | Your own fine-tuned model |
| 4 | 42-45 | Capstone | Deployed agent, demo, write-up |

```mermaid
flowchart LR
    A[LLM basics] --> B[Prompts and tools]
    B --> C[Agent loop]
    C --> D[Context, memory, RAG]
    D --> E[MCP and multi-agent]
    E --> F[Evals and security]
    F --> G[Build in .NET]
    G --> H[Fine-tune]
    H --> I[Deploy capstone]
```

---

## 5. Day 0: setup

- [ ] Install the .NET 10 SDK. Verify with `dotnet --version`.
- [ ] Install Git and an editor (Visual Studio, VS Code or Rider).
- [ ] Install [Ollama](https://ollama.com), then pull one chat model and one embedding model:

```bash
# Pick ONE chat model for your machine
ollama pull qwen3.5:4b      # about 8 GB RAM
ollama pull qwen3.5:9b      # 16 GB RAM, or an 8 GB GPU

# Embedding model
ollama pull nomic-embed-text

# Test it
ollama run qwen3.5:4b "Explain what an API is in one sentence."
```

- [ ] Create the GitHub repo `agentic-ai-journey` and push this file as `README.md` or `ROADMAP.md`.
- [ ] Add a .NET `.gitignore` before the first commit: `dotnet new gitignore`.
- [ ] Create a Google account for Colab and a Hugging Face account. You need them on Day 36.
- [ ] Leave Azure until Day 24.

> **Secrets rule:** never commit keys or connection strings. Use `dotnet user-secrets` locally and managed identity in Azure.

---

## 6. Phase 1: theory (Days 1-18)

No application code in this phase. The exercises use paper, a chat window or an online tool.

### Phase 1A: how LLMs work

#### Day 1: The map of the field
- **Concepts:** AI, machine learning, deep learning, generative AI, LLMs, agentic AI. What makes software "agentic": a goal, a model that decides, tools that act, and a loop.
- **Learn:** [AI Agents for Beginners, lesson 1](https://microsoft.github.io/ai-agents-for-beginners/01-intro-to-ai-agents/)
- **Do:** List 5 tasks from your own work. Mark each as *plain code*, *single LLM call*, *workflow* or *agent*, with a reason.
- **Done when:** you can explain chatbot vs workflow vs agent to a colleague in 60 seconds.

#### Day 2: Neural networks and learning
- **Concepts:** neuron, weights, bias, layers, activation, loss, gradient descent, backpropagation, overfitting.
- **Learn:** [3Blue1Brown: neural networks](https://www.3blue1brown.com/topics/neural-networks), chapters 1 to 3
- **Do:** By hand, compute one neuron's output and one gradient descent step for `y = w * x`.
- **Done when:** you can explain what "training" changes inside a model.

#### Day 3: Tokens
- **Concepts:** tokenization, vocabulary, byte-pair encoding, why models miscount letters, tokens as the unit of cost and limits, why some languages use more tokens.
- **Learn:** [Deep Dive into LLMs like ChatGPT](https://youtu.be/7xTGNNLPyMI), first hour
- **Do:** Paste English text, C# code, JSON and a Hindi sentence into an online tokenizer. Compare the counts.
- **Done when:** you can estimate the token count of a page of text (roughly 4 characters per token in English).

#### Day 4: Embeddings
- **Concepts:** vectors as meaning, dimensions, cosine similarity, dot product, semantic search vs keyword search.
- **Learn:** [Transformers, the tech behind LLMs](https://youtu.be/wjZofJX0v4M)
- **Do:** Calculate the cosine similarity of `[1,2,3]` and `[2,4,6]`, then of `[1,0]` and `[0,1]`, by hand.
- **Done when:** you can explain why "car" and "vehicle" are close, and give a case where embeddings fail (IDs, exact codes, negation).

#### Day 5: Transformers and attention
- **Concepts:** self-attention, query/key/value, multi-head attention, positional information, next-token prediction, parameters.
- **Learn:** [Attention in transformers, step by step](https://youtu.be/eMlx5fFNoYc), then [The Illustrated Transformer](https://jalammar.github.io/illustrated-transformer/)
- **Do:** Draw the path from input text to next token on one page.
- **Done when:** you can say what Q, K and V each do, in plain words.

#### Day 6: How models are trained
- **Concepts:** pretraining, base vs instruct models, supervised fine-tuning (SFT), RLHF, DPO, reasoning models, distillation, knowledge cutoff, why models hallucinate.
- **Learn:** the rest of [Deep Dive into LLMs like ChatGPT](https://youtu.be/7xTGNNLPyMI)
- **Do:** Make a table of each training stage: its data, its goal and what it adds.
- **Done when:** you can explain why a model states wrong facts confidently.

#### Day 7: Inference, plus checkpoint 1
- **Concepts:** temperature, top-p, context window, input vs output tokens, latency, KV cache, prompt caching, quantization, open vs closed models.
- **Do:** Estimate the monthly cost of a bot with 1,000 chats a day, 6 turns each. Remember that history is resent on every turn.
- **Checkpoint 1:** 15 questions on Days 1 to 7.
- **Done when:** you can explain why long conversations cost more per message.

### Phase 1B: how agents work

#### Day 8: Prompting and structured output
- **Concepts:** system/user/assistant roles, clear instructions, few-shot examples, chain of thought, JSON schema output, prompt versioning.
- **Learn:** [Prompt engineering overview](https://docs.claude.com/en/docs/build-with-claude/prompt-engineering/overview)
- **Do:** Write a prompt that turns a messy support email into fixed JSON. Try to break it with 5 difficult emails.
- **Done when:** your prompt survives at least 4 of the 5.

#### Day 9: Tool calling
- **Concepts:** the model only *requests* a tool and your code *runs* it. Tool name, description, JSON schema, arguments, results, parallel calls, errors.
- **Learn:** [AI Agents for Beginners, lesson 4](https://microsoft.github.io/ai-agents-for-beginners/04-tool-use/) and [Writing effective tools for agents](https://www.anthropic.com/engineering/writing-tools-for-agents)
- **Do:** Design 3 tools on paper with name, description, parameters, return value and error messages.
- **Done when:** you can draw the full message sequence of one tool call.

#### Day 10: The agent loop
- **Concepts:** think, act, observe, repeat. ReAct. Stop conditions, step limits, budgets. Workflows vs agents.
- **Learn:** [Building effective agents](https://www.anthropic.com/engineering/building-effective-agents). This is the most important article in Phase 1.
- **Do:** Write the agent loop in pseudocode, including every way it can stop.
- **Done when:** you can say when *not* to use an agent.

#### Day 11: Design patterns
- **Concepts:** prompt chaining, routing, parallelization, orchestrator-workers, evaluator-optimizer, reflection, planning.
- **Learn:** lessons [3](https://microsoft.github.io/ai-agents-for-beginners/03-agentic-design-patterns/), [7](https://microsoft.github.io/ai-agents-for-beginners/07-planning-design/) and [9](https://microsoft.github.io/ai-agents-for-beginners/09-metacognition/)
- **Do:** Match each pattern to a real problem. Sketch two of them.
- **Done when:** given a problem, you can pick the simplest pattern that solves it.

#### Day 12: Context engineering
- **Concepts:** context as a limited budget, context rot, "lost in the middle", compaction, just-in-time retrieval, note-taking, sub-agents for isolation.
- **Learn:** [Effective context engineering for AI agents](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents) and [lesson 12](https://microsoft.github.io/ai-agents-for-beginners/12-context-engineering/)
- **Do:** Plan a token budget for an 8,000-token context: system prompt, tools, history, retrieved data and answer.
- **Done when:** you can name 4 ways to handle a context that is filling up.

#### Day 13: Memory
- **Concepts:** short-term vs long-term memory. Semantic, episodic and procedural memory. What to store, when to update, when to forget, privacy.
- **Learn:** [lesson 13](https://microsoft.github.io/ai-agents-for-beginners/13-agent-memory/)
- **Do:** Design SQL tables for sessions, messages and long-term memories.
- **Done when:** you can explain how stored memory can become wrong or be poisoned.

#### Day 14: RAG, plus checkpoint 2
- **Concepts:** load, chunk, embed, store, retrieve, generate. Chunk size and overlap, metadata filters, hybrid search, reranking, citations, groundedness, agentic RAG.
- **Learn:** [lesson 5](https://microsoft.github.io/ai-agents-for-beginners/05-agentic-rag/)
- **Do:** Take one real document and mark how you would chunk it. Write 5 questions and mark which chunk answers each.
- **Checkpoint 2:** 20 questions on Days 8 to 14, plus one design problem.
- **Done when:** you can tell a retrieval failure from a generation failure.

### Phase 1C: production concepts

#### Day 15: MCP and A2A
- **Concepts:** the integration problem MCP solves. Host, client, server. Tools, resources, prompts. stdio vs HTTP transport, authorization, stateless requests. A2A for agent-to-agent communication.
- **Learn:** [MCP introduction](https://modelcontextprotocol.io) and [lesson 11](https://microsoft.github.io/ai-agents-for-beginners/11-agentic-protocols/)
- **Do:** Draw an MCP setup with one host, two servers and one database.
- **Done when:** you can explain MCP vs a REST API vs A2A.

#### Day 16: Multi-agent systems
- **Concepts:** sequential, concurrent, handoff, group chat and supervisor patterns. Shared state. Extra cost, latency and error spread. Why one good agent often beats five.
- **Learn:** [lesson 8](https://microsoft.github.io/ai-agents-for-beginners/08-multi-agent/)
- **Do:** Design one problem twice, with a single agent and with three. Compare cost and failure points.
- **Done when:** you can justify *not* splitting an agent.

#### Day 17: Evals and observability
- **Concepts:** test datasets, code graders, LLM-as-judge, human review, outcome vs path, repeated trials, regression sets. Traces, spans and token metrics.
- **Learn:** [Demystifying evals for AI agents](https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents) and [lesson 10](https://microsoft.github.io/ai-agents-for-beginners/10-ai-agents-production/)
- **Do:** Write 20 test cases for your capstone: 10 normal, 5 edge, 5 "should refuse".
- **Done when:** you can explain why one successful run proves very little.

#### Day 18: Security, plus theory exam
- **Concepts:** direct and indirect prompt injection, least privilege, human approval, sandboxing, output validation, and the dangerous mix of private data + untrusted content + a way to send data out.
- **OWASP Top 10 for Agentic Applications:**

| ID | Risk | ID | Risk |
|---|---|---|---|
| ASI01 | Agent goal hijack | ASI06 | Memory and context poisoning |
| ASI02 | Tool misuse and exploitation | ASI07 | Insecure inter-agent communication |
| ASI03 | Identity and privilege abuse | ASI08 | Cascading failures |
| ASI04 | Agentic supply chain vulnerabilities | ASI09 | Human-agent trust exploitation |
| ASI05 | Unexpected code execution | ASI10 | Rogue agents |

- **Learn:** [OWASP announcement and guide](https://genai.owasp.org/2025-12-09/owasp-top-10-for-agentic-applications-the-benchmark-for-agentic-security-in-the-age-of-autonomous-ai/) and lessons [6](https://microsoft.github.io/ai-agents-for-beginners/06-building-trustworthy-agents/) and [18](https://microsoft.github.io/ai-agents-for-beginners/18-securing-ai-agents/)
- **Do:** Write a one-page threat model for the capstone.
- **Theory exam:** 30 questions, plus a full agent design on one page.
- **Done when:** you score 80% or more. Then Phase 2 begins.

---

## 7. Phase 2: implementation (Days 19-35)

Work on a branch per day, open a pull request and merge it. Each day ends with working, committed code.

**Main packages**

| Package | Purpose |
|---|---|
| `Microsoft.Extensions.AI` | Common chat and embedding interfaces |
| `OllamaSharp` | Connects to local Ollama models |
| `Microsoft.Agents.AI` | Microsoft Agent Framework |
| `Microsoft.Agents.AI.Workflows` | Multi-step and multi-agent workflows |
| `ModelContextProtocol`, `ModelContextProtocol.AspNetCore` | MCP client and server |
| `Microsoft.EntityFrameworkCore.SqlServer` (10.x) | Azure SQL, including vectors |
| `Microsoft.Extensions.AI.Evaluation` and `.Quality`, `.Reporting` | Evals |
| `OpenTelemetry.Extensions.Hosting` | Tracing |

Check exact versions on NuGet on the day. Some Agent Framework integration packages are still prerelease.

### Phase 2A: the agent core

| Day | Build | Done when |
|---|---|---|
| **19** | Solution, projects, GitHub Actions build. First chat call through `IChatClient` to Ollama. | CI is green and the console app answers. |
| **20** | Streaming, conversation history, structured output into a C# record, token counting. | Bad model output is caught and handled, not a crash. |
| **21** | **The agent loop by hand, no framework:** send messages and tools, run the requested tool, add the result, repeat, stop at a limit. | You can step through every message in the debugger. |
| **22** | Tool quality: input validation, timeouts, retries, useful error text, cancellation tokens, read vs write tools. | The agent recovers from a failing tool. |
| **23** | The same agent in Microsoft Agent Framework, with sessions and middleware. | You can list what the framework does for you and what it hides. |

**Learn:** [Agent Framework docs](https://learn.microsoft.com/en-us/agent-framework/) and [Generative AI for Beginners .NET](https://github.com/microsoft/Generative-AI-for-beginners-dotnet)

> Day 21 is the most important day of the roadmap. Do not skip it. Once you have written the loop yourself, no framework will feel like magic.

### Phase 2B: Azure SQL and RAG

| Day | Build | Done when |
|---|---|---|
| **24** | Azure SQL free database, budget alert, Entra ID sign-in, EF Core migrations. Save sessions and messages. | You restart the app and the conversation continues. |
| **25** | Ingestion pipeline: read Markdown files, chunk, embed, store. Re-running it creates no duplicates. | Documents are stored as chunks with vectors and metadata. |
| **26** | Vector search and a RAG answer with citations. | Answers cite the right chunk, and the agent says "I don't know" when nothing fits. |
| **27** | Hybrid search (keyword + vector), metadata filters, and retrieval exposed as a tool so the agent decides when to search. | You have measured hit rate on 20 questions, before and after. |

**Starter code: vectors in EF Core 10**

```csharp
public class DocumentChunk
{
    public int Id { get; set; }
    public required string Source { get; set; }
    public required string Content { get; set; }

    // The size must match your embedding model. nomic-embed-text = 768.
    [Column(TypeName = "vector(768)")]
    public SqlVector<float> Embedding { get; set; }
}

// Exact nearest-neighbour search
var matches = await db.Chunks
    .OrderBy(c => EF.Functions.VectorDistance("cosine", c.Embedding, queryVector))
    .Take(5)
    .ToListAsync();
```

**Points to remember**
- Start with exact search as above. It is accurate and fast enough for thousands of rows.
- Add a vector index only when the data grows. The index feature is generally available in Azure SQL Database, but preview in SQL Server 2025. Check the EF Core page for the status of its index APIs.
- If you change the embedding model, you must re-embed every row.

**Learn:** [EF Core vector search](https://learn.microsoft.com/en-us/ef/core/providers/sql-server/vector-search) and [Azure SQL free offer](https://learn.microsoft.com/en-us/azure/azure-sql/database/free-offer)

### Phase 2C: protocols, memory and orchestration

| Day | Build | Done when |
|---|---|---|
| **28** | An MCP server in C# that exposes safe, read-only database tools. | An MCP client can list and call your tools. |
| **29** | Your agent as an MCP client. Move to HTTP transport and add authentication. | The agent uses tools from a separate process, and unauthenticated calls fail. |
| **30** | Long-term memory in Azure SQL, plus history compaction. | The agent recalls a fact from an earlier session, and the user can delete it. |
| **31** | A workflow with branching, checkpointing and human approval before any write. | You can stop the process at the approval step, restart it and continue. |
| **32** | A multi-agent version: triage, researcher and reviewer. | You have compared quality, cost and latency with the single agent and chosen one. |

**Learn:** [MCP C# SDK](https://github.com/modelcontextprotocol/csharp-sdk) and [MCP C# SDK 2.0 announcement](https://devblogs.microsoft.com/dotnet/announcing-v20-of-the-official-mcp-csharp-sdk/)

### Phase 2D: making it trustworthy

| Day | Build | Done when |
|---|---|---|
| **33** | OpenTelemetry traces for every model and tool call, with tokens, time and cost. | You can find the slowest step of any request. |
| **34** | Evals as tests: code checks plus an LLM judge, with a report. A small set runs in GitHub Actions. | A deliberately bad prompt makes the build fail. |
| **35** | Security: allow-listed tools, a least-privilege SQL user, input limits, approval gates and 15 attack tests. **Checkpoint 4.** | An injected instruction inside a document does not trigger a tool. |

**Learn:** [.NET AI evaluation libraries](https://learn.microsoft.com/en-us/dotnet/ai/evaluation/libraries) and [Agent Framework evaluation](https://learn.microsoft.com/en-us/agent-framework/agents/evaluation)

> **CI note:** GitHub's standard runners are slow for local models. Run code-based checks on every pull request, and run model-based evals on a schedule or by hand against a hosted model.

---

## 8. Phase 3: model training (Days 36-41)

### First, choose the right fix

| Problem | Use |
|---|---|
| The model lacks your facts, or the facts change | RAG |
| The model misunderstands the task | A better prompt and examples |
| The model must act or read live data | Tools |
| The output style or format stays inconsistent, or you need a smaller, cheaper model for one narrow task | **Fine-tuning** |

Fine-tuning teaches behaviour. It is a poor way to add facts.

### The training project

Train a small model for one narrow job: read an alert message and return strict JSON with `category`, `severity` and `next_action`. You can measure this precisely, so you will know whether training worked.

| Day | Topic | Work | Done when |
|---|---|---|---|
| **36** | Decide and measure | Full fine-tuning vs LoRA vs QLoRA. Python basics for C# developers. Build a 100-item test set and score the **untrained** model. | You have a baseline score in the repo. |
| **37** | Build a tiny GPT | Follow [Let's build GPT](https://www.youtube.com/watch?v=kCc8FmEb1nY) in Colab. | You have trained a small character-level model and can point to the attention code. |
| **38** | Data | Create 300 to 1,000 synthetic examples in JSONL. Remove duplicates, balance classes and split train/validation/test. | No test item appears in the training data. |
| **39** | Train | LoRA SFT on a small Qwen model with Unsloth on a free Colab GPU. Learn epochs, learning rate, rank, and training vs validation loss. | Training finishes and you can read the loss curves. |
| **40** | Export and compare | Export to GGUF, load it in Ollama and call it from your .NET app. Run the same test set. | You have a table: base model vs prompted model vs fine-tuned model. |
| **41** | Beyond SFT | DPO, reinforcement fine-tuning, distillation, and managed training on Microsoft Foundry. **Checkpoint 5.** | You can pick a method for 5 scenarios and give the reason. |

**Warnings**
- If the fine-tuned model does not beat a good prompt, that is a valid result. Record it.
- Training data quality matters more than settings.
- Never train on client or personal data. Use synthetic data only.

**Learn:** [Unsloth notebooks](https://unsloth.ai/docs/get-started/unsloth-notebooks), [Saving to Ollama](https://unsloth.ai/docs/basics/inference-and-deployment/saving-to-ollama), [Hugging Face courses](https://huggingface.co/learn) and [Training in Microsoft Foundry](https://learn.microsoft.com/en-us/azure/foundry/fine-tuning/overview)

---

## 9. Phase 4: capstone (Days 42-45)

By now most of the parts exist. These four days join them into one product.

| Day | Work | Done when |
|---|---|---|
| **42** | ASP.NET Core API with streaming, sign-in and rate limiting, plus a simple chat page. | A user can sign in and complete a task end to end. |
| **43** | Deploy to Azure with GitHub Actions, using OIDC sign-in and managed identity. Switch to a hosted model, because the cloud app cannot reach Ollama on your laptop. | A push to `main` deploys, and no secret is stored in the repo. |
| **44** | Full eval run, attack tests, cost per request, load test, runbook. | All targets in section 10 are met, or the gap is documented. |
| **45** | README with an architecture diagram, 3-minute demo video, lessons learned, next plan. | A stranger can understand and run the project from the README. |

---

## 10. Capstone specification

**MeterOps Agent:** an assistant for a smart-meter operations team. It uses **synthetic data only**. You can swap the domain and keep the same architecture.

**What it does**
1. Answers questions from operating manuals, with citations (RAG).
2. Looks up meters, readings and alerts (SQL tools through MCP).
3. Investigates an alert in several steps and suggests a likely cause (agent loop).
4. Classifies alerts with your fine-tuned model (Phase 3).
5. Drafts a work order, but creates it only after human approval (workflow).

```mermaid
flowchart TD
    U[User] --> API[ASP.NET Core API]
    API --> AG[Agent: Microsoft Agent Framework]
    AG --> LLM[Chat model]
    AG --> CLS[Fine-tuned classifier]
    AG --> MCP[MCP server]
    MCP --> SQL[(Azure SQL: data, vectors, memory)]
    AG --> HIL{Human approval}
    HIL -->|approved| WO[Create work order]
    AG -.traces.-> OT[OpenTelemetry]
```

**Targets** (starting points, adjust them once you have a baseline)

| Measure | Target |
|---|---|
| Task success on 50 test cases, 3 runs each | 85% or more |
| Correct document in top 5 results | 90% or more |
| Answers with a correct citation | 90% or more |
| Writes made without approval | 0 |
| Attack tests that succeed | 0 of 15 |
| Maximum steps per request | 10 |

---

## 11. Repository structure

```text
agentic-ai-journey/
├── ROADMAP.md
├── notes/                    # one file per day
├── designs/                  # paper designs, threat model
├── src/
│   ├── Agentic.Core/         # agent, tools, memory
│   ├── Agentic.Data/         # EF Core, migrations, vector search
│   ├── Agentic.McpServer/    # MCP tools
│   ├── Agentic.Ingestion/    # chunk and embed documents
│   ├── Agentic.Api/          # web API and chat page
│   └── Agentic.Console/      # daily experiments
├── tests/
│   ├── Agentic.Tests/        # unit tests
│   └── Agentic.Evals/        # quality tests
├── training/                 # notebooks, synthetic data, results
├── data/                     # sample documents
└── .github/workflows/        # build, evals, deploy
```

**Commit format:** `day-21: add hand-written agent loop with step limit`

---

## 12. References

**Legend:** ✓ = found in live research on 30 December 2026. ○ = a well-known resource listed from general knowledge, with the link not opened that day.

### Main path (use these)

| Resource | Use for | |
|---|---|---|
| [AI Agents for Beginners](https://microsoft.github.io/ai-agents-for-beginners) (Microsoft, 18 lessons, free) | Phase 1 backbone | ✓ |
| [Generative AI for Beginners .NET](https://github.com/microsoft/Generative-AI-for-beginners-dotnet) (updated for .NET 10) | Phase 2 | ✓ |
| [Microsoft Agent Framework docs](https://learn.microsoft.com/en-us/agent-framework/) | Phase 2 | ✓ |
| [Building effective agents](https://www.anthropic.com/engineering/building-effective-agents) | Days 10-11 | ○ |
| [Effective context engineering](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents) | Day 12 | ✓ |
| [Writing effective tools for agents](https://www.anthropic.com/engineering/writing-tools-for-agents) | Days 9, 22 | ✓ |
| [Demystifying evals for AI agents](https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents) | Days 17, 34 | ✓ |
| [Neural Networks: Zero to Hero](https://karpathy.ai/zero-to-hero.html) (Karpathy) | Days 3-6, 37 | ✓ |
| [3Blue1Brown neural networks](https://www.3blue1brown.com/topics/neural-networks) | Days 2-5 | ○ |

### Official documentation

| Resource | |
|---|---|
| [MCP C# SDK](https://github.com/modelcontextprotocol/csharp-sdk) | ✓ |
| [Model Context Protocol](https://modelcontextprotocol.io) | ○ |
| [A2A protocol](https://a2a-protocol.org) | ○ |
| [EF Core vector search](https://learn.microsoft.com/en-us/ef/core/providers/sql-server/vector-search) | ✓ |
| [CREATE VECTOR INDEX](https://learn.microsoft.com/en-us/sql/t-sql/statements/create-vector-index-transact-sql?view=sql-server-ver17) | ✓ |
| [Azure SQL free offer](https://learn.microsoft.com/en-us/azure/azure-sql/database/free-offer) | ✓ |
| [.NET AI evaluation libraries](https://learn.microsoft.com/en-us/dotnet/ai/evaluation/libraries) | ✓ |
| [Training in Microsoft Foundry](https://learn.microsoft.com/en-us/azure/foundry/fine-tuning/overview) | ✓ |
| [.NET support policy](https://dotnet.microsoft.com/en-us/platform/support/policy) | ✓ |

### Extra courses (optional)

| Resource | Note | |
|---|---|---|
| [Agentic AI, Andrew Ng](https://www.deeplearning.ai/courses/agentic-ai/) | Videos free to watch. Graded labs and certificate need a paid plan. Python. | ○ |
| [Hugging Face Agents Course and smol course](https://huggingface.co/learn) | Free, with certificates. Python. | ✓ |
| [MCP for Beginners](https://github.com/microsoft/mcp-for-beginners) | Includes C# samples | ○ |

### Books

- *AI Engineering*, Chip Huyen. The best single book for this roadmap.
- *Build a Large Language Model (From Scratch)*, Sebastian Raschka. For Phase 3 and beyond.

### Papers

Read the abstract, introduction and figures first. All links ○.

| Paper | Read around |
|---|---|
| [Attention Is All You Need](https://arxiv.org/abs/1706.03762) | Day 5 |
| [InstructGPT](https://arxiv.org/abs/2203.02155) | Day 6 |
| [Chain-of-Thought Prompting](https://arxiv.org/abs/2201.11903) | Day 8 |
| [ReAct](https://arxiv.org/abs/2210.03629) | Day 10 |
| [Reflexion](https://arxiv.org/abs/2303.11366) | Day 11 |
| [Lost in the Middle](https://arxiv.org/abs/2307.03172) | Day 12 |
| [MemGPT](https://arxiv.org/abs/2310.08560) | Day 13 |
| [Retrieval-Augmented Generation](https://arxiv.org/abs/2005.11401) | Day 14 |
| [LoRA](https://arxiv.org/abs/2106.09685) and [QLoRA](https://arxiv.org/abs/2305.14314) | Day 36 |
| [Direct Preference Optimization](https://arxiv.org/abs/2305.18290) | Day 41 |

---

## 13. Glossary

| Term | Meaning |
|---|---|
| **Agent** | An LLM that chooses actions in a loop to reach a goal |
| **Workflow** | Steps whose order is fixed in code, some using an LLM |
| **Token** | A piece of text the model reads or writes |
| **Context window** | The most tokens a model can handle in one request |
| **Embedding** | A list of numbers that represents meaning |
| **RAG** | Finding relevant text and giving it to the model before it answers |
| **Tool call** | A model's request for your code to run a function |
| **MCP** | A standard way to connect AI apps to tools and data |
| **A2A** | A standard way for agents to talk to each other |
| **Grounding** | Basing an answer on supplied sources |
| **Hallucination** | A confident output that is false |
| **Eval** | A repeatable test of AI quality |
| **Prompt injection** | Text that tricks a model into following an attacker's instructions |
| **Guardrail** | A check that blocks or limits unsafe input, output or actions |
| **SFT** | Training on example inputs and ideal outputs |
| **LoRA** | Training a small add-on in place of the whole model |
| **QLoRA** | LoRA on a compressed model, which needs less memory |
| **Quantization** | Storing model weights with fewer bits |
| **GGUF** | A file format for running models locally |

---

## 14. After Day 45: the path to mastery

| Period | Focus | Evidence of progress |
|---|---|---|
| Months 2-3 | Put one agent in front of 5 to 10 real users. Review traces weekly. | Test set grown from real failures to 150+ cases |
| Months 4-5 | Go deep in **one** area: evals, security, retrieval, or training | A published write-up or an open-source contribution |
| Months 6-8 | Long-running agents, durable execution, computer-use agents, cost tuning | A second agent that runs unattended for hours |
| Months 9-12 | Reinforcement fine-tuning, research papers, mentoring others | You reproduce one paper's result and teach it |

**Signs of real expertise**
- You often recommend a simpler solution than an agent.
- You ask for the evals before giving an opinion.
- You can predict how a design will fail before it is built.

---

## 15. Progress tracker

### Phase 0
- [ ] Day 0: Setup

### Phase 1: theory
- [ ] Day 1: The map of the field
- [ ] Day 2: Neural networks and learning
- [ ] Day 3: Tokens
- [ ] Day 4: Embeddings
- [ ] Day 5: Transformers and attention
- [ ] Day 6: How models are trained
- [ ] Day 7: Inference, checkpoint 1. Score: ___
- [ ] Day 8: Prompting and structured output
- [ ] Day 9: Tool calling
- [ ] Day 10: The agent loop
- [ ] Day 11: Design patterns
- [ ] Day 12: Context engineering
- [ ] Day 13: Memory
- [ ] Day 14: RAG, checkpoint 2. Score: ___
- [ ] Day 15: MCP and A2A
- [ ] Day 16: Multi-agent systems
- [ ] Day 17: Evals and observability
- [ ] Day 18: Security, theory exam (checkpoint 3). Score: ___

### Phase 2: implementation
- [ ] Day 19: First chat call and CI
- [ ] Day 20: Streaming and structured output
- [ ] Day 21: Hand-written agent loop
- [ ] Day 22: Reliable tools
- [ ] Day 23: Microsoft Agent Framework
- [ ] Day 24: Azure SQL sessions
- [ ] Day 25: Ingestion pipeline
- [ ] Day 26: Vector search and RAG
- [ ] Day 27: Hybrid and agentic RAG
- [ ] Day 28: MCP server
- [ ] Day 29: MCP client and authentication
- [ ] Day 30: Long-term memory
- [ ] Day 31: Workflow with human approval
- [ ] Day 32: Multi-agent
- [ ] Day 33: Tracing
- [ ] Day 34: Evals in CI
- [ ] Day 35: Security hardening, checkpoint 4. Score: ___

### Phase 3: model training
- [ ] Day 36: Baseline and method choice
- [ ] Day 37: Tiny GPT
- [ ] Day 38: Dataset
- [ ] Day 39: LoRA training
- [ ] Day 40: Export and compare
- [ ] Day 41: DPO, RFT, distillation, checkpoint 5. Score: ___

### Phase 4: capstone
- [ ] Day 42: API and chat page
- [ ] Day 43: Deployment
- [ ] Day 44: Full evaluation
- [ ] Day 45: Demo and retrospective
