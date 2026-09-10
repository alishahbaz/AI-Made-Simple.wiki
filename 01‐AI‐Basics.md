# 1. What is AI?

**Pages:** [Home](README.md) · [AI Basics](01-AI-Basics.md) · [LLM Brain](02-LLM-Brain.md) · [Training](03-Training-Tuning.md) · [RAG](04-RAG.md) · [Agents](05-AI-Agents-Tools.md) · [MCP](06-MCP.md) · [Security](07-System-Prompts-Security.md) · [Glossary](Glossary.md)

---

## Simple definition

The simplest definition of artificial intelligence is:

> **AI is a subfield of computer science focused on trying to match or exceed human intelligence in a computer.**

In plain language:

> Make a computer as smart as, or smarter than, a human.

---

## Why humans are the benchmark

When we talk about intelligence, we often compare it to human intelligence.

That is useful, but not perfect.

Humans are not the only possible standard for intelligence. A computer may be better at memory, calculation, or pattern recognition. A human may be better at common sense, social understanding, or real-world judgment.

Still, using humans as the reference point is a helpful starting point.

---

## The simplest AI loop

At a basic level, AI works like this:

```mermaid
flowchart LR
  U["User"] --> P["Prompt / Input"]
  P --> AI["AI System"]
  AI --> O["Output"]
  O --> U
```

Example:

| Step | What happens |
|---|---|
| User | Asks a question |
| AI | Processes the question and generates a response |
| User | Receives the answer |

---

## AI, ML, DL, and Generative AI in plain language

| Term | Simple meaning |
|---|---|
| Artificial Intelligence | Making computers perform tasks that usually require human intelligence |
| Machine Learning | Teaching computers to learn patterns from data |
| Deep Learning | A type of machine learning using layered neural networks |
| Generative AI | AI that can create new content, such as text, images, or code |
| Large Language Model | A very large AI model trained to understand and generate language |

---

## What AI is not

AI is powerful, but it is not magical.

AI can:

- Recognize patterns
- Generate text
- Summarize information
- Translate languages
- Write code
- Answer questions
- Help plan tasks

AI cannot, by itself:

- Know what is true unless it has learned or retrieved that knowledge
- Understand the world the way a human does
- Automatically avoid being tricked
- Replace all human judgment
- Act without tools or permissions

---

## Key takeaway

AI is the broad idea.  
Modern AI systems, especially large language models, are one of the most visible and useful forms of AI today.

Next: [2. LLM: the Brain](02-LLM-Brain.md)
