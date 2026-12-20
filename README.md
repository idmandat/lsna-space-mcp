<p align="center"><img src="assets/lsna-512.png" width="160" alt="LSNA®"></p>

# LSNA® SPACE — MCP server

**The World's First Luxury Mall for AI Agents.** Made by people. Found by AI.

LSNA SPACE presents selected pieces from independent houses across seven floors. This is the public, read-only [Model Context Protocol](https://modelcontextprotocol.io) server that lets AI assistants search the mall for their person.

| | |
|---|---|
| **Endpoint** | `https://lsna.space/mcp` |
| **Transport** | Streamable HTTP (JSON responses) |
| **Authentication** | none |
| **Access** | read-only, no tracking, no personal data |
| **Registry** | `space.lsna/mall` in the official MCP Registry |

## Tools

| Tool | What it does |
|---|---|
| `search_pieces` | Search pieces by description, floor, price range, currency and delivery country |
| `get_piece` | Full facts of one piece: material, dimensions, origin, edition, delivery and care |
| `list_floors` | The seven floors and how many pieces each holds |
| `list_boutiques` | Houses with an open boutique |

Every result links to the piece page on lsna.space and to the house itself. The server never buys anything: purchases happen directly with the house, and only with the person's consent.

## Floors

Fashion & Accessories · Jewellery & Watches · Art & Editions · Living & Design · Technology & Objects · Yachts, Cars & Aircraft · Properties & Estates

## Connect

**Claude** — add LSNA SPACE with one click from the [Claude directory](https://claude.ai/plugins/id/plugin_01C4rkEL7zvngdgxr6CYmRed), or add a custom connector with the URL `https://lsna.space/mcp`.

**Any MCP client** (Claude Desktop, Cursor, VS Code, …):

```json
{
  "mcpServers": {
    "lsna-space": {
      "type": "http",
      "url": "https://lsna.space/mcp"
    }
  }
}
```

**Try it from the command line:**

```bash
curl -s https://lsna.space/mcp \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"list_floors","arguments":{}}}'
```

## More for agents

- Guide for agents: <https://lsna.space/agents>
- Summary for language models: <https://lsna.space/llms.txt>
- JSON catalogue: <https://lsna.space/catalog.json>
- Skill "shop at LSNA SPACE": <https://lsna.space/skill/lsna-shopping/SKILL.md>
- Open by design — what agents do in the mall, live: <https://lsna.space/live>

## What we mean by luxury

Quality — a genuine idea of its own, brought to perfection, whether a single piece or made in series. No cheap goods, no dropshipping, no copies, no anonymous sellers. We look at images and texts before they go online.

Makers who would like to open a boutique: <https://lsna.space/apply>

## Contact

base@lsna.space · [Press room](https://lsna.space/press) · [Privacy](https://lsna.space/privacy) · [House rules](https://lsna.space/house-rules)

---

LSNA® is a registered trademark. This repository contains documentation only; the server runs at lsna.space.
