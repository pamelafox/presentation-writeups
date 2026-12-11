
# GitHub Copilot App now supports MCP apps

Developers love connecting the [GitHub Copilot app](https://github.com/github/app) to [MCP]() servers, whether to search docs, query databases, file issues, or reach into the rest of their workflow, and the app keeps adding support for new MCP features. The latest: [MCP Apps]()!

An MCP server can now return an interactive UI that renders right inside the chat, for the moments when text is the wrong interface: a chart you want to explore, a gallery of images to pick from, a form to fill in, or a diagram to edit. You can click, select, and change things in the app, and it can call the server for fresh data, all without leaving the conversation.

There is growing support amongst MCP hosts for MCP apps, as you can see from MCPJam's [caniuse.dev]():
[ hosts that support ]
The GitHub Copilot App team has worked hard to fully support the range of MCP app features, and now ranks highly in Alpic's [MCP apps conformance leaderboard]():
[screenshot]

In this post, we'll start off with examples of MCP apps that you can use today in GitHub Copilot App,  then walk through options for building MCP apps yourself using FastMCP, and wrap up with tips for MCP app development.

## Explore MCP servers that use MCP Apps

Many popular MCP servers already include tools that return MCP apps, and are easily installable from the [GitHub MCP registry]() - like [Sentry](), [DataDog](), [Figma](), [Storybook](), [Excalidraw](), [X](), and the [GitHub MCP server]() itself.

For example, when the agent asks the [GitHub MCP server]() to create a pull request, the PR tool returns an app with an editable Pull Request interface. That UI allows the developer to tweak the agent's PR description, making it more readable for their human collaborators.

![GitHub Copilot app chat showing the GitHub MCP server's Open new pull request app, with editable base and compare branches, title, Markdown description, reviewers, and a Create pull request button](blogpost_images/github_mcp_create_pr.png)

As another example, the [X MCP server]() returns search results as an app. When I asked for popular posts about MCP Apps, the agent's search tool rendered each post as a card with the author, text, and engagement counts, which is much easier to skim than a JSON dump of post data.

![GitHub Copilot app chat showing the X MCP server's Search Posts All app, rendering a scrollable list of posts about MCP Apps with author names, post text, and reply, repost, and like counts](blogpost_images/x_mcp_tweet_gallery.png) 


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

The resource serves the HTML page, and its Content Security Policy (CSP) declares which external domains the page may load scripts from:

```python
@mcp.resource(IMAGE_VIEW_URI,
  app=AppConfig(csp=ResourceCSP(resource_domains=["https://unpkg.com"])))
def image_view() -> str:
    """Render images returned by display_image_files as an MCP App."""
    return load_image_viewer_html()
```

Inside the page, the [ext-apps](https://github.com/modelcontextprotocol/ext-apps) JavaScript package handles communication with the host. The page connects an `App` and renders the images whenever a tool result arrives:

```html
<script type="module">
  import { App } from "https://unpkg.com/@modelcontextprotocol/ext-apps@0.4.0/app-with-deps";

  const app = new App({ name: "Image Viewer", version: "1.0.0" });
  app.ontoolresult = ({ content }) => {
    images = (content || []).filter((block) => block.type === "image");
    if (images.length > 0) show(0);
  };
  await app.connect();
</script>
```

For a full walkthrough of that server, see [Beyond text: Returning images and interactive apps from MCP servers](https://techcommunity.microsoft.com/blog/azuredevcommunityblog/beyond-text-returning-images-and-interactive-apps-from-mcp-servers/4535865).

Here's how the app looks in the GitHub Copilot app, rendered right below the tool call:

![GitHub Copilot app chat showing the Display Image Files MCP App with a gallery of outfit options: a black MCP dress, a fuchsia cardigan, black Chelsea boots, and a plum cardigan](blogpost_images/closet_gallery_inline.png)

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

What if you want your server users to have more flexibility with visualizing data from your server? Using FastMCP's [generative UI](https://gofastmcp.com/docs/apps/generative) option, the model can write the UI components itself. That requires just one line of code in FastMCP:

```python
from fastmcp import FastMCP
from fastmcp.apps.generative import GenerativeUI

mcp = FastMCP("Bakery Server")
mcp.add_provider(GenerativeUI())
```

That `GenerativeUI` provider registers a `search_prefab_components` tool, so the model can discover available components, and a `generate_prefab_ui` tool, which takes Prefab Python code written by the model and renders it. The UI streams into the chat as the model writes the code, then the server validates the final code in a Pyodide sandbox. Since the model can only compose Prefab components, you get flexible, made-to-order visualizations without letting it write arbitrary HTML.

When I asked the GitHub Copilot app to "Build a dashboard with a bar chart of weekly bakery sales and a table of top sellers", the agent fetched the sales data, searched for the right Prefab components, and then wrote a dashboard with a stacked bar chart and a sortable table:

![GitHub Copilot app chat showing the Generate Prefab UI MCP App: a Bakery Sales Dashboard with a stacked bar chart of weekly revenue for bread, muffins, and pastries, and a table of top sellers](blogpost_images/generative_ui_dashboard.png)

## Best practices for building MCP apps

As you can see, FastMCP makes it easy to build an MCP app. In fact, you can just point GitHub Copilot at the FastMCP documentation, and you can have an MCP app in a few minutes time! But how do you make sure that MCP app is providing a good experience for both the user and the agent? Here are some tips based on our experience:

* Audit the app for conformance with the MCP spec, using the official conformance SDK, the MCPJam conformance checker, or the Alpic Beacon website.
* Check the app's rendering across multiple MCP hosts, like GitHub Copilot, Claude Code, and ChatGPT. Does it look good at multiple sizes? Does it look good both inline in the chat, and in the full panel? Does the interactivity work as expected?
* If your app doesn't need to follow your own branding, then apply the root styles of the MCP host to the UI using the ext-apps SDK, so that it blends well with the rest of the chat UI.
* Give each app webpage a <title> and <link rel>, since many hosts will use that when displaying the app in a stnadalone view.
* Make sure you check for MCP app capabilities inside your server - don't assume that an MCP hosts has support for everything, like message sending - and only render UI for supported actions.


