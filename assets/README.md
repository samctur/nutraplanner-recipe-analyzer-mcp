# Assets

NutraPlanner's mark, exactly as nutraplanner.com serves it, rasterised without redrawing. Every file keeps the whole
mark inside the icon's inscribed circle, so a circular or rounded-tile mask (Google's results page, iOS, most
directories) never clips it. Regenerate them from the main repo with
`node scripts/brand/export-connector-icons.mjs <this repo>/assets`, then redo the copies named below.

| File | Use it for |
|---|---|
| `nutraplanner-mark.svg` | Anywhere that takes an SVG (scalable; transparent) |
| `nutraplanner-mark-48.png`, `-64`, `-128`, `-256`, `-400`, `-512` | Transparent square PNGs. 48/128/512 are also served at `https://nutraplanner.com/brand/nutraplanner/mark-<size>.png` (with `mark.svg`), which `server.json`, the MCP `serverInfo.icons` and Docker's `about.icon` point at. |
| `nutraplanner-tile-512.png` | Upload forms that mask the icon into a rounded tile: Claude Connectors Directory icon, ChatGPT `logo` (copied to `chatgpt/assets/logo.png`), mcp.so, MCP Market. The transparent icon on opaque white, with the mark inside the circle. Also the Claude Code plugin's icon (`plugins/nutraplanner-recipe-analyzer/.claude-plugin/icon.png`). |
| `nutraplanner-tile-400.png` | Cline's MCP Marketplace (asks for 400 x 400) |
| `../chatgpt/assets/icon.png` | ChatGPT `composerIcon`: `nutraplanner-mark-128.png` |

Still to come: `screenshot-1.png` … `screenshot-5.png`, PNG at least 1000 px wide,
cropped to the assistant's answer, for directories that show screenshots (mcp.so, MCP Market, Glama) and the README
once public. Claude's directory asks for screenshots only for MCP Apps (interactive UI), so this server does not need
them there. Suggested shots: (1) a pasted recipe and its per-serving totals; (2) a CNF food lookup in French; (3) a
CNF 2015 → 2026 comparison; (4) line-by-line matching with `compute_cnf_recipe`.
