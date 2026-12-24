# Korean Law Search for Gemini CLI

Find Korean statutes, ordinances and court decisions, then check the relevant passages against the public source. This extension connects to the [Korean Law MCP](https://github.com/chrisryugj/korean-law-mcp) server.

## Install

```sh
gemini extensions install https://github.com/chrisryugj/korean-law-gemini
```

Restart Gemini CLI and run `/mcp` to check the connection. Review each tool request before approving it.

## Try a lookup

Ask Gemini to search for `지방자치법` using `search_law`, retrieve Article 1 with `get_law_text`, and provide its effective date and a source link. Check the text and the applicable version at the [National Law Information Center](https://www.law.go.kr/). The service provides public legal information. Consult a qualified professional for individual legal advice.

## Remote processing

The extension uses the read-only, statically declared tool set at `https://mcp.gomdori.app/law/openai`. The final path segment identifies the server's tool profile. No OpenAI account or user API key is required. The server may query public legal databases. Use public terms and document identifiers only. Omit personal information, credentials and confidential case facts. Request only the records you need and honor retry delays.

[Privacy](https://pubax.org/law/privacy/) · [Terms](https://pubax.org/law/terms/)

Remove the extension with `gemini extensions uninstall korean-law-search`.
