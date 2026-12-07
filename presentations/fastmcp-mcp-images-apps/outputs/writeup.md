# Multimodal MCP servers with images and apps

MCP servers can return more than text and JSON. This talk from the FastMCP meetup walks through a FastMCP server that searches photos of Pamela Fox's closet, shows them in an interactive MCP App gallery, and generates outfit images with an image generation model. It follows each protocol message: stateless client-server discovery, a tool that returns image content, a tool that renders an MCP App, the three ways an App View can talk back to the host and server, and how one tool can return different results depending on whether the client supports MCP Apps. The code is at [github.com/Azure-Samples/image-search-aisearch](https://github.com/Azure-Samples/image-search-aisearch) and the slides are at [pamelafox.github.io/my-py-talks/mcp-images-apps](https://pamelafox.github.io/my-py-talks/mcp-images-apps/).

## Table of contents

- [MCP servers can return more than text](#mcp-servers-can-return-more-than-text)
- [MCP brings mashups to everyone](#mcp-brings-mashups-to-everyone)
- [Demo: an MCP server for a closet](#demo-an-mcp-server-for-a-closet)
- [The architecture: host, server, and Azure services](#the-architecture-host-server-and-azure-services)
- [Discovery: each request declares its version and capabilities](#discovery-each-request-declares-its-version-and-capabilities)
- [tools/list links tools to their App Views](#toolslist-links-tools-to-their-app-views)
- [image_search runs a hybrid search](#imagesearch-runs-a-hybrid-search)
- [image_search returns resized thumbnails as image content](#imagesearch-returns-resized-thumbnails-as-image-content)
- [The model sees the images](#the-model-sees-the-images)
- [display_image_files is a FastMCP tool that returns an App](#displayimagefiles-is-a-fastmcp-tool-that-returns-an-app)
- [The host loads the App View while the tool runs](#the-host-loads-the-app-view-while-the-tool-runs)
- [ui/initialize reports what the host supports](#uiinitialize-reports-what-the-host-supports)
- [Tool input arrives before the result](#tool-input-arrives-before-the-result)
- [The App View renders the tool result](#the-app-view-renders-the-tool-result)
- [Tell the model what the user already sees](#tell-the-model-what-the-user-already-sees)
- [content, structuredContent, and _meta go to different places](#content-structuredcontent-and-meta-go-to-different-places)
- [Three ways the App View talks back](#three-ways-the-app-view-talks-back)
- [Make a collage: the App calls a server tool](#make-a-collage-the-app-calls-a-server-tool)
- [The host checks tool visibility](#the-host-checks-tool-visibility)
- [The server calls MAI-Image-2.7](#the-server-calls-mai-image-27)
- [The collage goes back to the App View only](#the-collage-goes-back-to-the-app-view-only)
- [Use in next message: ui/update-model-context](#use-in-next-message-uiupdate-model-context)
- [VS Code stores the context as an attachment](#vs-code-stores-the-context-as-an-attachment)
- [The stored context joins your next message](#the-stored-context-joins-your-next-message)
- [Ask in chat: ui/message](#ask-in-chat-uimessage)
- [VS Code fills in the chat box](#vs-code-fills-in-the-chat-box)
- [The model acts on the new message](#the-model-acts-on-the-new-message)
- [generate_image returns one of two result shapes](#generateimage-returns-one-of-two-result-shapes)
- [Open questions: what would you do?](#open-questions-what-would-you-do)
- [Resources](#resources)

## MCP servers can return more than text

![Title slide with MCP and FastMCP logos](slide_images/slide_1.png)
[Watch from 00:00](https://www.youtube.com/watch?v=inaQ6_VU6rc&t=0s)

MCP servers can build visual, interactive experiences instead of only returning text and JSON results. This talk covers two ways to do that: returning images as tool content, and returning MCP Apps, which are HTML views rendered inside the chat.

## MCP brings mashups to everyone

![About me slide for Pamela Fox](slide_images/slide_2.png)
[Watch from 00:19](https://www.youtube.com/watch?v=inaQ6_VU6rc&t=19s)

Pamela Fox is a Principal Cloud Advocate at Microsoft and GitHub, working with Azure, Foundry, and VS Code. She was at Google in 2006 during the Ajax, mashups, and Web 2.0 era, and APIs and mashups are what got her back into web development. MCP feels like mashups at a consumer level: people who are not developers can now combine tools to make what they need. Even non-developer friends now ask her about MCP.

## Demo: an MCP server for a closet

![MCP Host with a chat UI and an App View showing two dresses](slide_images/slide_3.png)
[Watch from 01:39](https://www.youtube.com/watch?v=inaQ6_VU6rc&t=99s)

The demo server holds photos of clothes from Pamela's closet and helps decide what to wear. In VS Code with GitHub Copilot and Claude Opus 5.5, the prompt is "I want to wear my MCP dress tonight, find me a bunch of options for what to wear with the dress." The model first calls the image search tool and finds the black sleeveless dress. It knows it is December, so it searches for layers, shoes, and earrings, and notes that the closet has a lot of hot pink. The results come back as an MCP App: an interactive gallery embedded as an iframe in the VS Code chat. You can expand it, select items, and click buttons for what to do next.

## The architecture: host, server, and Azure services

![Architecture diagram with MCP Host, FastMCP server, and Azure services](slide_images/slide_5.png)
[Watch from 03:17](https://www.youtube.com/watch?v=inaQ6_VU6rc&t=197s)

The MCP Host is the app the user runs, such as VS Code or GitHub Copilot. The server also works in other hosts that support MCP Apps. Apps have been around for months, so support across clients is fairly good, though terminal-based hosts can't render them. The host coordinates the LLM, one MCP client per server, and App Views. An App View is HTML from a `ui://` resource, rendered in a sandboxed iframe. A content security policy controls which domains it can reach. The App View never talks to the server directly. It sends JSON-RPC over `postMessage` to the host's App bridge, which handles `ui/*` methods and proxies permitted `tools/call` requests to the server. The [MCP Apps TypeScript SDK](https://github.com/modelcontextprotocol/ext-apps/blob/main/src/app-bridge.ts) (`@modelcontextprotocol/ext-apps`) provides an `AppBridge` class for hosts and an `App` class for Views.

The server is built with FastMCP in Python over Streamable HTTP and has three tools:

- `image_search` returns image content.
- `display_image_files` renders an MCP App gallery.
- `generate_image` renders an MCP App, or falls back to image content.

The two App tools link to the UI resources `ui://image-search/image-viewer.html` and `ui://image-search/generated-image.html`. The server reaches Azure with Entra ID, not keys. Foundry IQ (formerly Azure AI Search, [renamed in November 2026](https://learn.microsoft.com/en-us/azure/search/whats-new#azure-ai-search-is-now-foundry-iq)) runs hybrid search over LLM-written photo descriptions and image embedding vectors. Blob Storage holds the original photos, JPEGs of about 1 to 1.5 MB each. MAI-Image-2.7 generates images. The server is defined in [`mcp_server.py`](https://github.com/Azure-Samples/image-search-aisearch/blob/439509665d1488dbd2b7f66d6a5abc0b3f4c9d4d/app/backend/mcp_server.py#L45-L56), with the UI resource URIs on [lines 63–64](https://github.com/Azure-Samples/image-search-aisearch/blob/439509665d1488dbd2b7f66d6a5abc0b3f4c9d4d/app/backend/mcp_server.py#L63-L64).

## Discovery: each request declares its version and capabilities

![server/discover request with the MCP Apps UI extension in _meta](slide_images/slide_8.png)
[Watch from 05:06](https://www.youtube.com/watch?v=inaQ6_VU6rc&t=306s)

The client must tell the server what it supports. The stateless MCP spec released on July 28 (2026-07-28) removed the required initialization handshake. The host's MCP client can optionally send [`server/discover`](https://modelcontextprotocol.io/specification/2026-07-28/server/discover) to the server's `/mcp` endpoint. Its `params._meta` declares `io.modelcontextprotocol/protocolVersion`, `clientInfo`, and `clientCapabilities`. For MCP Apps, the capabilities include the extension `io.modelcontextprotocol/ui` with `mimeTypes: ["text/html;profile=mcp-app"]`. The client also sets the `MCP-Protocol-Version` and `Mcp-Method` HTTP headers.

The `server/discover` result lists the supported versions and the server's capabilities: tools, resources, prompts, logging, and the `io.modelcontextprotocol/ui` extension. It also includes server info and the [server instructions](https://github.com/Azure-Samples/image-search-aisearch/blob/439509665d1488dbd2b7f66d6a5abc0b3f4c9d4d/app/backend/mcp_server.py#L47-L53). FastMCP makes the client's declared capabilities available to tool code, so the server can expose different tools or return different results depending on what the host supports. Older clients still use `initialize` → response → `notifications/initialized`, and FastMCP 4 supports both flows.

## tools/list links tools to their App Views

![tools/list result with _meta.ui.resourceUri on two tools](slide_images/slide_10.png)
[Watch from 07:00](https://www.youtube.com/watch?v=inaQ6_VU6rc&t=420s)

Every host must call `tools/list`. That request repeats the same `_meta` with the protocol version and Apps capability. Because every request carries this metadata, MCP can be stateless: each request stands alone and the server never needs a session. In the result, tools that render Apps carry `_meta.ui.resourceUri`, such as `ui://image-search/image-viewer.html` for `display_image_files`. This tells the host to fetch that HTML resource from the server when the tool runs. Some hosts prefetch these resources right after `tools/list`. `image_search` has no App View and only returns content.

## image_search runs a hybrid search

![image_search sequence with the hybrid search code](slide_images/slide_14.png)
[Watch from 07:27](https://www.youtube.com/watch?v=inaQ6_VU6rc&t=447s)

In the demo, the model called `image_search` many times in parallel: "MCP dress", then cardigans, jackets, tights, shoes, boots, sneakers, scarves, necklaces, and earrings. For each call, the host sends `tools/call` with the name and arguments. The server runs a hybrid search in Foundry IQ:

```python
results = await search_client.search(
    search_text=query,  # keywords
    top=max_results,
    vector_queries=[VectorizableTextQuery(
        k_nearest_neighbors=max_results,
        fields="embedding",  # image vectors
        text=query)],
    select=["metadata_storage_path", "verbalized_image"])
```

The keyword half searches `verbalized_image`, a description a chat model wrote for each photo at indexing time. The vector half has Foundry IQ vectorize the query text with the AI Vision vectorizer, into the same space as the image embeddings. The top 5 results come back with blob paths and descriptions, such as "A floral-print dress hangs on a clothes hanger…". See the [`image_search` tool](https://github.com/Azure-Samples/image-search-aisearch/blob/439509665d1488dbd2b7f66d6a5abc0b3f4c9d4d/app/backend/mcp_server.py#L493-L522), the [verbalization skill](https://github.com/Azure-Samples/image-search-aisearch/blob/439509665d1488dbd2b7f66d6a5abc0b3f4c9d4d/app/backend/setup_search_service.py#L334-L357), and the [index's vector search and AI Vision vectorizer](https://github.com/Azure-Samples/image-search-aisearch/blob/439509665d1488dbd2b7f66d6a5abc0b3f4c9d4d/app/backend/setup_search_service.py#L210-L229).

## image_search returns resized thumbnails as image content

![image_search tools/call result with a text block and image blocks](slide_images/slide_19.png)
[Watch from 08:25](https://www.youtube.com/watch?v=inaQ6_VU6rc&t=505s)

The server downloads each blob and gets back full-size JPEG bytes. Images become tokens in the context window, so the server resizes them to 256 pixels or less. That size is big enough for the LLM to judge whether a result answers the question or whether it needs to search again. The `tools/call` result has one text block containing JSON with the query and the filename, display name, and description of each result, then one image block per result with the thumbnail data.

The tool returns no `structuredContent`. No App or code reads it, and the spec says structured content should also be serialized as text, so hosts that forward both would send the same JSON twice. See [`resize_image_bytes`](https://github.com/Azure-Samples/image-search-aisearch/blob/439509665d1488dbd2b7f66d6a5abc0b3f4c9d4d/app/backend/mcp_server.py#L191-L199), [where each result is resized](https://github.com/Azure-Samples/image-search-aisearch/blob/439509665d1488dbd2b7f66d6a5abc0b3f4c9d4d/app/backend/mcp_server.py#L543-L544), and [the returned `ToolResult`](https://github.com/Azure-Samples/image-search-aisearch/blob/439509665d1488dbd2b7f66d6a5abc0b3f4c9d4d/app/backend/mcp_server.py#L559-L563).

## The model sees the images

![Host forwards the JSON text and images to the LLM](slide_images/slide_20.png)
[Watch from 09:15](https://www.youtube.com/watch?v=inaQ6_VU6rc&t=555s)

The host passes the content to the LLM as the tool result: the JSON text, then each image. If the coding agent uses a vision-capable model, it can reason about the dresses it found. It also reads the filenames it needs to pass to later tools like `generate_image`. How well this works depends on the model powering the agent.

## display_image_files is a FastMCP tool that returns an App

![display_image_files sequence with the FastMCP tool decorator](slide_images/slide_23.png)
[Watch from 09:33](https://www.youtube.com/watch?v=inaQ6_VU6rc&t=573s)

The model calls `display_image_files` with the filenames and descriptions it copied from the `image_search` result, and the host sends `tools/call` to the server. In FastMCP, a tool that returns an App uses the regular decorator plus an `AppConfig` with the resource URI:

```python
@mcp.tool(app=AppConfig(resource_uri=IMAGE_VIEW_URI))
async def display_image_files(
    filenames: list[str],
    descriptions: list[str] | None = None,
) -> ToolResult:
    ...  # download each blob, read its size
```

FastMCP maps the arguments to the Python parameters, and `resource_uri` tells hosts which App View to render. The tool then downloads the images. See [`display_image_files`](https://github.com/Azure-Samples/image-search-aisearch/blob/439509665d1488dbd2b7f66d6a5abc0b3f4c9d4d/app/backend/mcp_server.py#L417-L433).

## The host loads the App View while the tool runs

![resources/read result with App View HTML and CSP](slide_images/slide_26.png)
[Watch from 10:07](https://www.youtube.com/watch?v=inaQ6_VU6rc&t=607s)

While the tool call is still running, the host sees that the tool has an App, sends `resources/read` for its `ui://` URI, and loads the HTML. The result has `mimeType: "text/html;profile=mcp-app"`, the HTML text, and `_meta.ui.csp` listing allowed origins. FastMCP builds the CSP from `@mcp.resource(…, app=AppConfig(csp=…))`. Here it allows `https://unpkg.com` so the page can load the ext-apps SDK. Because the App renders before the tool result arrives, you can design your own loading screen. See the [two `@mcp.resource` definitions](https://github.com/Azure-Samples/image-search-aisearch/blob/439509665d1488dbd2b7f66d6a5abc0b3f4c9d4d/app/backend/mcp_server.py#L399-L414).

## ui/initialize reports what the host supports

![ui/initialize result with hostCapabilities and hostContext](slide_images/slide_28.png)
[Watch from 10:46](https://www.youtube.com/watch?v=inaQ6_VU6rc&t=646s)

Once loaded, the App View calls `app.connect()` from the ext-apps SDK (version 2.0.4), which sends `ui/initialize` with `appInfo`, `appCapabilities`, and `protocolVersion: "2026-01-26"`. The host replies with `hostInfo`, `hostContext` (such as `theme: "dark"`), and `hostCapabilities`. The gallery only shows its Use, Ask, and Collage buttons if the host offers `updateModelContext`, `message`, and `serverTools` ([image-viewer.html](https://github.com/Azure-Samples/image-search-aisearch/blob/439509665d1488dbd2b7f66d6a5abc0b3f4c9d4d/app/backend/image-viewer.html#L395-L401)).

Testing these flows matters. When Pamela tested on a Monday, VS Code handled `ui/message` but didn't declare `message` in its capabilities. After she filed the bug, the fix shipped the morning of the talk, just in time for the full demo. VS Code now declares `message` in its [`ui/initialize` result](https://github.com/microsoft/vscode/blob/10c7eb5772acebf584bebe1336f4fa2e868f02ab/src/vs/workbench/contrib/chat/browser/widget/chatContentParts/toolInvocationParts/chatMcpAppModel.ts#L874-L898).

## Tool input arrives before the result

![ui/notifications/tool-input sent from host to App View](slide_images/slide_30.png)
[Watch from 11:21](https://www.youtube.com/watch?v=inaQ6_VU6rc&t=681s)

The App View sends `ui/notifications/initialized` with no params to tell the host it's ready. The host then sends `ui/notifications/tool-input` with the original arguments, filenames and descriptions. That is all the App has at first, and the gallery uses it to show "Loading 2 images…" until the result arrives ([`app.ontoolinput`](https://github.com/Azure-Samples/image-search-aisearch/blob/439509665d1488dbd2b7f66d6a5abc0b3f4c9d4d/app/backend/image-viewer.html#L363-L366)).

## The App View renders the tool result

![ui/notifications/tool-result handled in app.ontoolresult](slide_images/slide_32.png)
[Watch from 11:37](https://www.youtube.com/watch?v=inaQ6_VU6rc&t=697s)

The server returns a `ToolResult` with three parts ([source](https://github.com/Azure-Samples/image-search-aisearch/blob/439509665d1488dbd2b7f66d6a5abc0b3f4c9d4d/app/backend/mcp_server.py#L475-L490)):

```python
return ToolResult(
    content=f"Retrieved {count} images: …",
    structured_content={"images": image_results},
    meta={"imageData": image_data})
```

The host forwards the whole result, unchanged, to the App View as `ui/notifications/tool-result`. The SDK hands it to a JavaScript callback ([full version](https://github.com/Azure-Samples/image-search-aisearch/blob/439509665d1488dbd2b7f66d6a5abc0b3f4c9d4d/app/backend/image-viewer.html#L368-L386)):

```javascript
app.ontoolresult = (result) => {
  const meta = result.structuredContent.images;  // filenames, descriptions, sizes
  const pixels = result._meta.imageData;          // base64 full-size originals
  renderGallery(meta, pixels);
};
```

## Tell the model what the user already sees

![Host sends content text to the LLM as the tool result](slide_images/slide_33.png)
[Watch from 11:51](https://www.youtube.com/watch?v=inaQ6_VU6rc&t=711s)

The host also sends a tool result to the LLM so it knows what happened. The model always gets `content`, here "Retrieved 2 images: IMG_2616.jpg (A floral-print dress …); IMG_2606.jpg (…)". Use the tool description and result text to tell the model that this tool renders an App for the user. Otherwise the model may repeat the same information in its reply, so the user sees it twice.

## content, structuredContent, and _meta go to different places

![Diagram of where content, structuredContent, and _meta are sent](slide_images/slide_38.png)
[Watch from 12:26](https://www.youtube.com/watch?v=inaQ6_VU6rc&t=746s)

A tool result can hold `content`, `structuredContent`, and `_meta`, and it's hard to decide what goes where. When Pamela asked on Twitter, MCP maintainers and others gave conflicting answers, and guidance is expected to improve. Here is how each part is handled:

1. Every host sends `content` to the LLM, so put anything the model must see there, as text blocks and image blocks.
2. Some hosts, like VS Code, also send `structuredContent` to the LLM. Others don't.
3. Hosts may render `content` in the chat UI as tool output, like debug output.
4. All three parts go to the App View.

So the full-size originals go in `_meta.imageData`, about 1.7 MB of base64 text each. The App can render them without flooding the model's context window, even on hosts that forward `structuredContent`. The MCP Apps "Data Passing" best practices also say `structuredContent` and `_meta` are not meant for model context. `structuredContent` holds captions and sizes for the gallery. The [code comments on the `ToolResult`](https://github.com/Azure-Samples/image-search-aisearch/blob/439509665d1488dbd2b7f66d6a5abc0b3f4c9d4d/app/backend/mcp_server.py#L487-L489) explain this split.

## Three ways the App View talks back

![Gallery buttons mapped to tools/call, ui/update-model-context, and ui/message](slide_images/slide_42.png)
[Watch from 13:55](https://www.youtube.com/watch?v=inaQ6_VU6rc&t=835s)

An MCP App does more than show pictures. It can make the experience interactive. After you select images in the gallery, three buttons map to three ways an App View can reach the server or host. Each one sends a request to the host over `postMessage`, and the host decides whether to forward it.

- **Make a collage** sends `tools/call`, which the host forwards to the server to run `generate_image`. The result returns only to the App View. Requires `hostCapabilities.serverTools`.
- **Use in next message** sends `ui/update-model-context`, which the host stores and adds to the model's next turn. Requires `updateModelContext`.
- **Ask in chat…** sends `ui/message`, which adds a user message to the conversation. Requires `message`.

## Make a collage: the App calls a server tool

![App View calls generate_image with callServerTool](slide_images/slide_45.png)
[Watch from 14:17](https://www.youtube.com/watch?v=inaQ6_VU6rc&t=857s)

`generate_image` is an MCP tool that either the LLM or the App View can call. Selecting 2 to 5 photos enables Make a collage. Clicking it calls ([full handler](https://github.com/Azure-Samples/image-search-aisearch/blob/439509665d1488dbd2b7f66d6a5abc0b3f4c9d4d/app/backend/image-viewer.html#L338-L354)):

```javascript
const result = await app.callServerTool({
  name: "generate_image",
  arguments: {
    prompt: "Create an aesthetic collage that combines all selected images into a single composition. …",
    reference_images: ["IMG_2616.jpg", "IMG_2606.jpg"],
  },
});
```

The SDK sends this to the host as a JSON-RPC `tools/call` over `postMessage`. Use this pattern for work that stays inside the App. The image model takes a little while, then the collage appears in the gallery.

## The host checks tool visibility

![Host forwards tools/call; FastMCP tool declares visibility](slide_images/slide_47.png)
[Watch from 15:02](https://www.youtube.com/watch?v=inaQ6_VU6rc&t=902s)

Before forwarding, the host checks that the tool is visible to apps. The host must reject App calls to tools whose `_meta.ui.visibility` doesn't include `"app"`. The default is `["model", "app"]`. FastMCP sets this in the [decorator](https://github.com/Azure-Samples/image-search-aisearch/blob/439509665d1488dbd2b7f66d6a5abc0b3f4c9d4d/app/backend/mcp_server.py#L273-L279):

```python
@mcp.tool(app=AppConfig(
    resource_uri=GENERATED_IMAGE_URI,
    visibility=["model", "app"]))
async def generate_image(
    prompt: str,
    reference_images: list[str] | None = None,
    ...,
    ctx: Context | None = None,
) -> ToolResult:
```

The host forwards `tools/call` to the server with the client's MCP metadata.

## The server calls MAI-Image-2.7

![MAI image edits request with Entra ID token and reference images](slide_images/slide_49.png)
[Watch from 15:20](https://www.youtube.com/watch?v=inaQ6_VU6rc&t=920s)

The server downloads the reference blobs and sends a multipart `POST {endpoint}/mai/v1/images/edits` to MAI-Image-2.7. It authenticates with an Entra ID bearer token and sends the deployment name, the prompt, and each reference image as a downscaled JPEG. Without reference images, the server calls `/images/generations` with JSON instead. MAI returns `{"data": [{"b64_json": "iVBORw0KGgo…"}], "usage": {…}}`, and the server decodes it with `base64.b64decode(result["data"][0]["b64_json"])`. See the [request and decoding code](https://github.com/Azure-Samples/image-search-aisearch/blob/439509665d1488dbd2b7f66d6a5abc0b3f4c9d4d/app/backend/mcp_server.py#L334-L367), [`_fetch_reference_images`](https://github.com/Azure-Samples/image-search-aisearch/blob/439509665d1488dbd2b7f66d6a5abc0b3f4c9d4d/app/backend/mcp_server.py#L263-L270), and [`prepare_reference_image`](https://github.com/Azure-Samples/image-search-aisearch/blob/439509665d1488dbd2b7f66d6a5abc0b3f4c9d4d/app/backend/mcp_server.py#L203-L214).

## The collage goes back to the App View only

![App View renders the collage from _meta.imageData](slide_images/slide_53.png)
[Watch from 15:27](https://www.youtube.com/watch?v=inaQ6_VU6rc&t=927s)

The server returns text and a 256-pixel thumbnail in `content`, metadata in `structuredContent`, and the full PNG in `_meta` ([source](https://github.com/Azure-Samples/image-search-aisearch/blob/439509665d1488dbd2b7f66d6a5abc0b3f4c9d4d/app/backend/mcp_server.py#L378-L392)):

```python
return ToolResult(
    content=["Image generated successfully. …",
             Image(data=thumbnail, format="png")],
    structured_content=structured_content,
    meta={"imageData": [b64_png]})
```

The host returns the whole result to the App View, which shows it with `img.src = "data:image/png;base64," + result._meta.imageData[0]`. Because the App View made the call, the model never sees the result unless the App shares it, for example with `ui/update-model-context`.

## Use in next message: ui/update-model-context

![App View sends ui/update-model-context with selected filenames](slide_images/slide_56.png)
[Watch from 15:41](https://www.youtube.com/watch?v=inaQ6_VU6rc&t=941s)

Clicking Use in next message shows nothing in the chat yet. The App View calls ([source](https://github.com/Azure-Samples/image-search-aisearch/blob/439509665d1488dbd2b7f66d6a5abc0b3f4c9d4d/app/backend/image-viewer.html#L288-L300)):

```javascript
await app.updateModelContext({
  content: [{type: "text",
    text: `The user selected these image filenames…: ${filenamesText(items)}…`}],
});
```

This sends `ui/update-model-context` with text such as "The user selected these image filenames from their image collection: IMG_2616.jpg, IMG_2606.jpg. Use them as image references if relevant to the user's next request." Nothing goes to the model at this point.

## VS Code stores the context as an attachment

![VS Code code that stores model context as a chat attachment](slide_images/slide_57.png)
[Watch from 16:18](https://www.youtube.com/watch?v=inaQ6_VU6rc&t=978s)

The host stores the context in its own memory. In VS Code ([`_handleUpdateModelContext` in `chatMcpAppModel.ts`](https://github.com/microsoft/vscode/blob/10c7eb5772acebf584bebe1336f4fa2e868f02ab/src/vs/workbench/contrib/chat/browser/widget/chatContentParts/toolInvocationParts/chatMcpAppModel.ts#L990-L1050)), each content block becomes an attachment chip on the chat input. Text blocks show a 20-character preview, and each chip ID starts with `mcpui-context-` plus a hash of the server's origin. A new update from the same server replaces the old attachments, because each `ui/update-model-context` call overwrites the previous one. The host returns an empty `{}` result. In the demo, an attachment reading "The user selected these image file names…" appears in the chat box.

## The stored context joins your next message

![LLM receives the stored context alongside the user's message](slide_images/slide_60.png)
[Watch from 16:39](https://www.youtube.com/watch?v=inaQ6_VU6rc&t=999s)

When you send your next message, such as "visualize on a mannequin" or "make an outfit image with these", the host includes the stored context. The LLM gets a user turn with the selection text and your prompt. Each host formats this its own way, and VS Code sends it as an attachment with your prompt. In the demo, the model called `generate_image`, whose App View showed a "Generating image" loading screen and then a mannequin outfit. The model kept putting the leg warmers on as a scarf. Claude Opus 5.5 also critiqued the outfit, calling the earrings exaggerated.

## Ask in chat: ui/message

![App View sends ui/message with the question and filenames](slide_images/slide_63.png)
[Watch from 17:25](https://www.youtube.com/watch?v=inaQ6_VU6rc&t=1045s)

With Ask in chat…, you select photos, type a question such as "Which goes with white sneakers?", and click Send to chat. The App View calls ([source](https://github.com/Azure-Samples/image-search-aisearch/blob/439509665d1488dbd2b7f66d6a5abc0b3f4c9d4d/app/backend/image-viewer.html#L308-L328)):

```javascript
await app.sendMessage({
  role: "user",
  content: [{type: "text",
    text: `${request}\n\nSelected image filenames: ${filenamesText(items)}`}],
});
```

This sends `ui/message` with role `"user"`. The host may ask you to confirm before sending. In the demo, the question was to visualize the outfit on a mannequin with lightning earrings.

## VS Code fills in the chat box

![VS Code code that puts the ui/message text into the chat input](slide_images/slide_65.png)
[Watch from 18:18](https://www.youtube.com/watch?v=inaQ6_VU6rc&t=1098s)

VS Code asks first: it places the text in your chat box and focuses it, and you press Enter to send. If you are already typing, it doesn't overwrite your input and returns `{ isError: true }`. See [`_handleUiMessage`](https://github.com/microsoft/vscode/blob/10c7eb5772acebf584bebe1336f4fa2e868f02ab/src/vs/workbench/contrib/chat/browser/widget/chatContentParts/toolInvocationParts/chatMcpAppModel.ts#L963-L988). This makes it easy for an App to help the user write their next question, and the conversation continues as normal.

## The model acts on the new message

![LLM calls generate_image with the filenames from the message](slide_images/slide_66.png)
[Watch from 18:37](https://www.youtube.com/watch?v=inaQ6_VU6rc&t=1117s)

The new user turn goes to the LLM, which reuses the filenames from the message, for example by calling `generate_image` with `prompt: "Each dress styled with white sneakers"` and `reference_images: ["IMG_2616.jpg", "IMG_2606.jpg"]`. In the demo, the closet had no lightning earrings, so the model invented them.

## generate_image returns one of two result shapes

![Decision diagram for Apps and non-Apps clients](slide_images/slide_69.png)
[Watch from 18:55](https://www.youtube.com/watch?v=inaQ6_VU6rc&t=1135s)

Tools that return images and Apps need a plan for clients that can't render Apps. `generate_image` should still work in hosts that show images but not Apps. The server checks `ctx.client_supports_extension("io.modelcontextprotocol/ui")`. It reads the client capabilities from the request's `_meta`, or from `initialize` for legacy clients. See [both branches](https://github.com/Azure-Samples/image-search-aisearch/blob/439509665d1488dbd2b7f66d6a5abc0b3f4c9d4d/app/backend/mcp_server.py#L378-L396). The MCP Apps spec says servers should check client capabilities and provide a fallback for hosts without Apps support.

- **Apps client:** `content` has the text and a 256-pixel thumbnail, and `_meta.imageData` has the full PNG. The model sees the thumbnail, and the App View renders the full image in `generated-image.html` or the gallery collage.
- **Client without Apps:** `content` holds the image itself, and the `_meta` is dropped. The model can see the image to describe it or iterate on it, and the host shows it inline. There's no App View, so nothing renders twice.

The check uses declared capabilities, not who made the call. On an Apps host, model-initiated calls and App-initiated calls like the collage button get the same shape. The returned PNG is downscaled to `inline_size`, and `output_size` records MAI's original size.

## Open questions: what would you do?

![Four open design questions with the approach taken](slide_images/slide_70.png)
[Watch from 19:58](https://www.youtube.com/watch?v=inaQ6_VU6rc&t=1198s)

Building this raised design questions the community is still working out:

- **Should a tool with an App View also return the image as content?** Yes, but only as a 256-pixel thumbnail, with the full PNG in `_meta`. Before this fix, `generate_image` returned the full image as content plus an App View, so some hosts showed it twice. With no image content, the model can't see what it generated.
- **Where should large bytes go?** In `_meta`. Resource links or blob URLs could also work. When the base64 was in `structuredContent`, VS Code sent it to the model. The data was saved to a temp file, and the agent decoded it with Python.
- **Should App-only tools be hidden from clients without Apps?** Here, `display_image_files` is listed for every client and returns only text without Apps. Hiding them per client is still an open question for FastMCP.
- **Is host sniffing OK when a host doesn't declare a feature it supports?** No. The server trusts declared capabilities, like avoiding browser user-agent sniffing. So Ask in chat… stayed hidden in VS Code until VS Code declared `message`.

Experiment with new MCP features like apps, skills, events, and tasks across different scenarios, clients, and hosts, then share feedback with the MCP community. Best practices for designing Apps are still unclear, especially for making one server work well across agents like Claude, GitHub Copilot, and Grok Build.

## Resources

![Thank you slide with links to slides and code](slide_images/slide_71.png)
[Watch from 20:48](https://www.youtube.com/watch?v=inaQ6_VU6rc&t=1248s)

The code is a generic repo for searching and generating any images, not just a closet: [github.com/Azure-Samples/image-search-aisearch](https://github.com/Azure-Samples/image-search-aisearch). The code links in this write-up point to commit [`4395096`](https://github.com/Azure-Samples/image-search-aisearch/tree/439509665d1488dbd2b7f66d6a5abc0b3f4c9d4d), the state of the repo at the talk. VS Code links point to commit [`10c7eb5`](https://github.com/microsoft/vscode/tree/10c7eb5772acebf584bebe1336f4fa2e868f02ab). Slides are at [pamelafox.github.io/my-py-talks/mcp-images-apps](https://pamelafox.github.io/my-py-talks/mcp-images-apps/). Pamela Fox is [@pamelafox](https://twitter.com/pamelafox) on Twitter and [GitHub](https://github.com/pamelafox), and at [pamelafox.org](https://pamelafox.org).
