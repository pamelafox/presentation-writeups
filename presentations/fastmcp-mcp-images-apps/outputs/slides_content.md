# RevealJS Slide Content

## Slide 1

[Image: Model Context Protocol logo] [Image: FastMCP logo] Multimodal MCP servers with images and apps Pamela Fox pamelafox.org

**Links:**
- https://pamelafox.org/

## Slide 2

About me Pamela Fox Principal Cloud Advocate at Microsoft / GitHub Formerly: UC Berkeley, Coursera, Khan Academy, Google Twitter 🔗 @pamelafox LinkedIn 🔗 linkedin.com/in/pamela-s-fox GitHub 🔗 github.com/pamelafox Website 🔗 pamelafox.org [Image: Pamela Fox smiling with an Olaf statue]

**Links:**
- https://twitter.com/pamelafox
- https://www.linkedin.com/in/pamela-s-fox/
- https://github.com/pamelafox
- https://pamelafox.org

## Slide 3

MCP Server architecture You MCP Host e.g. GitHub Copilot, VS Code Chat UI find summer dresses ▸ image_search ▸ display_image_files App View sandboxed iframe Use Ask Collage HTML from a ui:// resource, talks only to the host Here are two summer dresses from your closet. Ask anything… LLM MCP client one per server App bridge handles ui/*, proxies tools/call tool calls proxied calls prompts postMessage JSON-RPC MCP JSON-RPC over HTTP MCP Server FastMCP TOOLS image_search returns image content display_image_files renders an MCP App (gallery) generate_image MCP App, or image content fallback UI RESOURCES ui://image-search/generated-image.html ui://image-search/image-viewer.html Entra ID Azure Foundry IQ hybrid search on: • LLM-written photo descriptions • Image embedding vectors Blob Storage original closet photos JPEG, ~1–1.5 MB each MAI-Image-2.7 image generation API MCP Host = the app the user runs (GitHub Copilot, VS Code). It coordinates the model, one MCP client per server, and sandboxed MCP App Views rendered inline in the chat.
						App bridge = host-side code that talks to the App View over postMessage (JSON-RPC). It handles ui/initialize, delivers tool inputs/results, proxies permitted server tool calls, and handles chat/context requests.
						The MCP Apps TypeScript SDK (@modelcontextprotocol/ext-apps) ships an AppBridge class for hosts, and an App class for Views; hosts can also implement the protocol themselves. Not part of our FastMCP Server. AppBridge SDK implementation .
						Views never talk to the server directly: they send JSON-RPC over postMessage to the host, which proxies tools/call and resources/read (MCP Apps spec, "Lifecycle" and "Communication").
						Server: FastMCP over Streamable HTTP. Tools link to UI resources with _meta.ui.resourceUri. Server → Azure uses Entra ID (no keys). Azure AI Search was renamed to Foundry IQ in November 2026 ; existing APIs and SDK names are unchanged.

**Links:**
- https://github.com/modelcontextprotocol/ext-apps/blob/main/src/app-bridge.ts
- https://learn.microsoft.com/en-us/azure/search/whats-new#azure-ai-search-is-now-foundry-iq

## Slide 4

MCP client–server discovery As of MCP 2026-07-28 spec, there is no initialization handshake. Each request declares its version and capabilities. Discover The host's MCP client sends requests to the server's /mcp endpoint (Streamable HTTP). server/discover is optional for clients. They can call tools directly without initializing a session. Older clients still use initialize → response → notifications/initialized . FastMCP 4 supports both flows. MCP 2026-07-28 discovery : server/discover is mandatory for servers, optional for clients; its result type is DiscoverResult. No initialize or notifications/initialized in the modern flow.
						Every request's params._meta declares io.modelcontextprotocol/protocolVersion, io.modelcontextprotocol/clientInfo, and io.modelcontextprotocol/clientCapabilities. Apps support is extensions["io.modelcontextprotocol/ui"] with mimeTypes containing "text/html;profile=mcp-app".
						HTTP also carries MCP-Protocol-Version and Mcp-Method headers, plus Mcp-Name for tools/call and resources/read. Later slides abbreviate these common request metadata and result envelopes.
						ctx.client_supports_extension(UI_EXTENSION_ID) reads capabilities from the current request in the modern protocol or from initialize in a legacy session. Upgrading the server does not force an older client to switch protocols.
						tools/list: tools carry _meta.ui.resourceUri. The host reads that resource with resources/read on the display_image_files slide (hosts MAY prefetch it right after tools/list).
						Real VS Code (1.149 Insiders) also sends subscriptions/listen after discovery to get list-changed notifications; that is optional and omitted here. Results also carry ttlMs and cacheScope caching hints.

**Links:**
- https://modelcontextprotocol.io/specification/2026-07-28/server/discover

## Slide 5

image_search : MCP tool that returns images You ask Find my summer dresses The model decides to call image_search . Hybrid search: keyword search over verbalized_image (descriptions written by a chat model at indexing time) plus a vector query that Foundry IQ vectorizes with the AI Vision vectorizer into the same space as the image embeddings.
						Server resizes originals to ≤256px thumbnails before returning ImageContent blocks, to keep image tokens down.
						image_search returns no structuredContent: no App or code reads it, and the model needs content anyway for the images. Returning both would mean the same JSON twice in hosts that forward both (the spec says structured content SHOULD also be serialized as text). So content is the JSON text with filenames and descriptions, then the image blocks.

## Slide 6

display_image_files : MCP tool that returns MCP app MCP Apps spec, "Lifecycle": the host sends tools/call and, in parallel, reads the ui:// resource (resources/read returns mimeType text/html;profile=mcp-app with _meta.ui.csp listing allowed origins) and renders the iframe; the App View sends ui/initialize, gets McpUiInitializeResult, sends ui/notifications/initialized; the host sends tool-input (and optional tool-input-partial), then tool-result (or tool-cancelled).
						ext-apps SDK 2.0.4 (used by the gallery) sends protocolVersion "2026-01-26", the SDK's LATEST_PROTOCOL_VERSION; the host answers with the version it supports.
						The gallery only shows its Use / Ask / Collage buttons when hostCapabilities includes updateModelContext, message and serverTools.
						Request ids are illustrative.

## Slide 7

display_image_files : who sees which part? tools/call result from display_image_files content [{"type": "text", "text": "Retrieved 2 images: IMG_2616.jpg (A floral-print dress …); IMG_2606.jpg (A sleeveless, V-neck dress …)."}] structuredContent {"images": [ {"filename": "IMG_2616.jpg", "description": "A floral-print dress …", "mimeType": "image/jpeg", "width": 1603, "height": 3430, "format": "JPEG", "sizeBytes": 1346952}, …]} _meta {"imageData": [ "/9j/4AAQSkZJRgABAQAAAQAB…", "/9j/4AAQSkZJRgABAQAAAQAB…"]} base64 full-size originals, ~1.7 MB of text each LLM added to the model context MCP Host chat UI may show content as tool output App View gallery iframe structuredContent → captions, sizes _meta.imageData → full-size pixels Gallery reads both in app.ontoolresult 1. The MCP Host always sends content to the LLM, which uses it to answer the user's request.
						2. Some hosts, like VS Code, also send structuredContent to the LLM.
						3. Hosts that show tool call requests and responses may also render content as the tool output.
						4. content, structuredContent, and _meta all go to the App View (ui/notifications/tool-result), so it can use them for rendering.
						We put the base64 image data in _meta so it doesn't overwhelm the context window on hosts that send structuredContent to the model.
						Spec: MCP Apps "Data Passing" best practices: structuredContent and _meta are not intended for model context.

## Slide 8

Three ways the App View talks back App View gallery iframe 2 images selected Make a collage Use in next message Ask in chat… tools/call MCP Server runs generate_image; result returns to the App View ui/update-model-context LLM selection added to context for the next turn ui/message MCP Host posts a new user message in the chat Every request goes from the App View to the MCP Host over postMessage; the host decides whether to forward it.
						Make a collage: tools/call, forwarded to the MCP Server (needs hostCapabilities.serverTools). The result comes back only to the App View.
						Use in next message: ui/update-model-context; the host stores it for the model's next turn (needs hostCapabilities.updateModelContext).
						Ask in chat…: ui/message; the host adds a user message to the conversation (needs hostCapabilities.message).

## Slide 9

The App calls a tool: “Make a collage” generate_image is an MCP tool that the LLM or the App View can call. Here, the App View calls it. In the gallery You select 2 photos and click Make a collage (enabled for 2–5). MCP Apps spec, "Interactive phase": the App View sends tools/call to the host over postMessage; the host forwards it to the server with the client's MCP metadata and returns the tools/call response to the App View.
						Requires hostCapabilities.serverTools. The host MUST reject App calls to tools whose _meta.ui.visibility doesn't include "app"; the default visibility is ["model", "app"].
						Because the client declares the Apps extension, generate_image returns a 256px thumbnail in content and the full PNG in _meta.imageData. The result goes back to the App View only; nothing reaches the model unless the App View shares it (for example with ui/update-model-context).

## Slide 10

The App updates the model context: “Use in next message” ui/update-model-context stores your selection, and the host adds it to your next message. In the gallery You select 2 photos and click Use in next message . Nothing shows up in the chat yet. ui/update-model-context: the host stores the context for future turns; each call overwrites the previous one. Gated by hostCapabilities.updateModelContext.
						Hosts decide exactly how stored context is presented to the model.

## Slide 11

The App sends a message: “Ask in chat…” ui/message posts your question and selection as a new user message. In the gallery You select 2 photos, click Ask in chat… , type a question, and click Send to chat . ui/message: sends a message with role "user" to the conversation; the host responds and then processes it (it may ask for consent). Gated by hostCapabilities.message.

## Slide 12

generate_image : one tool, two result shapes The server checks client capabilities in the request's _meta (or initialize for legacy clients). tools/call  generate_image from the model, or from an App View MAI-Image-2.7 returns a PNG ctx.client_supports_extension( "io.modelcontextprotocol/ui") Does this request's client declare MCP Apps support? yes Apps client content: [{"type": "text", "text": "Image generated…"}, {"type": "image", "data": "iVBOR…"} ]  # 256px structuredContent: {"prompt": …, "reference_images": …, "output_size": …, "inline_size": …, "usage": …} _meta: { "imageData": ["iVBORw0KGgo…"] } Model context sees text + a 256px thumbnail full PNG in _meta isn't model context App View renders the PNG generated-image.html, or the gallery's collage (callServerTool) no Client without Apps content: [{"type": "image", "mimeType": "image/png", "data": "iVBORw0KGgo…"}] structuredContent: {"prompt": …, "reference_images": …, "output_size": …, "inline_size": …, "usage": …} Model sees the image image content is model input so it can describe or iterate on it Chat shows it inline host renders image content no App View, so nothing renders twice The check uses declared client capabilities, not the caller's identity: on an Apps host, both model-initiated and App-initiated calls (the collage button) get the thumbnail + _meta shape. The thumbnail lets the model see the result, like image_search; the App View uses the full PNG from _meta. Modern clients declare capabilities on every request; legacy clients declare them during initialize.
						MCP Apps spec, "Client<>Server Capability Negotiation": servers SHOULD check client capabilities and provide a text-only fallback for hosts without Apps support. FastMCP exposes it as ctx.client_supports_extension(UI_EXTENSION_ID).
						The PNG is downscaled before returning (inline_size); output_size is MAI's original size.
						Open question for FastMCP: hiding App-only tools from clients without Apps support.

## Slide 13

Open questions: what would you do? When a tool has an App View, should it also return the image as content? Our approach Yes, but as a 256px thumbnail for the model. The full PNG goes in _meta for the App View. Where should large bytes go? (Considering that some hosts send structuredContent to the model) Our approach _meta . Resource links or blob URLs could work too. Should tools that only make sense in an App View be hidden from clients without Apps? Our approach display_image_files is listed for every client. Without Apps, it returns only text. If a host doesn't declare a feature it supports, is host sniffing OK? Our approach No. We trust declared capabilities, so “Ask in chat…” stayed hidden in VS Code until it declared message . Images as content: before the fix, generate_image returned the full-size ImageContent plus an App View, so hosts that render image content showed it twice. Without any image content, the model can't see what it generated. The thumbnail is a compromise.
						Large bytes: VS Code forwards structuredContent to the model; the base64 was spilled to a temp file and the agent decoded it with Python. Spec says _meta isn't for the model.
						App-only tools: hiding them per client is an open question for FastMCP too.
						Host sniffing: like browser user-agent sniffing. VS Code's ui/initialize response listed updateModelContext and serverTools but not message, even though it handled ui/message (microsoft/vscode#285864). VS Code Insiders now declares it.

## Slide 14

[Image: Model Context Protocol logo] Thank you! Slides: 🔗 pamelafox.github.io/my-py-talks/mcp-images-apps Code: 🔗 github.com/Azure-Samples/image-search-aisearch Twitter 🔗 @pamelafox LinkedIn 🔗 linkedin.com/in/pamela-s-fox GitHub 🔗 github.com/pamelafox Website 🔗 pamelafox.org

**Links:**
- https://pamelafox.github.io/my-py-talks/mcp-images-apps/
- https://github.com/Azure-Samples/image-search-aisearch
- https://twitter.com/pamelafox
- https://www.linkedin.com/in/pamela-s-fox/
- https://github.com/pamelafox
- https://pamelafox.org/
