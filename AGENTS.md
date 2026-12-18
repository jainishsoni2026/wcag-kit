# AGENTS.md

## What this is
`wcag-kit`: a Model Context Protocol (MCP) server, published on npm, that gives AI editors WCAG 2.1 and 2.2 knowledge. Tools: `list_patterns`, `get_pattern`, `check_component`, `suggest_fix`.

## Layout
- `src/` TypeScript source (entry `src/index.ts`). `dist/` is the build output (gitignored, published to npm).
- `package.json` defines the `wcag-kit` binary and `engines.node >= 18`.

## Commands
```bash
npm ci
npm run build      # tsc
npm start          # runs dist/index.js over stdio
npm run dev        # ts-node src/index.ts
```
Editor config (Cursor, Claude Desktop): `{"mcpServers":{"wcag-kit":{"command":"npx","args":["-y","wcag-kit"]}}}`

## Rules
- No environment variables or secrets are needed. Do not add any.
- Patterns come from wcaginpractice.com. Keep fixes accurate to WCAG; cite the success criterion.
- Bump `version` in `package.json` for any published change. Do not publish without the owner's go-ahead.
- Related repos: `wcaginpractice` (site), `wcag-in-practice-skill` (Claude skill).
