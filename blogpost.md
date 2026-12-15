
# GitHub Copilot app now supports MCP Apps

Developers love connecting the [GitHub Copilot app](https://github.com/github/app) to [MCP](https://modelcontextprotocol.io/) servers, whether to search docs, query databases, file issues, or reach into the rest of their workflow, and the app keeps adding support for new MCP features. The latest: [MCP Apps](https://modelcontextprotocol.io/extensions/apps/overview)!

An MCP server can now return an interactive UI that renders right inside the chat, for the moments when text is the wrong interface: a chart you want to explore, a gallery of images to pick from, a form to fill in, or a diagram to edit. You interact with the app right in the chat, and it can call back to the server for fresh data.

![GitHub Copilot app chat with the prompt "I want to re-allocate the spending budget" and the Budget Allocator MCP App showing sliders and industry percentiles for reallocating a $100,000 budget across Marketing, Engineering, Operations, Sales, and R&D](blogpost_images/budget_allocator_app.png)

MCP Apps support is growing across MCP hosts, as you can see from MCPJam's [caniuse.dev](https://caniuse.dev/) compatibility matrix and Alpic's [MCP Apps conformance dashboard](https://alpic-ai.github.io/mcp-app-conformance/).

In this post, we'll explore MCP Apps you can use today in the GitHub Copilot app, build our own with FastMCP, audit them, and share tips for MCP App development:

* [Explore MCP servers that use MCP Apps](#explore-mcp-servers-that-use-mcp-apps)
* [Build your own MCP Apps](#build-your-own-mcp-apps)
* [Audit your MCP Apps](#audit-your-mcp-apps)
* [More tips for building MCP Apps](#more-tips-for-building-mcp-apps)
* [Try it yourself](#try-it-yourself)

## Explore MCP servers that use MCP Apps

Many popular MCP servers already include tools that return MCP Apps, like [Sentry](https://github.com/mcp/getsentry/sentry-mcp), [Datadog](https://docs.datadoghq.com/mcp_server/), [Figma](https://github.com/mcp/com.figma.mcp/mcp), [Logfire](https://pydantic.dev/docs/logfire/guides/mcp-server/), [Excalidraw](https://github.com/excalidraw/excalidraw-mcp), [X](https://docs.x.com/tools/mcp), and the [GitHub MCP server](https://github.com/mcp/github/github-mcp-server) itself.

For example, when the agent asks the [GitHub MCP server](https://github.com/mcp/github/github-mcp-server) to create a pull request, the PR tool returns an app with an editable pull request interface. That UI allows the developer to tweak the agent's PR description, making it more readable for their human collaborators.

![GitHub Copilot app chat showing the GitHub MCP server's Open new pull request app, with editable base and compare branches, title, Markdown description, reviewers, and a Create pull request button](blogpost_images/github_mcp_create_pr.png)

As another example, the [X MCP server](https://docs.x.com/tools/mcp) returns search results as an app. When I asked for popular posts about MCP Apps, the agent's search tool rendered each post as a card with the author, text, and engagement counts, which is much easier to skim than a JSON dump of post data.

![GitHub Copilot app chat showing the X MCP server's Search Posts All app, rendering a scrollable list of posts about MCP Apps with author names, post text, and reply, repost, and like counts](blogpost_images/x_mcp_tweet_gallery.png) 

To try out a wide variety of MCP Apps, connect to the [hosted example servers](https://example-server.modelcontextprotocol.io/) from the MCP Apps team. Each one shows off different features, from interactive 3D scenes and shaders to maps, charts, sheet music, and PDFs:

![Montage of nine example MCP Apps rendered in the GitHub Copilot app: a Three.js solar system, a Shadertoy shader, a map of the San Francisco Bay Area, a customer segmentation scatter plot, a budget allocator, a system monitor, sheet music, a PDF viewer, and a Wikipedia link network](blogpost_images/example_apps_montage.png)

Many apps can also expand from inline in the chat to fullscreen. Here's the Three.js example open in the Copilot app's side panel, where you can rotate and zoom around the solar system:

![GitHub Copilot app with a prompt to create an interactive 3D solar system, and the Three.js MCP App open fullscreen in the side panel, showing planets orbiting a glowing sun](blogpost_images/example_threejs_fullscreen.png)


## Build your own MCP Apps

To build your own MCP servers that return apps, check out [FastMCP](https://gofastmcp.com/), a popular Python framework for writing MCP servers. It supports [multiple ways](https://gofastmcp.com/docs/apps/overview) of serving MCP Apps from tools. Let's look at three of them.

### Custom HTML

For full control over the UI, you can write the app's HTML, CSS, and JavaScript yourself. In my [image search MCP server](https://github.com/Azure-Samples/image-search-aisearch), a tool renders the agent's selected images in a gallery. The tool's decorator points at an MCP resource with a `ui://` URI:

```python
@mcp.tool(app=AppConfig(
  resource_uri=IMAGE_VIEW_URI),
  annotations={"readOnlyHint": True})
async def display_image_files(
    filenames: Annotated[list[str], "List of image filenames to retrieve and display in a gallery."],
    descriptions: Annotated[list[str], "Image descriptions, in the same order as filenames."],
) -> ToolResult:
    """Fetch images by filename and render in gallery with filenames, descriptions, and file details."""
```

The resource serves the HTML page, and its Content Security Policy (CSP) declares which external domains the page may load resources like scripts, styles, images, and fonts from. Apps can't make network requests by default, so if your page fetches data from another domain, declare that domain in `connect_domains` too:

```python
@mcp.resource(IMAGE_VIEW_URI,
  app=AppConfig(csp=ResourceCSP(resource_domains=["https://unpkg.com"])))
def image_view() -> str:
    """Render images returned by display_image_files as an MCP App."""
    return load_image_viewer_html()
```

Inside the page, the [ext-apps](https://github.com/modelcontextprotocol/ext-apps) JavaScript package handles communication with the host. The page constructs an `App` and renders the gallery whenever a tool result arrives, combining the image file details from `structuredContent` with the full-size image data from `_meta`:

```html
<script type="module">
  import { App } from "https://unpkg.com/@modelcontextprotocol/ext-apps@2.0.4/app-with-deps";

  const app = new App({ name: "Image Gallery", version: "1.0.0" });
  app.addEventListener("toolresult", ({ structuredContent, _meta }) => {
    const imageData = _meta?.imageData || [];
    images = (structuredContent?.images || []).map((image, i) => ({ ...image, data: imageData[i] }));
    renderImages();
  });
  await app.connect();
</script>
```

For a full walkthrough of that server, see [Beyond text: Returning images and interactive apps from MCP servers](https://techcommunity.microsoft.com/blog/azuredevcommunityblog/beyond-text-returning-images-and-interactive-apps-from-mcp-servers/4535865).

Here's how the gallery looks in the GitHub Copilot app, rendered right below the tool call:

![GitHub Copilot app chat showing the Display Image Files MCP App with a gallery of outfit options: a black MCP dress, a fuchsia cardigan, black Chelsea boots, and a plum cardigan](blogpost_images/closet_gallery_inline.png)

If you're writing custom HTML apps, your coding agent can help. The ext-apps repository includes [agent skills](https://github.com/modelcontextprotocol/ext-apps/blob/main/docs/agent-skills.md) for creating a new MCP App, adding app UI to an existing MCP server, and converting an existing web app into an MCP App. Install them by following the instructions in their docs, then ask your agent to "Add UI to my MCP server".

### Prefab components

If your server is already pure Python and you want to avoid adding HTML/CSS/JS to your codebase, check out the [Prefab](https://prefab.prefect.io) package from the creators of FastMCP. Prefab offers 100+ ready-made UI components, like tables, charts, forms, and cards, that FastMCP renders as an MCP App. Add `app=True` to the tool decorator and return a `PrefabApp`. Components nest inside `with` blocks, so the indentation is the layout:

```python
from prefab_ui.app import PrefabApp
from prefab_ui.components import Column, Heading
from prefab_ui.components.charts import BarChart, ChartSeries

@mcp.tool(app=True)
def show_inventory_chart() -> PrefabApp:
    """Show current inventory levels as an interactive bar chart."""
    data = [{"product": name, "quantity": info["quantity"]}
        for name, info in INVENTORY.items()]

    with Column(gap=4, css_class="p-6") as view:
        Heading("Inventory Levels")
        BarChart(
            data=data,
            series=[ChartSeries(data_key="quantity", label="In Stock")],
            x_axis="product",
        )

    return PrefabApp(view=view)
```

Prefab generates the app resource HTML and JS for you, and sends it down from the server:

![GitHub Copilot app chat showing the Show Inventory Chart MCP App: an Inventory Levels bar chart of croissants, sourdough loaves, cinnamon rolls, and blueberry muffins](blogpost_images/prefab_inventory_chart.png)

### Generative UI

What if you want your server users to have more flexibility with visualizing data from your server? Using FastMCP's [generative UI](https://gofastmcp.com/docs/apps/generative) option with the `prefab-ui` package, the model can write the UI components itself. It only takes one line of code:

```python
from fastmcp import FastMCP
from fastmcp.apps.generative import GenerativeUI

mcp = FastMCP("Bakery Server")
mcp.add_provider(GenerativeUI())
```

That `GenerativeUI` provider registers a `search_prefab_components` tool, so the model can discover available components, and a `generate_prefab_ui` tool, which takes Prefab Python code written by the model and renders it. The UI streams into the chat as the model writes the code, then the server validates the final code in a Pyodide sandbox, which requires [Deno](https://deno.land) in your server's environment. Since the model can only compose Prefab components, you get flexible, made-to-order visualizations without letting it write arbitrary HTML.

When I asked the GitHub Copilot app to "Build a dashboard with a bar chart of weekly bakery sales and a table of top sellers", the agent fetched the sales data, searched for the right Prefab components, and then wrote a dashboard with a stacked bar chart and a sortable table:

![GitHub Copilot app chat showing the Generate Prefab UI MCP App: a Bakery Sales Dashboard with a stacked bar chart of weekly revenue for bread, muffins, and pastries, and a table of top sellers](blogpost_images/generative_ui_dashboard.png)

## Audit your MCP Apps

As you can see, FastMCP makes it easy to build an MCP App. In fact, you can just point GitHub Copilot at the FastMCP documentation, and you can have an MCP App in a few minutes! But how do you make sure that MCP App is providing a good experience for both the user and the agent?

Start by auditing it. There's no official conformance test for individual MCP Apps yet, but several tools from the MCP community will audit your server and tell you what to fix. They don't all check the same things, so it's worth trying more than one.

### Alpic Beacon

[Alpic Beacon](https://beacon.alpic.ai) audits an MCP server against the requirements of MCP hosts, checking the protocol, tool quality, app rendering, and CSP. It's like the W3C validator, but for MCP Apps! For example, Beacon found 1 error, 4 warnings, and 1 suggestion for my closet image search server, like missing tool hint annotations and output schemas:

![Alpic Beacon audit results for the closet image search MCP server, showing an error for missing tool hint annotations and warnings for missing output schemas, tool invocation metadata, and view domains](blogpost_images/beacon_audit.png)

### Manufact

[Manufact](https://manufact.com/leaderboard) gives your MCP server a free quality score and shows you what to fix. On [my closet server](https://manufact.com/leaderboard/imagesearchserver?v=2-66-mxjkcnuz), the MCP Apps report flagged two tools that were missing the status text ChatGPT shows while they run:

![Manufact report for the closet image search MCP server, showing the MCP Apps section scored 83/100 with a warning that 2 tools are missing openai/toolInvocation metadata](blogpost_images/manufact_mcp_apps.png)

You can also run [publishing checks in CI/CD](https://docs.manufact.com/dashboard/publish-checks-ci) and set up [custom evals](https://docs.manufact.com/dashboard/evals-ci) to catch regressions in your own workflows after a release.

### Ora

[Ora](https://ora.ai) scores how ready a website or MCP server is for agents, including a few MCP Apps checks. Run it on your server's full `/mcp` URL with the `ax` CLI:

```shell
npx ax audit https://your-server.example.com/mcp
```

Here's an excerpt of the results for my closet server, which passed all the MCP Apps checks:

```text
ImageSearchServer  65/100 C

✓ Passed (15)
┌───────────────────────────────┬──────────────────────────────────────────────────────────────┐
│ Check                         │ Details                                                      │
├───────────────────────────────┼──────────────────────────────────────────────────────────────┤
│ MCP Apps support              │ MCP Apps: 2 ui:// resources, 2 UI-enabled tools              │
│                               │ (generate_image, display_image_files), correct MIME type     │
├───────────────────────────────┼──────────────────────────────────────────────────────────────┤
│ MCP Apps UI quality           │ MCP Apps resource quality: correct MIME type, valid HTML5,   │
│                               │ dark mode support                                            │
├───────────────────────────────┼──────────────────────────────────────────────────────────────┤
│ MCP App view reachable        │ Inline ui:// view delivered with valid HTML and no auth wall │
├───────────────────────────────┼──────────────────────────────────────────────────────────────┤
│ MCP App view CSP              │ ui://image-search/image-viewer.html declares _meta.ui.csp    │
│                               │ on its resources/read content: resourceDomains               │
│                               │ [https://unpkg.com]                                          │
└───────────────────────────────┴──────────────────────────────────────────────────────────────┘
```

### MCPJam

[MCPJam](https://www.mcpjam.com/) checks the MCP Apps surface of a server: that tools point at valid `ui://` resources, and that those resources are readable, use the MCP Apps MIME type, and have valid CSP and other metadata. Run the checks with the [MCPJam CLI](https://docs.mcpjam.com/cli/apps-conformance), or use the [conformance SDK](https://docs.mcpjam.com/sdk/reference/apps-conformance) to run them in your own tests and CI:

```shell
npx @mcpjam/cli apps conformance --url https://your-server.example.com/mcp
```

My closet server passed all 7 checks. Here's an excerpt of the JSON output:

```text
{
  "passed": true,
  "outcome": "passed",
  "summary": "7/7 checks passed, 0 failed, 0 could not run, 0 not applicable",
  "discovery": {
    "toolCount": 3,
    "uiToolCount": 2,
    "listedResourceCount": 2,
    "listedUiResourceCount": 2,
    "checkedUiResourceCount": 2
  }
}
Score: 100/100 — 7/7 applicable checks passed [2026-07-28]
```

## More tips for building MCP Apps

Audits catch many issues, but not all of them. Here are more tips based on our experience:

* **Check rendering across hosts.** Try your app in multiple MCP hosts, like the GitHub Copilot app, Claude Desktop, and ChatGPT. Does it look good at multiple sizes? Does it look good in each display mode the host supports, whether that's inline, fullscreen, or pip (picture-in-picture)? Does the interactivity work as expected?
* **Plan for hosts without MCP Apps.** Not every host can render apps, and those hosts only pass the tool's text `content` to the model and user. Either make sure that text works on its own, like a short summary of what the app would have shown, or [check whether the host supports MCP Apps](https://github.com/modelcontextprotocol/ext-apps/blob/main/specification/2026-01-26/apps.mdx#clientserver-capability-negotiation) and leave out the app tools when it doesn't.
* **Test every user flow.** Pay special attention to flows that communicate back to the server or the MCP host. An app can talk back in three main ways: calling a server tool with `tools/call`, adding information to the model's context for future turns with `ui/update-model-context`, or posting a new user message in the chat with `ui/message`. Make sure each flow works, and that the server, model, and host respond the way you expect.
* **Check host capabilities.** Don't assume that an MCP host supports everything, like sending messages. When your app starts up, the host tells it which [capabilities](https://github.com/modelcontextprotocol/ext-apps/blob/main/specification/draft/apps.mdx#host-capabilities) are available, so only render UI for those actions.
* **Blend in with the host.** If your app doesn't need to follow your own branding, apply the MCP host's root styles to the UI using the ext-apps SDK, so that it matches the rest of the chat. The ext-apps docs show how to [adapt to the host's theme, styles, and fonts](https://github.com/modelcontextprotocol/ext-apps/blob/main/docs/patterns.md#adapting-to-host-context-theme-styling-fonts-and-safe-areas).

## Try it yourself

MCP Apps make it possible for agents and humans to work together on the same UI, right in the chat. Try connecting the GitHub Copilot app to the [example servers](https://example-server.modelcontextprotocol.io/) to see what's possible, then build your own with [FastMCP](https://gofastmcp.com/docs/apps/overview), [Alpic Skybridge](https://github.com/alpic-ai/skybridge), or one of the [official Tier 1 MCP SDKs](https://modelcontextprotocol.io/docs/sdk). I'd love to see what you build!
