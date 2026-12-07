## Slide 1

![Slide 1](slide_images/slide_1.png)

```
Multimodal MCP
    servers with
    images and apps


     Pamela Fox
    pamelafox.org

                      1
```

## Slide 2

![Slide 2](slide_images/slide_2.png)

```
ABOUT ME
Pamela Fox
Principal Cloud Advocate at Microsoft / GitHub
Formerly: UC Berkeley, Coursera,
Khan Academy, Google
Twitter 🔗 @pamelafox
LinkedIn 🔗 linkedin.com/in/pamela-s-fox
GitHub 🔗 github.com/pamelafox
Website 🔗 pamelafox.org


  
                                                 2
```

## Slide 3

![Slide 3](slide_images/slide_3.png)

```
MCP Server architecture
      MCP Host e.g. GitHub Copilot, VS Code
       Chat UI
                                       prompts
              find summer dresses                       LLM
        ▸ image_search

        ▸ display_image_files

                                                             tool calls
       App View
       sandboxed iframe
                                                    MCP client
                                                    one per server

You
          Use         Ask Collage                            proxied calls
       HTML from a ui:// resource,   postMessage
       talks only to the host                       App bridge
                                      JSON-RPC
                                                     handles ui/*,
        Here are two summer                        proxies tools/call
        dresses from your closet.

        Ask anything…



 
                                                                             3
```

## Slide 4

![Slide 4](slide_images/slide_4.png)

```
MCP Server architecture
      MCP Host e.g. GitHub Copilot, VS Code
       Chat UI
                                       prompts
                                                                                         MCP Server
              find summer dresses                       LLM                                FastMCP
        ▸ image_search                                                                   TOOLS
        ▸ display_image_files                                                             image_search
                                                             tool calls                   returns image content
       App View
       sandboxed iframe                                                                   display_image_files
                                                    MCP client               MCP          renders an MCP App (gallery)
                                                    one per server           JSON-RPC
                                                                             over HTTP    generate_image
                                                                                          MCP App, or image content fallback
You
          Use         Ask Collage                            proxied calls               UI RESOURCES
       HTML from a ui:// resource,   postMessage                                          ui://image-search/generated-image.html
       talks only to the host                       App bridge
                                      JSON-RPC
                                                     handles ui/*,
        Here are two summer                        proxies tools/call                     ui://image-search/image-viewer.html
        dresses from your closet.

        Ask anything…



 
                                                                                                                                   3.1
```

## Slide 5

![Slide 5](slide_images/slide_5.png)

```
MCP Server architecture

      MCP Host e.g. GitHub Copilot, VS Code
       Chat UI                                                                           MCP Server
              find summer dresses      prompts
                                                        LLM                                FastMCP                                            Azure
        ▸ image_search                                                                   TOOLS
                                                                                                                                              Foundry IQ
        ▸ display_image_files                                                             image_search                                        hybrid search on:
                                                             tool calls                   returns image content                               • LLM-written photo
       App View                                                                                                                                 descriptions
       sandboxed iframe                                                                   display_image_files                                 • Image embedding vectors
                                                    MCP client               MCP          renders an MCP App (gallery)             Entra ID
                                                    one per server           JSON-RPC
                                                                             over HTTP    generate_image                                      Blob Storage
                                                                                          MCP App, or image content fallback                  original closet photos
You                                                                                                                                           JPEG, ~1–1.5 MB each
          Use         Ask Collage                            proxied calls               UI RESOURCES
       HTML from a ui:// resource,   postMessage                                          ui://image-search/generated-image.html              MAI-Image-2.7
       talks only to the host                       App bridge                                                                                image generation API
                                      JSON-RPC
                                                     handles ui/*,
        Here are two summer                        proxies tools/call                     ui://image-search/image-viewer.html
        dresses from your closet.

        Ask anything…



 
                                                                                                                                                                          3.2
```

## Slide 6

![Slide 6](slide_images/slide_6.png)

```
MCP client–server discovery
As of MCP 2026-07-28 spec, there is no initialization handshake. Each request declares its version and capabilities.
       MCP Host                                             MCP Server         Discover
                                                                               The host's MCP client sends requests to the server's /mcp endpoint (Streamable HTTP).
                                                                               server/discover is optional for clients. They can call tools directly without initializing a
                                                                               session.
                                                                               Older clients still use initialize → response → notifications/initialized . FastMCP 4
                                                                               supports both flows.




   
                                                                                                                                                                              4
```

## Slide 7

![Slide 7](slide_images/slide_7.png)

```
MCP client–server discovery
As of MCP 2026-07-28 spec, there is no initialization handshake. Each request declares its version and capabilities.
         MCP Host                                                      MCP Server    1 server/discover request                                              MCP Host → MCP Server
                                                                                    {"jsonrpc": "2.0", "id": 0, "method": "server/discover",
                                                                                     "params": {"_meta": {
                                                                                       "io.modelcontextprotocol/protocolVersion": "2026-07-28",
                         server/discover (optional)                                    "io.modelcontextprotocol/clientInfo": {
 1                                                                                       "name": "ExampleClient", "version": "1.0"
                       version + client identity + Apps capabilities                   },
                                                                                       "io.modelcontextprotocol/clientCapabilities": {
                                                                                         "extensions": {
                                                                                           "io.modelcontextprotocol/ui": {
                                                                                             "mimeTypes": ["text/html;profile=mcp-app"]
                                                                                           }
                                                                                         }
                                                                                       }
                                                                                     }}}
                                                                                    The client sends the same _meta on every request, and sets the HTTP headers
                                                                                    MCP-Protocol-Version and Mcp-Method .




     
                                                                                                                                                                              4.1
```

## Slide 8

![Slide 8](slide_images/slide_8.png)

```
MCP client–server discovery
As of MCP 2026-07-28 spec, there is no initialization handshake. Each request declares its version and capabilities.
         MCP Host                                                      MCP Server   2 server/discover result                                       MCP Server → MCP Host
                                                                                    {"resultType": "complete",
                                                                                     "supportedVersions": ["2026-07-28"],
                                                                                     "capabilities": {
                         server/discover (optional)                                    "tools": {"listChanged": true},
 1                                                                                     "resources": {"subscribe": true, "listChanged": true},
                       version + client identity + Apps capabilities                   "prompts": {"listChanged": true},
                                                                                       "logging": {},
                                                                                       "extensions": {"io.modelcontextprotocol/ui": {}}
                                                                                     },
                            server/discover result                                   "_meta": {"io.modelcontextprotocol/serverInfo": {
 2                                                                                     "name": "ImageSearchServer", "version": "4.2.5"}},
                        supported versions + server capabilities                     "instructions": "Tools for the user's own indexed image collection. …"}




     
                                                                                                                                                                     4.2
```

## Slide 9

![Slide 9](slide_images/slide_9.png)

```
MCP client–server discovery
As of MCP 2026-07-28 spec, there is no initialization handshake. Each request declares its version and capabilities.
         MCP Host                                                      MCP Server    2 server/discover result                                                MCP Server → MCP Host
                                                                                    {"resultType": "complete",
                                                                                     "supportedVersions": ["2026-07-28"],
                                                                                     "capabilities": {
                         server/discover (optional)                                    "tools": {"listChanged": true},
 1                                                                                     "resources": {"subscribe": true, "listChanged": true},
                       version + client identity + Apps capabilities                   "prompts": {"listChanged": true},
                                                                                       "logging": {},
                                                                                       "extensions": {"io.modelcontextprotocol/ui": {}}
                                                                                     },
                            server/discover result                                   "_meta": {"io.modelcontextprotocol/serverInfo": {
 2                                                                                     "name": "ImageSearchServer", "version": "4.2.5"}},
                        supported versions + server capabilities                     "instructions": "Tools for the user's own indexed image collection. …"}



                                                                                     3 tools/list request                                                    MCP Host → MCP Server
                                     tools/list
 3                                                                                  {"jsonrpc": "2.0", "id": 1, "method": "tools/list",
                                same per-request _meta                               "params": {"_meta": {
                                                                                       "io.modelcontextprotocol/protocolVersion": "2026-07-28",
                                                                                       "io.modelcontextprotocol/clientInfo": {…},
                                                                                       "io.modelcontextprotocol/clientCapabilities": {…}
                                                                                     }}}
                                                                                    Same _meta as server/discover . No session: each request stands alone.




     
                                                                                                                                                                               4.3
```

## Slide 10

![Slide 10](slide_images/slide_10.png)

```
MCP client–server discovery
As of MCP 2026-07-28 spec, there is no initialization handshake. Each request declares its version and capabilities.
         MCP Host                                                        MCP Server   2 server/discover result                                          MCP Server → MCP Host
                                                                                      {"resultType": "complete",
                                                                                       "supportedVersions": ["2026-07-28"],
                                                                                       "capabilities": {
                         server/discover (optional)                                      "tools": {"listChanged": true},
 1                                                                                       "resources": {"subscribe": true, "listChanged": true},
                       version + client identity + Apps capabilities                     "prompts": {"listChanged": true},
                                                                                         "logging": {},
                                                                                         "extensions": {"io.modelcontextprotocol/ui": {}}
                                                                                       },
                            server/discover result                                     "_meta": {"io.modelcontextprotocol/serverInfo": {
 2                                                                                       "name": "ImageSearchServer", "version": "4.2.5"}},
                         supported versions + server capabilities                      "instructions": "Tools for the user's own indexed image collection. …"}



                                                                                      4 tools/list result                                               MCP Server → MCP Host
                                     tools/list
 3                                                                                    {"tools": [
                                same per-request _meta                                  {"name": "image_search", "inputSchema": {…}},
                                                                                        {"name": "display_image_files", "inputSchema": {…},
                                                                                         "_meta": {"ui": {
                                                                                           "resourceUri": "ui://image-search/image-viewer.html"}}},
                                                                                        {"name": "generate_image", "inputSchema": {…},
                                tools/list result
 4                                                                                       "_meta": {"ui": {
                     _meta.ui.resourceUri links a tool to its App View                     "resourceUri": "ui://image-search/generated-image.html"}}}
                                                                                      ]}
                                                                                      image_search   has no App View: it only returns content.


     
                                                                                                                                                                          4.4
```

## Slide 11

![Slide 11](slide_images/slide_11.png)

```
image_search : MCP tool that returns images
     LLM    MCP Host   MCP Server   Foundry IQ   Azure Blob   You ask
                                                               Find my summer dresses
                                                              The model decides to call image_search .




 
                                                                                                         5
```

## Slide 12

![Slide 12](slide_images/slide_12.png)

```
image_search : MCP tool that returns images
        LLM               MCP Host   MCP Server   Foundry IQ   Azure Blob   You ask

1         image_search(…)                                                    Find my summer dresses
          query: "summer dress"                                             The model decides to call image_search .




    
                                                                                                                       5.1
```

## Slide 13

![Slide 13](slide_images/slide_13.png)

```
image_search : MCP tool that returns images
        LLM               MCP Host            MCP Server   Foundry IQ   Azure Blob   2 tools/call                           MCP Host → MCP Server
                                                                                     {"jsonrpc": "2.0", "id": 4,
          image_search(…)                                                             "method": "tools/call",
1                                                                                     "params": {
          query: "summer dress"                                                         "name": "image_search",
                                   tools/call                                           "arguments": {"query": "summer dress"}}}
2
                                  name + arguments




    
                                                                                                                                              5.2
```

## Slide 14

![Slide 14](slide_images/slide_14.png)

```
image_search : MCP tool that returns images
        LLM               MCP Host            MCP Server                Foundry IQ     Azure Blob    3 Hybrid search                              MCP Server → Foundry IQ
                                                                                                    results = await search_client.search(
          image_search(…)                                                                               search_text=query, # keywords
1                                                                                                       top=max_results,
          query: "summer dress"                                                                         vector_queries=[VectorizableTextQuery(
                                   tools/call                                                               k_nearest_neighbors=max_results,
2
                                  name + arguments                                                          fields="embedding", # image vectors
                                                                                                            text=query)],
                                                              search
3                                                                                                       select=["metadata_storage_path",
                                                 keywords + vector, top 5 by default                            "verbalized_image"])
                                                                                                    verbalized_image    is a description a chat model wrote for each photo
                                                                                                    at indexing time.




    
                                                                                                                                                                        5.3
```

## Slide 15

![Slide 15](slide_images/slide_15.png)

```
image_search : MCP tool that returns images
        LLM               MCP Host            MCP Server                Foundry IQ     Azure Blob   4 Search results                      Foundry IQ → MCP Server
                                                                                                    [{"metadata_storage_path":
          image_search(…)                                                                               "https://…/IMG_2616.jpg",
1                                                                                                     "verbalized_image": "A floral-print dress hangs on a
          query: "summer dress"                                                                         clothes hanger. It has shoulder straps, a fitted bodice,
                                   tools/call                                                           …"},
2
                                  name + arguments                                                   {"metadata_storage_path":
                                                                                                        "https://…/IMG_2606.jpg",
                                                              search
3                                                                                                     "verbalized_image": "A sleeveless, V-neck dress hangs on a
                                                 keywords + vector, top 5 by default                    hanger. It has buttons down the front, …"},
                                                        top 5 results                                …]
4
                                                 blob path + AI-written description




    
                                                                                                                                                              5.4
```

## Slide 16

![Slide 16](slide_images/slide_16.png)

```
image_search : MCP tool that returns images
        LLM               MCP Host            MCP Server                Foundry IQ       Azure Blob
          image_search(…)
1
          query: "summer dress"
                                   tools/call
2
                                  name + arguments
                                                              search
3
                                                 keywords + vector, top 5 by default
                                                        top 5 results
4
                                                 blob path + AI-written description
                                                                     download_blob
5
                                                                        one per result




    
                                                                                                      5.5
```

## Slide 17

![Slide 17](slide_images/slide_17.png)

```
image_search : MCP tool that returns images
        LLM               MCP Host            MCP Server                Foundry IQ           Azure Blob
          image_search(…)
1
          query: "summer dress"
                                   tools/call
2
                                  name + arguments
                                                              search
3
                                                 keywords + vector, top 5 by default
                                                        top 5 results
4
                                                 blob path + AI-written description
                                                                     download_blob
5
                                                                        one per result
                                                                        JPEG bytes
6
                                                                       full-size originals




    
                                                                                                          5.6
```

## Slide 18

![Slide 18](slide_images/slide_18.png)

```
image_search : MCP tool that returns images
        LLM               MCP Host            MCP Server                Foundry IQ       Azure Blob
          image_search(…)
1
          query: "summer dress"
                                   tools/call
2
                                  name + arguments
                                                              search
3
                                                 keywords + vector, top 5 by default
                                                        top 5 results
4
                                                 blob path + AI-written description
                                                                     download_blob
5
                                                                        one per result
                                                                        JPEG bytes
6
                                                                  full-size originals
7                                            resize ≤ 256 px fewer image tokens




    
                                                                                                      5.7
```

## Slide 19

![Slide 19](slide_images/slide_19.png)

```
image_search : MCP tool that returns images
        LLM               MCP Host                MCP Server                Foundry IQ        Azure Blob   8 tools/call result                    MCP Server → MCP Host
                                                                                                           {"content": [
          image_search(…)                                                                                     {"type": "text",
1                                                                                                              "text": "{\"query\": \"summer dress\",
          query: "summer dress"                                                                                  \"results\": [
                                       tools/call                                                                  {\"filename\": \"IMG_2616.jpg\",
2
                                     name + arguments                                                               \"display_name\": \"IMG_2616.jpg\",
                                                                                                                    \"description\": \"A floral-print …\"},
                                                                  search
3                                                                                                                  …]}"},
                                                     keywords + vector, top 5 by default                      {"type": "image", "mimeType": "image/jpeg",
                                                             top 5 results                                     "data": "/9j/4AAQSkZJRgABAQAAAQAB…"},
4
                                                      blob path + AI-written description                      {"type": "image", "mimeType": "image/jpeg",
                                                                                                               "data": "/9j/4AAQSkZJRgABAQAAAQAB…"},
                                                                          download_blob
5                                                                                                             …],
                                                                             one per result                 "isError": false}
                                                                            JPEG bytes
6
                                                                       full-size originals
7                                                 resize ≤ 256 px fewer image tokens
                                  tools/call result
8
                                  JSON text + image blocks




    
                                                                                                                                                                    5.8
```

## Slide 20

![Slide 20](slide_images/slide_20.png)

```
image_search : MCP tool that returns images
        LLM                  MCP Host                MCP Server                Foundry IQ       Azure Blob    9 Forwarded to the LLM                              MCP Host → LLM
                                                                                                             {"query": "summer dress",
            image_search(…)                                                                                   "results": [
1                                                                                                               {"filename": "IMG_2616.jpg",
            query: "summer dress"                                                                                "display_name": "IMG_2616.jpg",
                                          tools/call                                                             "description": "A floral-print …"},
2
                                         name + arguments                                                       …]}
                                                                     search
3

4
                                                        keywords + vector, top 5 by default
                                                               top 5 results
                                                                                                                                    …
                                                        blob path + AI-written description
5                                                                           download_blob                    The host passes content along as the tool result: the JSON text, then
                                                                               one per result                each image. The model can see the dresses, and reads the filenames it
                                                                               JPEG bytes
                                                                                                             needs for generate_image .
6
                                                                         full-size originals
7                                                   resize ≤ 256 px fewer image tokens
                                    tools/call result
8
                                    JSON text + image blocks
               tool result
9
        content forwarded to the model




    
                                                                                                                                                                                5.9
```

## Slide 21

![Slide 21](slide_images/slide_21.png)

```
display_image_files : MCP tool that returns MCP app
     LLM      App View       MCP Host   MCP Server
              ext-apps SDK                FastMCP




 
                                                      6
```

## Slide 22

![Slide 22](slide_images/slide_22.png)

```
display_image_files : MCP tool that returns MCP app
        LLM                  App View                      MCP Host   MCP Server    1 Model's tool call                                 LLM → MCP Host
                            ext-apps SDK                                FastMCP
                                                                                   {"name": "display_image_files",
                   display_image_files(…)                                           "arguments": {
1
              filenames + descriptions from image_search                              "filenames": ["IMG_2616.jpg",
                                                                                                    "IMG_2606.jpg"],
                                                                                      "descriptions": [
                                                                                        "A floral-print dress …",
                                                                                        "A sleeveless, V-neck dress …"]}}
                                                                                   The model copies the filenames and descriptions from the
                                                                                   image_search result.




    
                                                                                                                                                   6.1
```

## Slide 23

![Slide 23](slide_images/slide_23.png)

```
display_image_files : MCP tool that returns MCP app
        LLM                  App View                      MCP Host                  MCP Server     2 tools/call                               MCP Host → MCP Server
                            ext-apps SDK                                                 FastMCP
                                                                                                   {"jsonrpc": "2.0", "id": 5,
                   display_image_files(…)                                                           "method": "tools/call",
1
              filenames + descriptions from image_search                                            "params": {
                                                                                                      "name": "display_image_files",
                                                                       tools/call
2                                                                     name + arguments                "arguments": {
                                                                                                        "filenames": ["IMG_2616.jpg",
                                                                                                                      "IMG_2606.jpg"],
                                                                                                        "descriptions": [
                                                                                                          "A floral-print dress …",
                                                                                                          "A sleeveless, V-neck dress …"]}}}

                                                                                                   The FastMCP tool that handles it:
                                                                                                   @mcp.tool(
                                                                                                       app=AppConfig(resource_uri=IMAGE_VIEW_URI))
                                                                                                   async def display_image_files(
                                                                                                       filenames: list[str],
                                                                                                       descriptions: list[str] | None = None,
                                                                                                   ) -> ToolResult:
                                                                                                       ... # download each blob, read its size
                                                                                                   FastMCP passes the arguments to the matching Python parameters.
                                                                                                   resource_uri tells hosts which App View to render.




    
                                                                                                                                                                     6.2
```

## Slide 24

![Slide 24](slide_images/slide_24.png)

```
display_image_files : MCP tool that returns MCP app
        LLM                  App View                      MCP Host                  MCP Server
                            ext-apps SDK                                                 FastMCP
                   display_image_files(…)
1
              filenames + descriptions from image_search
                                                                       tools/call
2                                                                     name + arguments
3                                                                                   download blobs




    
                                                                                                     6.3
```

## Slide 25

![Slide 25](slide_images/slide_25.png)

```
display_image_files : MCP tool that returns MCP app
        LLM                  App View                      MCP Host                     MCP Server                                        4 resources/read                              MCP Host → MCP Server
                            ext-apps SDK                                                    FastMCP
                                                                                                                                         {"jsonrpc": "2.0", "id": 6,
                   display_image_files(…)                                                                                                 "method": "resources/read",
1
              filenames + descriptions from image_search                                                                                  "params": {
                                                                                                                                            "uri": "ui://image-search/image-viewer.html"}}
                                                                       tools/call
2                                                                     name + arguments                                                   Hosts can also read the App View ahead of time, right after
3                                                                                      download blobs                                    tools/list .

                                                                   resources/read
4
                                                                 the tool's ui:// resourceUri




                                                                                                        S N U R L O OT E H T E L I H W




    
                                                                                                                                                                                                          6.4
```

## Slide 26

![Slide 26](slide_images/slide_26.png)

```
display_image_files : MCP tool that returns MCP app
        LLM                  App View                      MCP Host                     MCP Server                                        5 resources/read result                     MCP Server → MCP Host
                            ext-apps SDK                                                    FastMCP
                                                                                                                                         {"contents": [{
                   display_image_files(…)                                                                                                  "uri": "ui://image-search/image-viewer.html",
1
              filenames + descriptions from image_search                                                                                   "mimeType": "text/html;profile=mcp-app",
                                                                                                                                           "text": "<!DOCTYPE html>\n<html lang=\"en\">…",
                                                                       tools/call
2                                                                     name + arguments                                                     "_meta": {"ui": {"csp": {
                                                                                                                                             "resourceDomains": ["https://unpkg.com"]}}}
3                                                                                      download blobs                                    }]}

4                                                                  resources/read                                                        The host renders this HTML in a sandboxed iframe. FastMCP builds the
                                                                 the tool's ui:// resourceUri                                            CSP from @mcp.resource(…, app=AppConfig(csp=…)) , allowing
                                                               resources/read result                                                     unpkg for the ext-apps SDK.
5
                                                                  App View HTML + CSP


                                                                                                        S N U R L O OT E H T E L I H W




    
                                                                                                                                                                                                           6.5
```

## Slide 27

![Slide 27](slide_images/slide_27.png)

```
display_image_files : MCP tool that returns MCP app
        LLM                  App View                       MCP Host                      MCP Server                                        6 ui/initialize                              App View → MCP Host
                            ext-apps SDK                                                      FastMCP
                                                                                                                                           {"jsonrpc": "2.0", "id": 0,
                   display_image_files(…)                                                                                                   "method": "ui/initialize",
1
              filenames + descriptions from image_search                                                                                    "params": {
                                                                                                                                              "appInfo": {"name": "Image Gallery",
                                                                        tools/call
2                                                                      name + arguments                                                                   "version": "1.0.0"},
                                                                                                                                              "appCapabilities": {},
3                                                                                        download blobs                                       "protocolVersion": "2026-01-26"}}

4                                                                    resources/read                                                        Sent by app.connect() in the ext-apps SDK 2.0.4.
                                                                   the tool's ui:// resourceUri
                                                                  resources/read result
5
                                                                    App View HTML + CSP


                                                                                                          S N U R L O OT E H T E L I H W
                                           ui/initialize
6
                                      appInfo + appCapabilities




    
                                                                                                                                                                                                         6.6
```

## Slide 28

![Slide 28](slide_images/slide_28.png)

```
display_image_files : MCP tool that returns MCP app
        LLM                  App View                       MCP Host                         MCP Server                                        7 ui/initialize result                          MCP Host → App View
                            ext-apps SDK                                                         FastMCP
                                                                                                                                              {"protocolVersion": "2026-01-26",
                   display_image_files(…)                                                                                                      "hostInfo": {"name": "…", "version": "…"},
1
              filenames + descriptions from image_search                                                                                       "hostCapabilities": {
                                                                                                                                                 "serverTools": {},
                                                                           tools/call
2                                                                        name + arguments                                                        "updateModelContext": {"text": {}},
                                                                                                                                                 "message": {"text": {}},
3                                                                                           download blobs                                       …},
                                                                        resources/read                                                         "hostContext": {"theme": "dark", …}}
4                                                                                                                                             The gallery shows Use, Ask, and Collage only if the host offers
                                                                      the tool's ui:// resourceUri
                                                                     resources/read result                                                    updateModelContext , message , and serverTools .
5
                                                                       App View HTML + CSP


                                                                                                             S N U R L O OT E H T E L I H W
                                           ui/initialize
6
                                      appInfo + appCapabilities
                                    ui/initialize result
7
                                    hostCapabilities + hostContext




    
                                                                                                                                                                                                                6.7
```

## Slide 29

![Slide 29](slide_images/slide_29.png)

```
display_image_files : MCP tool that returns MCP app
        LLM                  App View                       MCP Host                         MCP Server                                        8 ui/notifications/initialized                   App View → MCP Host
                            ext-apps SDK                                                         FastMCP
                                                                                                                                              {"jsonrpc": "2.0",
                   display_image_files(…)                                                                                                      "method": "ui/notifications/initialized"}
1
              filenames + descriptions from image_search                                                                                      No params: it just tells the host the App View is ready. Now the host can
2                                                                          tools/call                                                         start sending it notifications, like the tool input.
                                                                         name + arguments
3                                                                                           download blobs
                                                                        resources/read
4
                                                                      the tool's ui:// resourceUri
                                                                     resources/read result
5
                                                                       App View HTML + CSP


                                                                                                             S N U R L O OT E H T E L I H W
                                           ui/initialize
6
                                      appInfo + appCapabilities
                                    ui/initialize result
7
                                    hostCapabilities + hostContext
                               ui/notifications/initialized
8




    
                                                                                                                                                                                                                    6.8
```

## Slide 30

![Slide 30](slide_images/slide_30.png)

```
display_image_files : MCP tool that returns MCP app
        LLM                  App View                       MCP Host                         MCP Server                                        9 tool-input                                    MCP Host → App View
                            ext-apps SDK                                                         FastMCP
                                                                                                                                              {"jsonrpc": "2.0",
                   display_image_files(…)                                                                                                      "method": "ui/notifications/tool-input",
1
              filenames + descriptions from image_search                                                                                       "params": {"arguments": {
                                                                                                                                                 "filenames": ["IMG_2616.jpg",
                                                                           tools/call
2                                                                        name + arguments                                                                      "IMG_2606.jpg"],
                                                                                                                                                 "descriptions": […]}}}
3                                                                                           download blobs                                    The gallery uses this to show “Loading 2 images…” before the result
4                                                                       resources/read                                                        arrives.
                                                                      the tool's ui:// resourceUri
                                                                     resources/read result
5
                                                                       App View HTML + CSP


                                                                                                             S N U R L O OT E H T E L I H W
                                           ui/initialize
6
                                      appInfo + appCapabilities
                                    ui/initialize result
7
                                    hostCapabilities + hostContext
                               ui/notifications/initialized
8
                               ui/notifications/tool-input
9
                                         the tool's arguments




    
                                                                                                                                                                                                                    6.9
```

## Slide 31

![Slide 31](slide_images/slide_31.png)

```
display_image_files : MCP tool that returns MCP app
         LLM                  App View                       MCP Host                           MCP Server                                       10 tools/call result                   MCP Server → MCP Host
                             ext-apps SDK                                                           FastMCP
                                                                                                                                                 {"content": [{"type": "text",
                    display_image_files(…)                                                                                                          "text": "Retrieved 2 images: IMG_2616.jpg (A floral-print
1
               filenames + descriptions from image_search                                                                                             dress …); IMG_2606.jpg (A sleeveless, V-neck dress
                                                                                                                                                      …)."}],
                                                                              tools/call
2                                                                            name + arguments                                                     "structuredContent": {"images": [
                                                                                                                                                    {"filename": "IMG_2616.jpg",
3                                                                                              download blobs                                        "description": "A floral-print dress …",
                                                                            resources/read                                                           "mimeType": "image/jpeg",
4                                                                                                                                                    "width": 1603, "height": 3430,
                                                                         the tool's ui:// resourceUri                                                "format": "JPEG", "sizeBytes": 1346952},
                                                                       resources/read result                                                        …]},
5
                                                                           App View HTML + CSP


                                                                                                                S N U R L O OT E H T E L I H W
                                                                                                                                                  "_meta": {"imageData": [
                                                                                                                                                    "/9j/4AAQSkZJRgABAQAAAQAB…",
                                            ui/initialize
6                                                                                                                                                   "/9j/4AAQSkZJRgABAQAAAQAB…"]}}
                                       appInfo + appCapabilities
7                                    ui/initialize result                                                                                        The FastMCP code that returns it:
                                     hostCapabilities + hostContext                                                                              return ToolResult(
                                ui/notifications/initialized                                                                                         content=f"Retrieved {count} images: …",
8                                                                                                                                                    structured_content={"images": image_results},
                                                                                                                                                     meta={"imageData": image_data})
                                ui/notifications/tool-input
9
                                          the tool's arguments
                                                                         tools/call result
10                                                                    text + structuredContent + _meta




     
                                                                                                                                                                                                         6.10
```

## Slide 32

![Slide 32](slide_images/slide_32.png)

```
display_image_files : MCP tool that returns MCP app
         LLM                  App View                         MCP Host                         MCP Server                                       11 tool-result                               MCP Host → App View
                             ext-apps SDK                                                           FastMCP
                                                                                                                                                 // simplified from image-viewer.html
                    display_image_files(…)                                                                                                       app.ontoolresult = (result) => {
1
               filenames + descriptions from image_search                                                                                          // filenames, descriptions, sizes
                                                                                                                                                   const meta = result.structuredContent.images;
                                                                              tools/call
2                                                                            name + arguments                                                      // base64 full-size originals
                                                                                                                                                   const pixels = result._meta.imageData;
3                                                                                              download blobs                                      renderGallery(meta, pixels);
                                                                            resources/read                                                       };
4                                                                                                                                                The params are the tools/call result, unchanged. The SDK hands
                                                                         the tool's ui:// resourceUri
                                                                       resources/read result                                                     them to ontoolresult .
5
                                                                           App View HTML + CSP


                                                                                                                S N U R L O OT E H T E L I H W
                                            ui/initialize
6
                                       appInfo + appCapabilities
                                     ui/initialize result
7
                                     hostCapabilities + hostContext
                                ui/notifications/initialized
8
                                ui/notifications/tool-input
9
                                          the tool's arguments
                                                                         tools/call result
10                                                                    text + structuredContent + _meta
                                ui/notifications/tool-result
11
                                       the whole tools/call result


     
                                                                                                                                                                                                              6.11
```

## Slide 33

![Slide 33](slide_images/slide_33.png)

```
display_image_files : MCP tool that returns MCP app
         LLM                  App View                         MCP Host                         MCP Server                                       12 Tool result for the model                        MCP Host → LLM
                             ext-apps SDK                                                           FastMCP
                                                                                                                                                 {"role": "tool",
                    display_image_files(…)                                                                                                        "name": "display_image_files",
1
               filenames + descriptions from image_search                                                                                         "content": "Retrieved 2 images: IMG_2616.jpg (A floral-
                                                                                                                                                    print dress …); IMG_2606.jpg (A sleeveless, V-neck dress
                                                                              tools/call
2                                                                            name + arguments                                                       …)."}

3                                                                                              download blobs                                    The model always gets content . Some hosts, like VS Code, also pass
                                                                                                                                                 along structuredContent . _meta.imageData is only for the App
4                                                                           resources/read                                                       View.
                                                                         the tool's ui:// resourceUri
                                                                       resources/read result
5
                                                                           App View HTML + CSP


                                                                                                                S N U R L O OT E H T E L I H W
                                            ui/initialize
6
                                       appInfo + appCapabilities
                                     ui/initialize result
7
                                     hostCapabilities + hostContext
                                ui/notifications/initialized
8
                                ui/notifications/tool-input
9
                                          the tool's arguments
                                                                         tools/call result
10                                                                    text + structuredContent + _meta
                                ui/notifications/tool-result
11
                                       the whole tools/call result
                            tool result
12
                      content text → model context
     
                                                                                                                                                                                                                 6.12
```

## Slide 34

![Slide 34](slide_images/slide_34.png)

```
display_image_files : who sees which part?
 tools/call result           from display_image_files
                                                        LLM
  content                                               added to the model context
  [{"type": "text",
  "text": "Retrieved 2 images: IMG_2616.jpg
  (A floral-print dress …); IMG_2606.jpg
  (A sleeveless, V-neck dress …)."}]

                                                        MCP Host
  structuredContent                                     chat UI may show content as tool output
  {"images": [
  {"filename": "IMG_2616.jpg",
  "description": "A floral-print dress …",
  "mimeType": "image/jpeg", "width": 1603,
  "height": 3430, "format": "JPEG",
  "sizeBytes": 1346952}, …]}
                                                        App View gallery iframe
                                                                                     structuredContent
                                                                                     → captions, sizes
  _meta
                                                                                     _meta.imageData
  {"imageData": [
  "/9j/4AAQSkZJRgABAQAAAQAB…",
                                                                                     → full-size pixels
  "/9j/4AAQSkZJRgABAQAAAQAB…"]}

  base64 full-size originals, ~1.7 MB of text each      Gallery reads both in
                                                        app.ontoolresult




 
                                                                                                          7
```

## Slide 35

![Slide 35](slide_images/slide_35.png)

```
display_image_files : who sees which part?
 tools/call result           from display_image_files
                                                        LLM
  content                                               added to the model context
  [{"type": "text",
  "text": "Retrieved 2 images: IMG_2616.jpg
  (A floral-print dress …); IMG_2606.jpg
  (A sleeveless, V-neck dress …)."}]

                                                        MCP Host
  structuredContent                                     chat UI may show content as tool output
  {"images": [
  {"filename": "IMG_2616.jpg",
  "description": "A floral-print dress …",
  "mimeType": "image/jpeg", "width": 1603,
  "height": 3430, "format": "JPEG",
  "sizeBytes": 1346952}, …]}
                                                        App View gallery iframe
                                                                                     structuredContent
                                                                                     → captions, sizes
  _meta
                                                                                     _meta.imageData
  {"imageData": [
  "/9j/4AAQSkZJRgABAQAAAQAB…",
                                                                                     → full-size pixels
  "/9j/4AAQSkZJRgABAQAAAQAB…"]}

  base64 full-size originals, ~1.7 MB of text each      Gallery reads both in
                                                        app.ontoolresult




 
                                                                                                          7.1
```

## Slide 36

![Slide 36](slide_images/slide_36.png)

```
display_image_files : who sees which part?
 tools/call result           from display_image_files
                                                        LLM
  content                                               added to the model context
  [{"type": "text",
  "text": "Retrieved 2 images: IMG_2616.jpg
  (A floral-print dress …); IMG_2606.jpg
  (A sleeveless, V-neck dress …)."}]

                                                        MCP Host
  structuredContent                                     chat UI may show content as tool output
  {"images": [
  {"filename": "IMG_2616.jpg",
  "description": "A floral-print dress …",
  "mimeType": "image/jpeg", "width": 1603,
  "height": 3430, "format": "JPEG",
  "sizeBytes": 1346952}, …]}
                                                        App View gallery iframe
                                                                                     structuredContent
                                                                                     → captions, sizes
  _meta
                                                                                     _meta.imageData
  {"imageData": [
  "/9j/4AAQSkZJRgABAQAAAQAB…",
                                                                                     → full-size pixels
  "/9j/4AAQSkZJRgABAQAAAQAB…"]}

  base64 full-size originals, ~1.7 MB of text each      Gallery reads both in
                                                        app.ontoolresult




 
                                                                                                          7.2
```

## Slide 37

![Slide 37](slide_images/slide_37.png)

```
display_image_files : who sees which part?
 tools/call result           from display_image_files
                                                        LLM
  content                                               added to the model context
  [{"type": "text",
  "text": "Retrieved 2 images: IMG_2616.jpg
  (A floral-print dress …); IMG_2606.jpg
  (A sleeveless, V-neck dress …)."}]

                                                        MCP Host
  structuredContent                                     chat UI may show content as tool output
  {"images": [
  {"filename": "IMG_2616.jpg",
  "description": "A floral-print dress …",
  "mimeType": "image/jpeg", "width": 1603,
  "height": 3430, "format": "JPEG",
  "sizeBytes": 1346952}, …]}
                                                        App View gallery iframe
                                                                                     structuredContent
                                                                                     → captions, sizes
  _meta
                                                                                     _meta.imageData
  {"imageData": [
  "/9j/4AAQSkZJRgABAQAAAQAB…",
                                                                                     → full-size pixels
  "/9j/4AAQSkZJRgABAQAAAQAB…"]}

  base64 full-size originals, ~1.7 MB of text each      Gallery reads both in
                                                        app.ontoolresult




 
                                                                                                          7.3
```

## Slide 38

![Slide 38](slide_images/slide_38.png)

```
display_image_files : who sees which part?
 tools/call result           from display_image_files
                                                        LLM
  content                                               added to the model context
  [{"type": "text",
  "text": "Retrieved 2 images: IMG_2616.jpg
  (A floral-print dress …); IMG_2606.jpg
  (A sleeveless, V-neck dress …)."}]

                                                        MCP Host
  structuredContent                                     chat UI may show content as tool output
  {"images": [
  {"filename": "IMG_2616.jpg",
  "description": "A floral-print dress …",
  "mimeType": "image/jpeg", "width": 1603,
  "height": 3430, "format": "JPEG",
  "sizeBytes": 1346952}, …]}
                                                        App View gallery iframe
                                                                                     structuredContent
                                                                                     → captions, sizes
  _meta
                                                                                     _meta.imageData
  {"imageData": [
  "/9j/4AAQSkZJRgABAQAAAQAB…",
                                                                                     → full-size pixels
  "/9j/4AAQSkZJRgABAQAAAQAB…"]}

  base64 full-size originals, ~1.7 MB of text each      Gallery reads both in
                                                        app.ontoolresult




 
                                                                                                          7.4
```

## Slide 39

![Slide 39](slide_images/slide_39.png)

```
Three ways the App View talks back

  App View gallery iframe



  2 images selected
               Make a collage

            Use in next message

                Ask in chat…




 
                                     8
```

## Slide 40

![Slide 40](slide_images/slide_40.png)

```
Three ways the App View talks back

  App View gallery iframe



  2 images selected
               Make a collage
                                  tools/call   MCP Server
                                               runs generate_image; result returns to the App View

            Use in next message

                Ask in chat…




 
                                                                                                     8.1
```

## Slide 41

![Slide 41](slide_images/slide_41.png)

```
Three ways the App View talks back

  App View gallery iframe



  2 images selected
               Make a collage
                                        tools/call          MCP Server
                                                            runs generate_image; result returns to the App View

            Use in next message
                                  ui/update-model-context   LLM
                                                            selection added to context for the next turn

                Ask in chat…




 
                                                                                                                  8.2
```

## Slide 42

![Slide 42](slide_images/slide_42.png)

```
Three ways the App View talks back

  App View gallery iframe



  2 images selected
               Make a collage
                                        tools/call          MCP Server
                                                            runs generate_image; result returns to the App View

            Use in next message
                                  ui/update-model-context   LLM
                                                            selection added to context for the next turn

                Ask in chat…
                                        ui/message          MCP Host
                                                            posts a new user message in the chat




 
                                                                                                                  8.3
```

## Slide 43

![Slide 43](slide_images/slide_43.png)

```
The App calls a tool: “Make a collage”
generate_image is an MCP tool that the LLM or the App View can call. Here, the App View calls it.

          You             App View          MCP Host          MCP Server       MAI-Image-2.7        In the gallery


                                                                                                      IMG_2616.jpg         IMG_2606.jpg         IMG_2631.jpg
                                                                                                         Select               Select               Select
                                                                                                     2 images selected
                                                                                                                             Make a collage

                                                                                                    You select 2 photos and click Make a collage (enabled for 2–5).




   
                                                                                                                                                                      9
```

## Slide 44

![Slide 44](slide_images/slide_44.png)

```
The App calls a tool: “Make a collage”
generate_image is an MCP tool that the LLM or the App View can call. Here, the App View calls it.

          You                 App View      MCP Host          MCP Server       MAI-Image-2.7        In the gallery

 1                   click
                “Make a collage”
                                                                                                      IMG_2616.jpg         IMG_2606.jpg         IMG_2631.jpg
                                                                                                         Select               Select               Select
                                                                                                     2 images selected
                                                                                                                             Make a collage

                                                                                                    You select 2 photos and click Make a collage (enabled for 2–5).




     
                                                                                                                                                                  9.1
```

## Slide 45

![Slide 45](slide_images/slide_45.png)

```
The App calls a tool: “Make a collage”
generate_image is an MCP tool that the LLM or the App View can call. Here, the App View calls it.

          You                 App View                MCP Host    MCP Server   MAI-Image-2.7         2 callServerTool                            App View → MCP Host
                                                                                                    const result = await app.callServerTool({

 1                   click                                                                            name: "generate_image",
                                                                                                      arguments: {
                “Make a collage”                                                                        prompt: "Create an aesthetic collage that combines all
                                          tools/call
 2                                                                                                        selected images into a single composition. …",
                                   generate_image + 2 filenames                                         reference_images: ["IMG_2616.jpg",
                                                                                                                           "IMG_2606.jpg"],
                                                                                                      },
                                                                                                    });
                                                                                                    The SDK sends this to the host as a JSON-RPC tools/call request
                                                                                                    over postMessage .




     
                                                                                                                                                                      9.2
```

## Slide 46

![Slide 46](slide_images/slide_46.png)

```
The App calls a tool: “Make a collage”
generate_image is an MCP tool that the LLM or the App View can call. Here, the App View calls it.

          You                 App View                MCP Host            MCP Server   MAI-Image-2.7
 1                   click
                “Make a collage”
                                          tools/call
 2
                                   generate_image + 2 filenames
 3                                                tool visible to apps?




     
                                                                                                       9.3
```

## Slide 47

![Slide 47](slide_images/slide_47.png)

```
The App calls a tool: “Make a collage”
generate_image is an MCP tool that the LLM or the App View can call. Here, the App View calls it.

          You                 App View                MCP Host                MCP Server   MAI-Image-2.7    4 tools/call                          MCP Host → MCP Server
                                                                                                           {"jsonrpc": "2.0", "id": 12,

 1                   click                                                                                  "method": "tools/call",
                                                                                                            "params": {
                “Make a collage”                                                                              "name": "generate_image",
                                          tools/call
 2                                                                                                            "arguments": {
                                   generate_image + 2 filenames                                                 "prompt": "Create an aesthetic collage …",
                                                                                                                "reference_images": ["IMG_2616.jpg",
 3                                                tool visible to apps?                                                              "IMG_2606.jpg"]}}}
                                                                   tools/call
 4
                                                                  name + arguments                         The FastMCP tool that handles it:
                                                                                                           @mcp.tool(app=AppConfig(
                                                                                                               resource_uri=GENERATED_IMAGE_URI,
                                                                                                               visibility=["model", "app"]))
                                                                                                           async def generate_image(
                                                                                                               prompt: str,
                                                                                                               reference_images: list[str] | None = None,
                                                                                                               ...,
                                                                                                               ctx: Context | None = None,
                                                                                                           ) -> ToolResult:




     
                                                                                                                                                                    9.4
```

## Slide 48

![Slide 48](slide_images/slide_48.png)

```
The App calls a tool: “Make a collage”
generate_image is an MCP tool that the LLM or the App View can call. Here, the App View calls it.

          You                 App View                MCP Host                MCP Server      MAI-Image-2.7
 1                   click
                “Make a collage”
                                          tools/call
 2
                                   generate_image + 2 filenames
 3                                                tool visible to apps?
                                                                   tools/call
 4
                                                                  name + arguments
 5                                                                           download blobs




     
                                                                                                              9.5
```

## Slide 49

![Slide 49](slide_images/slide_49.png)

```
The App calls a tool: “Make a collage”
generate_image is an MCP tool that the LLM or the App View can call. Here, the App View calls it.

          You                 App View                MCP Host                MCP Server             MAI-Image-2.7    6 MAI edits request                   MCP Server → MAI-Image-2.7
                                                                                                                     POST {endpoint}/mai/v1/images/edits

 1                   click                                                                                           Authorization: Bearer <Entra ID token>
                                                                                                                     Content-Type: multipart/form-data
                “Make a collage”
                                          tools/call
 2                                                                                                                   model=<deployment>
                                   generate_image + 2 filenames                                                      prompt=Create an aesthetic collage …
                                                                                                                     image=IMG_2616.jpg (downscaled JPEG)
 3                                                tool visible to apps?                                              image=IMG_2606.jpg (downscaled JPEG)

 4                                                                 tools/call                                        Without references, the server calls /images/generations with JSON
                                                                  name + arguments                                   instead.
 5                                                                           download blobs
                                                                                     POST …/images/edits
 6
                                                                                     prompt + 2 reference images




     
                                                                                                                                                                                     9.6
```

## Slide 50

![Slide 50](slide_images/slide_50.png)

```
The App calls a tool: “Make a collage”
generate_image is an MCP tool that the LLM or the App View can call. Here, the App View calls it.

          You                 App View                MCP Host                MCP Server             MAI-Image-2.7    7 MAI edits response                MAI-Image-2.7 → MCP Server
                                                                                                                     {"data": [{

 1                   click                                                                                              "b64_json": "iVBORw0KGgo…"}],
                                                                                                                      "usage": {…}}
                “Make a collage”
                                          tools/call
 2
                                   generate_image + 2 filenames
                                                                                                                     The server decodes it:
                                                                                                                     image_bytes = base64.b64decode(
 3                                                tool visible to apps?                                                  result["data"][0]["b64_json"])

                                                                   tools/call
 4
                                                                  name + arguments
 5                                                                           download blobs
                                                                                     POST …/images/edits
 6
                                                                                     prompt + 2 reference images
                                                                                         generated PNG
 7
                                                                                          base64 in JSON




     
                                                                                                                                                                                 9.7
```

## Slide 51

![Slide 51](slide_images/slide_51.png)

```
The App calls a tool: “Make a collage”
generate_image is an MCP tool that the LLM or the App View can call. Here, the App View calls it.

          You                 App View                MCP Host                MCP Server             MAI-Image-2.7    8 tools/call result                   MCP Server → MCP Host
                                                                                                                     {"content": [

 1                   click                                                                                              {"type": "text", "text": "Image generated…"},
                                                                                                                        {"type": "image", "data": "iVBOR…"}],
                “Make a collage”                                                                                      "structuredContent": {
                                          tools/call
 2                                                                                                                      "prompt": "Create an aesthetic collage …",
                                   generate_image + 2 filenames                                                         "reference_images": ["IMG_2616.jpg",
                                                                                                                                             "IMG_2606.jpg"],
 3                                                tool visible to apps?                                                 "output_size": {…}, "inline_size": {…},
                                                                                                                        "usage": {…}},
                                                                   tools/call
 4                                                                                                                    "_meta": {
                                                                  name + arguments                                      "imageData": ["iVBORw0KGgo…"]}}
 5                                                                           download blobs                          The FastMCP code that returns it:
                                                                                     POST …/images/edits
 6                                                                                                                   return ToolResult(
                                                                                     prompt + 2 reference images         content=["Image generated successfully. …",
                                                                                         generated PNG                            Image(data=thumbnail, format="png")],
 7
                                                                                          base64 in JSON                 structured_content=structured_content,
                                                                                                                         meta={"imageData": [b64_png]})
                                                             tools/call result
 8
                                                             text + thumbnail + _meta




     
                                                                                                                                                                              9.8
```

## Slide 52

![Slide 52](slide_images/slide_52.png)

```
The App calls a tool: “Make a collage”
generate_image is an MCP tool that the LLM or the App View can call. Here, the App View calls it.

          You                 App View                 MCP Host               MCP Server             MAI-Image-2.7
 1                   click
                “Make a collage”
                                          tools/call
 2
                                   generate_image + 2 filenames
 3                                                tool visible to apps?
                                                                   tools/call
 4
                                                                  name + arguments
 5                                                                           download blobs
                                                                                     POST …/images/edits
 6
                                                                                     prompt + 2 reference images
                                                                                         generated PNG
 7
                                                                                          base64 in JSON
                                                             tools/call result
 8
                                                             text + thumbnail + _meta
                                     tools/call result
 9
                                         the whole result




     
                                                                                                                     9.9
```

## Slide 53

![Slide 53](slide_images/slide_53.png)

```
The App calls a tool: “Make a collage”
generate_image is an MCP tool that the LLM or the App View can call. Here, the App View calls it.

          You                  App View               MCP Host                MCP Server             MAI-Image-2.7   10 Render it                                                 App View

 1                   click
                “Make a collage”
                                          tools/call
 2
                                   generate_image + 2 filenames
 3                                                tool visible to apps?
                                                                   tools/call
 4
                                                                  name + arguments
 5                                                                           download blobs
                                                                                                                     // simplified from image-viewer.html
                                                                                     POST …/images/edits
 6                                                                                                                   const data = result._meta.imageData;
                                                                                     prompt + 2 reference images     img.src = "data:image/png;base64," + data[0];

 7                                                                                       generated PNG               The result goes back to the App View only. The model never sees it
                                                                                          base64 in JSON             unless the App View shares it.
                                                             tools/call result
 8
                                                             text + thumbnail + _meta
                                     tools/call result
 9
                                          the whole result
10                           show the collage _meta.imageData[0]



     
                                                                                                                                                                                          9.10
```

## Slide 54

![Slide 54](slide_images/slide_54.png)

```
The App updates the model context: “Use in next message”
ui/update-model-context stores your selection, and the host adds it to your next message.

        You               App View           MCP Host               LLM         In the gallery


                                                                                  IMG_2616.jpg        IMG_2606.jpg          IMG_2631.jpg
                                                                                     Select              Select                Select
                                                                                 2 images selected
                                                                                                      Use in next message

                                                                                You select 2 photos and click Use in next message. Nothing
                                                                                shows up in the chat yet.




  
                                                                                                                                             10
```

## Slide 55

![Slide 55](slide_images/slide_55.png)

```
The App updates the model context: “Use in next message”
ui/update-model-context stores your selection, and the host adds it to your next message.

         You                       App View   MCP Host              LLM         In the gallery

 1                  click
               2 photos selected
                                                                                  IMG_2616.jpg        IMG_2606.jpg          IMG_2631.jpg
                                                                                     Select              Select                Select
                                                                                 2 images selected
                                                                                                      Use in next message

                                                                                You select 2 photos and click Use in next message. Nothing
                                                                                shows up in the chat yet.




     
                                                                                                                                             10.1
```

## Slide 56

![Slide 56](slide_images/slide_56.png)

```
The App updates the model context: “Use in next message”
ui/update-model-context stores your selection, and the host adds it to your next message.

         You                       App View                     MCP Host   LLM    2 ui/update-model-context               App View → MCP Host
                                                                                 {"jsonrpc": "2.0", "id": 3,
                                                                                  "method": "ui/update-model-context",
 1                  click                                                         "params": {"content": [{"type": "text",
               2 photos selected                                                    "text": "The user selected these image filenames from
                                                                                      their image collection: IMG_2616.jpg, IMG_2606.jpg. Use
                                                                                      them as image references if relevant to the user's next
                                       ui/update-model-context
 2                                                                                    request."}]}}
                                         selected filenames as text
                                                                                 The App View code that sends it:
                                                                                 await app.updateModelContext({
                                                                                   content: [{type: "text",
                                                                                     text: `The user selected these image
                                                                                       filenames…: ${filenamesText(items)}…`}],
                                                                                 });
                                                                                 Nothing is sent to the model yet.




     
                                                                                                                                         10.2
```

## Slide 57

![Slide 57](slide_images/slide_57.png)

```
The App updates the model context: “Use in next message”
ui/update-model-context stores your selection, and the host adds it to your next message.

         You                       App View                     MCP Host                          LLM     3 How VS Code stores it                                     MCP Host
                                                                                                         // simplified from VS Code's chatMcpAppModel.ts
                                                                                                         const prefix = `mcpui-context-${serverId}-`;
 1                  click                                                                                const old = ids.filter(
               2 photos selected                                                                           id => id.startsWith(prefix));
                                                                                                         const chips = params.content.map((b, i) => ({
                                                                                                           id: prefix + i, kind: "generic",
                                       ui/update-model-context
 2                                                                                                         name: b.text.slice(0, 20) + "…",
                                         selected filenames as text                                        value: b.text }));
                                                                                                         widget.attachmentModel.updateContext(
3                                                              store context replaces the previous one     old, chips);
                                                                                                         In memory, as an attachment on your chat box:
                                                                                                           The user selected th…

                                                                                                         A new update from this server replaces its old attachment.




     
                                                                                                                                                                          10.3
```

## Slide 58

![Slide 58](slide_images/slide_58.png)

```
The App updates the model context: “Use in next message”
ui/update-model-context stores your selection, and the host adds it to your next message.

         You                       App View                     MCP Host                          LLM

 1                  click
               2 photos selected
                                       ui/update-model-context
 2
                                         selected filenames as text

3                                                              store context replaces the previous one
                                   ui/update-model-context result
4
                                                 empty {}




     
                                                                                                         10.4
```

## Slide 59

![Slide 59](slide_images/slide_59.png)

```
The App updates the model context: “Use in next message”
ui/update-model-context stores your selection, and the host adds it to your next message.

         You                       App View                       MCP Host                          LLM

 1                  click
               2 photos selected
                                       ui/update-model-context
 2
                                           selected filenames as text

3                                                                store context replaces the previous one
                                   ui/update-model-context result
4
                                                    empty {}

 5                           your next message
                       “make an outfit image with these”




     
                                                                                                           10.5
```

## Slide 60

![Slide 60](slide_images/slide_60.png)

```
The App updates the model context: “Use in next message”
ui/update-model-context stores your selection, and the host adds it to your next message.

         You                       App View                       MCP Host                             LLM    6 What the LLM gets (illustrative)                  MCP Host → LLM
                                                                                                             {"role": "user",
                                                                                                              "content": [
 1                  click                                                                                       {"type": "text",
               2 photos selected                                                                                 "text": "The user selected these image filenames from
                                                                                                                   their image collection: IMG_2616.jpg, IMG_2606.jpg.
                                                                                                                   …"},
                                       ui/update-model-context
 2                                                                                                              {"type": "text",
                                           selected filenames as text                                            "text": "make an outfit image with these"}]}
                                                                                                             Each host formats this its own way. VS Code sends the attachment
3                                                                store context replaces the previous one     along with your prompt.
                                   ui/update-model-context result
4
                                                    empty {}

 5                           your next message
                       “make an outfit image with these”

6                                                                       message + stored context
                                                                        the host decides how to include it




     
                                                                                                                                                                                10.6
```

## Slide 61

![Slide 61](slide_images/slide_61.png)

```
The App sends a message: “Ask in chat…”
ui/message posts your question and selection as a new user message.

        You                App View             MCP Host              LLM   In the gallery


                                                                              IMG_2616.jpg           IMG_2606.jpg             IMG_2631.jpg
                                                                                 Select                 Select                   Select
                                                                             2 images selected
                                                                                                          Ask in chat…
                                                                             What would you like to ask about these images?
                                                                              Which goes with white sneakers?

                                                                                                         Send to chat

                                                                            You select 2 photos, click Ask in chat…, type a question, and
                                                                            click Send to chat.




   
                                                                                                                                             11
```

## Slide 62

![Slide 62](slide_images/slide_62.png)

```
The App sends a message: “Ask in chat…”
ui/message posts your question and selection as a new user message.

         You                        App View    MCP Host              LLM   In the gallery

 1                 type + Send
          “Which goes with white sneakers?”
                                                                              IMG_2616.jpg           IMG_2606.jpg             IMG_2631.jpg
                                                                                 Select                 Select                   Select
                                                                             2 images selected
                                                                                                          Ask in chat…
                                                                             What would you like to ask about these images?
                                                                              Which goes with white sneakers?

                                                                                                         Send to chat

                                                                            You select 2 photos, click Ask in chat…, type a question, and
                                                                            click Send to chat.




     
                                                                                                                                             11.1
```

## Slide 63

![Slide 63](slide_images/slide_63.png)

```
The App sends a message: “Ask in chat…”
ui/message posts your question and selection as a new user message.

         You                        App View                          MCP Host   LLM    2 ui/message                                     App View → MCP Host
                                                                                       {"jsonrpc": "2.0", "id": 4,
                                                                                        "method": "ui/message",
 1                 type + Send                                                          "params": {"role": "user",
          “Which goes with white sneakers?”                                               "content": [{"type": "text",
                                                                                            "text": "Which goes with white sneakers?\n\nSelected
                                                                                              image filenames: IMG_2616.jpg, IMG_2606.jpg"}]}}
                                                 ui/message
 2
                                               question + filenames                    The App View code that sends it:
                                                                                       await app.sendMessage({
                                                                                         role: "user",
                                                                                         content: [{type: "text",
                                                                                           text: `${request}\n\nSelected image
                                                                                             filenames: ${filenamesText(items)}`}],
                                                                                       });
                                                                                       The host may ask you to confirm before sending.




     
                                                                                                                                                        11.2
```

## Slide 64

![Slide 64](slide_images/slide_64.png)

```
The App sends a message: “Ask in chat…”
ui/message posts your question and selection as a new user message.

         You                        App View                          MCP Host   LLM

 1                 type + Send
          “Which goes with white sneakers?”
                                                 ui/message
 2
                                               question + filenames
                                              ui/message result
 3
                                                    empty {}




     
                                                                                       11.3
```

## Slide 65

![Slide 65](slide_images/slide_65.png)

```
The App sends a message: “Ask in chat…”
ui/message posts your question and selection as a new user message.

         You                        App View                          MCP Host                           LLM    4 How VS Code handles it                                 MCP Host → LLM
                                                                                                               // simplified from VS Code's chatMcpAppModel.ts
                                                                                                               // don't overwrite what you're typing

 1                 type + Send                                                                                 if (widget.getInput()) {
          “Which goes with white sneakers?”                                                                    }
                                                                                                                 return { isError: true };

                                                                                                               widget.setInput(texts.join("\n\n"));
                                                 ui/message                                                    widget.focusInput();
 2
                                               question + filenames                                             Which goes with white sneakers?
 3                                            ui/message result                                                 Selected image filenames: IMG_2616.jpg, IMG_2606.jpg
                                                    empty {}
                                                                                                               VS Code asks first: it fills in your chat box, and you press Enter to send.
 4                                                                               new user turn
                                                                            the host may ask you first




     
                                                                                                                                                                                      11.4
```

## Slide 66

![Slide 66](slide_images/slide_66.png)

```
The App sends a message: “Ask in chat…”
ui/message posts your question and selection as a new user message.

         You                        App View                          MCP Host                             LLM     5 tools/call                                     LLM → MCP Host
                                                                                                                  {"method": "tools/call",
                                                                                                                   "params": {"name": "generate_image",
 1                 type + Send                                                                                       "arguments": {
          “Which goes with white sneakers?”                                                                            "prompt": "Each dress styled with white sneakers",
                                                                                                                       "reference_images": ["IMG_2616.jpg", "IMG_2606.jpg"]}}}

                                                 ui/message                                                       The LLM reuses the filenames from your message.
 2
                                               question + filenames
                                              ui/message result
 3
                                                    empty {}

 4                                                                                new user turn
                                                                              the host may ask you first

 5                                                                                  tool calls…
                                                                       e.g. generate_image with those filenames




     
                                                                                                                                                                              11.5
```

## Slide 67

![Slide 67](slide_images/slide_67.png)

```
generate_image : one tool, two result shapes
The server checks client capabilities in the request's _meta (or initialize for legacy clients).
                                                             tools/call generate_image
                                                              from the model, or from an App View

                                                               MAI-Image-2.7 returns a PNG

                                                           ctx.client_supports_extension(
                                                           "io.modelcontextprotocol/ui")

                                                      Does this request's client declare MCP Apps support?




   
                                                                                                             12
```

## Slide 68

![Slide 68](slide_images/slide_68.png)

```
generate_image : one tool, two result shapes
The server checks client capabilities in the request's _meta (or initialize for legacy clients).
                                                                                tools/call generate_image
                                                                                 from the model, or from an App View

                                                                                  MAI-Image-2.7 returns a PNG

                                                                             ctx.client_supports_extension(
                                                                             "io.modelcontextprotocol/ui")
                                             yes                        Does this request's client declare MCP Apps support?

     Apps client
     content: [{"type": "text", "text": "Image generated…"},
     {"type": "image", "data": "iVBOR…"}] # 256px
     structuredContent: {"prompt": …, "reference_images": …,
     "output_size": …, "inline_size": …, "usage": …}
     _meta: {"imageData": ["iVBORw0KGgo…"]}


     Model context                                 App View renders the PNG
     sees text + a 256px thumbnail                 generated-image.html, or the
     full PNG in _meta isn't model context         gallery's collage (callServerTool)



   
                                                                                                                               12.1
```

## Slide 69

![Slide 69](slide_images/slide_69.png)

```
generate_image : one tool, two result shapes
The server checks client capabilities in the request's _meta (or initialize for legacy clients).
                                                                                tools/call generate_image
                                                                                 from the model, or from an App View

                                                                                  MAI-Image-2.7 returns a PNG

                                                                             ctx.client_supports_extension(
                                                                             "io.modelcontextprotocol/ui")
                                             yes                        Does this request's client declare MCP Apps support?                   no

     Apps client                                                                                          Client without Apps
     content: [{"type": "text", "text": "Image generated…"},                                              content: [{"type": "image", "mimeType": "image/png",
     {"type": "image", "data": "iVBOR…"}] # 256px                                                         "data": "iVBORw0KGgo…"}]
     structuredContent: {"prompt": …, "reference_images": …,                                              structuredContent: {"prompt": …, "reference_images": …,
     "output_size": …, "inline_size": …, "usage": …}                                                      "output_size": …, "inline_size": …, "usage": …}
     _meta: {"imageData": ["iVBORw0KGgo…"]}


     Model context                                 App View renders the PNG                              Model sees the image                       Chat shows it inline
     sees text + a 256px thumbnail                 generated-image.html, or the                          image content is model input               host renders image content
     full PNG in _meta isn't model context         gallery's collage (callServerTool)                    so it can describe or iterate on it        no App View, so nothing renders twice



   
                                                                                                                                                                                            12.2
```

## Slide 70

![Slide 70](slide_images/slide_70.png)

```
Open questions: what would you do?

 When a tool has an App View, should it also return                  Where should large bytes go?
 the image as content?                                               (Considering that some hosts send structuredContent to the
                                                                     model)
  OUR APPROACH                                                        OUR APPROACH
 Yes, but as a 256px thumbnail for the model. The full PNG goes      _meta   . Resource links or blob URLs could work too.
 in _meta for the App View.

 Should tools that only make sense in an App View                    If a host doesn't declare a feature it supports, is
 be hidden from clients without Apps?                                host sniffing OK?
  OUR APPROACH                                                        OUR APPROACH
 display_image_files           is listed for every client. Without   No. We trust declared capabilities, so “Ask in chat…” stayed
 Apps, it returns only text.                                         hidden in VS Code until it declared message .


 
                                                                                                                                    13
```

## Slide 71

![Slide 71](slide_images/slide_71.png)

```
Thank you!
Slides: 🔗 pamelafox.github.io/my-py-talks/mcp-images-apps
Code: 🔗 github.com/Azure-Samples/image-search-aisearch
Twitter 🔗 @pamelafox
LinkedIn 🔗 linkedin.com/in/pamela-s-fox
GitHub 🔗 github.com/pamelafox
Website 🔗 pamelafox.org




  
                                                            14
```
