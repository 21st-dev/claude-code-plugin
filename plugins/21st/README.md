# 21st

**Give your agent taste.**

Find real UI and build with it, without leaving Claude. Ask for a pricing
section, a sign-in form or a dark theme: Claude searches 21st, shows you a few
options with previews, and adds the one you pick to your project in its own
style.

## Install

```
/plugin install 21st --marketplace 21st-dev/claude-code-plugin
```

Then run `/mcp`, choose `21st` and sign in.

## Try

- "Find a pricing section on 21st and add it to this page"
- "Show me three hero sections for a fintech landing page"
- "Check the UI files I just changed"

## What it contains

- One MCP server, `https://21st.dev/api/mcp`. You sign in to 21st in the
  browser with OAuth. The plugin stores no key.
- Four skills: `21st` (find, show, draw and check UI), `21st-registry` (publish
  your components), `21st-design-sync` (publish your design tokens as a theme)
  and `21st-video` (make a product video).
- No hooks and no code that runs on its own.

## What it sends

Claude sends 21st your search words, the ids of results you open, and the text
of the UI files you ask it to check. Publishing and videos send what you choose
to publish or upload. Canvases need the 21st CLI, which installs only after you
say yes.

Searching is free. Fetching component code has a daily limit on the free plan.

[Support](https://21st.dev/mcp/support) · [Privacy](https://21st.dev/privacy) ·
[Terms](https://21st.dev/terms)
