# TubeAgentKit

Open-source SDKs, agent tools and automation integrations for getting YouTube transcripts into software. Everything here calls the [GetYouTubeTranscript](https://getyoutubetranscript.com) API, which returns a video's transcript (with optional timestamps), plus search, channel and playlist listings, over plain HTTPS. API reference: [getyoutubetranscript.com/docs](https://getyoutubetranscript.com/docs), OpenAPI spec: [getyoutubetranscript.com/openapi.json](https://getyoutubetranscript.com/openapi.json).

## Which tool do you need?

- **A few transcripts from your own machine:** the free open-source library [jdepoix/youtube-transcript-api](https://github.com/jdepoix/youtube-transcript-api) works well. Libraries like it fetch directly from YouTube, and developers commonly report requests being blocked once code runs from cloud or datacenter IPs.
- **A server, serverless function or agent that needs transcripts reliably:** a hosted API is the usual answer. The packages below wrap ours.
- **An AI assistant (Claude, ChatGPT, Cursor, VS Code):** use the MCP server or the agent skill.
- **Comparing every option, ours and others:** see [awesome-youtube-transcripts](https://github.com/tubeagentkit/awesome-youtube-transcripts), a curated list of libraries, hosted APIs, MCP servers, speech-to-text tools and apps.

## Packages and integrations

| Use it from | Repo | Install |
|---|---|---|
| Python | [youtube-transcript-api-python](https://github.com/tubeagentkit/youtube-transcript-api-python) | `pip install getyoutubetranscript` |
| JavaScript / TypeScript | [youtube-transcript-api-node](https://github.com/tubeagentkit/youtube-transcript-api-node) | `npm install @tubeagentkit/getyoutubetranscript` |
| Go | [getyoutubetranscript-go](https://github.com/pushkarsingh32/getyoutubetranscript-go) | `go get github.com/pushkarsingh32/getyoutubetranscript-go` |
| Any language (REST, OpenAPI, curl examples) | [youtube-transcript-api](https://github.com/tubeagentkit/youtube-transcript-api) | none, HTTP |
| MCP clients (remote server) | [youtube-mcp](https://github.com/tubeagentkit/youtube-mcp) | `https://getyoutubetranscript.com/api/mcp` |
| Agent skill (Claude Code, Codex and others) | [youtube-transcript-skills](https://github.com/tubeagentkit/youtube-transcript-skills) | `npx skills add tubeagentkit/youtube-transcript-skills --skill youtube-transcript` |
| Cursor | [youtube-transcript-cursor-plugin](https://github.com/tubeagentkit/youtube-transcript-cursor-plugin) | plugin bundle |
| Vercel AI SDK | [ai-sdk-getyoutubetranscript](https://github.com/tubeagentkit/ai-sdk-getyoutubetranscript) | `npm install @tubeagentkit/ai-sdk` |
| LangChain (Python) | [langchain-getyoutubetranscript](https://github.com/tubeagentkit/langchain-getyoutubetranscript) | `pip install langchain-getyoutubetranscript` |
| LangChain (JavaScript) | [langchain-getyoutubetranscript-js](https://github.com/tubeagentkit/langchain-getyoutubetranscript-js) | `npm install @tubeagentkit/langchain-getyoutubetranscript` |
| LlamaIndex | [llama-index-readers-getyoutubetranscript](https://github.com/tubeagentkit/llama-index-readers-getyoutubetranscript) | `pip install llama-index-readers-getyoutubetranscript` |
| Haystack | [getyoutubetranscript-haystack](https://github.com/tubeagentkit/getyoutubetranscript-haystack) | `pip install getyoutubetranscript-haystack` |
| CrewAI | [crewai-getyoutubetranscript](https://github.com/tubeagentkit/crewai-getyoutubetranscript) | `pip install crewai-getyoutubetranscript` |
| `llm` CLI | [llm-getyoutubetranscript](https://github.com/tubeagentkit/llm-getyoutubetranscript) | `llm install llm-getyoutubetranscript` |
| Terminal | [youtube-transcript-cli](https://github.com/tubeagentkit/youtube-transcript-cli) | `npm install -g @tubeagentkit/cli` |
| Whole channels and playlists (one file per video) | [youtube-channel-transcript-downloader](https://github.com/tubeagentkit/youtube-channel-transcript-downloader) | `pip install youtube-channel-transcripts` |
| Claude Code plugin | [getyoutubetranscript-claude-plugin](https://github.com/tubeagentkit/getyoutubetranscript-claude-plugin) | `/plugin install getyoutubetranscript --marketplace tubeagentkit/getyoutubetranscript-claude-plugin` |
| Hermes Agent | [youtube-transcript-hermes-plugin](https://github.com/tubeagentkit/youtube-transcript-hermes-plugin) | `hermes plugins install tubeagentkit/youtube-transcript-hermes-plugin --no-enable` |
| VS Code, Cursor and Windsurf (editor extension) | [getyoutubetranscript-vscode](https://github.com/tubeagentkit/getyoutubetranscript-vscode) | editor extension |
| Obsidian | [youtube-transcript-obsidian](https://github.com/tubeagentkit/youtube-transcript-obsidian) | community plugin |
| Joplin | [youtube-transcript-joplin](https://github.com/tubeagentkit/youtube-transcript-joplin) | `joplin-plugin-getyoutubetranscript` |
| Node-RED | [node-red-contrib-getyoutubetranscript](https://github.com/tubeagentkit/node-red-contrib-getyoutubetranscript) | `npm install node-red-contrib-getyoutubetranscript` |
| n8n | [n8n-nodes-getyoutubetranscript](https://github.com/tubeagentkit/n8n-nodes-getyoutubetranscript) | `n8n-nodes-getyoutubetranscript` (community node) |
| Activepieces | [activepieces-piece-getyoutubetranscript](https://github.com/tubeagentkit/activepieces-piece-getyoutubetranscript) | `@tubeagentkit/piece-getyoutubetranscript` |
| Dify | [dify-plugin-getyoutubetranscript](https://github.com/tubeagentkit/dify-plugin-getyoutubetranscript) | plugin package |
| Zapier | [zapier-getyoutubetranscript](https://github.com/tubeagentkit/zapier-getyoutubetranscript) | app source |
| Make | [make-getyoutubetranscript](https://github.com/tubeagentkit/make-getyoutubetranscript) | app source |
| Apify | [apify-youtube-transcript-api](https://github.com/tubeagentkit/apify-youtube-transcript-api) | Actor source |
| Browser (Tampermonkey, Violentmonkey) | [youtube-transcript-userscript](https://github.com/tubeagentkit/youtube-transcript-userscript) | install the `.user.js` |

## Common questions

**What is GetYouTubeTranscript?**
GetYouTubeTranscript is a web tool, Chrome extension, REST API and MCP server that returns the transcript of a YouTube video as text, with timestamps if you want them.

**Is the API a separate plan?**
No. Every GetYouTubeTranscript plan includes the REST API and the MCP server, and the free credits work there too. Bigger plans add credits and higher rate limits. Current plans: [pricing page](https://getyoutubetranscript.com/pricing?utm_source=github&utm_medium=readme&utm_campaign=org-profile).

**Can it transcribe a YouTube video without captions?**
Yes. When a video has no captions, GetYouTubeTranscript can make an AI transcript from the audio. In the API that is `mode=auto`. Live streams have to end first.

## About

These repositories are maintained by the team behind GetYouTubeTranscript and are MIT licensed. Issues and pull requests are welcome on any of them.
