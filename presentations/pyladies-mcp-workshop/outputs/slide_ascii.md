## Slide 1

![Slide 1](slide_images/slide_1.png)

```
HANDS-ON WORKSHOP


Build MCP servers in Python
                 Pamela Fox
       pamelafox.github.io/python-mcp-workshop





                                                 1
```

## Slide 2

![Slide 2](slide_images/slide_2.png)

```
Introductions





                    2
```

## Slide 3

![Slide 3](slide_images/slide_3.png)

```
About me

Python Cloud Advocate at Microsoft
Formerly: UC Berkeley, Coursera, Khan Academy, Google
Find me online at:
Mastodon   @pamelafox@fosstodon.org
BlueSky    @pamelafox.bsky.social
Twitter    @pamelafox
LinkedIn   www.linkedin.com/in/pamela-s-fox/
GitHub     www.github.com/pamelafox
Website    pamelafox.org





                                                        3
```

## Slide 4

![Slide 4](slide_images/slide_4.png)

```
About you

Introduce yourself in the chat:
   Name
   Location
   Which coding agents have you tried, if any?
   What tool would you like to give an AI agent?
   Make up a new meaning for "MCP" (e.g. "More Coffee Please").





                                                                  4
```

## Slide 5

![Slide 5](slide_images/slide_5.png)

```
Today's agenda

Welcome and setup check                         10 min
MCP 101                                         15 min
Exercise: Use MCP servers from a coding agent   25 min
Building an MCP server                          15 min
Exercise: Build your own server                 30 min
☕️ break                                        10 min
MCP Apps and elicitation                        15 min
Exercise: Add an MCP App UI and elicitation     25 min
Agent skills                                    10 min
Exercise: Write a skill for your server         15 min
Next steps                                      10 min





                                                         5
```

## Slide 6

![Slide 6](slide_images/slide_6.png)

```
MCP 101





              6
```

## Slide 7

![Slide 7](slide_images/slide_7.png)

```
AI agents

 Agent loop                           An AI agent uses an LLM to run tools in a
              User query              loop to achieve a goal.
                                      Agents are often augmented by:
                LLM        Tools
                                         Context from files, docs, or databases
                                         Memory across a session or project
                Goal
                                         Human approvals and feedback
🔗 Simon Willison on defining agents



                                                                                  7
```

## Slide 8

![Slide 8](slide_images/slide_8.png)

```
AI agents are used on a daily basis

Coding agents
GitHub Copilot · Claude Code · Codex · Pi


Chatbots
ChatGPT · M365 Copilot · Gemini


Assistants
OpenClaw · Hermes · Meta Muse · Grok Bot





                                            8
```

## Slide 9

![Slide 9](slide_images/slide_9.png)

```
Build your own agents

You can build your own agents in any language, with frameworks like:
 LangChain                  Microsoft Agent           Pydantic AI
                            Framework
    Python                                               Python
    JavaScript                 Python
                               .NET
                               Go





                                                                       9
```

## Slide 10

![Slide 10](slide_images/slide_10.png)

```
The agentic loop in action

Agent loop                   User    Can I reorder my last bakery order for pickup today?
        User query           LLM    find_customer("Pamela")
                             Tool
                             result customer_id = "cust_42"
             LLM     Tools   LLM    get_last_order("cust_42")
                             Tool
                             result items = [croissant, baguette]
             Goal
                             LLM    check_inventory(items)
                             Tool
                             result croissant yes; baguette sold out
                             LLM    find_substitute("baguette")
                             Tool
                             result substitute = sourdough
                             Answer I can reorder it with sourdough instead. Want me to place it?



                                                                                                    10
```

## Slide 11

![Slide 11](slide_images/slide_11.png)

```
Agents rely on LLM tool-calling

LLMs have been trained to know how
to "call tools".
                                                      User request              LLM
    LLM sees the available tools and
    their descriptions.
    LLM suggests a tool name and arguments.                              suggested tool call
    Agent runtime runs the actual code.                               get_last_order("cust_42")

    Tool result is sent back to the LLM as context.
    LLM decides whether to call another tool
    or answer.                                          tool result   Agent runtime executes tool
                                                      items = [...]

The model does not execute the tool.
The runtime does.



                                                                                                    11
```

## Slide 12

![Slide 12](slide_images/slide_12.png)

```
MCP: Model Context Protocol

MCP is the open standard that tells agent runtimes how to discover and
connect to the tools they can call.

                                   🤖 AI agent
                     MCP                              MCP
                                      MCP




       🗄️ Database                  💬 Slack                     🐙 GitHub
🔗 MCP specification: modelcontextprotocol.io

                                                                           12
```

## Slide 13

![Slide 13](slide_images/slide_13.png)

```
MCP architecture


       MCP Host
    AI agents and apps
                                       MCP Server A
     MCP Client A        MCP
                               Tools      Prompts   Resources



                                       MCP Server B
     MCP Client B        MCP

                               Tools      Prompts   Resources

                                                                13
```

## Slide 14

![Slide 14](slide_images/slide_14.png)

```
MCP client/server request flow

    MCP Client                                                                              MCP Server
         ① Discover tools                 {"method": "tools/list"}

         {"tools": [{"name": "get_product", "description": "...", "inputSchema": {...}}, ...]}



         ② Call a tool                    {"method": "tools/call",
                         "params": {"name": "get_product", "arguments": {"id": 1}}}


                 {"content": [{"type": "text", "text": "Product: Widget (id=1), $9.99"}]}





                                                                                                         14
```

## Slide 15

![Slide 15](slide_images/slide_15.png)

```
MCP clients

Clients with the strongest support:     Support across 100+ clients varies:

     🤖
    Claude
                 🖥️
               Claude
                               💻
                            VS Code +
                                         Capability
                                         Tools
                                                                 Support
                                                                 All
     Code      Desktop       GitHub      Prompts                 43/113
                             Copilot
                                         Resources               47/113

     🪿
    goose
                 🔬
                MCPJam
                               🔍
                              MCP
                                         OAuth with DCR
                                         Elicitation
                                                                 16/113
                                                                 16/113
               Inspector    Inspector    Apps                    10/113


                                                                              15
```

## Slide 16

![Slide 16](slide_images/slide_16.png)

```
Coding agents + MCP





                          16
```

## Slide 17

![Slide 17](slide_images/slide_17.png)

```
Coding agent: VS Code + GitHub Copilot

1. Add MCP servers                                         2. Use from Copilot
Install from Extensions:                                   Once added, tools appear in chat with
                                                           approvals and structured results.




Or configure .mcp.json file:
    {
        "mcpServers": {
          "mslearn": {
            "type": "http",
            "url": "https://learn.microsoft.com/api/mcp"
          }
        }
    }





                                                                                                   17
```

## Slide 18

![Slide 18](slide_images/slide_18.png)

```
Coding agent: Claude Code Desktop

1. Add MCP servers                                      2. Use from Claude Code
Configure the same .mcp.json file:                      Claude Code calls the server's tools, and
    {
                                                        shows each call's inputs and outputs.
        "mcpServers": {
          "huggingface": {
            "type": "http",
            "url": "https://huggingface.co/mcp?login"
          }
        }
    }

For authenticated servers, select Connect in the
session sidebar:





                                                                                                    18
```

## Slide 19

![Slide 19](slide_images/slide_19.png)

```
Many coding agents speak MCP

The configuration format differs, but every agent needs the same information: a
URL or a command.
Agent               Add a remote (HTTP) MCP server
VS Code + Copilot   .mcp.json with "type": "http" and a "url"
Claude Code         .mcp.json (same file as VS Code), or claude mcp add --transport http
                    mslearn URL in the CLI
Codex               codex mcp add mslearn --url URL
Goose, Pi, ...      See the agent's docs for "remote" or "Streamable HTTP" servers





                                                                                           19
```

## Slide 20

![Slide 20](slide_images/slide_20.png)

```
Adding an MCP server is a trust decision

An MCP server gives the agent new abilities, and it acts with your access.
 🖥️ Who runs it?                🔧 What can it do?                📥 What comes back?
 Local servers run code on      Some tools only read. Others     Tool descriptions and results
 your machine. Remote servers   change files, repositories, or   are untrusted input that can
 see every request you send.    shared services.                 steer the agent.


    You stay in control at two moments: when you connect a server, and each
    time a tool is called.




                                                                                                 20
```

## Slide 21

![Slide 21](slide_images/slide_21.png)

```
Inspecting a tool call

1                        1 Which tool? A write tool deserves more scrutiny
                           than a search.
2
                         2 What
                           sent.
                                 arguments? Read exactly what will be

                         3 What  changes? Remote state means other
                           people will see it.
3
4                        4 For how long? Session approval skips future
                           prompts. Skip anything surprising.





                                                                         21
```

## Slide 22

![Slide 22](slide_images/slide_22.png)

```
EXERCISE 1
                                         ⏳ 25 min
Connect your coding agent to an MCP server

exercise1.md
1. Open the repository in GitHub Codespaces or locally.
2. Set up your coding agent.
3. Connect the Microsoft Learn MCP server and ask it a question.
Bonus: try an authenticated MCP server.





                                                                   22
```

## Slide 23

![Slide 23](slide_images/slide_23.png)

```
Building an MCP server





                             23
```

## Slide 24

![Slide 24](slide_images/slide_24.png)

```
Python MCP frameworks

Framework    Description
python-sdk   Official Python SDK for MCP. Lets you build both clients and servers
             fully compatible with the protocol specification. Handles transport
             (stdio, SSE, HTTP), message cycles, tools, resources, and prompts.
fastmcp      Framework built on top of the official SDK. Adds production-focused
             features like server composition, proxying, OpenAPI/FastAPI
             generation, enterprise authentication (Google, GitHub, Azure, Auth0,
             etc.), deployment utilities, and client libraries.





                                                                                    24
```

## Slide 25

![Slide 25](slide_images/slide_25.png)

```
FastMCP server skeleton

from fastmcp import FastMCP

mcp = FastMCP("Expenses tracker")

# Define tools, prompts, and resources here...

if __name__ == "__main__":
    mcp.run(transport="http", host="127.0.0.1", port=8420)

🔗 Docs: gofastmcp.com



                                                             25
```

## Slide 26

![Slide 26](slide_images/slide_26.png)

```
MCP transports: STDIO vs. HTTP

                 STDIO                                   HTTP (Streamable)
 Client config   Command to run:                         Server URL:
                  fastmcp run server.py                  http://localhost:8420/mcp
 Startup         Client launches the server process      Server runs before clients connect
 Best for        Local tools, quick tests, single-       Remote access, web apps,
                 user apps                               multiple clients
 Tradeoff        Simple, but tied to one local process   More flexible, but needs host/port setup
Learn more: gofastmcp.com/deployment/running-server





                                                                                                    26
```

## Slide 27

![Slide 27](slide_images/slide_27.png)

```
Tool with FastMCP

 @mcp.tool
 async def add_expense(
     date: Annotated[date, "Date of the expense in YYYY-MM-DD format"],
     amount: Annotated[float, "Positive numeric amount of the expense"],
     category: Annotated[Category, "Category label"],
     description: Annotated[str, "Human-readable description of the expense"],
     payment_method: Annotated[PaymentMethod, "Payment method used"],
 ) -> str:
     """Add a new expense to the expenses.csv file."""
     # Implementation ...

     return f"Added expense: ${amount} for {description} on {date_iso}"

🔗 Full example: expenses_tracker.py



                                                                                 27
```

## Slide 28

![Slide 28](slide_images/slide_28.png)

```
Tool signature → JSON schema

This tool signature:                            becomes this schema:
 @mcp.tool                                       {
                                                     "name": "add_expense",
 async def add_expense(




                                            →
                                                     "description": "Add a new expense.",
     date: Annotated[date, "YYYY-MM-DD"],            "inputSchema": {
     amount: Annotated[float, "Amount"],               "type": "object",
     category: Category,                               "properties": {
                                                         "date": {
     description: str,                                     "type": "string",
     payment_method: PaymentMethod,                        "format": "date"
 ) -> str:                                               },
                                                         "amount": {"type": "number"},
     """Add a new expense."""                            "category": {"type": "string"},
     ...                                                 "description": {"type": "string"},
                                                         "payment_method": {"type": "string"}
                                                       },
                                                       "required": ["date", "amount", "category",
                                                         "description", "payment_method"]
                                                     }
                                                 }





                                                                                                    28
```

## Slide 29

![Slide 29](slide_images/slide_29.png)

```
Run the server

Start the server:
 uv run servers/expenses_tracker.py




Point agent at the local URL:
 http://localhost:8000/mcp




                                      29
```

## Slide 30

![Slide 30](slide_images/slide_30.png)

```
Test with MCP Inspector or MCPJam

MCP Inspector                             MCPJam
 npx @modelcontextprotocol/inspector       npx @mcpjam/inspector@latest


Official local tester for inspecting      A friendly web UI for trying MCP
tools, resources, prompts, and raw        servers during development.
MCP messages.                             mcpjam.com

    Useful debugging loop: direct server logs first, Inspector or MCPJam second,
    LLM client last.




                                                                                   30
```

## Slide 31

![Slide 31](slide_images/slide_31.png)

```
EXERCISE 2
Build your own MCP server                             ⏳ 30 min
exercise2.md
1. Write list_products and buy_product tools.
2. Run the server over HTTP and connect your agent.
3. Test with MCP Inspector or MCPJam.





                                                                 31
```

## Slide 32

![Slide 32](slide_images/slide_32.png)

```
MCP Apps and elicitation





                               32
```

## Slide 33

![Slide 33](slide_images/slide_33.png)

```
MCP as a collaboration protocol

New MCP features turn agents from executors into collaborators.

    💬                       🖥️                        ⏳
 Elicitations               MCP Apps                  Tasks
 Servers request            Render interactive UI     Run long work without
 structured input from      inside the client, so     blocking, with progress
 the user mid-flow, so      users can inspect and     updates and partial
 agents can ask instead     manipulate results.       failure handling.
 of guess.




                                                                                33
```

## Slide 34

![Slide 34](slide_images/slide_34.png)

```
Elicitations

Elicitations let servers request user input through the client.
 Form mode                                    purchase-product                                FORM ELICITATION

 Structured data collection in the client,    Buy 2x Raspberry Pi Pico for $13.98?
 optionally schema-validated.                   Cancel
 Example uses: Clarification of parameters,      Confirm purchase
 confirmation (especially before write ops)                                                            Confirm
                                                                                             Cancel


 URL mode                                     connect-payments                                  URL ELICITATION

 Out-of-band flow for sensitive info that     Open a secure page to connect your payment provider.
 must not pass through the MCP client.         https://payments.example.com/connect
 Example uses: API keys, OAuth, payment
                                                                                           Cancel     Open URL




                                                                                                                  34
```

## Slide 35

![Slide 35](slide_images/slide_35.png)

```
Form mode elicitation flow

    User                                               MCP Client                                             MCP Server

                                                                               tools/call id: 1


                                                                                                      Server needs more info

                                                                    InputRequiredResult: elicitation/create
                                                                                 mode: "form"
           Client presents elicitation UI

                 User provides requested information


                                                        Client retries request with new information
                                                                      tools/call id: 2 + user response





                                                                                                                               35
```

## Slide 36

![Slide 36](slide_images/slide_36.png)

```
Elicitations in FastMCP

 @mcp.tool
 async def remove_expenses_for_date(
   expense_date: Annotated[date, "Date to remove expenses for"],
   ctx: Context,
 ) -> str | InputRequiredResult:
   if ctx.input_responses is None: # Round 1: ask
     return InputRequiredResult(
       result_type="input_required",
       input_requests={"confirm": ElicitRequest(
         method="elicitation/create",
         params=ElicitRequestFormParams(
           message=f"Delete expenses from {expense_date}?",
           requested_schema=CONFIRM_SCHEMA))})

    answer = ctx.input_responses["confirm"] # Round 2: answer
    if answer.action != "accept" or not answer.content["confirm"]:
      return "Deletion cancelled."
    # Delete matching rows from expenses.csv ...


🔗 Full example: expenses_tracker.py
📖 Learn more: gofastmcp.com/servers/elicitation



                                                                     36
```

## Slide 37

![Slide 37](slide_images/slide_37.png)

```
MCP Apps

MCP Apps let tools return rich, interactive UI that renders inside chat.
 Example uses                                                   🤖 🖥️   Here's the performance profile for handle_request() :
                                                                             MCP App
 Drag-and-drop ordering                                                                                                              flame-graph

 Visual profiling and flame graphs                                         main() - 420ms
 Form-based selection
                                                                           handle_request() - 302ms
 Data visualization dashboards
                                                                           db.query()                            serialize()


Examples of MCP servers using MCP Apps
 📕 Storybook                                   ✏️ Excalidraw                                          🎨 Figma
 Interactive component previews from design-   Live diagrams in chat for visual planning and edits.   Design context and assets rendered where
 system tasks.                                                                                        agents work.





                                                                                                                                                   37
```

## Slide 38

![Slide 38](slide_images/slide_38.png)

```
MCP Apps flow

    User                          Agent                                     MCP App iframe        MCP Server
           "show me analytics"

                         Interactive app rendered in chat

                                                                             tools/call


                                                                            tool input/result

                                                tool result pushed to app

                                   user interacts

                                                    tools/call request

                                                                    forwarded call + fresh data





                                                                                                               38
```

## Slide 39

![Slide 39](slide_images/slide_39.png)

```
Making MCP Apps with FastMCP

Four paths, from Python components to custom UI.
    ⚡                                                   🧩
 Prefab Apps                                            FastMCPApp
 Quickest path: add app=True to a tool and return       For multi-tool UIs: separate model-visible entry points from
 Prefab components.                                     UI-only backend tools.


    🌐                                                   ✨
 Custom HTML                                            Generative AI
 Use your own HTML, CSS, JavaScript, or framework for   Let the model design Prefab UI at runtime, execute it in a
 maps, 3D, video, and bespoke UI.                       sandbox, and stream the result.

Learn more: gofastmcp.com/apps/overview




                                                                                                                       39
```

## Slide 40

![Slide 40](slide_images/slide_40.png)

```
Prefab app with FastMCP

 from prefab_ui.app import PrefabApp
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

    return PrefabApp(view=view)


🔗 Full example: expenses_tracker.py

                                                                                                        40
```

## Slide 41

![Slide 41](slide_images/slide_41.png)

```
EXERCISE 3
Add an MCP App UI and elicitation                ⏳ 25 min
exercise3.md
1. Add a tool that returns a Prefab bar chart.
2. Ask your agent to show the inventory chart.
3. Buy a product, then view the chart again.
4. Confirm purchases with elicitation.





                                                            41
```

## Slide 42

![Slide 42](slide_images/slide_42.png)

```
Agent skills





                   42
```

## Slide 43

![Slide 43](slide_images/slide_43.png)

```
What is an agent skill?

A folder with SKILL.md instructions, plus optional scripts, references,
and assets.
 event-shopping-planner/          ---
 ├── SKILL.md                     name: event-shopping-planner
 ├── references/                  description: Plan and buy products from
                                    the product-store MCP server for an event.
 │   └── quantity-guide.md
                                    Use when the user asks what to buy for an
 └── scripts/
                                    event or wants to shop for a group.
                                  ---
                                  1. Call `list_products`. Never guess prices.
                                  2. Read references/quantity-guide.md.
                                  3. Present the plan as a table.
                                  4. Call `buy_product` only after approval.



🔗 Open standard: agentskills.io


                                                                                 43
```

## Slide 44

![Slide 44](slide_images/slide_44.png)

```
How agents load skills

1. Discover                          2. Activate                        3. Execute
At startup, only each skill's name   When a task matches a              Scripts and references are loaded
and description are in context.      description, the agent reads the   only when the instructions point
                                     full SKILL.md .                    to them.




    Test your description: the skill should activate when it's needed, and stay
    quiet when it's not.



                                                                                                            44
```

## Slide 45

![Slide 45](slide_images/slide_45.png)

```
Where skills live

Agent             Project skills                    Personal skills
GitHub Copilot     .agents/skills/ ,                ~/.agents/skills/ ,
                   .github/skills/ ,                ~/.copilot/skills/
                   .claude/skills/
Codex              .agents/skills/                  ~/.agents/skills/
Claude Code        .claude/skills/                  ~/.claude/skills/

Project skills are committed with the repository, so everyone who works on it
gets them.





                                                                                45
```

## Slide 46

![Slide 46](slide_images/slide_46.png)

```
Pairing skills with MCP tools

🔧 MCP server                                  📘 Skill
Capabilities: what the agent can do           Know-how: when and how to do it
     Typed tool schemas                         Which tools to call, in what order
     Validation and errors                      Domain knowledge and rules of thumb
     Interactive UIs with MCP Apps              Output format for the user
     Works the same for every agent             Workflow guardrails ("ask before buying")


    Put hard rules in the server, since skills are guidance. A skill can say "ask
    first", but only the server can enforce it.



                                                                                            46
```

## Slide 47

![Slide 47](slide_images/slide_47.png)

```
Skills over MCP

MCP servers can serve skills alongside tools, via the skills extension
(SEP-2640).
 from fastmcp import FastMCP, Skill
 from fastmcp.skills.provider import SkillCatalogProvider
                                                            How it works
                                                             Server declares the
 planner = Skill.from_directory(
   "skills/event-shopping-planner")
                                                             io.modelcontextprotocol/skills extension
                                                              skills/list returns each skill's
 mcp = FastMCP("Bake & Take")                                frontmatter and files
 mcp.add_provider(SkillCatalogProvider([planner]))
                                                             Files are skill:// resources, read
                                                             on demand
                                                             Host asks before loading a server's skills

Try it: VS Code 1.147+, Claude Code Desktop. Other agents: caniuse.dev



                                                                                                          47
```

## Slide 48

![Slide 48](slide_images/slide_48.png)

```
Agent plugins

An open standard for packaging skills and MCP servers into one portable plugin.
 my-plugin/
                                                plugin.json : names the plugin and the spec
 ├── plugin.json
 ├── skills/                                    version it targets
 │
 │
     └── summarize/
         └── SKILL.md
                                                 skills/ : Agent Skills, in the standard format
 ├── mcp.json                                    mcp.json : MCP servers to connect
 └── com.example.client/
     └── hooks/                                 Reverse-domain folders: client-specific extras,
                                                like hooks

Version 1.0.0. Steering committee from Amazon, Cursor, Microsoft, OpenAI, and Vercel. 🔗
agent-plugins.org





                                                                                                  48
```

## Slide 49

![Slide 49](slide_images/slide_49.png)

```
Three ways to ship a skill

             📁 Standalone folder                  📦 Agent Plugin                 🔌 Served over MCP
Package      SKILL.md folder in a repo or         plugin.json + skills/ +        skill:// resources from
             home directory                       mcp.json                       an MCP server
Install      Commit it, or gh skill install /     The agent's plugin install     Connect to the server
             npx skills add                       command or marketplace
Updates      Users pull or reinstall              Users update the plugin        Everyone gets the new
                                                                                 version when you deploy
MCP tools?   Uses whatever servers the user has   Bundles the servers it needs   Tools and skills share one
             set up                                                              server and sign-in
Support      Nearly every coding agent            Clients implementing Agent     Newest: VS Code 1.147+,
                                                  Plugins 1.0                    Claude Code Desktop
Best for     Project conventions,                 Distributing a toolkit         Teaching agents to use your
             personal workflows                   across agents                  server's tools





                                                                                                               49
```

## Slide 50

![Slide 50](slide_images/slide_50.png)

```
Skill, MCP server, or plugin?

Does the agent need live data or actions in another system?   yes →   MCP server

Does it need a repeatable procedure or team know-how?         yes →    Agent skill

Is the procedure tied to one server's tools?                  yes →
                                                                      Skill served
                                                                       over MCP

Do you want to share skills and servers as one package?       yes →   Agent plugin

    These combine: a skill can call MCP tools, and a plugin can bundle both.




                                                                                     50
```

## Slide 51

![Slide 51](slide_images/slide_51.png)

```
EXERCISE 4
Write an agent skill for your server         ⏳ 15 min
exercise4.md
1. Create an event-shopping-planner skill.
2. Try it with a brunch shopping prompt.
3. Add a reference file for quantities.
4. Serve the skill from your MCP server.





                                                        51
```

## Slide 52

![Slide 52](slide_images/slide_52.png)

```
Next steps





                 52
```

## Slide 53

![Slide 53](slide_images/slide_53.png)

```
Deploying MCP servers

                                                               🤖 Coding agent           OAuth sign-in         🔐 Auth provider
                                                                                                              Entra · GitHub · Google
    Host remote servers over Streamable HTTP on any
    Python host: containers, serverless functions, or
    app services.                                                MCP over HTTPS

    Add authentication with MCP's OAuth 2.1 flow, using
    a FastMCP auth provider like Entra, GitHub, Google,        ☁️ Python host: container, function, or app service
    or Keycloak.
    Store state outside the process, in a database instead        ⚡ FastMCP             ⚡ FastMCP                 ⚡ FastMCP
    of a Python dict, so that you can run multiple replicas.
    Observe tool calls with logs and OpenTelemetry,
    without logging sensitive payloads.
    Evaluate tool names and descriptions with real user
    scenarios, across several agents and models.                        🗄️ Database                 📈 OpenTelemetry
                                                                         Shared state                   Logs, traces, metrics





                                                                                                                                        53
```

## Slide 54

![Slide 54](slide_images/slide_54.png)

```
Security considerations

When building servers                          When using servers and skills
1. Access: Who is allowed to call this tool?   1. Source: Do I trust this server or skill?
2. Data: What can each tool read or change?    2. Identity: Which account and organization
3. Validation: Are the arguments valid? The       policy apply?
   model will send surprising ones.            3. Scope: Which systems and private data can
4. Confirmation: Does the user approve state      it access?
   changes? Use elicitation.                   4. Operation: Is it read-only, mutating,
5. Output: Does the result leak secrets or        or destructive?
   private data?                               5. Payload: Are the target, arguments, and
                                                  outgoing data correct?





                                                                                              54
```

## Slide 55

![Slide 55](slide_images/slide_55.png)

```
Further learning

    📜 modelcontextprotocol.io: The MCP specification and docs
    ⚡️ gofastmcp.com: FastMCP docs, including apps, auth, and deployment
    🧩 MCP Apps and Agent Skills specifications
    🐍 python-mcp-demos: FastMCP examples with auth and Azure deployment
    📺 Python + MCP series: Recordings of a 3-part live series
    🎙️ MCP Live: Recordings of sessions on the latest in MCP




                                                                           55
```

## Slide 56

![Slide 56](slide_images/slide_56.png)

```
Thank you!

Repository:
github.com/pamelafox/python-mcp-workshop
Check out more of my MCP talks:
   Improving MCP tool schemas to increase agent reliability
   Identity-aware MCP Servers with Azure Cosmos DB
   An MCP for your Postgres DB
   Python + MCP 3-part series





                                                              56
```

## Slide 57

![Slide 57](slide_images/slide_57.png)

```

```
