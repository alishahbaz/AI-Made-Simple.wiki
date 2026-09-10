# Quick Reference: Modern AI in One Page

**Pages:** [Home](https://github.com/alishahbaz/AI-Made-Simple/wiki) · [AI Basics](https://github.com/alishahbaz/AI-Made-Simple/wiki/01%E2%80%90AI%E2%80%90Basics) · [LLM Brain](https://github.com/alishahbaz/AI-Made-Simple/wiki/02%E2%80%90LLM%E2%80%90Brain) · [Training](https://github.com/alishahbaz/AI-Made-Simple/wiki/03%E2%80%90Training%E2%80%90Tuning) · [RAG](https://github.com/alishahbaz/AI-Made-Simple/wiki/04%E2%80%90RAG) · [Agents](https://github.com/alishahbaz/AI-Made-Simple/wiki/05%E2%80%90AI%E2%80%90Agents%E2%80%90Tools) · [MCP](https://github.com/alishahbaz/AI-Made-Simple/wiki/06%E2%80%90MCP) · [Security](https://github.com/alishahbaz/AI-Made-Simple/wiki/07%E2%80%90System%E2%80%90Prompts%E2%80%90Security) · [Glossary](https://github.com/alishahbaz/AI-Made-Simple/wiki/Glossary)

---

## The core idea

Modern AI systems are like a person made of software:

| Human part | AI part | Purpose |
|---|---|---|
| Brain | LLM | Core intelligence and generation |
| School | Training and tuning | Learns language, patterns, and behavior |
| Books / news / documentation | RAG | Adds current or specific external knowledge |
| Hands and feet | Tools | Takes actions in the world |
| Nervous system | MCP | Coordinates the model with tools and data |
| Rules and ethics | System prompt | Guides safe and acceptable behavior |

---

## Simple system diagram

```mermaid
flowchart TD
  User["User"] --> Prompt["Prompt"]
  SystemPrompt["System prompt"] --> LLM["LLM"]
  Prompt --> LLM
  KnowledgeBase[("Knowledge base")] --> RAG["RAG"]
  RAG --> LLM
  LLM <--> MCP["MCP"]
  MCP <--> Tools["Tools"]
  Tools --> World["World / APIs / Data"]
```

---

## Six key sentences

1. An LLM is the brain that reasons and generates output.
2. Training teaches the model how to understand and behave.
3. RAG gives the model access to external, current, or specific knowledge.
4. Tools let the AI take actions, not just answer questions.
5. MCP helps connect and coordinate the model with tools and data.
6. System prompts provide rules, guardrails, and safety guidance.
