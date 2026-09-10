# 7. System Prompts and Security: Rules and the Angel on the Shoulder

**Pages:** [Home](https://github.com/alishahbaz/AI-Made-Simple/wiki) · [AI Basics](https://github.com/alishahbaz/AI-Made-Simple/wiki/01%E2%80%90AI%E2%80%90Basics) · [LLM Brain](https://github.com/alishahbaz/AI-Made-Simple/wiki/02%E2%80%90LLM%E2%80%90Brain) · [Training](https://github.com/alishahbaz/AI-Made-Simple/wiki/03%E2%80%90Training%E2%80%90Tuning) · [RAG](https://github.com/alishahbaz/AI-Made-Simple/wiki/04%E2%80%90RAG) · [Agents](https://github.com/alishahbaz/AI-Made-Simple/wiki/05%E2%80%90AI%E2%80%90Agents%E2%80%90Tools) · [MCP](https://github.com/alishahbaz/AI-Made-Simple/wiki/06%E2%80%90MCP) · [Security](https://github.com/alishahbaz/AI-Made-Simple/wiki/07%E2%80%90System%E2%80%90Prompts%E2%80%90Security) · [Glossary](https://github.com/alishahbaz/AI-Made-Simple/wiki/Glossary)

---

## Human analogy

Humans learn rules from:

- Parents
- Teachers
- Friends
- Society
- Experience

We learn things like:

- Be helpful
- Be courteous
- Do not hurt others
- Do not steal
- Do not share secrets
- Do not follow dangerous instructions from strangers

AI does not have decades of life experience.

It can be useful, but it can also be surprisingly naive.

That is why AI systems need clear guiding principles.

In AI, one important source of those principles is:

> **The system prompt**

---

## What is a system prompt?

A system prompt is a set of instructions given to the model that shapes its behavior.

It can define:

- The AI’s role
- Its tone
- Its goals
- Its restrictions
- What it should do
- What it should refuse
- How to handle sensitive topics
- How to use tools safely

A system prompt is like the “angel on the shoulder” that helps guide the AI’s behavior.

---

## Why system prompts matter

A model may be capable of doing many things.

But capability alone is not enough.

We also need control.

System prompts help answer:

- What should the AI help with?
- What should it avoid?
- How should it handle uncertainty?
- How should it respond to unsafe requests?
- How should it use tools?
- What should it never do?

---

## Prompt injection

A **prompt injection** is an attack where someone tries to trick the AI into ignoring its normal instructions.

It is similar to social engineering.

Social engineering tricks humans by exploiting trust, curiosity, urgency, or authority.

Prompt injection tries to trick the model using carefully crafted input.

---

## Example, simplified

A safe system prompt might say:

> You are a helpful assistant. You must refuse requests that ask for dangerous, illegal, or harmful instructions.

A malicious user might try to get around that with a clever prompt.

The system should still refuse unsafe requests, but attackers keep finding new tricks. That is why system prompts and safety rules need to be updated over time.

---

## Defense diagram

```mermaid
flowchart TD
  U["User prompt"] --> Combine["Model input"]
  S["System prompt / guardrails"] --> Combine
  M["Malicious injection"] --> Combine
  Combine --> LLM["LLM"]
  LLM --> Check{"Does it follow guardrails?"}
  Check -- Yes --> Safe["Safe answer / refusal"]
  Check -- No --> Risk["Risky output"]
```

---

## How protection works

Modern AI systems use multiple layers:

1. **Training**  
   The model is trained to be helpful and safe.

2. **System prompt**  
   The current application gives the model specific rules.

3. **Tool permissions**  
   The AI may only access certain tools.

4. **Output filtering**  
   Dangerous outputs can be blocked.

5. **Monitoring**  
   Teams can detect unusual behavior.

6. **Updates**  
   Rules are improved as new attack methods appear.

---

## Ongoing adaptation

Security is not one-time.

As attackers find new ways to misuse AI, the system’s rules must evolve.

This is similar to how humans learn to recognize:

- Phishing emails
- Scams
- Social engineering
- Impersonation
- Manipulation

AI systems also need continuous improvement.

---

## Key takeaway

System prompts provide guiding principles.

They help tell the AI what it should do, what it should avoid, and how to behave safely in the world.

Next: [Glossary](Glossary.md)
