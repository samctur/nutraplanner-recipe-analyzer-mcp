# Changelog

Versions of the server as the directories see them (`server.json` `version`, the MCP `serverInfo.version`). Each
directory release follows a deployed server; this repository holds no server code.

## Unreleased

- README and the Claude Code plugin README describe `analyze_recipe_text` as live, with its real limits and the
  privacy wording on nutraplanner.com (about a day, at most 48 hours; keyed digests).

## 1.1.0 (live 2026-11-29, app PR #820)

- New tool `analyze_recipe_text`: a pasted ingredient list in, nutrients per serving out, with counts of the lines
  that were counted, left out or not matched (by line number). Totals only; never the food a line matched.
- `initialize` issues a signed `Mcp-Session-Id`. Callers from Claude's shared servers are counted per session, within
  a daily allowance shared by all Claude users that also caps new ingredient names.
- OpenAI's ChatGPT ranges get the same treatment once app PR #822 is deployed; until then ChatGPT calls count as
  ordinary addresses (20 recipe analyses a day each).

## 1.0.1 (2026-11-19)

- The server is named for NutraPlanner: `serverInfo` name `nutraplanner-recipe-analyzer`, title "NutraPlanner Recipe
  Analyzer", NutraPlanner's mark as `icons`, and the connector page as `websiteUrl`. Registry entry
  `com.nutraplanner/recipe-analyzer`. Same URL and the same four tools.

## 1.0.0 (live since 2026-11-19)

- `search_cnf_foods`, `get_cnf_food`, `compare_cnf_editions`, `compute_cnf_recipe` over Health Canada's Canadian
  Nutrient File 2026 and 2015.
- Streamable HTTP, stateless JSON responses, MCP protocol versions 2025-11-25 and 2025-06-18. No sign-in.
