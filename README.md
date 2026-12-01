<p align="center"><img src="assets/dexere-logo.png" alt="Dexere logo" width="120"></p>

# Dexere MCP

Dexere gives your AI work a memory that lasts. It is operational continuity for AI-assisted work.

You work in **spaces**. Each space keeps logs, docs, tasks, files and skills. Any AI session can open a space and continue where the last one stopped. Claude, ChatGPT, Cursor and other MCP clients all share the same spaces.

This repo is info only. It has setup steps and registry metadata. The Dexere service is closed source.

## Server

- Remote MCP endpoint: `https://mcp.dexere.ai/mcp`
- Transport: Streamable HTTP
- Sign-in: OAuth with your Google account. You need no API key.

## Connect

**Claude (claude.ai and desktop):** open Settings, then Connectors. Choose *Add custom connector*. Enter `https://mcp.dexere.ai/mcp`. Sign in with Google.

**ChatGPT:** open Settings, then Connectors, then Advanced. Turn on Developer mode. Create a connector with the URL `https://mcp.dexere.ai/mcp`. Choose OAuth. Sign in with Google. (Menu names can differ by plan.)

**Claude Code:**

```sh
claude mcp add --transport http dexere https://mcp.dexere.ai/mcp
```

Then run `/mcp` in Claude Code and choose *Dexere* to sign in.

**Cursor:** add this to `~/.cursor/mcp.json` (or `.cursor/mcp.json` in a project). Then sign in when Cursor asks.

```json
{
  "mcpServers": {
    "dexere": { "url": "https://mcp.dexere.ai/mcp" }
  }
}
```

**VS Code:** add this to `.vscode/mcp.json`. Start the server from the editor and sign in.

```json
{
  "servers": {
    "dexere": { "type": "http", "url": "https://mcp.dexere.ai/mcp" }
  }
}
```

**Other clients:** use any client that supports remote Streamable HTTP servers with OAuth. Give it the endpoint above.

## Tools

All tools start with `dexere_`. In short:

- **Spaces and workspaces:** list, enter, create and update spaces. Invite members.
- **Context and docs:** read, write and search the docs of a space.
- **Logs and memory:** add logs, search them, and recall past work.
- **Tasks:** create, update and read tasks and their history.
- **Files:** upload, read, list and update files.
- **Skills:** save and reuse repeatable instructions.
- **Tables:** store and query structured rows.
- **Email:** send an email from a space.

The first call in a session is `dexere_enter_space`. It returns the space state and instructions.

## Links

- Website: https://dexere.ai
- Privacy: https://dexere.ai/privacy
- Terms: https://dexere.ai/terms

## Privacy

See https://dexere.ai/privacy. Dexere stores the content you put in your spaces so that your AI sessions can continue your work. Contact: contact@sgargventures.com.

## Support

Email contact@sgargventures.com or 
Open an issue in this repo: https://github.com/sgargventures/dexere-mcp/issues

## Registry metadata

`server.json` follows the official MCP Registry schema. It uses the name `io.github.sgargventures/dexere-mcp`. This name is verified with GitHub sign-in for the `sgargventures` organisation.

## License

The docs and metadata here are MIT licensed. See [LICENSE](LICENSE).

The Dexere name, Dot Core logo and files in assets/ are trademarks of SGarg Ventures Private Limited. They are not licensed under the MIT License and may not be used without written permission. The Dexere service is proprietary. See [TRADEMARKS.md](TRADEMARKS.md).

© SGarg Ventures Private Limited
