# 3. Training and Tuning: Sending the LLM to School

**Pages:** [Home](README.md) · [AI Basics](01-AI-Basics.md) · [LLM Brain](02-LLM-Brain.md) · [Training](03-Training-Tuning.md) · [RAG](04-RAG.md) · [Agents](05-AI-Agents-Tools.md) · [MCP](06-MCP.md) · [Security](07-System-Prompts-Security.md) · [Glossary](Glossary.md)

---

## Human analogy

A brain is not useful on its own.

You had to go to school.

You learned:

- Language
- Math
- Science
- History
- How to follow instructions
- How to solve problems
- How to communicate

For an AI system:

> **Training and tuning is the process of sending the model to school.**

---

## Why training matters

A raw model is not automatically good at being helpful.

Training teaches the model:

- How language works
- How to predict useful output
- How to answer questions
- How to follow instructions
- How to behave in expected ways
- How to avoid many obvious mistakes

Without training, the model would not be very useful.

---

## Main stages of model training

```mermaid
flowchart LR
  Data["Large dataset"] --> Pre["Pretraining"]
  Pre --> Base["Base model"]
  Base --> IT["Instruction tuning"]
  IT --> Tune["Fine-tuning / safety tuning"]
  Tune --> Eval["Evaluation"]
  Eval --> Tune
```

### 1. Pretraining

The model learns from a huge amount of data.

This helps it learn:

- Language patterns
- World knowledge
- Facts
- Code
- Writing styles
- General reasoning patterns

### 2. Instruction tuning

The model learns how to respond to human instructions.

Example:

Instead of just predicting the next text, it learns to do things like:

- Summarize
- Translate
- Explain
- Classify
- Generate code
- Follow formatting rules

### 3. Fine-tuning

The model can be further trained for a specific job.

Examples:

- Customer support
- Medical documentation
- Legal analysis
- Software development
- Creative writing
- Scientific explanation

### 4. Evaluation and safety tuning

The model is tested and improved.

Teams check:

- Accuracy
- Helpfulness
- Safety
- Bias
- Refusals
- Instruction following
- Risk of harmful output

---

## What training is not

Training is not the same as giving the model real-time knowledge.

A model is only as current as its training data and the external knowledge given to it later.

That is why systems often use RAG.

Next: [4. RAG: Retrieval-Augmented Generation](04-RAG.md)

---

## Key takeaway

Training is how the AI model learns basic intelligence and behavior.

Tuning is how it becomes better at specific tasks and safer to use.