# 21st — Claude Code plugin

One install wires up **both** the 21st MCP server and the 21st.dev Agent
Skills in Claude Code, so Claude searches, installs and publishes on 21st.dev
from the terminal or via MCP tool calls, instead of hand-writing UI.

## What's inside

- **MCP server `21st`** — the remote endpoint `https://21st.dev/api/mcp`
  (JSON-RPC over HTTP), exposing 21 tools: `search`, `get_component`,
  `get_theme`, bookmarks + bookmark lists, teams, `get_usage`, `generate`, and
  edit/delete for components/themes/templates. Metadata search is free;
  component code, generation and writes are metered.
- **Skills**: nine focused Agent Skills that teach the `21st` CLI
  (`npx @21st-dev/cli`), auto-activating when the project has a
  `components.json`: `21st-cli-use` (search / install), `21st-ai` (generate,
  iterate on, and grab code from 21st AI drafts), `21st-registry` (publish &
  manage components/themes/templates), and `21st-design-sync` (publish the
  project's design tokens as a theme), plus project-aware Build, Explore, and
  Review workflows, and `21st-video` for editable product videos through the
  server's video tools.

## Install

1. Add this marketplace and install the plugin from inside Claude Code:

   ```
   /plugin marketplace add 21st-dev/claude-code-plugin
   /plugin install 21st@21st
   ```

   (`21st@21st` = plugin `21st` from marketplace `21st`. Replace
   `21st-dev/claude-code-plugin` with the actual `<org>/<repo>` that hosts this
   directory, or a local path / git URL.)

2. Restart Claude Code (or reload), run `/mcp`, pick `plugin:21st:21st`,
   choose Authenticate and sign in to 21st in the browser.

3. Verify with `/mcp`: you should see the `21st` server connected with its
   full tool list (`search`, `get_component`, `get_theme`, bookmarks, teams,
   `generate` and the rest).

## Auth

The plugin signs in with OAuth: `/mcp`, then Authenticate, opens 21st in the
browser, and no API key is stored in your config. If tool calls report "Not
authenticated", run `/mcp` and authenticate again.

Earlier versions of this plugin sent `API_KEY_21ST` as an `x-api-key` header.
That header is gone, so after updating you sign in once through `/mcp`. For CI
or a machine without a browser, skip the plugin and register the server with a
key instead:

```bash
claude mcp add --scope user --transport http 21st https://21st.dev/api/mcp --header "x-api-key: $API_KEY_21ST"
```

## Layout

```
.claude-plugin/
  marketplace.json          # marketplace listing this plugin
plugins/
  21st/
    .claude-plugin/
      plugin.json           # skills + mcpServers (via ${CLAUDE_PLUGIN_ROOT})
    .mcp.json               # remote 21st MCP (OAuth sign-in via /mcp)
    skills/
      21st-cli-use/
        SKILL.md            # bundled Agent Skills (same source as
      21st-ai/              # https://21st.dev/api/skills/<name>)
        SKILL.md
      21st-registry/
        SKILL.md
      21st-design-sync/
        SKILL.md
```

Bundled paths in `plugin.json` use `${CLAUDE_PLUGIN_ROOT}` so they resolve
regardless of where the plugin is installed.
