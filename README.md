# LogLens

A smart, dark-mode log & JSON formatter. Paste messy log output on the left;
LogLens figures out what it is and renders a clean, syntax-highlighted result on
the right. **One file, zero dependencies, no build step, works offline** — open
`index.html` in a browser or drop it on any static host.

## What it auto-detects

The core is a parser cascade (`parseLogInput`) — it tries each strategy in order
and stops at the first that works:

1. **Buried JSON** — strips log prefixes/levels and extracts the JSON.
   `2023-10-27T10:00:00Z [INFO] User updated: {"userId":123,...}` → just the JSON.
   Uses a brace-balanced scan so a `[INFO]` bracket doesn't confuse extraction.
2. **Escaped JSON** — un-escapes `\"` (and `\n`, `\t`, `\\`, …) then formats.
   `{\"level\":\"error\"}` → clean JSON.
3. **Base64** — detects and decodes; if the decoded text is itself JSON or
   key/value, it re-parses it (`Base64 → JSON`).
4. **Key=Value** — turns `request_id=abc status=500 path=/api` into a table
   (copies as a Markdown table). Handles quoted values with spaces.
5. **Plain text** — falls back to cleaned-up text.

## Features

- Side-by-side panes, strict dark mode
- Live formatting as you type + a detection badge showing what was found
- Custom dependency-free JSON syntax highlighting
- **Copy** button with a checkmark draw animation (copies Markdown for tables)
- Sample buttons for each input type, wrap toggle, in/out/line stats

## Deploy

It's a static file. Any of:

- **Vercel/Netlify**: drop the folder in, no config.
- **GitHub Pages**: push and enable Pages.
- Or just double-click `index.html`.
