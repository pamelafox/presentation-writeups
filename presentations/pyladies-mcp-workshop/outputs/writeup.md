# Build MCP servers in Python: a hands-on workshop

This three-hour PyLadiesCon 2026 workshop goes from "what is an agent?" to a working MCP server with tools, an interactive MCP App, elicitation-based purchase confirmation, and an agent skill served from the server. It uses FastMCP for the server and GitHub Copilot in VS Code or Claude Code Desktop as the MCP client. Everything runs from the [python-mcp-workshop repository](https://github.com/pamelafox/python-mcp-workshop/), which has four exercise files and a solutions folder. The slides are at [pamelafox.github.io/python-mcp-workshop](https://pamelafox.github.io/python-mcp-workshop/). The recording is split into [part 1](https://www.youtube.com/watch?v=4Meenyw1rDw) (MCP basics through exercise 2) and [part 2](https://www.youtube.com/watch?v=4lYrMsqWqQk) (MCP Apps, elicitation, skills, and next steps).

## Table of contents

- [Hands-on workshop: build MCP servers in Python](#hands-on-workshop-build-mcp-servers-in-python)
- [MCP 101](#mcp-101)
- [Coding agents + MCP](#coding-agents-mcp)
- [Building an MCP server](#building-an-mcp-server)
- [MCP Apps and elicitation](#mcp-apps-and-elicitation)
- [Agent skills](#agent-skills)
- [Next steps](#next-steps)
- [Q&A](#qa)

## Hands-on workshop: build MCP servers in Python

![Title slide: Hands-on workshop, Build MCP servers in Python, Pamela Fox](slide_images/slide_1.png)
[Watch from 00:00](https://www.youtube.com/watch?v=4Meenyw1rDw&t=0s)

This is a hands-on workshop: the goal is to leave with running code, not just an understanding of MCP. MCP has become a core building block of the AI ecosystem, so everyone should build at least one MCP server. The exercises run in GitHub Codespaces or locally, and you can work through them at your own pace using the [repository](https://github.com/pamelafox/python-mcp-workshop/).

## MCP 101

![Section heading: MCP 101](slide_images/slide_6.png)
[Watch from 09:57](https://www.youtube.com/watch?v=4Meenyw1rDw&t=597s)

Explaining MCP requires first explaining how AI agents work, because the agent loop explains why MCP is designed the way it is.

### AI agents

![Agent loop diagram: user query, LLM, tools, goal](slide_images/slide_7.png)
[Watch from 10:03](https://www.youtube.com/watch?v=4Meenyw1rDw&t=603s)

An AI agent uses an LLM to run tools in a loop to achieve a goal. It keeps calling tools until it decides it has enough information to answer the original user query. This is the definition [Simon Willison settled on in 2025](https://simonwillison.net/2025/Sep/18/agents/). Agents are often augmented with context from files, docs, or databases, with memory of user preferences or best practices across a session or project, and with human approvals, where the agent asks before running a tool or asks the user a question. At its heart, though, an agent is a tool-calling loop.

### AI agents are used on a daily basis

![Categories of agents with a screenshot of a chat assistant running web search tools](slide_images/slide_8.png)
[Watch from 11:33](https://www.youtube.com/watch?v=4Meenyw1rDw&t=693s)

Developers mostly use coding agents: GitHub Copilot, Claude Code, Codex, and Pi. Consumer chatbots like ChatGPT, M365 Copilot, and Gemini have become agents too, because they now have tools such as web search, code interpreter, and access to your M365 or Google account. Assistants like OpenClaw, Hermes, Meta Muse, and Grok Bot go further, with daily cron jobs, tight integrations, and much more autonomy. That autonomy means more risk, and most "agent gone wild" stories involve assistants with broad access.

### Build your own agents

![Agent frameworks: LangChain, Microsoft Agent Framework, Pydantic AI](slide_images/slide_9.png)
[Watch from 13:34](https://www.youtube.com/watch?v=4Meenyw1rDw&t=814s)

You can build your own agent when you need an agentic loop in a server workflow or a custom chat front end. LangChain was the original LLM framework and is available in Python and JavaScript. Microsoft Agent Framework integrates well with Microsoft technologies and supports Python, .NET, and Go. Pydantic AI, from the Pydantic team, is a good choice if you care about type safety. All of these can connect to the MCP servers built in this workshop. These days, more developers build context for agents as MCP servers than build agents themselves, because most people want to keep using their favorite agent and just give it access to the right tools and data.

### The agentic loop in action

![Bakery reorder example showing a sequence of dependent tool calls](slide_images/slide_10.png)
[Watch from 15:22](https://www.youtube.com/watch?v=4Meenyw1rDw&t=922s)

A bakery chatbot gets the question "Can I reorder my last bakery order for pickup today?" The LLM calls `find_customer("Pamela")` and gets back a customer ID. It then calls `get_last_order` with that ID, `check_inventory` on the returned items, and `find_substitute` for the sold-out baguette. Finally it answers that it can reorder with sourdough instead. The model cannot plan every call up front, because each call depends on the previous result. The LLM only says which tool to call and with what arguments. It never runs the tool itself.

### Agents rely on LLM tool-calling

![Diagram: LLM suggests a tool call, agent runtime executes it, result goes back to the LLM](slide_images/slide_11.png)
[Watch from 16:53](https://www.youtube.com/watch?v=4Meenyw1rDw&t=1013s)

Modern LLMs are post-trained to call tools. The LLM sees the available tools and their descriptions, then suggests a tool name and arguments. The agent runtime, such as GitHub Copilot or Claude Code, runs the actual code, or forwards the call to an MCP server that runs it. The tool result is sent back to the LLM as context, and the LLM decides whether to call another tool or answer. This boundary matters for security: the model produces a structured request, and the application decides whether to allow it.

### MCP: Model Context Protocol

![MCP connects an AI agent to a database, Slack, and GitHub](slide_images/slide_12.png)
[Watch from 17:43](https://www.youtube.com/watch?v=4Meenyw1rDw&t=1063s)

[MCP](https://modelcontextprotocol.io/) is the open standard that tells agent runtimes how to discover tools on a server and how to call them. It came from Anthropic and was quickly adopted across the industry, and it is now the standard way for agents of all kinds to call tools on other servers. Why not just use APIs? Plain APIs are not standardized enough for agents to reliably figure out which tools exist and how to call them. MCP standardizes one level above APIs. If you already have an API, it is often easy to wrap it in MCP, and FastMCP can even generate a server from an OpenAPI schema. Why not just use CLIs? CLIs only work locally, while many agents run over a network and need to reach data elsewhere, so a protocol that works over HTTP helps.

### MCP architecture

![MCP architecture: a host with two clients connecting to two servers](slide_images/slide_13.png)
[Watch from 19:58](https://www.youtube.com/watch?v=4Meenyw1rDw&t=1198s)

An MCP server exposes tools (functions the LLM can call), resources (read-only data), prompts (instruction templates), and now skills. An MCP host is the application that connects to servers, like Claude Code, GitHub Copilot, or Kiro. When the host connects to a server, it creates a separate MCP client for that server, and the client sends all requests over the MCP protocol. "Host" and "client" are often used interchangeably, but strictly the host is the app and the client is the per-server connection, typically an MCP client class in Python.

### MCP client/server request flow

![JSON-RPC messages for tools/list and tools/call](slide_images/slide_14.png)
[Watch from 21:16](https://www.youtube.com/watch?v=4Meenyw1rDw&t=1276s)

MCP uses JSON-RPC 2.0 over HTTP. When you first add a server, the client sends a `tools/list` request, and the server returns each tool's name, description, and `inputSchema` (its arguments). When the LLM wants to use a tool, the client sends `tools/call` with the tool name and the arguments the LLM suggested. The server executes the tool and returns content, which the client passes back to the LLM.

Each client maps to exactly one server. In the [Python MCP SDK](https://github.com/modelcontextprotocol/python-sdk) client, you create a client for a specific server and then call tools on it, so a host that uses several servers opens several clients.

### MCP clients

![List of clients with strong MCP support and a feature support table](slide_images/slide_15.png)
[Watch from 28:22](https://www.youtube.com/watch?v=4Meenyw1rDw&t=1702s)

Clients with the strongest MCP support include Claude Code, Claude Desktop, VS Code with GitHub Copilot, and goose, plus testing tools MCPJam Inspector and MCP Inspector. Across 100+ [clients](https://modelcontextprotocol.io/clients), support varies: every client supports tools, but only about 43 of 113 support prompts, 47 support resources, and 16 support OAuth with dynamic client registration, elicitation, or MCP Apps (10). To check which features your target clients support, use [caniuse.dev](https://caniuse.dev/), built by the MCPJam team and inspired by caniuse.com for browser features.

## Coding agents + MCP

![Section heading: Coding agents + MCP](slide_images/slide_16.png)
[Watch from 29:57](https://www.youtube.com/watch?v=4Meenyw1rDw&t=1797s)

### Coding agent: VS Code + GitHub Copilot

![Adding MCP servers in VS Code via Extensions or .mcp.json, and using them from Copilot chat](slide_images/slide_17.png)
[Watch from 30:05](https://www.youtube.com/watch?v=4Meenyw1rDw&t=1805s)

VS Code offers several ways to add MCP servers. You can browse a gallery, use the command palette, edit a global user configuration, or add a `.mcp.json` file to a repository. Once a server is added, its tools appear in Copilot chat with approval prompts and structured results.

### Demo: adding MCP servers in VS Code

![VS Code customizations dialog listing MCP servers in the workspace and user scopes](video_frames/vscode_mcp_gallery.png)
[Watch from 30:41](https://www.youtube.com/watch?v=4Meenyw1rDw&t=1841s)

The customizations menu (a puzzle icon in the chat box) opens a gallery that covers both MCP servers and skills. From there you can browse public marketplaces for servers like Atlassian, Azure DevOps, or Box. Some organizations also run internal MCP marketplaces. Servers you configure yourself go in one of two places. The global user configuration (on a Mac, `mcp-config.json` under the Copilot settings folder) holds servers you want in every project. A repository-level `.mcp.json` holds servers that should always be used with that repo. `.mcp.json` is a standard shared by multiple coding agents. Think twice before committing it to a shared repo, since colleagues may not want those servers.

![Workspace customizations showing the mslearn server from .mcp.json](video_frames/vscode_workspace_mcp.png)
[Watch from 33:58](https://www.youtube.com/watch?v=4Meenyw1rDw&t=2038s)

Once `.mcp.json` lists the Microsoft Learn server, VS Code starts it automatically, and the customizations dialog shows it under **Workspace**. Copilot can then answer questions like "Does Azure support MCP?" by searching Microsoft docs. Built-in MCP servers can also appear alongside workspace and user servers.

### Coding agent: Claude Code Desktop

![Adding the Hugging Face server to .mcp.json and connecting it in the Claude Code sidebar](slide_images/slide_18.png)
[Watch from 35:23](https://www.youtube.com/watch?v=4Meenyw1rDw&t=2123s)

Claude Code also reads `.mcp.json`, so the same file works for both agents. For authenticated servers like Hugging Face (`https://huggingface.co/mcp?login`), select **Connect** next to the server under **Connectors** in the session sidebar and complete the OAuth flow in the browser. Claude Code then calls the server's tools and shows each call's inputs and outputs. The workshop uses Claude Code Desktop rather than the CLI because only the desktop app renders MCP Apps.

![Claude Code Desktop answering a research question with Hugging Face tools, with Connectors in the sidebar](video_frames/claude_code_connectors.png)
[Watch from 35:23](https://www.youtube.com/watch?v=4Meenyw1rDw&t=2123s)

In the Code view, the sidebar lists connectors from `.mcp.json`: Huggingface, Product store, and Mslearn. Claude Code calls servers "connectors", which is a friendlier term for what is usually an MCP server underneath.

![Claude Explore tab with the Add custom connector dialog asking for a server URL](video_frames/claude_custom_connector.png)
[Watch from 36:11](https://www.youtube.com/watch?v=4Meenyw1rDw&t=2171s)

The **Explore** tab has a connectors directory and an **Add custom connector** option, which asks for an MCP server URL like `https://mcp.example.com/mcp`. In the Claude Code CLI, use `claude mcp add --transport http <name> <url>`, and inside the CLI, `/mcp` manages servers. The GitHub Copilot CLI works much the same way.

### Many coding agents speak MCP

![Table of how VS Code, Claude Code, Codex, and other agents add remote MCP servers](slide_images/slide_19.png)
[Watch from 38:09](https://www.youtube.com/watch?v=4Meenyw1rDw&t=2289s)

Configuration formats differ, but every agent needs the same information: a URL for remote servers or a command for local ones. VS Code and Claude Code share `.mcp.json` with `"type": "http"` and a `"url"`. Claude Code also offers `claude mcp add --transport http mslearn URL`, and Codex uses `codex mcp add mslearn --url URL`. For goose, Pi, and others, look in the docs for "remote" or "Streamable HTTP" servers. Most agents support both repo-specific and user-wide servers. Claude Code Desktop only works on local folders, not Codespaces. Feature support varies across agents, especially for newer features like MCP Apps and elicitation.

### Adding an MCP server is a trust decision

![Three trust questions: who runs it, what can it do, what comes back](slide_images/slide_20.png)
[Watch from 38:36](https://www.youtube.com/watch?v=4Meenyw1rDw&t=2316s)

An MCP server gives the agent new abilities and acts with your access, so don't add servers casually. Local servers run code on your machine, and remote servers see every request you send. Some tools only read, while others change files, repositories, or shared services. Tool descriptions and results are untrusted input: even public content can contain prompt injection that steers the agent. Many servers use your API key or OAuth login, so they can reach your real data and may be able to perform destructive operations. You stay in control at two moments: when you connect a server, and each time a tool is called.

### Inspecting a tool call

![Annotated VS Code approval dialog for Create Pull Request](slide_images/slide_21.png)
[Watch from 39:37](https://www.youtube.com/watch?v=4Meenyw1rDw&t=2377s)

Before approving a call, check four things. Which tool? A write tool deserves more scrutiny than a search. What arguments? Read exactly what will be sent. What changes? Remote state means other people will see it. For how long? Session approval skips future prompts. Skip anything surprising. Trusting a server enough to start it is not blanket approval for every action. Approval behavior depends on the agent and your settings. Some people run VS Code in "allow all" mode, some organizations disallow that, and Claude Code by default did not prompt before calling the Microsoft Learn tools.

### Exercise 1: connect your coding agent to an MCP server

![Exercise 1: open the repo, set up a coding agent, connect Microsoft Learn MCP, bonus authenticated server](slide_images/slide_22.png)
[Watch from 40:21](https://www.youtube.com/watch?v=4Meenyw1rDw&t=2421s)

[exercise1.md](https://github.com/pamelafox/python-mcp-workshop/blob/main/exercise1.md) covers environment setup and connecting a public MCP server. GitHub Codespaces is the easiest path: it only needs a GitHub account and works with the free Copilot plan. You can also run locally with VS Code and Dev Containers, or with Python, uv, and Node.js installed (Node is needed for the inspector tools). For a local setup, clone the repo, `cd` into it, and run `uv sync`. The exercise has instructions for GitHub Copilot and Claude Code Desktop. Claude Code has no free tier, so it requires at least the $20 Pro plan.

### Demo: creating a Codespace

![GitHub repository page with the Codespaces tab and Create codespace on main button](video_frames/create_codespace.png)
[Watch from 43:04](https://www.youtube.com/watch?v=4Meenyw1rDw&t=2584s)

On the repository page, select **Code**, then the **Codespaces** tab, then **Create codespace on main**. A new tab opens VS Code in the browser, backed by a Docker container on a GitHub server with Python, uv, and Node.js already installed. Startup takes a few minutes while the container builds. When asked whether you trust the authors, select trust: VS Code uses a per-project trust model. You don't need to select **Sign in** for Copilot, because the chat works on the free tier with lower-cost models. Say "hello" in Copilot chat to confirm the agent works.

### Demo: connecting the Microsoft Learn MCP server

![Codespace with .mcp.json showing a Running code lens above the mslearn server](video_frames/codespace_mcp_json.png)
[Watch from 47:02](https://www.youtube.com/watch?v=4Meenyw1rDw&t=2822s)

The repo already contains an empty `.mcp.json`. Replace it with the configuration from the exercise, which points `mslearn` at `https://learn.microsoft.com/api/mcp`. VS Code immediately shows code lens buttons above the server (**Running | Stop | More...**). You can use them to stop the server or open its output log for debugging. Start a new chat session after adding a server so the agent sees the new tool definitions, then ask "What tools do you have from the mslearn MCP server?" It should list Microsoft Docs Search, Microsoft Docs Fetch, and Microsoft Code Sample Search.

![Copilot asking for approval to call the mslearn Microsoft Docs Search tool](video_frames/tool_approval_mslearn.png)
[Watch from 48:51](https://www.youtube.com/watch?v=4Meenyw1rDw&t=2931s)

Ask a question that needs the tools: "What kind of GPUs are available for Azure Container Apps?" With manual permissions, Copilot asks for approval and shows the search query it built from your question. **Allow Once** prompts again on every call, while **Allow in this Session** lets it call the tool for the rest of the chat. After approval it runs the tool, answers that Container Apps offers NVIDIA T4 and A100 GPUs, and links to the source docs.

![Claude Code Desktop answering the same GPU question using the mslearn server](video_frames/claude_code_mslearn_answer.png)
[Watch from 50:01](https://www.youtube.com/watch?v=4Meenyw1rDw&t=3001s)

In Claude Code Desktop, the same question uses the mslearn server from `.mcp.json` and answers with both serverless consumption GPU profiles and dedicated GPU profiles. Claude Code did not ask for permission before calling the tool, a sign that different agents take different default approaches to approvals.

### Demo: bonus authenticated server (Hugging Face)

![VS Code prompt to open the Hugging Face OAuth URL in an external browser](video_frames/huggingface_oauth_prompt.png)
[Watch from 52:52](https://www.youtube.com/watch?v=4Meenyw1rDw&t=3172s)

The bonus step adds an authenticated server. Auth is not a focus of this workshop, but the Hugging Face MCP server is a good example of a login flow. Add `huggingface` to `.mcp.json` with the URL `https://huggingface.co/mcp?login` (remember the comma between JSON entries). The code lens then shows **Authentication required**. Select it, choose **Authenticate**, and confirm opening the long OAuth URL. In the browser, grant VS Code access and authorize, then close the window. The server switches to running, and every request now sends your OAuth token.

![VS Code Tools customization listing Hugging Face tools such as User Info and Hub search](video_frames/huggingface_tools.png)
[Watch from 56:41](https://www.youtube.com/watch?v=4Meenyw1rDw&t=3401s)

The **Tools** view in the customizations dialog lets you expand each server to see its tools. This is often more useful than the **MCP Servers** view, which only shows which servers are enabled. Hugging Face exposes tools for user info, repository details, Hub search for models, datasets, and papers, and even image generation.

![Claude permission page asking to grant Claude Code access to a Hugging Face account](video_frames/claude_huggingface_authorize.png)
[Watch from 1:02:30](https://www.youtube.com/watch?v=4Meenyw1rDw&t=3750s)

In Claude Code Desktop, finding the OAuth flow is less obvious. Start a new session, open the sidebar, select **Connect** next to Huggingface under Connectors, and approve on the Hugging Face permission page. The connector then shows six tools.

### Demo: troubleshooting MCP setup in VS Code

![Command palette prompt to enter an MCP server URL](video_frames/mcp_add_server_command.png)
[Watch from 57:30](https://www.youtube.com/watch?v=4Meenyw1rDw&t=3450s)

If no **Start** button appears in `.mcp.json`, the file name or syntax is usually wrong. It must be exactly `.mcp.json` with a top-level `"mcpServers"` key holding an object of servers. As an alternative, open the command palette (Cmd+Shift+P), run **MCP: Add Server**, pick **HTTP**, enter the URL and a name, and choose **Workspace**. VS Code writes a correctly formatted entry to `.mcp.json`. To debug a server that won't start, run **MCP: List Servers**, pick the server, and select **Show Output**. If Copilot chat replies "Sorry, something went wrong", the problem is with the Copilot connection rather than MCP. Try **Developer: Reload Window**, creating a new codespace, or a separate GitHub account. Work laptops sometimes block these flows.

## Building an MCP server

![Section heading: Building an MCP server](slide_images/slide_23.png)
[Watch from 1:09:45](https://www.youtube.com/watch?v=4Meenyw1rDw&t=4185s)

### Python MCP frameworks

![Table comparing the official python-sdk and FastMCP](slide_images/slide_24.png)
[Watch from 1:09:57](https://www.youtube.com/watch?v=4Meenyw1rDw&t=4197s)

The official [Python SDK](https://github.com/modelcontextprotocol/python-sdk) lives in the Model Context Protocol GitHub org and is maintained by Marcelo Trylesinski, who also maintains Uvicorn and Starlette. It is a tier-one SDK that tracks the spec closely and has both server and client classes, and it handles transports, message cycles, tools, resources, and prompts. Always use at least an official SDK. An agent might think it can write MCP from scratch, but the protocol is more complicated than it looks. The recommended choice is [FastMCP](https://gofastmcp.com/), from the company Prefect. It builds on the official SDK and adds auth providers (Google, GitHub, Azure, Auth0, and more), server composition, proxying, OpenAPI and FastAPI integration, deployment utilities, logging, OpenTelemetry, and strong MCP Apps support. Think of it as the Django of MCP: batteries included.

### FastMCP server skeleton

![FastMCP server skeleton code](slide_images/slide_25.png)
[Watch from 1:12:27](https://www.youtube.com/watch?v=4Meenyw1rDw&t=4347s)

```python
from fastmcp import FastMCP

mcp = FastMCP("Expenses tracker")

# Define tools, prompts, and resources here...

if __name__ == "__main__":
    mcp.run(transport="http", host="127.0.0.1", port=8420)
```

Add `fastmcp` to your dependencies, construct the server with a descriptive name (the name is sent to the LLM), define tools and other features, and run it over HTTP on a local port. See [gofastmcp.com](https://gofastmcp.com/) for docs.

### MCP transports: STDIO vs. HTTP

![Comparison table of STDIO and Streamable HTTP transports](slide_images/slide_26.png)
[Watch from 1:13:15](https://www.youtube.com/watch?v=4Meenyw1rDw&t=4395s)

With STDIO, the client config gives a command such as `fastmcp run server.py`, and the client launches the server process. Early MCP was all STDIO, but the ergonomics are poor. Every user's machine needs the right runtime (uv, Python, or a working Node install) to run that command. Streamable HTTP runs the server first and gives the client a URL like `http://localhost:8420/mcp`. Every agent speaks HTTP, nothing extra has to be installed locally, and it is how servers are deployed and secured with OAuth in production. The exercises only use HTTP, though you will still see STDIO servers, especially in Node. See [running a server](https://gofastmcp.com/deployment/running-server) for details.

### Tool with FastMCP

![add_expense tool defined with FastMCP and Annotated type hints](slide_images/slide_27.png)
[Watch from 1:15:12](https://www.youtube.com/watch?v=4Meenyw1rDw&t=4512s)

```python
@mcp.tool
async def add_expense(
    date: Annotated[date, "Date of the expense in YYYY-MM-DD format"],
    amount: Annotated[float, "Positive numeric amount of the expense"],
    category: Annotated[Category, "Category label"],
    description: Annotated[str, "Human-readable description of the expense"],
    payment_method: Annotated[PaymentMethod, "Payment method used"],
) -> str:
    """Add a new expense to the expenses.csv file."""
```

FastMCP turns a decorated Python function into an MCP tool. Everything is async, similar to FastAPI. The function name, parameter names, `Annotated` descriptions, and docstring all go to the LLM, so writing them well is a form of prompt engineering. Use enums like `Category` and `PaymentMethod` whenever there is a limited set of values. If you don't constrain the LLM, it will invent its own values and you have to handle them. Be most careful with free-text `str` parameters, because output varies a lot by model: some will be verbose, some terse. Return types can be strings, JSON dicts, or even binary data like images. Here the tool returns a message so the LLM knows the expense was added, or returns an error. The [full example](https://github.com/pamelafox/python-mcp-workshop/blob/main/servers/expenses_tracker.py) writes to a CSV file; a real server would write to a database.

### Tool signature → JSON schema

![A tool signature next to its generated JSON schema](slide_images/slide_28.png)
[Watch from 1:19:26](https://www.youtube.com/watch?v=4Meenyw1rDw&t=4766s)

FastMCP converts the tool signature into a JSON Schema with `name`, `description`, and `inputSchema`. Python types map to JSON types (`date` becomes a string with `"format": "date"`, `float` becomes `number`), `Annotated` strings become property descriptions, enums become string enums, and parameters without defaults are listed as `required`. Optional Python arguments are left out of `required`. The LLM uses this schema to decide which tool to call and what arguments to pass.

### Run the server

![Running the expenses tracker server and pointing the agent at the local URL](slide_images/slide_29.png)
[Watch from 1:20:28](https://www.youtube.com/watch?v=4Meenyw1rDw&t=4828s)

Start the server with `uv run servers/expenses_tracker.py`. The log shows Uvicorn running on `http://0.0.0.0:8000`. Add `http://localhost:8000/mcp` to `.mcp.json` (the file also has an **Add Server** button), and VS Code connects automatically. Server logs show every request as `POST /mcp`, because JSON-RPC puts the actual method name in the request body, so plain HTTP logs don't show which tool was called.

### Demo: calling the expenses tracker from Copilot

![Copilot chat with the Add Expense tool call expanded to show input and output](video_frames/add_expense_tool_call.png)
[Watch from 1:21:58](https://www.youtube.com/watch?v=4Meenyw1rDw&t=4918s)

The prompt "I bought $30 worth of Ghirardelli ice cream yesterday on my Visa" makes Copilot call `add_expense`. When debugging, expand the agent's tool calls to see exactly what happened. Coding agents hide tool details in different ways. Here the input shows `amount: 30`, `category: "food"`, the inferred date, the description "Ghirardelli ice cream", and `payment_method: "visa"`. The LLM picked valid enum values. The output is "Successfully added expense", and a new row appears in `expenses.csv`.

### Test with MCP Inspector or MCPJam

![MCP Inspector and MCPJam commands and descriptions](slide_images/slide_30.png)
[Watch from 1:23:12](https://www.youtube.com/watch?v=4Meenyw1rDw&t=4992s)

Inspectors are like Postman for MCP: they let you call tools directly without going through an LLM. MCP Inspector (`npx @modelcontextprotocol/inspector`) is the official tester from the MCP org. It covers the standard parts of a server and shows tools, resources, prompts, and raw messages. [MCPJam](https://www.mcpjam.com/) (`npx @mcpjam/inspector@latest`) has a friendlier UI and more advanced features, and is the usual choice. A good debugging loop is server logs first, then Inspector or MCPJam, then the LLM client last, so you verify the server before adding the uncertainty of model-driven tool calls.

### Exercise 2: build your own MCP server

![Exercise 2: write list_products and buy_product, run over HTTP, test with an inspector](slide_images/slide_31.png)
[Watch from 1:25:20](https://www.youtube.com/watch?v=4Meenyw1rDw&t=5120s)

[exercise2.md](https://github.com/pamelafox/python-mcp-workshop/blob/main/exercise2.md) builds a store server with `list_products` and `buy_product` tools, runs it over HTTP, connects your agent, and tests it with MCP Inspector or MCPJam. You can still build and inspect the server even if your coding agent isn't working. Every step has a solution in the `solutions` folder.

### Demo: building the ice cream store server

![store_server.py with the Ice Cream Store name and an INVENTORY dictionary](video_frames/store_server_inventory.png)
[Watch from 1:25:50](https://www.youtube.com/watch?v=4Meenyw1rDw&t=5150s)

Create `servers/store_server.py` from the skeleton in the exercise, name the server (here `FastMCP("Ice Cream Store")`), and fill in the inventory: a dict of dicts mapping product names to price and quantity, such as Mint Chip, Choco Chip, Dark Chocolate, and Pistachio. The `list_products` tool just returns `INVENTORY` with a return type of `dict[str, dict]`. Returning structured data works, but it is not the only option. A CSV-formatted string is very token-efficient and LLMs understand CSV well, while JSON is more verbose.

![buy_product tool with Annotated parameters and ToolError checks](video_frames/buy_product_code.png)
[Watch from 1:29:47](https://www.youtube.com/watch?v=4Meenyw1rDw&t=5387s)

```python
@mcp.tool
async def buy_product(
    product_name: Annotated[str, "Name of the product, based on the products list tool result"],
    product_quantity: Annotated[int, "Number of scoops to buy, based on availability from list tool"],
) -> str:
    """Buy a product from the store, reducing its inventory."""
    if product_name not in INVENTORY:
        raise ToolError(f"{product_name} not in INVENTORY")
    if (INVENTORY[product_name]["quantity"] - product_quantity) < 0:
        raise ToolError(f"{product_name} supplies not high enough")
    INVENTORY[product_name]["quantity"] -= product_quantity
    return f"Purchased {product_name}, {product_quantity} scoops"
```

The parameter descriptions hint that the LLM should call `list_products` first. An enum for `product_name` would be stricter. For errors, raise FastMCP's `ToolError` instead of returning an error string. MCP has a specific way to mark tool results as errors, and people often forget to use it. You can constrain the schema further, for example requiring `quantity >= 1`. If Copilot is signed in, it will happily write this code for you.

![Terminal showing the Ice Cream Store MCP server starting on port 8420](video_frames/store_server_running.png)
[Watch from 1:36:07](https://www.youtube.com/watch?v=4Meenyw1rDw&t=5767s)

Run `uv run servers/store_server.py` in the terminal. The server starts with streamable HTTP on `http://127.0.0.1:8420/mcp`. Then add a `product-store` entry pointing at that URL to `.mcp.json`. Code lenses can take a few seconds to appear.

### Demo: testing the store server from Copilot

![Copilot asking to approve two parallel buy_product calls](video_frames/parallel_buy_approvals.png)
[Watch from 1:37:05](https://www.youtube.com/watch?v=4Meenyw1rDw&t=5825s)

When testing in the same VS Code window where the server code lives, close the server file so the agent answers from the tool listing rather than by reading your implementation. Ask "What tools do you have from the product-store MCP server?", then "What products are available?" and approve the `list_products` call. Asking to "buy 1 mint chip and 2 choco chip" makes Copilot call `buy_product` twice in parallel, because the tool only buys one product at a time. That suggests a design improvement: a tool that accepts multiple items would cut down on round trips. A follow-up "what's current inventory?" confirms the quantities went down. In Claude Code Desktop, update `.mcp.json`, start a new session, and make sure the port matches. A connector showing **Reconnect** usually means the server isn't running.

### Demo: MCP Inspector in Codespaces

![Codespaces Ports tab showing the product store server's forwarded address and visibility](video_frames/codespaces_ports_tab.png)
[Watch from 1:40:22](https://www.youtube.com/watch?v=4Meenyw1rDw&t=6022s)

Locally, the inspector can just use `localhost`. In Codespaces, the server runs on a remote container, so you need its forwarded URL. In the **Ports** tab, right-click the row for port 8420, set **Port Visibility** to **Public** (anyone with the URL can then reach it, which is fine for a test server), and copy the forwarded address.

![MCP Inspector with the ice-cream-shop server connected over Streamable HTTP](video_frames/inspector_connected.png)
[Watch from 1:41:44](https://www.youtube.com/watch?v=4Meenyw1rDw&t=6104s)

In a second terminal, run `npx @modelcontextprotocol/inspector`. npx installs the packages just for that process, not globally. The inspector opens on its own forwarded URL. Choose **Add Servers**, then **Add manually**, give it an ID, set the transport to **Streamable HTTP**, and paste the forwarded address with `/mcp` appended, since FastMCP serves its endpoint at `/mcp` by default. Then connect.

![MCP Inspector Tools tab executing buy_product with Choco Chip and quantity 2](video_frames/inspector_buy_product.png)
[Watch from 1:43:27](https://www.youtube.com/watch?v=4Meenyw1rDw&t=6207s)

The **Tools** tab lists `buy_product` and `list_products`. Running `list_products` shows the dict as structured output. Running `buy_product` with Choco Chip and 2 shows the result immediately, along with a history of runs.

### Demo: MCPJam

![MCPJam playground with Claude, ChatGPT, and Cursor panes and the store server's tools](video_frames/mcpjam_playground.png)
[Watch from 1:44:40](https://www.youtube.com/watch?v=4Meenyw1rDw&t=6280s)

Stop the inspector and run `npx @mcpjam/inspector@latest` in the same terminal. The first run installs more packages and may show dependency warnings. In Codespaces, the page loses its token when opened on the forwarded URL, so paste the full token link from the terminal into the landing page. Then connect using the forwarded server URL plus `/mcp`. Decline the prompt to let agents use your browser, since this exercise doesn't need it. The playground runs emulations of multiple clients side by side, Claude, ChatGPT, and Cursor by default, so you can spot differences in how your server behaves across agents. The MCPJam team, who also built caniuse.dev, regularly shares learnings about MCP server design on social media.

![MCPJam showing the raw JSON-RPC result for buy_product with content, isError, and structuredContent](video_frames/mcpjam_raw_result.png)
[Watch from 1:50:03](https://www.youtube.com/watch?v=4Meenyw1rDw&t=6603s)

Calling `buy_product` from MCPJam shows the full JSON-RPC result. `_meta` holds server metadata. `content` holds the actual result and can include other content types like images. `isError` is a top-level flag that is `true` when the tool raised a `ToolError`. `structuredContent` holds the structured return value. For a basic server MCPJam adds little over the official inspector, but it shines for OAuth, events, tasks, WebMCP, and built-in evaluations.

If the inspector says "Forbidden" in Codespaces, open the forwarded URL in the browser with the globe icon. The root should show "Not Found" and `/mcp` should return a JSON-RPC error, because you can't send a GET request to that endpoint. Both responses mean the port is public and reachable. Inside Codespaces, tools can't use `localhost` for the server, because each port is exposed through its own forwarded URL.

## MCP Apps and elicitation

![Section heading: MCP Apps and elicitation](slide_images/slide_32.png)
[Watch part 2 from 03:24](https://www.youtube.com/watch?v=4lYrMsqWqQk&t=204s)

MCP servers can do more than return plain strings. These features show the difference between an API and an MCP server.

### MCP as a collaboration protocol

![Three collaboration features: elicitations, MCP Apps, and tasks](slide_images/slide_33.png)
[Watch part 2 from 04:03](https://www.youtube.com/watch?v=4lYrMsqWqQk&t=243s)

MCP is a collaboration protocol, not just a way to call APIs. Sometimes agents run on their own overnight, but often you want to work back and forth with them. Three features turn agents from executors into collaborators. Elicitations let servers ask the user for structured input in the middle of a tool call, so agents can ask instead of guess. MCP Apps render interactive UI inside the client when a gallery, chart, or form presents information better than text. Tasks run long work without blocking, with progress updates and handling of partial failures. This workshop covers elicitations and apps.

### Elicitations

![Form mode and URL mode elicitation examples](slide_images/slide_34.png)
[Watch part 2 from 05:36](https://www.youtube.com/watch?v=4lYrMsqWqQk&t=336s)

Form mode presents a form in the client to collect structured data, optionally validated against a schema. Use it to clarify parameters, such as metric or imperial units, and to confirm before write operations. Many servers always confirm destructive operations, like "Are you sure you want to delete 20 million rows?" URL mode sends the user to a page out of band, for sensitive data that must not pass through the MCP client or LLM, such as API keys, OAuth, or payment details. You never want an LLM asking for your Visa number. Form mode must not be used for secrets.

### Form mode elicitation flow

![Sequence diagram: tools/call, InputRequiredResult, user input, retried tools/call](slide_images/slide_35.png)
[Watch part 2 from 07:47](https://www.youtube.com/watch?v=4lYrMsqWqQk&t=467s)

The client calls a tool. The server decides it needs more information and returns an `InputRequiredResult` containing an `elicitation/create` request with `mode: "form"`. The client renders the form, the user fills it in, and the client retries the same `tools/call` with the original arguments plus the user's response. With that extra information, the server can finish the tool call. This is the flow in the 2026-07-28 protocol version. Older versions sent a server-to-client request in the middle of the call instead.

### Elicitations in FastMCP

![remove_expenses_for_date tool returning an InputRequiredResult in round one and reading the answer in round two](slide_images/slide_36.png)
[Watch part 2 from 08:56](https://www.youtube.com/watch?v=4lYrMsqWqQk&t=536s)

```python
@mcp.tool
async def remove_expenses_for_date(
  expense_date: Annotated[date, "Date to remove expenses for"],
  ctx: Context,
) -> str | InputRequiredResult:
  if ctx.input_responses is None:  # Round 1: ask
    return InputRequiredResult(
      result_type="input_required",
      input_requests={"confirm": ElicitRequest(
        method="elicitation/create",
        params=ElicitRequestFormParams(
          message=f"Delete expenses from {expense_date}?",
          requested_schema=CONFIRM_SCHEMA))})

  answer = ctx.input_responses["confirm"]  # Round 2: answer
  if answer.action != "accept" or not answer.content["confirm"]:
    return "Deletion cancelled."
  # Delete matching rows from expenses.csv ...
```

The tool runs twice. The return type `str | InputRequiredResult` signals it may elicit. In round one, `ctx.input_responses` is empty, so it returns a form schema with a boolean `confirm` field. In round two, FastMCP fills `ctx.input_responses`, and the tool reads the answer by the same key (`"confirm"`), checks for `accept`, and either cancels or deletes. For agents still on older protocol versions, FastMCP's `ctx.elicit()` sends the request mid-call. The [full example](https://github.com/pamelafox/python-mcp-workshop/blob/main/servers/expenses_tracker.py) handles both. See [FastMCP elicitation docs](https://gofastmcp.com/servers/elicitation).

### Demo: confirming a deletion with elicitation

![Copilot showing a Delete expenses form asking to delete 1 expense totaling $20.00, with Yes and No options](video_frames/elicitation_delete_expense.png)
[Watch part 2 from 10:59](https://www.youtube.com/watch?v=4lYrMsqWqQk&t=659s)

Asking Copilot to "delete avocado toast expense" makes it call the removal tool, and VS Code shows a **Delete expenses** form: "Delete 1 expense(s) from 2026-06-17 totaling $20.00?" with Yes and No. After you select Yes and submit, the client retries the call, and the tool reports the $20 avocado toast expense was deleted. The code is a bit unwieldy, but elicitation is important for servers with write operations, especially destructive ones. Elicitations also work in CLIs, which can present form-like prompts, so they have the broadest cross-agent support. Use them when you can.

### MCP Apps

![MCP Apps example uses, a flame graph mock, and servers like Storybook, Excalidraw, and Figma](slide_images/slide_37.png)
[Watch part 2 from 12:43](https://www.youtube.com/watch?v=4lYrMsqWqQk&t=763s)

MCP Apps let tools return interactive UI that renders inside chat, which is useful when prose is a poor interface: drag-and-drop ordering, flame graphs, form-based selection, or dashboards. Visual servers like Figma, Excalidraw, and Storybook are natural fits. Other servers use apps too: the GitHub MCP server returns an app for editing a PR description, and a closet MCP server can return a gallery of clothing photos.

### MCP Apps flow

![Sequence diagram of the MCP Apps flow between user, agent, app iframe, and server](slide_images/slide_38.png)
[Watch part 2 from 13:42](https://www.youtube.com/watch?v=4lYrMsqWqQk&t=822s)

An app is a tool call whose result is an app. When the user asks "show me analytics", the agent calls the tool, starts rendering the app in an iframe, and pushes the tool input and result into it. The result also goes back to the LLM. The user can interact with the app, and the app can request more tool calls through the host to get fresh data.

### Making MCP Apps with FastMCP

![Four paths to MCP Apps in FastMCP: Prefab Apps, FastMCPApp, custom HTML, generative AI](slide_images/slide_39.png)
[Watch part 2 from 14:26](https://www.youtube.com/watch?v=4lYrMsqWqQk&t=866s)

FastMCP offers four ways to build apps ([overview](https://gofastmcp.com/apps/overview)). Prefab Apps are the quickest: add `app=True` to a tool and return Prefab components, built-in Python wrappers for common UI like charts, tables, and filterable tables, so all your logic stays in Python. FastMCPApp is for multi-tool UIs that separate model-visible entry points from UI-only backend tools. Custom HTML gives full control with your own HTML, CSS, and JavaScript, which suits front-end developers and bespoke UIs like maps or 3D. Generative UI lets the model design a Prefab UI at runtime and run it in a sandbox. It sounds risky, but it is limited to Prefab components and gives users flexible custom visualizations.

### Prefab app with FastMCP

![render_expenses tool returning a PrefabApp table](slide_images/slide_40.png)
[Watch part 2 from 16:38](https://www.youtube.com/watch?v=4lYrMsqWqQk&t=998s)

```python
@mcp.tool(app=True)
def render_expenses() -> PrefabApp:
  """Render the expenses as an interactive table."""
  expenses = load_expenses_from_csv()
  with Column(gap=4) as view:
    Heading("Expenses")
    with Table():
      ...
  return PrefabApp(view=view)
```

`@mcp.tool(app=True)` marks a tool that returns an app, and it still needs a good docstring so the LLM knows when to call it. Prefab components come from the separate `prefab_ui` package, and nested Python `with` statements build the UI, which is an interesting way to write HTML. See the [full example](https://github.com/pamelafox/python-mcp-workshop/blob/main/servers/expenses_tracker.py).

### Demo: rendering expenses as an app

![Copilot chat rendering an Expenses table with date, amount, category, description, and payment columns](video_frames/prefab_expenses_table.png)
[Watch part 2 from 17:38](https://www.youtube.com/watch?v=4lYrMsqWqQk&t=1058s)

"Render my expenses" calls `render_expenses`, and VS Code embeds the Prefab table, a web page, directly in the chat. Apps only work in desktop or web agents, not CLIs, which can't render web pages. Plan a fallback. The client's metadata says whether it supports apps, so you can hide app tools from clients that don't support them, or have the tool return something else for those clients.

### Exercise 3: add an MCP App UI and elicitation

![Exercise 3: Prefab bar chart, inventory chart, buy and view again, confirm purchases](slide_images/slide_41.png)
[Watch part 2 from 18:59](https://www.youtube.com/watch?v=4lYrMsqWqQk&t=1139s)

[exercise3.md](https://github.com/pamelafox/python-mcp-workshop/blob/main/exercise3.md) adds a tool that returns a Prefab bar chart of inventory, then adds purchase confirmation with elicitation. To catch up, copy `solutions/exercise2/store_server.py`. Use VS Code or MCPJam, since terminal agents won't render the app.

### Demo: inventory chart app

![Copilot rendering an Inventory Levels bar chart from the product-store server](video_frames/prefab_inventory_chart.png)
[Watch part 2 from 19:47](https://www.youtube.com/watch?v=4lYrMsqWqQk&t=1187s)

Add the Prefab imports and a new `@mcp.tool(app=True)` tool that reads the inventory and passes it to Prefab's built-in bar chart: about five lines of code. After each change, restart the Python server (Ctrl+C, then `uv run` again), then stop and start the server from the code lens in `.mcp.json`, and start a new chat session. "Address already in use" means another terminal is still running the server, so stop that process first. Use a single terminal for the server to avoid this. If new tools don't appear, check that you edited the file you are actually running and not the solution file. "Render my ice cream store inventory chart" then shows an **Inventory Levels** chart with hover tooltips.

### Demo: confirming purchases with elicitation

![Copilot showing a Confirm purchase form: Buy 1x Croissant for $3.50?](video_frames/elicitation_confirm_purchase.png)
[Watch part 2 from 26:27](https://www.youtube.com/watch?v=4lYrMsqWqQk&t=1587s)

Add the elicitation imports and replace `buy_product` with the version from the exercise, which follows the same two-round pattern as the expenses tracker. After restarting, buying a product first shows VS Code's tool approval, then the elicitation form "Confirm purchase: Buy 1x Croissant for $3.50?" (the solution store is a bakery). Tool approval and elicitation are different: approval comes from the client, while the elicitation's title, message, and fields come from your server. Best practice is to repeat back exactly what the agent is about to do so the user confirms the real action.

## Agent skills

![Section heading: Agent skills](slide_images/slide_42.png)
[Watch part 2 from 30:19](https://www.youtube.com/watch?v=4lYrMsqWqQk&t=1819s)

MCP servers give agents new capabilities. Skills give agents the know-how to use them.

### What is an agent skill?

![Skill folder structure and an example SKILL.md for event-shopping-planner](slide_images/slide_43.png)
[Watch part 2 from 30:28](https://www.youtube.com/watch?v=4lYrMsqWqQk&t=1828s)

A skill is a folder with a `SKILL.md` file of instructions, plus optional scripts (often Python or bash), references, and assets. [Agent Skills](https://agentskills.io/) is an open format, originally from Anthropic, supported by GitHub Copilot, VS Code, Claude Code, Codex, and many others. The frontmatter needs a `name` and `description`, and the description tells the agent when to use the skill. The body is plain Markdown, for example: call `list_products` and never guess prices, read `references/quantity-guide.md`, present the plan as a table, and call `buy_product` only after approval. Frontier models do fine with little instruction, but skills make repeated workflows consistent and are easy to share with colleagues.

### How agents load skills

![Three steps: discover, activate, execute](slide_images/slide_44.png)
[Watch part 2 from 31:52](https://www.youtube.com/watch?v=4lYrMsqWqQk&t=1912s)

At startup, only each skill's name and description are in the LLM's context, so those fields are your prompt optimization surface. When a task matches a description, the agent reads the full `SKILL.md`, which can be long and detailed. Scripts and references load only when the instructions point to them. This is progressive disclosure. Test your description: the skill should activate when needed and stay quiet otherwise, because unnecessary context costs tokens and can hurt results. Most agents also let you invoke a skill directly, with `/event-shopping-planner` (or `$event-shopping-planner` in Codex).

### Where skills live

![Table of project and personal skill locations for GitHub Copilot, Codex, and Claude Code](slide_images/slide_45.png)
[Watch part 2 from 33:48](https://www.youtube.com/watch?v=4lYrMsqWqQk&t=2028s)

The standard location is `.agents/skills/` in a project and `~/.agents/skills/` for personal skills. GitHub Copilot also reads `.github/skills/` and `.claude/skills/` (plus `~/.copilot/skills/`). Codex uses `.agents/skills/`. Claude Code doesn't support the standard location yet and needs `.claude/skills/` or `~/.claude/skills/`. Project skills are committed with the repo, so everyone who works on it gets them. A common pattern is to start a skill in one repo and move it to its own repo once it is useful across projects, so it can be installed globally and shared.

### Pairing skills with MCP tools

![MCP server provides capabilities, skill provides know-how](slide_images/slide_46.png)
[Watch part 2 from 35:27](https://www.youtube.com/watch?v=4lYrMsqWqQk&t=2127s)

Skills and MCP servers are complementary, not competitors. An MCP server is usually data-centric: typed tool schemas, validation and errors, interactive UIs, and the same behavior for every agent. A skill is about process: which tools to call in what order, domain knowledge, output format, and workflow guardrails like "ask before buying". Skills are guidance, not guarantees. A skill can say "ask first", but only the server can enforce it, so put hard rules like purchase confirmation in the server with elicitation.

### Skills over MCP

![Code for serving a skill with SkillCatalogProvider and how the skills extension works](slide_images/slide_47.png)
[Watch part 2 from 36:53](https://www.youtube.com/watch?v=4lYrMsqWqQk&t=2213s)

```python
from fastmcp import FastMCP, Skill
from fastmcp.skills.provider import SkillCatalogProvider

planner = Skill.from_directory("skills/event-shopping-planner")

mcp = FastMCP("Bake & Take")
mcp.add_provider(SkillCatalogProvider([planner]))
```

With the [skills extension (SEP-2640)](https://modelcontextprotocol.io/seps/2640-skills-extension), servers can serve skills alongside tools, so anyone who installs the server also gets its skills. The server declares the `io.modelcontextprotocol/skills` extension. `skills/list` returns each skill's frontmatter and a file manifest with digests. Files are `skill://` resources that the agent reads on demand, so progressive disclosure still applies. The host asks before loading a server's skills. Skills over MCP share the server's connection, auth, and trust model, and update as soon as you deploy. Support arrived about a month before the workshop: VS Code 1.147+ and Claude Code Desktop support it, the Hugging Face server already serves skills, and the GitHub MCP server plans to. Check [caniuse.dev](https://caniuse.dev/) for other agents. FastMCP can point at one skill or a whole directory of skills.

### Agent plugins

![Agent plugin folder structure with plugin.json, skills, mcp.json, and client-specific folders](slide_images/slide_48.png)
[Watch part 2 from 38:12](https://www.youtube.com/watch?v=4lYrMsqWqQk&t=2292s)

[Agent plugins](https://agent-plugins.org/) are an open standard (version 1.0.0, with a steering committee from Amazon, Cursor, Microsoft, OpenAI, and Vercel) for packaging skills and MCP servers into one portable plugin. A plugin has `plugin.json` (name and spec version), `skills/` in the standard format, `mcp.json` for servers, and reverse-domain folders for client-specific extras like hooks. Each compatible agent decides how to install it and which permissions to grant. Support is broad, including Antigravity, Cursor, goose, Devin, ChatGPT, OpenHands, Kiro, Grok, and VS Code, but not Claude Code at the time of the workshop. The GitHub MCP server repo already ships an agent plugin.

### Three ways to ship a skill

![Comparison table: standalone folder, agent plugin, served over MCP](slide_images/slide_49.png)
[Watch part 2 from 39:17](https://www.youtube.com/watch?v=4lYrMsqWqQk&t=2357s)

A standalone folder in a repo or home directory works with nearly every coding agent. Install it by committing it or with `gh skill install` / `npx skills add`, and users pull or reinstall to update. It uses whatever servers the user has set up. An agent plugin bundles the servers it needs and is installed from the agent's plugin marketplace, but people who only install your MCP server won't get the skills. Serving over MCP means everyone gets the new version as soon as you deploy, and tools and skills share one server and sign-in. With an authenticated server, you can even personalize skills per user, for example serving different skills to different groups or templating user data into them. All three use the same `SKILL.md` format, so you can start standalone and move later. Broad support for skills over MCP is likely within a few months.

### Skill, MCP server, or plugin?

![Decision guide for choosing a skill, MCP server, or plugin](slide_images/slide_50.png)
[Watch part 2 from 40:35](https://www.youtube.com/watch?v=4lYrMsqWqQk&t=2435s)

If the agent needs live data or actions in another system, build an MCP server. If it needs a repeatable procedure or team know-how, write a skill. If that procedure is tied to one server's tools, serve the skill over MCP. If you want to share skills and servers as one package, make an agent plugin. These combine: a skill can call MCP tools, and a plugin can bundle both.

### Exercise 4: write an agent skill for your server

![Exercise 4: create an event-shopping-planner skill, add a reference, serve it from your server](slide_images/slide_51.png)
[Watch part 2 from 40:48](https://www.youtube.com/watch?v=4lYrMsqWqQk&t=2448s)

[exercise4.md](https://github.com/pamelafox/python-mcp-workshop/blob/main/exercise4.md) creates an `event-shopping-planner` skill, tries it with a brunch prompt, adds a quantity reference file, and serves the skill from the MCP server. Start a new chat after creating the skill so the agent discovers it. Claude Code users must use `.claude/skills/` instead of `.agents/skills/`. Serving over MCP requires VS Code 1.147+ or Claude Code Desktop.

### Demo: creating and invoking the skill

![SKILL.md open in the editor and the slash command menu listing event-shopping-planner](video_frames/skill_slash_command.png)
[Watch part 2 from 41:24](https://www.youtube.com/watch?v=4lYrMsqWqQk&t=2484s)

In VS Code, the quickest way to create a nested file is **New File**, then paste the full path (`.agents/skills/event-shopping-planner/SKILL.md`). VS Code creates the folders and opens the empty file. Paste in the skill from the exercise. Its description says to plan and buy products from the product-store server for an event, using the number of guests and budget. Typing `/` in chat shows autocomplete of built-in commands and skills. Seeing `/event-shopping-planner` in the list confirms the skill is installed.

Next, test whether the agent picks the skill on its own with "I'm hosting 12 people for brunch on Saturday, and I can spend $60. What should I get from the store?" The chat shows **Read skill event-shopping-planner**, then calls `list_products` as the skill instructs, and presents a purchase plan for approval.

### Demo: adding a reference file

![Copilot chat showing Read skill event-shopping-planner followed by Read quantity-guide.md](video_frames/skill_reads_quantity_guide.png)
[Watch part 2 from 44:12](https://www.youtube.com/watch?v=4lYrMsqWqQk&t=2652s)

Create `references/quantity-guide.md` inside the skill folder and update `SKILL.md` to link to it with a relative path. References can be any file. Running the same prompt now shows **Read skill** and then **Read quantity-guide.md**: the agent read the skill, saw the link, and pulled in the reference. Many people use this pattern as progressive documentation, gradually bringing more context into the window as needed, which works as long as the descriptions trigger reads at the right points.

### Demo: serving the skill from the MCP server

![VS Code asking to Allow Skills from product-store](video_frames/allow_skills_from_server.png)
[Watch part 2 from 46:06](https://www.youtube.com/watch?v=4lYrMsqWqQk&t=2766s)

Create `servers/skills/` and move the whole skill folder there, so it no longer exists in `.agents/skills/`. In `store_server.py`, import `Skill`, `SkillCatalogProvider`, and `Path`, then call `mcp.add_provider(SkillCatalogProvider([...]))` with the skill loaded from that directory. That's all it takes. The skill is served as `skill://` resources. Restart the server with `uv run`, then stop and start it in `.mcp.json`. When you run the brunch prompt again, VS Code first asks **Allow Skills from product-store?**, because it is cautious about loading skills from an MCP server.

![Chat showing Read skill with a long mcp:// resource ID as input](video_frames/skill_read_mcp_resource.png)
[Watch part 2 from 49:02](https://www.youtube.com/watch?v=4lYrMsqWqQk&t=2942s)

After you allow it, the agent reads the skill through a long `mcp://` resource ID, labeled as reading an MCP resource. It fetches `SKILL.md` from the server and then the quantity guide.

![Final inventory chart and summary: purchased 9 blueberry muffins and 9 croissants for $58.50](video_frames/skill_final_purchase.png)
[Watch part 2 from 49:43](https://www.youtube.com/watch?v=4lYrMsqWqQk&t=2983s)

The final run uses every feature from the workshop. The agent loads the skill from the server, reads the quantity guide, and presents a plan for approval as the skill says. It calls `buy_product`, which confirms each purchase through elicitation, then shows the inventory chart app. It bought 9 blueberry muffins and 9 croissants for $58.50, leaving $1.50 of the $60 budget. Claude Code added support for skills over MCP about two weeks before the workshop and gives a similar experience.

## Next steps

![Section heading: Next steps](slide_images/slide_52.png)
[Watch part 2 from 51:59](https://www.youtube.com/watch?v=4lYrMsqWqQk&t=3119s)

### Deploying MCP servers

![Deployment diagram: coding agent, auth provider, Python hosts running FastMCP, database, OpenTelemetry](slide_images/slide_53.png)
[Watch part 2 from 51:59](https://www.youtube.com/watch?v=4lYrMsqWqQk&t=3119s)

Personal servers can stay local, but servers for an organization should be deployed. An MCP server is just an HTTP service, so you can host it over Streamable HTTP on containers, serverless functions, or app services. The new protocol is stateless, which makes scaling across replicas easier. Add authentication with MCP's OAuth 2.1 flow using a [FastMCP auth provider](https://gofastmcp.com/servers/auth/authentication) like Entra, GitHub, Google, or Keycloak. Okta has the best support today, because MCP needs full OAuth plus some extras. Auth is the best way for users to identify themselves consistently across agents when servers access user data. Store state outside the process, in a database like PostgreSQL or Cosmos DB instead of a Python dict or local file. Observe tool calls with logs and OpenTelemetry, since agents will call your server in ways you didn't expect, but mask PII. Evaluate tool names and descriptions with real scenarios across several agents and models, using your own framework or a tool like MCPJam's built-in evals. The [python-mcp-demos](https://github.com/Azure-Samples/python-mcp-demos) repo shows FastMCP servers deployed to Azure Container Apps and Azure Functions with Keycloak and Entra auth.

### Security considerations

![Security checklists for building servers and for using servers and skills](slide_images/slide_54.png)
[Watch part 2 from 54:26](https://www.youtube.com/watch?v=4lYrMsqWqQk&t=3266s)

When building servers, consider who is allowed to call each tool (restrict by access level if needed), what each tool can read or change, whether the arguments are valid, whether the user approves state changes (use elicitation), and whether the output leaks secrets or private data. The model will not protect you. A frontier model may behave, but someone could connect an agent with a smaller model that sends surprising arguments, so the only real protection is what your server allows. When using servers and skills, ask whether you trust the source, which account and org policies apply, which systems and private data it can reach, whether operations are read-only, mutating, or destructive, and whether the target, arguments, and outgoing data are correct.

### Further learning

![Further learning links](slide_images/slide_55.png)
[Watch part 2 from 55:30](https://www.youtube.com/watch?v=4lYrMsqWqQk&t=3330s)

- [modelcontextprotocol.io](https://modelcontextprotocol.io/): the MCP specification and docs.
- [gofastmcp.com](https://gofastmcp.com/): FastMCP docs, including apps, auth, and deployment. Coding agents do well when pointed at these docs.
- [MCP Apps](https://modelcontextprotocol.io/extensions/apps/overview) and [Agent Skills](https://agentskills.io/) specifications.
- [python-mcp-demos](https://github.com/Azure-Samples/python-mcp-demos): FastMCP examples with auth and Azure deployment.
- [Python + MCP series](https://aka.ms/pythonmcp/rewatch): recordings of a three-part live series on building MCP servers.
- [MCP Live](https://aka.ms/MCPLive/rewatch): sessions with MCP maintainers on the latest features, such as events and tasks.

### Thank you

![Thank you slide with repository link and other MCP talks](slide_images/slide_56.png)
[Watch part 2 from 56:16](https://www.youtube.com/watch?v=4lYrMsqWqQk&t=3376s)

The [repository](https://github.com/pamelafox/python-mcp-workshop) and slides will stay up for anyone to keep exploring. More MCP talks: [Improving MCP tool schemas to increase agent reliability](https://www.youtube.com/watch?v=l0McGgmngeU), [Identity-aware MCP servers with Azure Cosmos DB](https://www.youtube.com/watch?v=YsYzykMRvgA), [An MCP for your Postgres DB](https://posetteconf.com/2026/talks/an-mcp-for-your-postgres-db/), and the [Python + MCP 3-part series](https://aka.ms/pythonmcp/rewatch).

## Q&A

### Can one MCP client connect to more than one MCP server?

A host can connect to many servers, but each MCP client has a one-to-one connection with a single server. In the Python MCP SDK, you create a client for a specific server, usually backed by its own HTTP session, and call tools on it. A host using several servers creates one client per server.

### How does the agent know which tool to pick?

The LLM sees every tool's name, description, and argument schema with each request, and picks based on those. Write descriptive names and descriptions, detailed enough that it's clear when to call the tool, but not essays, since everything goes into the context window. Start with your best attempt, then set up evaluations against your target models and agents to check whether they pick the right tool with the right arguments, and refine the schema. The talk [Improving MCP tool schemas to increase agent reliability](https://www.youtube.com/watch?v=l0McGgmngeU) shows how to set up those evaluations.

### Are there naming guidelines for tools, like REST endpoint conventions?

Be descriptive and think about what other tools might be in the same agent. Some agents namespace tools (for example `server:images`), but not all do, so names that stand alone are safer. `microsoft_docs_search` is clearer than `images`. When porting a REST API, start with a one-to-one mapping, then consider merging or condensing tools, especially if the API has many endpoints. Microsoft's own MCP servers often merge API operations for this reason.

### The Start button doesn't appear in .mcp.json. What's wrong?

Check that the file is named exactly `.mcp.json` and follows the exact format: a top-level `"mcpServers"` key containing an object of servers, each with `"type": "http"` and a `"url"`. Alternatively, run **MCP: Add Server** from the command palette to have VS Code write a correct entry. Use **MCP: List Servers** and **Show Output** to see startup errors.

### Copilot chat says "Sorry, something went wrong" in Codespaces. How can I fix it?

That message points to a problem with the Copilot connection or model access, not MCP. Try **Developer: Reload Window** from the command palette, then say "hello" in chat. If that fails, create a new codespace or try a separate GitHub account. Work laptops and work accounts sometimes block these flows.

### Why does the MCP Inspector say Forbidden in Codespaces, and how do I change port visibility?

In Codespaces, the server is only reachable through its forwarded URL, and the port must be public. In the **Ports** tab, right-click the port's visibility column and choose **Port Visibility > Public**. To test, open the forwarded URL in the browser with the globe icon. The root should return "Not Found" and `/mcp` should return a JSON-RPC error. Both mean the port is reachable. Inside Codespaces, `localhost` won't work for the inspectors.

### Which coding agents have a free tier that works with MCP?

GitHub Copilot's free plan works in Codespaces without signing in to a paid account. Claude Code has no free tier and needs at least the $20 Pro plan. Other free options for future workshops are still being explored. The goose CLI is an open-source agent, but you would need to supply your own model.

### Will the recording be available?

Yes. The recording is on YouTube in two parts ([part 1](https://www.youtube.com/watch?v=4Meenyw1rDw), [part 2](https://www.youtube.com/watch?v=4lYrMsqWqQk)), and the repository and slides will stay online.
