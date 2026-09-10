# 5. AI Agents and Tools: Hands and Feet

**Pages:** [Home](https://github.com/alishahbaz/AI-Made-Simple/wiki) · [AI Basics](https://github.com/alishahbaz/AI-Made-Simple/wiki/01%E2%80%90AI%E2%80%90Basics) · [LLM Brain](https://github.com/alishahbaz/AI-Made-Simple/wiki/02%E2%80%90LLM%E2%80%90Brain) · [Training](https://github.com/alishahbaz/AI-Made-Simple/wiki/03%E2%80%90Training%E2%80%90Tuning) · [RAG](https://github.com/alishahbaz/AI-Made-Simple/wiki/04%E2%80%90RAG) · [Agents](https://github.com/alishahbaz/AI-Made-Simple/wiki/05%E2%80%90AI%E2%80%90Agents%E2%80%90Tools) · [MCP](https://github.com/alishahbaz/AI-Made-Simple/wiki/06%E2%80%90MCP) · [Security](https://github.com/alishahbaz/AI-Made-Simple/wiki/07%E2%80%90System%E2%80%90Prompts%E2%80%90Security) · [Glossary](https://github.com/alishahbaz/AI-Made-Simple/wiki/Glossary)

---

## Human analogy

A human brain is powerful, but a brain in a jar cannot do much.

To interact with the world, you need:

- Hands
- Feet
- Tools
- Senses
- The ability to take action

For AI:

> **Tools are the hands and feet.**

They allow the AI to do things, not just talk.

---

## Why tools matter

A language model can:

- Reason
- Plan
- Explain
- Draft
- Suggest

But by itself, it cannot:

- Search the live web
- Read a private database
- Send an email
- Book a meeting
- Write to a file
- Run code
- Buy something
- Update a ticket
- Access internal systems

To do that, the model needs tools.

---

## What is an AI agent?

A simple definition:

> **An AI agent is a model using tools in a loop autonomously.**

It means the AI can:

1. Understand a goal
2. Make a plan
3. Choose a tool
4. Use the tool
5. Observe the result
6. Decide what to do next
7. Repeat until the goal is complete

---

## Agent loop

```mermaid
flowchart LR
  G["Goal"] --> Plan["LLM plans"]
  Plan --> Choose["Choose tool"]
  Choose --> Exec["Execute tool"]
  Exec --> Obs["Observe result"]
  Obs --> Done{Goal met?}
  Done -- No --> Plan
  Done -- Yes --> Result["Final result"]
```

---

## Example

Goal:

> Find a meeting time with Sarah and send an invitation.

An AI agent might:

1. Check the user’s calendar
2. Check Sarah’s availability
3. Choose a time
4. Draft the invitation
5. Send the calendar invite
6. Confirm the result

This is more than answering a question. It is completing a task.

---

## Examples of tools

An AI agent might use tools such as:

| Tool type | What it can do |
|---|---|
| Web search | Find current information |
| Calculator | Perform math |
| Code interpreter | Run code and analyze data |
| Database tool | Query structured data |
| File system | Read or write files |
| Email tool | Send or read emails |
| Calendar tool | Create or check meetings |
| API tools | Interact with external systems |
| Browser tool | Navigate websites |
| Ticketing tool | Create or update support tickets |

---

## Agents are more powerful, but riskier

Giving an AI tools makes it more capable.

It also creates more risk.

Important questions include:

- Which tools can it access?
- Can it spend money?
- Can it delete data?
- Can it send messages?
- Can it access private information?
- What should it refuse to do?
- How do we audit its actions?

This is why agents need strong permissions, guardrails, and monitoring.

Next: [6. MCP: The Central Nervous System](06-MCP.md)
