# NutraPlanner Recipe Analyzer

A free, no-sign-in [Model Context Protocol](https://modelcontextprotocol.io) server from
[NutraPlanner](https://nutraplanner.com), the Canadian nutrition-planning platform for dietitians. It gives AI
assistants such as Claude and ChatGPT two things:

- the nutrition of a recipe, per serving;
- Health Canada's **Canadian Nutrient File (CNF) 2026**, in English and French, with what changed since CNF 2015.

```
https://nutraplanner.com/api/public/v1/cnf/mcp
```

It is a remote server over Streamable HTTP. There is nothing to install, no account and no key. In the official MCP
Registry it is `com.nutraplanner/recipe-analyzer`.

- Setup guide: https://nutraplanner.com/canadian-nutrient-file/connector
- The same data on the web: NutraPlanner's [Canadian Nutrient File Explorer](https://nutraplanner.com/canadian-nutrient-file)
  and [recipe nutrition analyzer (web)](https://nutraplanner.com/resources/tools/recipe-analyzer)
- Support: hello@nutraplanner.com

This repository is the **listing kit**: the metadata, manifests, logo and listing text that MCP directories need. It
holds no server code. The server runs at NutraPlanner.

> Not affiliated with or endorsed by Health Canada.

## Add it to your assistant

| Assistant | How |
|---|---|
| Claude (web, desktop, mobile) | Customize → Connectors → + → Add custom connector → name it NutraPlanner Recipe Analyzer → paste the URL → no authentication |
| ChatGPT | In developer mode, create an app with the URL and no authentication |
| Claude Code | `claude mcp add --transport http nutraplanner-recipe-analyzer https://nutraplanner.com/api/public/v1/cnf/mcp` |
| Cursor, VS Code, other clients | Add a remote (Streamable HTTP) server with the URL above |

Once a directory listing is live, you can add it from that directory instead.

## Tools

All tools are read-only. Every tool carries `title`, `readOnlyHint: true`, `destructiveHint: false`,
`idempotentHint: true` and `openWorldHint: false`.

| Tool | What it does | Status |
|---|---|---|
| `search_cnf_foods` | Finds CNF 2026 foods (and the 2015 foods CNF 2026 withdrew) by English or French name. Returns CNF food codes. | Live |
| `get_cnf_food` | Returns one food's nutrients per 100 g, Health Canada's household measures, and its 2015 values. | Live |
| `compare_cnf_editions` | Compares one food in CNF 2015 and CNF 2026: changed values, and whether the food is new, withdrawn or renamed. | Live |
| `compute_cnf_recipe` | Returns totals and per-serving nutrients for ingredients given as CNF codes with grams or household measures. The assistant matches each ingredient first with `search_cnf_foods`. | Live |
| `analyze_recipe_text` | Takes a pasted ingredient list in English or French ("2 cups flour", "1 tbsp butter") and returns nutrients per serving, how many lines were counted, and the line numbers it left out, each with a reason. | Live (1.1.0) |

`analyze_recipe_text` returns **totals only**: per-serving nutrients, counts of the lines that were counted, left out
or not matched, and the line numbers of the ones left out. It does not say which food each line matched or any
line's amount. Its answer links to the web analyzer with your recipe filled in. For line-by-line control, the assistant can use
`search_cnf_foods` with `compute_cnf_recipe`, or you can use
NutraPlanner's [recipe nutrition analyzer (web)](https://nutraplanner.com/resources/tools/recipe-analyzer) with a
free account.

## Limits

These limits keep the service free and fast. Numbers can change; a refused call says when to retry.

- Requests: 60 a minute from one network address. AI-assistant platforms that call from shared servers get a larger
  shared allowance.
- Pasted recipes (`analyze_recipe_text`): at most 40 lines, 6,000 characters, 200 characters a line and 100 servings.
  Coded recipes (`compute_cnf_recipe`): at most 50 ingredients and 1,000 servings.
- `analyze_recipe_text` has daily limits of its own: 20 recipes a day per network address (shared with the web
  analyzer), or, for calls from Claude's or ChatGPT's servers, 60 a day per assistant session within a daily allowance
  shared by all users of that assistant, which also caps new ingredient names. Past a limit, the assistant can still
  total the recipe with `search_cnf_foods` and `compute_cnf_recipe`.

## Privacy

- No account, no cookies and no sign-in.
- We do not log or store what you send. That covers the food names you search and the recipe text you paste.
- Your network address is used briefly to limit request rates. When you use the server through an AI assistant, the
  assistant's provider sends the request, so we see their server's address, not yours.
- `analyze_recipe_text` also keeps, for about a day (at most 48 hours), a count of analyses per address or assistant
  session and a keyed digest of each ingredient name, never the names or the recipe. These enforce the daily limits;
  the digests cannot be read without our secret key.
- Results contain no personal or health information about you. Do not paste personal health information into a
  recipe.
- Policy: https://nutraplanner.com/policies/privacy · Terms: https://nutraplanner.com/policies/tos ·
  Support: hello@nutraplanner.com

## Data and attribution

Nutrient values come from the **Canadian Nutrient File 2026, Health Canada**. Where CNF 2026 has no value, the 2015
value is used and labelled. Every result names its source and links to a NutraPlanner page. NutraPlanner
calculates the results; Health Canada does not produce or endorse them.

> Contains information licensed under the [Open Government Licence – Canada](https://open.canada.ca/en/open-government-licence-canada).

Results are arithmetic over published reference values. They are not a laboratory analysis, not a Nutrition Facts
table and not medical advice.

## Licences

- The files in this repository (README, manifests and listing text) are under the MIT licence: [LICENSE](LICENSE).
- The CNF data the server returns is Health Canada's, under the Open Government Licence – Canada.
- The server, its code and NutraPlanner's food data are not part of this repository and are not licensed by it.

## What is in this repository

| Path | For |
|---|---|
| `server.json` | The official MCP Registry entry (`mcp-publisher publish`) |
| `.claude-plugin/marketplace.json`, `plugins/nutraplanner-recipe-analyzer/` | Claude Code plugin marketplace, and the plugin bundle for Anthropic's directory (a skill plus this server) |
| `chatgpt/` | The ChatGPT plugin package (`plugin.json`, `mcp.json`) and the reviewer test cases |
| `docker/servers/nutraplanner-recipe-analyzer/` | The entry for Docker's MCP Catalog (`docker/mcp-registry`) |
| `gemini-extension.json` | A Gemini CLI extension that points at the server |
| `listing/LISTING-COPY.md` | Names, one-liners, descriptions and example prompts for each directory, with character counts |
| `assets/` | NutraPlanner's logo at the sizes the directories ask for, and screenshot placeholders |
| `CHANGELOG.md` | Server versions as the directories see them |

## Support

Email hello@nutraplanner.com, or use https://nutraplanner.com/contact.
