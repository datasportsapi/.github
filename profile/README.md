# DataSportsAPI

A real-time sports data API for developers. Scores as they happen, schedules,
line-ups, match stats and league tables across **25 sports** and 24,000+
competitions, all in one JSON shape with stable ids, served over REST, a
WebSocket, webhooks and an MCP server.

> **Live.** The API answers today. Start a 3-day free trial (100 requests in total,
> no card) at [datasportsapi.com](https://datasportsapi.com/signup/).

| | |
|---|---|
| Website | [datasportsapi.com](https://datasportsapi.com) |
| Docs | [datasportsapi.com/docs](https://datasportsapi.com/docs/) |
| OpenAPI 3.1 | [openapi.json](https://datasportsapi.com/openapi.json) ([repo](https://github.com/datasportsapi/openapi)) |
| MCP server | Claude and ChatGPT: sign in at `https://datasportsapi.com/mcp`; Cursor, VS Code, Claude Code: `https://mcp.datasportsapi.com/` with your key ([setup](https://datasportsapi.com/docs/mcp/)) |
| For AI assistants | [llms.txt](https://datasportsapi.com/llms.txt) |
| Pricing | [Free trial to Enterprise](https://datasportsapi.com/pricing/) |
| Community | [Developer Discord](https://datasportsapi.com/discord): help, API feedback, showcase |

## Clients

| Language | Package | Status |
|---|---|---|
| TypeScript / JavaScript | [`datasportsapi` on npm](https://www.npmjs.com/package/datasportsapi) ([source](https://github.com/datasportsapi/datasportsapi-js)) | released: a typed method per endpoint, retries, paging, live stream |
| Python | [`datasportsapi` on PyPI](https://pypi.org/project/datasportsapi/) ([source](https://github.com/datasportsapi/datasportsapi-python)) | released: sync and asyncio, typed answers, paging, live stream |
| Go | [`github.com/datasportsapi/datasportsapi-go`](https://pkg.go.dev/github.com/datasportsapi/datasportsapi-go) ([source](https://github.com/datasportsapi/datasportsapi-go)) | released: typed structs, iterators, live stream |
| Command line | `dsa` | in development |

Every client is generated from the [OpenAPI document](https://github.com/datasportsapi/openapi)
and has no runtime dependencies. Any other HTTP client works too: send
`Authorization: Bearer <your key>` to `https://api.datasportsapi.com/v2/...` and read the
`{ data, meta }` envelope.

## Contact

[info@datasportsapi.com](mailto:info@datasportsapi.com) · [Discord](https://datasportsapi.com/discord) · [datasportsapi.com](https://datasportsapi.com)
