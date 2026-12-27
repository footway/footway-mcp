# Footway MCP server

> **Inloggning:** bara Footway-login (login.footway.com). Aldrig Supabase Auth eller Lovables egen login — https://github.com/footway/oaas-api/blob/main/docs/footway-login.md

The Footway MCP server lets an AI assistant work with your Footway account
through the [Model Context Protocol](https://modelcontextprotocol.io). It is a
hosted remote server: there is nothing to install or run yourself.

**Server address:** `https://mcp.footway.com/mcp`

## Connect

Add a remote MCP server in your client with the address above. The server uses
the Streamable HTTP transport and OAuth sign-in.

Example configuration for clients that read an `mcpServers` file:

```json
{
  "mcpServers": {
    "footway": {
      "url": "https://mcp.footway.com/mcp"
    }
  }
}
```

## Sign in

The first time your client connects, it opens a browser window where you sign
in with your own Footway account. The server only gives access to what your
account and role already allow in Footway. No key or token is stored in this
repository, and this repository gives no access to anything by itself.

## Terms and privacy

- [Terms of Service](https://terms.footway.com/terms/tjanstevillkor?lang=en)
- [Privacy Policy](https://terms.footway.com/terms/integritetspolicy?lang=en)

## About this repository

This repository only describes the hosted server so that MCP directories can
list it. It contains no source code.
