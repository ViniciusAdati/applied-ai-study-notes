# LLM APIs and agents

**Source:** introductory API platform course by Anthropic · **Lessons:** 13 · **Type:** technical, with Python and TypeScript examples

[← Back to the index](README.md)

## In one paragraph

Chatting with a model is one thing, and putting it inside a product is another. Through an API, my code sends a structured request and gets a structured response, with control over the model, the length, the instructions and the tools. An **agent** is that same call inside a loop: the model asks for an action, my code runs it, and the result goes back until the task is done.

## 1. Anatomy of a request

| Part | What it does |
|---|---|
| Model | Decides capability, speed and cost |
| Maximum tokens | Caps the length of the response |
| System prompt | Sets the role, tone and rules |
| Messages | The conversation, with user and assistant roles |

- The response is a **list of blocks** (text, tool calls, reasoning), not a string, so I check the type of each one.
- The API key works like a password that spends my money. It stays in an environment variable, on the server, and never in the browser or in Git.

## 2. Choosing a model

| Task | Starting point |
|---|---|
| Simple and high volume, such as labeling | The smallest and fastest model |
| Small and well defined | A mid-size model |
| Complex, or when in doubt | A strong model |

Then test on **real examples**. If the result needs to change, adjust the effort setting first and the model second. Cheaper per call isn't always cheaper overall, because a wrong answer to a complex task costs time to fix.

## 3. The agent loop

```
send messages + tools
        |
        v
why did it stop?
  - wants a tool   ->  run it, send the result back, repeat
  - finished       ->  show the answer
  - anything else  ->  stop and handle it
```

- **The model decides, my code executes.** It never runs the tool by itself.
- **The last branch matters.** If a response is cut off by the token limit and the loop ignores it, the same request is sent and paid for again and again.
- SDKs have a helper that runs this loop. Writing it by hand once makes it clear what the helper does.

## 4. Giving the model more reach

| Feature | Use it for | Who maintains it |
|---|---|---|
| **Custom tool** | My own systems and data | Me |
| **Built-in tool** | Common needs, such as web search or running code | The provider, in most cases |
| **Skill** | Teaching a procedure, such as a report format | Me |
| **MCP server** | Third-party services | The service itself |

In short: tools are for my stuff, skills are for my way of working, and MCP is for everyone else's stuff.

- A vague tool description is the most common reason for an agent to pick the wrong tool.
- With a third-party server, it's safer to turn everything off and enable only the tools I need.

## 5. Extended thinking

The model can reason step by step before answering. It helps with multi-step logic, debugging and trade-offs. For classification or extraction, it only adds time and cost.

## 6. Managing context

Everything the model sees counts as context: instructions, history, tools, results and files. It costs money on every call, and it has a limit. The goal isn't to fit everything in, but to fit the right things in.

| Technique | Problem it solves |
|---|---|
| Load data just in time, through tools | Too much information up front |
| Compaction, which summarizes old turns | Long conversations |
| Prompt caching | Paying again for the parts that repeat |
| Memory | Losing information between sessions |

## 7. Who runs the loop?

| Option | When it fits |
|---|---|
| My own loop | I want full control, or the task is short |
| SDK helper | Same idea, with less code |
| Managed agent | Long tasks that need a sandbox, saved state and recovery after a failure |

A managed agent has four parts: the **agent** (model, instructions and tools), the **environment** where it runs, the **session** (one run) and the **events** going in and out.

## Quick checklist

- [ ] Is the key out of the code and out of the browser?
- [ ] Did I test the model on real examples?
- [ ] Does the loop handle every reason to stop?
- [ ] Does each tool description say when to use it?
- [ ] Does the agent have only the permissions it needs?
- [ ] Is anything in the context that doesn't need to be there?
