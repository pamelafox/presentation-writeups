# RevealJS Slide Content

## SECTION HEADING 1

Hands-on workshop Build MCP servers in Python Pamela Fox pamelafox.github.io/python-mcp-workshop Set the expectation that this is a hands-on workshop. The goal is not just to understand MCP, but to leave with running code.

**Links:**
- https://pamelafox.github.io/python-mcp-workshop/

## SECTION HEADING 2

Introductions

## Slide 3

About me [Image: Photo of Pamela smiling with an Olaf statue] Python Cloud Advocate at Microsoft Formerly: UC Berkeley, Coursera, Khan Academy, Google Find me online at: Mastodon @pamelafox@fosstodon.org BlueSky @pamelafox.bsky.social Twitter @pamelafox LinkedIn www.linkedin.com/in/pamela-s-fox/ GitHub www.github.com/pamelafox Website pamelafox.org

**Links:**
- https://fosstodon.org/@pamelafox
- https://bsky.app/profile/pamelafox.bsky.social
- https://www.twitter.com/pamelafox
- https://www.linkedin.com/in/pamela-s-fox/
- https://www.github.com/pamelafox
- https://www.pamelafox.org

## Slide 4

About you Introduce yourself in the chat: Name Location Which coding agents have you tried, if any? What tool would you like to give an AI agent? Make up a new meaning for " MCP " (e.g. " M ore C offee P lease").

## Slide 5

Today's agenda Part Time Welcome and setup check 10 min MCP 101 15 min Exercise: Use MCP servers from a coding agent 25 min Building an MCP server 15 min Exercise: Build your own server 30 min ☕️ break 10 min MCP Apps and elicitation 15 min Exercise: Add an MCP App UI and elicitation 25 min Agent skills 10 min Exercise: Write a skill for your server 15 min Next steps 10 min

## SECTION HEADING 6

MCP 101

## Slide 7

AI agents Agent loop User query LLM Goal Tools An AI agent uses an LLM to run tools in a loop to achieve a goal . Agents are often augmented by: Context from files, docs, or databases Memory across a session or project Human approvals and feedback 🔗 Simon Willison on defining agents

**Links:**
- https://simonwillison.net/2025/Sep/18/agents/

## Slide 8

AI agents are used on a daily basis Coding agents GitHub Copilot · Claude Code · Codex · Pi Chatbots ChatGPT · M365 Copilot · Gemini Assistants OpenClaw · Hermes · Meta Muse · Grok Bot [Image: Chat assistant running three web search tool calls before answering a question about a 1990s email program]

## Slide 9

Build your own agents You can build your own agents in any language, with frameworks like: LangChain Python JavaScript Microsoft Agent Framework Python .NET Go Pydantic AI Python This workshop uses coding agents as the MCP client, but every one of these Python frameworks can also connect to the MCP servers you build today.

## Slide 10

The agentic loop in action Agent loop User query LLM Goal Tools User Can I reorder my last bakery order for pickup today? LLM find_customer("Pamela") Tool result customer_id = "cust_42" LLM get_last_order("cust_42") Tool result items = [croissant, baguette] LLM check_inventory(items) Tool result croissant yes; baguette sold out LLM find_substitute("baguette") Tool result substitute = sourdough Answer I can reorder it with sourdough instead. Want me to place it? The key point is that the model cannot plan every call up front. It needs the customer ID before it can fetch the last order, the order items before it can check inventory, and the sold-out item before it can look for a substitute.

## Slide 11

Agents rely on LLM tool-calling LLMs have been trained to know how to "call tools". LLM sees the available tools and their descriptions. LLM suggests a tool name and arguments . Agent runtime runs the actual code. Tool result is sent back to the LLM as context. LLM decides whether to call another tool or answer. The model does not execute the tool. The runtime does. User request LLM suggested tool call get_last_order("cust_42") Agent runtime executes tool tool result items = [...] Emphasize the security and architecture boundary: the LLM produces a structured request for a tool call. The application, framework, or MCP client decides whether to allow it and runs the function. Then the result is added to the conversation for the next model step.

## Slide 12

MCP: Model Context Protocol MCP is the open standard that tells agent runtimes how to discover and connect to the tools they can call . 🤖 AI agent 🗄️ Database 💬 Slack 🐙 GitHub MCP MCP MCP 🔗 MCP specification: modelcontextprotocol.io

**Links:**
- https://modelcontextprotocol.io/

## Slide 13

MCP architecture MCP Host AI agents and apps MCP Client A MCP Client B MCP Server A MCP Server B Tools Prompts Resources Tools Prompts Resources MCP MCP MCP hosts like VS Code contain MCP clients that connect to servers. Servers expose tools (functions the LLM can call), resources (read-only data), and prompts (instruction templates).

## Slide 14

MCP client/server request flow MCP Client MCP Server ① Discover tools {"method": "tools/list"} {"tools": [{"name": "get_product", "description": "...", "inputSchema": {...}}, ...]} ② Call a tool {"method": "tools/call", "params": {"name": "get_product", "arguments": {"id": 1}}} {"content": [{"type": "text", "text": "Product: Widget (id=1), $9.99"}]} MCP uses JSON-RPC 2.0. The tools/list request returns tool schemas (name, description, inputSchema) that the LLM uses to understand what's available. The tools/call request invokes a specific tool with arguments and receives structured content back.

## Slide 15

MCP clients Clients with the strongest support: 🤖 Claude Code 🖥️ Claude Desktop 💻 VS Code + GitHub Copilot 🪿 goose 🔬 MCPJam Inspector 🔍 MCP Inspector Support across 100+ clients varies: Capability Support Tools All Prompts 43/113 Resources 47/113 OAuth with DCR 16/113 Elicitation 16/113 Apps 10/113 Tools are the universal denominator — every client supports them. VS Code and Claude Code have the strongest full-spec support including OAuth. MCPJam and MCP Inspector are testing tools rather than production agents.

**Links:**
- https://modelcontextprotocol.io/clients

## SECTION HEADING 16

Coding agents + MCP

## Slide 17

Coding agent: VS Code + GitHub Copilot 1. Add MCP servers Install from Extensions: [Image: VS Code extensions marketplace search results for MCP servers] Or configure .mcp.json file: {
  "mcpServers": {
    "mslearn": {
      "type": "http",
      "url": "https://learn.microsoft.com/api/mcp"
    }
  }
} 2. Use from Copilot Once added, tools appear in chat with approvals and structured results. [Image: GitHub Copilot chat using a GitHub MCP server tool in VS Code] Demo this live in VS Code. Show both ways to add an MCP server: install one from Extensions, then point out the .mcp.json configuration option. After that, open Copilot Chat and show the MCP tools available with approval prompts/results.

## Slide 18

Coding agent: Claude Code Desktop 1. Add MCP servers Configure the same .mcp.json file: {
  "mcpServers": {
    "huggingface": {
      "type": "http",
      "url": "https://huggingface.co/mcp?login"
    }
  }
} For authenticated servers, select Connect in the session sidebar: [Image: Connectors section of the Claude Code sidebar, with a Connect link next to Huggingface] 2. Use from Claude Code Claude Code calls the server's tools, and shows each call's inputs and outputs. [Image: Claude Code Desktop answering a question with Hugging Face MCP server tools] Demo this live in Claude Code Desktop, in the Code view. Add the Hugging Face server to .mcp.json with another editor, start a new session, and say hello. Then select Connect next to Huggingface under Connectors in the sidebar, and complete the OAuth flow in the browser. Ask about recent MCP research papers, and expand the tool calls. Claude Code Desktop renders MCP Apps, unlike the Claude Code CLI, which is why the workshop uses the desktop app.

## Slide 19

Many coding agents speak MCP The configuration format differs, but every agent needs the same information: a URL or a command. Agent Add a remote (HTTP) MCP server VS Code + Copilot .mcp.json with "type": "http" and a "url" Claude Code .mcp.json (same file as VS Code), or claude mcp add --transport http mslearn URL in the CLI Codex codex mcp add mslearn --url URL Goose, Pi, ... See the agent's docs for "remote" or "Streamable HTTP" servers The workshop exercises include instructions for GitHub Copilot in VS Code and Claude Code Desktop. Claude Code Desktop renders MCP Apps, unlike the Claude Code CLI, but it only works on local folders, not Codespaces. Other agents work too, but MCP feature support varies, especially for newer features like MCP Apps and elicitation.

## Slide 20

Adding an MCP server is a trust decision An MCP server gives the agent new abilities, and it acts with your access. 🖥️ Who runs it? Local servers run code on your machine. Remote servers see every request you send. 🔧 What can it do? Some tools only read. Others change files, repositories, or shared services. 📥 What comes back? Tool descriptions and results are untrusted input that can steer the agent. You stay in control at two moments: when you connect a server, and each time a tool is called.

## Slide 21

Inspecting a tool call [Image: VS Code tool approval dialog for Create Pull Request, showing the title and description arguments, a warning that it changes remote state, and Allow in this Session and Skip buttons] 1 2 3 4 1 Which tool? A write tool deserves more scrutiny than a search. 2 What arguments? Read exactly what will be sent. 3 What changes? Remote state means other people will see it. 4 For how long? Session approval skips future prompts. Skip anything surprising. Trusting a server to start is not blanket approval for every action. Approval behavior differs by agent and user settings.

## Slide 22

⏳ 25 min Exercise 1 Connect your coding agent to an MCP server exercise1.md Open the repository in GitHub Codespaces or locally. Set up your coding agent. Connect the Microsoft Learn MCP server and ask it a question. Bonus: try an authenticated MCP server. Give attendees time to work through exercise1.md. Use this time to make sure everyone has a working environment and coding agent. The authenticated server section is a bonus, since auth isn't a focus of this workshop.

**Links:**
- https://github.com/pamelafox/python-mcp-workshop/blob/main/exercise1.md

## SECTION HEADING 23

Building an MCP server

## Slide 24

Python MCP frameworks Framework Description python-sdk Official Python SDK for MCP. Lets you build both clients and servers fully compatible with the protocol specification. Handles transport (stdio, SSE, HTTP), message cycles, tools, resources, and prompts. fastmcp Framework built on top of the official SDK. Adds production-focused features like server composition, proxying, OpenAPI/FastAPI generation, enterprise authentication (Google, GitHub, Azure, Auth0, etc.), deployment utilities, and client libraries. We will use FastMCP for the workshop because it keeps the server code compact while still building on the official MCP Python SDK.
						The Python SDK is the official SDK, part of the Model Context Protocol GitHub organization. It stays as close to the specification as possible, and whenever something new lands in the spec it gets added to the SDK. However, the recommended choice is FastMCP. It is a framework built on top of the official SDK, so it has all the same functionality plus a lot more. FastMCP includes integration with auth providers, easier integration with FastAPI, easier deployment to production, logging, and OpenTelemetry support. That is why FastMCP is the framework used in this workshop.

**Links:**
- https://github.com/modelcontextprotocol/python-sdk
- https://gofastmcp.com/

## Slide 25

FastMCP server skeleton from fastmcp import FastMCP

mcp = FastMCP("Expenses tracker")

# Define tools, prompts, and resources here...

if __name__ == "__main__":
    mcp.run(transport="http", host="127.0.0.1", port=8420) 🔗 Docs: gofastmcp.com

**Links:**
- https://gofastmcp.com/

## Slide 26

MCP transports: STDIO vs. HTTP STDIO HTTP (Streamable) Client config Command to run: fastmcp run server.py Server URL: http://localhost:8420/mcp Startup Client launches the server process Server runs before clients connect Best for Local tools, quick tests, single-user apps Remote access, web apps, multiple clients Tradeoff Simple, but tied to one local process More flexible, but needs host/port setup Learn more: gofastmcp.com/deployment/running-server MCP supports multiple transports. STDIO is common for local tools that the client starts for you. In the exercise, we start with streamable HTTP so the server runs as a visible local service that can be reused by different clients and inspectors. HTTP is how most MCP servers are deployed today, so the exercises only use HTTP.

**Links:**
- https://gofastmcp.com/deployment/running-server

## Slide 27

Tool with FastMCP @mcp.tool
async def add_expense(
    date: Annotated[date, "Date of the expense in YYYY-MM-DD format"],
    amount: Annotated[float, "Positive numeric amount of the expense"],
    category: Annotated[Category, "Category label"],
    description: Annotated[str, "Human-readable description of the expense"],
    payment_method: Annotated[PaymentMethod, "Payment method used"],
) -> str:
    """Add a new expense to the expenses.csv file."""
    # Implementation ...

    return f"Added expense: ${amount} for {description} on {date_iso}" 🔗 Full example: expenses_tracker.py FastMCP turns a decorated Python function into an MCP tool. Type annotations and parameter descriptions become part of the tool schema the agent sees.

**Links:**
- https://github.com/pamelafox/python-mcp-workshop/blob/main/servers/expenses_tracker.py

## Slide 28

Tool signature → JSON schema This tool signature: @mcp.tool
async def add_expense(
    date: Annotated[date, "YYYY-MM-DD"],
    amount: Annotated[float, "Amount"],
    category: Category,
    description: str,
    payment_method: PaymentMethod,
) -> str:
    """Add a new expense."""
    ... → becomes this schema: {
	"name": "add_expense",
	"description": "Add a new expense.",
	"inputSchema": {
		"type": "object",
		"properties": {
			"date": {
				"type": "string",
				"format": "date"
			},
			"amount": {"type": "number"},
			"category": {"type": "string"},
			"description": {"type": "string"},
			"payment_method": {"type": "string"}
		},
		"required": ["date", "amount", "category",
			"description", "payment_method"]
	}
} FastMCP generates this schema from type annotations and Annotated descriptions. The LLM uses the schema to know what arguments to pass when calling the tool. Annotated strings become property descriptions, Python types map to JSON types, and enums become string enums.

## Slide 29

Run the server Start the server: uv run servers/expenses_tracker.py [Image: Terminal running the FastMCP server with log output] Point agent at the local URL: http://localhost:8000/mcp Start the server first, then configure the MCP client or coding agent to connect to the local streamable HTTP endpoint.

## Slide 30

Test with MCP Inspector or MCPJam MCP Inspector npx @modelcontextprotocol/inspector Official local tester for inspecting tools, resources, prompts, and raw MCP messages. MCPJam npx @mcpjam/inspector@latest A friendly web UI for trying MCP servers during development. mcpjam.com Useful debugging loop: direct server logs first, Inspector or MCPJam second, LLM client last. Inspector and MCPJam let you verify the server surface before adding the uncertainty of model-driven tool calls.

**Links:**
- https://www.mcpjam.com/

## Slide 31

⏳ 30 min Exercise 2 Build your own MCP server exercise2.md Write list_products and buy_product tools. Run the server over HTTP and connect your agent. Test with MCP Inspector or MCPJam. Give attendees time to work through exercise2.md. Remind them to test with direct server logs, MCP Inspector or MCPJam, and then their coding agent. In Codespaces, the Inspector web UI and MCPJam both work after making port 8420 public and using its forwarded URL. MCPJam also needs the token link from the terminal pasted into its landing page.

**Links:**
- https://github.com/pamelafox/python-mcp-workshop/blob/main/exercise2.md

## SECTION HEADING 32

MCP Apps and elicitation MCP servers can do more than return plain strings.

## Slide 33

MCP as a collaboration protocol New MCP features turn agents from executors into collaborators. 💬 Elicitations Servers request structured input from the user mid-flow, so agents can ask instead of guess. 🖥️ MCP Apps Render interactive UI inside the client, so users can inspect and manipulate results. ⏳ Tasks Run long work without blocking, with progress updates and partial failure handling.

## Slide 34

Elicitations Elicitations let servers request user input through the client. Form mode Structured data collection in the client, optionally schema-validated. Example uses: Clarification of parameters, confirmation (especially before write ops) URL mode Out-of-band flow for sensitive info that must not pass through the MCP client. Example uses: API keys, OAuth, payment purchase-product FORM ELICITATION Buy 2x Raspberry Pi Pico for $13.98? Cancel Confirm purchase Cancel Confirm connect-payments URL ELICITATION Open a secure page to connect your payment provider. https://payments.example.com/connect Cancel Open URL Elicitations let a server ask the user for input while handling a request, such as a tools/call. In the 2026-07-28 protocol, the server returns an input-required result and the client retries the request with the answer; older protocol versions sent a server-to-client request in the middle of the call instead. Form mode collects structured input in the client and must not be used for secrets; URL mode handles sensitive or external flows out of band. Attendees add purchase confirmation with elicitation in exercise 3, and the expenses example server shows a complete implementation.

## Slide 35

Form mode elicitation flow User MCP Client MCP Server tools/call id: 1 Server needs more info InputRequiredResult: elicitation/create mode: "form" Client presents elicitation UI User provides requested information Client retries request with new information tools/call id: 2 + user response Form mode elicitation is nested inside an originating client request. The server does not start an unrelated conversation; it returns an input-required result, the client presents UI to the user, and then the client retries the original operation with the user-provided information.

## Slide 36

Elicitations in FastMCP @mcp.tool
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
  # Delete matching rows from expenses.csv ... 🔗 Full example: expenses_tracker.py 📖 Learn more: gofastmcp.com/servers/elicitation The tool runs twice. In the first round, there are no input responses yet, so it returns an InputRequiredResult describing the form. The client shows the form, then calls the tool again with the answer in ctx.input_responses. For agents that still speak older protocol versions, FastMCP's ctx.elicit() sends the request mid-call instead; the full example server handles both.

**Links:**
- https://github.com/pamelafox/python-mcp-workshop/blob/main/servers/expenses_tracker.py
- https://gofastmcp.com/servers/elicitation

## Slide 37

MCP Apps MCP Apps let tools return rich, interactive UI that renders inside chat. Example uses Drag-and-drop ordering Visual profiling and flame graphs Form-based selection Data visualization dashboards 🤖 Here's the performance profile for handle_request() : 🖥️ MCP App flame-graph main() - 420ms handle_request() - 302ms db.query() serialize() Examples of MCP servers using MCP Apps 📕 Storybook Interactive component previews from design-system tasks. ✏️ Excalidraw Live diagrams in chat for visual planning and edits. 🎨 Figma Design context and assets rendered where agents work. MCP Apps are useful when prose is a poor interface. They let tool responses include interactive components for selection, visualization, exploration, and editing directly in the client.

## Slide 38

MCP Apps flow User Agent MCP App iframe MCP Server "show me analytics" Interactive app rendered in chat tools/call tool input/result tool result pushed to app user interacts tools/call request forwarded call + fresh data An MCP App is rendered in the client, but it can still participate in the tool loop. The agent calls the server, pushes returned data into the app iframe, the user interacts with the UI, and the app can request additional tool calls through the host.

## Slide 39

Making MCP Apps with FastMCP Four paths, from Python components to custom UI. ⚡ Prefab Apps Quickest path: add app=True to a tool and return Prefab components. 🧩 FastMCPApp For multi-tool UIs: separate model-visible entry points from UI-only backend tools. 🌐 Custom HTML Use your own HTML, CSS, JavaScript, or framework for maps, 3D, video, and bespoke UI. ✨ Generative AI Let the model design Prefab UI at runtime, execute it in a sandbox, and stream the result. Learn more: gofastmcp.com/apps/overview Most apps should start with Prefab Apps. Move to FastMCPApp when the UI needs multiple backend tools or composition safety. Generative UI lets the model create UI dynamically. Custom HTML is for full frontend control.

**Links:**
- https://gofastmcp.com/apps/overview

## Slide 40

Prefab app with FastMCP from prefab_ui.app import PrefabApp
from prefab_ui.components import Column, Heading
from prefab_ui.components.table import Table, TableBody, TableCell, TableHead, TableHeader, TableRow

@mcp.tool(app=True)
def render_expenses() -> PrefabApp:
  """Render the expenses as an interactive table."""
  expenses = load_expenses_from_csv()

  with Column(gap=4) as view:
    Heading("Expenses")
    with Table():
      with TableHeader():
        with TableRow():
          TableHead("Date")
	      TableHead("Amount")
        with TableBody():
          for expense in expenses:
            with TableRow():
              TableCell(expense["date"])
              TableCell(f"${float(expense['amount']):.2f}")

  return PrefabApp(view=view) 🔗 Full example: expenses_tracker.py The smallest Prefab pattern is a normal FastMCP tool with app=True. The tool returns a PrefabApp instead of plain text, and Prefab components define the UI that the client renders in chat.

**Links:**
- https://github.com/pamelafox/python-mcp-workshop/blob/main/servers/expenses_tracker.py

## Slide 41

⏳ 25 min Exercise 3 Add an MCP App UI and elicitation exercise3.md Add a tool that returns a Prefab bar chart. Ask your agent to show the inventory chart. Buy a product, then view the chart again. Confirm purchases with elicitation. Give attendees time to work through exercise3.md. Remind them to restart the server and reconnect their agent after each step. Terminal agents won't render the app UI, so suggest VS Code or MCPJam for this exercise.

**Links:**
- https://github.com/pamelafox/python-mcp-workshop/blob/main/exercise3.md

## SECTION HEADING 42

Agent skills MCP servers give agents new capabilities. Skills give agents the know-how to use them.

## Slide 43

What is an agent skill? A folder with SKILL.md instructions, plus optional scripts, references, and assets. event-shopping-planner/
├── SKILL.md
├── references/
│   └── quantity-guide.md
└── scripts/ ---
name: event-shopping-planner
description: Plan and buy products from
  the product-store MCP server for an event.
  Use when the user asks what to buy for an
  event or wants to shop for a group.
---
1. Call `list_products`. Never guess prices.
2. Read references/quantity-guide.md.
3. Present the plan as a table.
4. Call `buy_product` only after approval. 🔗 Open standard: agentskills.io Agent Skills is an open format, originally from Anthropic, supported by GitHub Copilot, VS Code, Claude Code, Codex, and many other agents. The frontmatter needs a name and description; the description tells the agent when to use the skill. The body is plain Markdown instructions, and the optional folders hold code, docs, and templates that the agent loads only when needed.

**Links:**
- https://agentskills.io/

## Slide 44

How agents load skills 1. Discover At startup, only each skill's name and description are in context. 2. Activate When a task matches a description, the agent reads the full SKILL.md . 3. Execute Scripts and references are loaded only when the instructions point to them. Test your description: the skill should activate when it's needed, and stay quiet when it's not. This is progressive disclosure, as described in the Agent Skills spec. Exact behavior varies by agent, and most agents also let you invoke a skill directly, with a slash command like /event-shopping-planner (or $event-shopping-planner in Codex).

## Slide 45

Where skills live Agent Project skills Personal skills GitHub Copilot .agents/skills/ , .github/skills/ , .claude/skills/ ~/.agents/skills/ , ~/.copilot/skills/ Codex .agents/skills/ ~/.agents/skills/ Claude Code .claude/skills/ ~/.claude/skills/ Project skills are committed with the repository, so everyone who works on it gets them.

## Slide 46

Pairing skills with MCP tools 🔧 MCP server Capabilities: what the agent can do Typed tool schemas Validation and errors Interactive UIs with MCP Apps Works the same for every agent 📘 Skill Know-how: when and how to do it Which tools to call, in what order Domain knowledge and rules of thumb Output format for the user Workflow guardrails ("ask before buying") Put hard rules in the server, since skills are guidance. A skill can say "ask first", but only the server can enforce it. Skills and MCP tools are complementary: the server defines what is possible and enforces the rules, and the skill teaches the agent the workflow. Next, we'll look at the different ways to ship a skill, including from the MCP server itself.

## Slide 47

Skills over MCP MCP servers can serve skills alongside tools, via the skills extension (SEP-2640) . from fastmcp import FastMCP, Skill
from fastmcp.skills.provider import SkillCatalogProvider

planner = Skill.from_directory(
  "skills/event-shopping-planner")

mcp = FastMCP("Bake & Take")
mcp.add_provider(SkillCatalogProvider([planner])) How it works Server declares the io.modelcontextprotocol/skills extension skills/list returns each skill's frontmatter and files Files are skill:// resources, read on demand Host asks before loading a server's skills Try it: VS Code 1.147+, Claude Code Desktop. Other agents: caniuse.dev Skills served over MCP use the same connection, auth, and trust model as the server's tools, and update the moment you deploy the server. The client still uses progressive disclosure: skills/list only returns names, descriptions, and a file manifest with digests, and the agent reads SKILL.md and supporting files as resources only when it needs them. In VS Code, the server's skills show up as slash commands. Blog post: Skills over MCP are now available in VS Code.

**Links:**
- https://modelcontextprotocol.io/seps/2640-skills-extension
- https://caniuse.dev/

## Slide 48

Agent plugins An open standard for packaging skills and MCP servers into one portable plugin. my-plugin/
├── plugin.json
├── skills/
│   └── summarize/
│       └── SKILL.md
├── mcp.json
└── com.example.client/
    └── hooks/ plugin.json : names the plugin and the spec version it targets skills/ : Agent Skills, in the standard format mcp.json : MCP servers to connect Reverse-domain folders: client-specific extras, like hooks Version 1.0.0. Steering committee from Amazon, Cursor, Microsoft, OpenAI, and Vercel. 🔗 agent-plugins.org Plugin authors write the package once, and each compatible agent decides how to install it, which permissions to grant, and how it appears in the UI. The GitHub MCP server repository already ships an agent plugin package.

**Links:**
- https://agent-plugins.org/

## Slide 49

Three ways to ship a skill 📁 Standalone folder 📦 Agent Plugin 🔌 Served over MCP Package SKILL.md folder in a repo or home directory plugin.json + skills/ + mcp.json skill:// resources from an MCP server Install Commit it, or gh skill install / npx skills add The agent's plugin install command or marketplace Connect to the server Updates Users pull or reinstall Users update the plugin Everyone gets the new version when you deploy MCP tools? Uses whatever servers the user has set up Bundles the servers it needs Tools and skills share one server and sign-in Support Nearly every coding agent Clients implementing Agent Plugins 1.0 Newest: VS Code 1.147+, Claude Code Desktop Best for Project conventions, personal workflows Distributing a toolkit across agents Teaching agents to use your server's tools All three use the same SKILL.md format, so you can start with a standalone folder and move it later. Agent Plugins is an open, vendor-neutral packaging standard (version 1.0.0) with a steering committee from Amazon, Cursor, Microsoft, OpenAI, and Vercel; client-specific extras live in reverse-domain folders. Skills over MCP is the newest option, and keeps skills versioned alongside the tools they describe.

**Links:**
- https://agent-plugins.org/

## Slide 50

Skill, MCP server, or plugin? Does the agent need live data or actions in another system? yes → MCP server Does it need a repeatable procedure or team know-how? yes → Agent skill Is the procedure tied to one server's tools? yes → Skill served over MCP Do you want to share skills and servers as one package? yes → Agent plugin These combine: a skill can call MCP tools, and a plugin can bundle both.

## Slide 51

⏳ 15 min Exercise 4 Write an agent skill for your server exercise4.md Create an event-shopping-planner skill. Try it with a brunch shopping prompt. Add a reference file for quantities. Serve the skill from your MCP server. Give attendees time to work through exercise4.md. Remind them to start a new chat or session after creating the skill, so that the agent discovers it. Claude Code users need to use .claude/skills/ instead of .agents/skills/. Serving the skill over MCP requires VS Code 1.147+, so attendees using other agents can skip that step.

**Links:**
- https://github.com/pamelafox/python-mcp-workshop/blob/main/exercise4.md

## SECTION HEADING 52

Next steps

## Slide 53

Deploying MCP servers Host remote servers over Streamable HTTP on any Python host: containers, serverless functions, or app services. Add authentication with MCP's OAuth 2.1 flow, using a FastMCP auth provider like Entra, GitHub, Google, or Keycloak. Store state outside the process , in a database instead of a Python dict, so that you can run multiple replicas. Observe tool calls with logs and OpenTelemetry, without logging sensitive payloads. Evaluate tool names and descriptions with real user scenarios, across several agents and models. 🤖 Coding agent 🔐 Auth provider Entra · GitHub · Google OAuth sign-in MCP over HTTPS ☁️ Python host: container, function, or app service ⚡ FastMCP ⚡ FastMCP ⚡ FastMCP 🗄️ Database Shared state 📈 OpenTelemetry Logs, traces, metrics The Python + MCP series and python-mcp-demos repository show complete examples of deploying FastMCP servers to Azure Container Apps and Azure Functions, with Keycloak and Entra authentication.

**Links:**
- https://gofastmcp.com/servers/auth/authentication

## Slide 54

Security considerations When building servers Access: Who is allowed to call this tool? Data: What can each tool read or change? Validation: Are the arguments valid? The model will send surprising ones. Confirmation: Does the user approve state changes? Use elicitation. Output: Does the result leak secrets or private data? When using servers and skills Source: Do I trust this server or skill? Identity: Which account and organization policy apply? Scope: Which systems and private data can it access? Operation: Is it read-only, mutating, or destructive? Payload: Are the target, arguments, and outgoing data correct?

## Slide 55

Further learning 📜 modelcontextprotocol.io : The MCP specification and docs ⚡️ gofastmcp.com : FastMCP docs, including apps, auth, and deployment 🧩 MCP Apps and Agent Skills specifications 🐍 python-mcp-demos : FastMCP examples with auth and Azure deployment 📺 Python + MCP series : Recordings of a 3-part live series 🎙️ MCP Live : Recordings of sessions on the latest in MCP

**Links:**
- https://modelcontextprotocol.io/
- https://gofastmcp.com/
- https://modelcontextprotocol.io/extensions/apps/overview
- https://agentskills.io/
- https://github.com/Azure-Samples/python-mcp-demos
- https://aka.ms/pythonmcp/rewatch
- https://aka.ms/MCPLive/rewatch

## Slide 56

Thank you! Repository: github.com/pamelafox/python-mcp-workshop Check out more of my MCP talks: Improving MCP tool schemas to increase agent reliability Identity-aware MCP Servers with Azure Cosmos DB An MCP for your Postgres DB Python + MCP 3-part series

**Links:**
- https://github.com/pamelafox/python-mcp-workshop
- https://www.youtube.com/watch?v=l0McGgmngeU
- https://www.youtube.com/watch?v=YsYzykMRvgA
- https://posetteconf.com/2026/talks/an-mcp-for-your-postgres-db/
- https://aka.ms/pythonmcp/rewatch
