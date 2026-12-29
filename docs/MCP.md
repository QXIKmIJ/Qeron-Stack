# MCP catalog

A-0.2.0 · 13 components. Connection methods and requirements were checked against the documentation; the servers were not run or tested. Before installing, check the documentation and compatibility for your specific client. For local servers, pin a package or release version you've reviewed. Don't run scripts you haven't checked.

| Server | Purpose | Connection and requirements |
| --- | --- | --- |
| [21st MCP / Magic](https://21st.dev/mcp) | UI components and examples | Follow 21st's current setup instructions for your client. You may need to sign in or provide your own key. Don't reuse an old package just because it appears in a local report. |
| [Browse](https://github.com/anomalyco/browse) | Interacting with a real browser | Runs locally via `browse mcp` and a paired extension. Prefer a separate browser profile and don't connect personal tabs unless necessary. |
| [Chrome DevTools MCP](https://github.com/ChromeDevTools/chrome-devtools-mcp) | DOM, console, and performance tools | Requires local Node.js and a compatible version of Chrome. Use an isolated profile for unattended diagnostics. |
| [Codebase Memory MCP](https://github.com/DeusData/codebase-memory-mcp/blob/main/server.json) | Indexing code and mapping its relationships | Local stdio via a supported npm or Python package. Point it at an authorized working copy and keep the index out of Git. |
| [Context7](https://github.com/upstash/context7) | Library documentation | Remote Streamable HTTP or local npm/stdio. Check whether your transport requires OAuth or an API key. |
| [Data Agent Kit Notebook](https://github.com/GoogleCloudPlatform/data-agent-kit-plugin) | Working with analytics notebooks | Part of Google's official Data Agent Kit. Standalone installation outside a supported client has not been verified. Cloud operations require your own Google Cloud project and credentials. Leave it disabled until you've verified how to run it in your client. |
| [Dart MCP](https://dart.dev/tools/mcp-server) | Dart and Flutter analysis, tests, and tools | Run `dart mcp-server` locally using a supported Dart SDK. Flutter operations require the Flutter SDK. |
| [Firecrawl MCP](https://github.com/firecrawl/firecrawl-mcp-server) | Searching and extracting information from web pages | Local npm/stdio or remote HTTP, as documented by Firecrawl. Full access may require an API key and available quota. |
| [Gemini API Docs MCP](https://ai.google.dev/gemini-api/docs/coding-agents#mcp-setup) | Searching Gemini documentation | Remote endpoint: `https://gemini-api-docs-mcp.dev`. This server provides documentation, not access to Gemini model generation. |
| [Ghidra Headless MCP](https://github.com/mrphrazer/ghidra-headless-mcp) | Static analysis of binaries you own or are authorized to inspect | Optional local server. Analysis requires compatible versions of Python, Ghidra, and PyGhidra; running a mock server does not verify that analysis works. |
| [Playwright MCP](https://github.com/microsoft/playwright-mcp) | Testing browser user flows | Requires local [Node.js 20+](https://github.com/microsoft/playwright-mcp/releases) and a supported browser. HTTP is also available. Prefer an isolated environment for tests. |
| [Serena](https://oraios.github.io/serena/02-usage/020_running.html) | Finding symbols and navigating code | Runs in the project's local environment over stdio or Streamable HTTP. Check Python/uv requirements and support for the project's language. |
| [Telegram Bot API MCP](https://github.com/TONresistor/telegram-mcp) | Acting on behalf of a Telegram bot | Requires local Node.js/stdio and a bot token from BotFather. Store `TELEGRAM_BOT_TOKEN` in your client's secret store. It does not connect personal accounts. Don't send test messages without an agreed recipient. |

## Connection checklist

1. Start with [Qeron Skills Setup](../setup/qeron-skills-setup/SKILL.md). Identify the client and transport: local stdio and remote HTTP aren't interchangeable.
2. Ask the user only for missing information: which servers they need, which projects or profiles they're authorizing, and whether they have credentials or available quota.
3. Connect the selected servers within the agreed scope. Start a new session, verify tool discovery, and run a harmless read-only test. If access is unavailable, state what you couldn't verify.
4. Don't enable Browse, Playwright, and Chrome DevTools together by default. Choose the one that fits the task. Don't copy tokens, browser profile settings, or absolute paths from someone else's configuration.

Shapez AI, MultiMarket, FunPay, and Telegram Account are excluded. Rune was not selected as a separate component.
