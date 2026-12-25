<p align="center">
  <a href="https://21st.dev"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/serafimcloud/21st/main/.github/assets/logo-dark.svg"><img src="https://raw.githubusercontent.com/serafimcloud/21st/main/.github/assets/logo-light.svg" height="32" alt="21st"></picture></a>
</p>

<p align="center">
  <a href="https://21st.dev"><img src="https://raw.githubusercontent.com/serafimcloud/21st/main/.github/assets/marks.png" width="152" alt=""></a>
</p>

<h1 align="center">21st for Claude Code</h1>

<p align="center"><strong>Give your agent taste</strong></p>

<p align="center">
  Claude finds real interfaces with their code, shows you options
  and checks the UI it wrote.
</p>

<p align="center">
  <a href="https://21st.dev">Open 21st</a> ·
  <a href="https://21st.dev/docs">Docs</a> ·
  <a href="https://x.com/i/chat/group_join/g2131617220790821258/8G9mRT8ILp">Community on X</a> ·
  <a href="https://21st.dev/mcp/support">Support</a>
</p>

<p>
  <a href="https://21st.dev/docs/inspiration">
    <picture>
      <source media="(max-width: 600px)" srcset="https://raw.githubusercontent.com/serafimcloud/21st/main/.github/assets/inspiration-phone.webp">
      <img src="https://raw.githubusercontent.com/serafimcloud/21st/main/.github/assets/inspiration.webp" width="100%" alt="Searching 21st for the moment “Send invitations”. One result is picked and saved to Personal Taste.">
    </picture>
  </a>
</p>

One install adds **both** the 21st MCP server and the 21st skills to Claude Code,
so Claude searches, installs and publishes on 21st instead of writing UI from
nothing.

## Install

1. Add this marketplace and install the plugin from inside Claude Code:

   ```
   /plugin marketplace add 21st-dev/claude-code-plugin
   /plugin install 21st@21st
   ```

   (`21st@21st` = plugin `21st` from marketplace `21st`. A fork,
   a local path or a git URL works in place of `21st-dev/claude-code-plugin`.)

2. Restart Claude Code (or reload), run `/mcp`, pick `plugin:21st:21st`,
   choose Authenticate and sign in to 21st in the browser.

3. Verify with `/mcp`: you should see the `21st` server connected with
   `find`, `show`, `create`, `check` and `more`.

## What's inside

- **MCP server `21st`**: the remote endpoint `https://21st.dev/api/mcp`
  (JSON-RPC over HTTP). Its main tools are `find` (components, themes,
  templates, real landing-page sections and logos, and the code for one
  result), `show` (put options in front of the user to pick), `create` (put
  screens Claude drew on a canvas you open and comment on, or start a video),
  `check` (review UI code against one design rule set) and `more` (list and
  call every other tool: bookmarks, teams, publishing, videos, usage). Search
  and canvases are free; component code has a daily limit on the free plan.
- **Skills**: the default `21st` skill (find, show, draw on canvases, check, build and
  review UI in the project's own language), plus three more: `21st-registry`
  (publish and manage components, themes and templates), `21st-design-sync`
  (publish the project's design tokens as a theme) and `21st-video` (editable
  product videos).

Taste, and canvases drawn from files on your computer, come from the 21st CLI,
not from this plugin: `npx -y @21st-dev/cli@latest setup`. Setup connects your
coding agents with its own copy of this plugin and turns this one off, so tools
are never listed twice.

<p>
  <a href="https://21st.dev/docs/connect">
    <picture>
      <source media="(max-width: 600px)" srcset="https://raw.githubusercontent.com/serafimcloud/21st/main/.github/assets/terminal-phone.webp">
      <img src="https://raw.githubusercontent.com/serafimcloud/21st/main/.github/assets/terminal.webp" width="100%" alt="Claude Code recalls the project's Taste and publishes two pricing directions to a 21st canvas.">
    </picture>
  </a>
</p>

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
```

Bundled paths in `plugin.json` use `${CLAUDE_PLUGIN_ROOT}` so they resolve
regardless of where the plugin is installed.

## Community and support

[Join the 21st community on X](https://x.com/i/chat/group_join/g2131617220790821258/8G9mRT8ILp) for setup questions and feedback.
For account or billing issues, [contact support privately](https://21st.dev/mcp/support).
Keep API keys and account details out of the group chat.
