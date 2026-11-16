# turbo-browser-mcp

turbo-browser-mcp is an MCP server for browser automation, built on Playwright. It exposes 11 tools, and each tool does more per call: one call can fill a whole form, return only the elements that changed, or run a list of steps. The aim is the fastest and most token-efficient browser MCP, with fewer model turns and less page text replayed in the conversation.

Buttons that look like a final commit (Submit, Send, Publish, Pay, Confirm and equivalents in several languages) are blocked by default, so an agent can prefill a form and leave the last click to a person.

It is for developers who run coding agents (Claude Code, Cursor, Codex and other MCP clients) against web forms, multi-page reading and signed-in sites, and who care about turn count and token cost.

## Pages

- [[Installation and Clients]]
- [[Choosing the Right Tool]]
- [[Token and Turn Budget]]
- [[Submit Guard and Safety]]
- [[Troubleshooting]]
- [[Benchmarks]]

The full reference is the [README](https://github.com/Tthanh2k6/turbo-browser-mcp/blob/main/README.md). Questions go to [Discussions](https://github.com/Tthanh2k6/turbo-browser-mcp/discussions). Bugs go to [Issues](https://github.com/Tthanh2k6/turbo-browser-mcp/issues).
