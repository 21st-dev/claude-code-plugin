# 21st — Claude Code plugin

One install wires up **both** the 21st MCP server and the 21st.dev Agent
Skills in Claude Code, so Claude searches, installs and publishes on 21st.dev
from the terminal or via MCP tool calls, instead of hand-writing UI.

## What's inside

- **MCP server `21st`** — the remote endpoint `https://21st.dev/api/mcp`
  (JSON-RPC over HTTP). It lists four tools: `find` (components, themes,
  templates, real landing-page sections and logos, and the code for one
  result), `show` (put options in front of the user to pick), `create` (21st
  AI drafts and editable videos), `check` (review UI code against one design
  rule set) and `more` (list and call every other tool: bookmarks, teams,
  publishing, usage). Search is
  free; component code, generation and writes are metered.
- **Skills**: the default `21st` skill (find, show, create, check, build and review UI
  in the project's own language), plus four optional packs: `21st-registry`
  (publish and manage components, themes and templates), `21st-design-sync`
  (publish the project's design tokens as a theme), `21st-video` (editable
  product videos) and `21st-ai` (generate and iterate with hosted 21st AI).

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

3. Verify with `/mcp`: you should see the `21st` server connected with
   `find`, `show`, `create`, `check` and `more`.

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
      21st/                 # default skill (same source as
        SKILL.md            # https://21st.dev/.well-known/skills/<name>/SKILL.md)
      21st-registry/        # optional packs
      21st-design-sync/
      21st-video/
      21st-ai/
```

Bundled paths in `plugin.json` use `${CLAUDE_PLUGIN_ROOT}` so they resolve
regardless of where the plugin is installed.

## Community and support

[Join the 21st community on X](https://x.com/i/chat/group_join/g2131617220790821258/8G9mRT8ILp) for setup questions and feedback.
For account or billing issues, [contact support privately](https://21st.dev/mcp/support).
Keep API keys and account details out of the group chat.
