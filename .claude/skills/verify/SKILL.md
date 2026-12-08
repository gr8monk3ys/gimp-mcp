---
name: verify
description: Starts the GIMP MCP server over stdio without GIMP and checks that it initializes and lists its 79 tools; says what a full check against a running GIMP 3.2 needs.
---

# Verify the MCP server

The server (`gimp_mcp_server.py`) starts without GIMP; only tool calls need
the plugin's socket on `localhost:9877`.

1. Install: `uv sync --frozen`

2. Handshake and list tools (the server exits when stdin closes):

   ```bash
   (printf '%s\n' \
     '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2025-03-26","capabilities":{},"clientInfo":{"name":"verify","version":"0"}}}' \
     '{"jsonrpc":"2.0","method":"notifications/initialized"}' \
     '{"jsonrpc":"2.0","id":2,"method":"tools/list"}'; sleep 3) \
     | uv run --frozen gimp_mcp_server.py 2>/dev/null \
     | grep -o '"inputSchema"' | wc -l
   ```

3. Expected: `79` (one per `@mcp.tool`; update this number when you add or
   remove a tool). `0` means the server failed to start: rerun without
   `2>/dev/null` and read the traceback.

## With GIMP (needs a desktop session with GIMP 3.2)

Not runnable headless. Install `gimp-mcp-plugin.py` as `CLAUDE.md` describes,
start **Tools > MCP > Start MCP Server** in GIMP, open any image, then:

```bash
python3 tests/test_add_text_metadata.py   # exits 0 on pass
```
