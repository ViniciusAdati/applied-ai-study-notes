# Build an MCP server

**Course by:** Anthropic · **Lessons:** 13 · **Type:** technical reading, with Python examples

**Practice:** [spaced-repetition-mcp-server](https://github.com/ViniciusAdati/spaced-repetition-mcp-server)

[← Back to the index](README.md)

## In one paragraph

MCP (Model Context Protocol) is an open standard for connecting AI assistants to external systems. I write one server for my system, and any compatible client can use it. The course goes from choosing whether MCP is the right option to designing, testing and hosting a server.

```
AI assistant (MCP client)  ->  MCP server  ->  API, database or files
```

## 1. Is MCP the right choice?

| Situation | Option |
|---|---|
| Only one app that I build needs the system | Call the API directly |
| A coding assistant on my computer, and a CLI already exists | Use the CLI |
| Assistants used on the web or on phones, or several clients | Remote MCP server |
| Only me, on my computer | Local MCP server |

## 2. Designing tools

- **One tool per task, not per endpoint.** If finding a room takes two API calls, that is still one tool.
- **Separate reading from writing**, so lookups can be always allowed while changes ask for confirmation.
- **Return only what is needed.** Everything a tool returns takes up space in the model's context.
- **The model never sees the code.** It sees the name, the description and the input types.

A good description says what the tool does, when to use it, and what it **can't** do. The last part is the easiest to forget, and it stops the model from guessing.

## 3. Errors the model can act on

An error should say what went wrong and what to do next. The next step depends on who can fix it:

| Who can fix it | What the message should say |
|---|---|
| The model | How to correct the call |
| The user | What to ask them |
| Neither | To stop and report the problem |

With the Python SDK, `ToolError` is what sends both the message and the failure flag:

| In the tool | Message arrives? | Marked as failed? |
|---|---|---|
| `raise ToolError("...")` | Yes | Yes |
| `return {"error": "..."}` | Yes | No |
| `raise ValueError("...")` | No | Yes |

**The dangerous case:** a write that times out may have worked. The message must say so and ask the model not to retry, or the action can happen twice.

## 4. Tools, resources and prompts

| Type | Who triggers it | Use it for |
|---|---|---|
| **Tool** | The model | Actions, and data it looks up during a task |
| **Resource** | The user | Data attached to a message |
| **Prompt** | The user | A message that gets sent often |

Some clients also let the model read resources by itself, so confidential data shouldn't be exposed as one.

## 5. Testing

- Test with the **MCP Inspector** before connecting a model. If the result is wrong there, the bug is in the server.
- Calls are real, so use test data for tools that write.
- Break things on purpose and read the error messages.
- The Inspector doesn't pass on terminal environment variables. They need the `-e` option.
- On a local server, `print()` goes to the channel the protocol uses. Log with `logging` instead.

## 6. Hosting for other people

- **Transport:** `stdio` for a local server, Streamable HTTP for a remote one.
- **Sign-in:**

| Situation | Option |
|---|---|
| Public data, read only, cheap to run | No sign-in |
| Only need to block outsiders | API key |
| Need to know who each person is | OAuth |

- **State between calls:** return an ID, called a *handle*, and ask for it in the next tool. Guessing "the most recent one" fails as soon as someone has two.
- **Long tasks:** send progress updates, because each one restarts the client's timeout.
- **Always:** validate inputs, control access, limit the call rate, sanitize outputs, and keep secrets out of code, URLs and logs.

## From theory to practice

The course is reading only, so I applied it in a [local server that manages a spaced repetition queue](https://github.com/ViniciusAdati/spaced-repetition-mcp-server):

| Idea from the course | Where it is in the project |
|---|---|
| Separate reading from writing | `listar_revisoes` reads; `adicionar_conceito` and `registrar_resultado` write |
| Errors with a next step | A duplicate concept points to the tool that records results |
| Safe repeats | A review that isn't due yet is refused, so it can't count twice |
| Tool, resource and prompt | All three are there |
| Testing without a model | Automated tests with an MCP client, plus the Inspector |

Not covered by the project yet: remote hosting, sign-in, handles and progress updates.
