# Listing copy

One server, one listing per directory, under one name everywhere: **NutraPlanner Recipe Analyzer** (registry
`com.nutraplanner/recipe-analyzer`). Every listing names NutraPlanner and links https://nutraplanner.com, in natural
copy with no keyword stuffing; directories reject spammy listings. The text below is written to each directory's
limits (counts include spaces). Every directory requires the text to match what the tools do, so update it with each
server version.

Shared facts:

| Field | Value |
|---|---|
| Server URL | `https://nutraplanner.com/api/public/v1/cnf/mcp` (Streamable HTTP, no authentication) |
| Documentation | https://nutraplanner.com/canadian-nutrient-file/connector |
| Privacy policy | https://nutraplanner.com/policies/privacy |
| Terms | https://nutraplanner.com/policies/tos |
| Support email | **hello@nutraplanner.com** (wherever a form asks for a support contact) |
| Support page | https://nutraplanner.com/contact (for forms that want a URL) |
| Icon | `assets/nutraplanner-tile-512.png` for upload forms that mask icons into tiles; `assets/nutraplanner-mark-512.png` (transparent) elsewhere; by URL: https://nutraplanner.com/brand/nutraplanner/mark-512.png |
| Developer / company | NutraPlanner, https://nutraplanner.com |
| Also link (where a form takes extra links) | CNF Explorer https://nutraplanner.com/canadian-nutrient-file · recipe nutrition analyzer (web) https://nutraplanner.com/resources/tools/recipe-analyzer |

**Name per directory.** None of these directories forbids a brand in the title, so every one uses the same title.

| Directory | Name field | Value |
|---|---|---|
| Official MCP Registry | `name` / `title` | `com.nutraplanner/recipe-analyzer` / `NutraPlanner Recipe Analyzer` |
| Claude Connectors Directory | Server name / slug | `NutraPlanner Recipe Analyzer` / `nutraplanner-recipe-analyzer` |
| Claude plugin + Claude Code marketplace | `displayName` / `name` | `NutraPlanner Recipe Analyzer` / `nutraplanner-recipe-analyzer` (marketplace `nutraplanner`) |
| ChatGPT | `displayName` | `NutraPlanner Recipe Analyzer` |
| Docker MCP Catalog | `about.title` / `name` | `NutraPlanner Recipe Analyzer` / `nutraplanner-recipe-analyzer` |
| Gemini CLI | `name` | `nutraplanner-recipe-analyzer` (the gallery shows the repo name) |
| Glama, awesome-remote-mcp-servers, mcp.so, MCP Market, Cline | Name | `NutraPlanner Recipe Analyzer` |
| MCP `serverInfo` (what clients see after connecting) | `name` / `title` | `nutraplanner-recipe-analyzer` / `NutraPlanner Recipe Analyzer` |

## Claude Connectors Directory (claude.ai/directory/manage → MCP connector)

- **Server name** (≤ 100): `NutraPlanner Recipe Analyzer` (28)
- **One-liner** (≤ 200): `Recipe nutrition and food lookups from Health Canada's Canadian Nutrient File 2026, by NutraPlanner. English and French, no sign-in.` (132)
- **Slug** (permanent once published): `nutraplanner-recipe-analyzer`
- **Categories** (1–5): pick the closest of the portal's list to Health, Food, Reference / Research.
- **Use cases**: nutrition per serving for a pasted recipe; look up a Canadian food's nutrients and household
  measures; what changed between CNF 2015 and 2026. **Prerequisites**: none. **Reads or writes**: reads only.
- **Authentication**: not required.
- **Support contact**: hello@nutraplanner.com. **Documentation**: https://nutraplanner.com/canadian-nutrient-file/connector.
- **Icon**: `assets/nutraplanner-tile-512.png`.
- **Data handling**: the API is our own (NutraPlanner hosts Health Canada's open data files and runs its own
  calculation). Personal health data: **no**. Sponsored content: **no**.
- **Description** (≤ 2,000), **1.1.0** (1348):

```
NutraPlanner Recipe Analyzer gives Claude Health Canada's Canadian Nutrient File (CNF) 2026, the reference food composition database for Canada, in English and French. It is built by NutraPlanner (https://nutraplanner.com), the Canadian nutrition-planning platform for dietitians.

Paste an ingredient list and ask for nutrition per serving. Claude can return quick totals, or match each ingredient to a CNF food so you see exactly what was counted. You can also look up any CNF food's nutrients per 100 g and Health Canada's household measures (1 cup, 1 tbsp, 1 medium), and see which values changed between CNF 2015 and CNF 2026.

Who it is for: dietitians, nutrition students, recipe developers and home cooks who want Canadian values rather than US data.

No sign-in, no account and no key. Requests are rate-limited. NutraPlanner does not log or keep the recipes or food names you send; to enforce limits it keeps keyed hashes of ingredient names for about a day. Setup guide and support: https://nutraplanner.com/canadian-nutrient-file/connector, hello@nutraplanner.com.

Values are estimates from published reference data: not a laboratory analysis, not a Nutrition Facts table and not medical advice. Contains information licensed under the Open Government Licence – Canada. NutraPlanner is not affiliated with or endorsed by Health Canada.
```

- **No practitioner-connector sentence** yet: a pointer to a product nobody can install from the directory reads as
  promotion under the Directory Policy. The connector page describes the practitioner path instead.
  Once the practitioner connector is itself listed, add one sentence that names that listing, for example "For saved
  recipes and meal-plan templates, NutraPlanner's practitioner connector is listed separately."

## ChatGPT plugin (platform.openai.com → Plugins)

The manifest text is in `chatgpt/plugin.json` (`displayName` "NutraPlanner Recipe Analyzer", `author.email`
hello@nutraplanner.com, `supportURL` the contact page, because the field must be an HTTPS URL), with `logo` and
`composerIcon` in `chatgpt/assets/`. Review details and test cases are in `chatgpt/REVIEW.md`. Where the portal asks
for a support email, give hello@nutraplanner.com. Rules that shaped
it: no prices, no "free trial", no upgrade prompts, no links to checkout; and OpenAI "cannot approve plugins that
primarily function as unofficial connectors to third-party services", so the title leads with NutraPlanner's own
analyzer and the text says the data is open data we host, not "unofficial".

## Official MCP Registry (`server.json`)

- `name`: `com.nutraplanner/recipe-analyzer` (proved by https://nutraplanner.com/.well-known/mcp-registry-auth)
- `title`: `NutraPlanner Recipe Analyzer`
- `description` (≤ 100): `Recipe nutrition and food lookups from Health Canada's Canadian Nutrient File 2026, by NutraPlanner.` (100)
- `websiteUrl`: the connector page; `icons`: NutraPlanner's mark, served from nutraplanner.com/brand/nutraplanner/

## awesome-remote-mcp-servers (README entry, after the Glama connector exists)

```
- [NutraPlanner Recipe Analyzer](https://nutraplanner.com/canadian-nutrient-file/connector) - `https://nutraplanner.com/api/public/v1/cnf/mcp`
  <Glama connector badge for com.nutraplanner/recipe-analyzer>
  🔓 - NutraPlanner's recipe nutrition and food lookups from Health Canada's Canadian Nutrient File 2026, EN/FR.
```

The description is 105 characters (limit 120). Copy the exact marker emoji and badge markup from the list's
CONTRIBUTING.md at the time of the PR; the account that opens the PR must have starred the repository.

## Example prompts (all directories)

1. "How many calories per serving are in this recipe? It makes 4 servings: 2 cups all-purpose flour, 1 cup milk,
   2 large eggs, 2 tbsp butter."
2. "How much sodium is in 100 g of cheddar cheese in the Canadian Nutrient File 2026?"
3. "Did the protein value for canned chickpeas change between CNF 2015 and CNF 2026?"
4. "Quelle est la teneur en fer des lentilles bouillies, selon le Fichier canadien sur les éléments nutritifs?"
5. "Match each ingredient to a CNF food and give me per-serving totals: 300 g cooked brown rice, 150 g raw broccoli,
   1 tbsp canola oil; 2 servings."

## Other directories (mcp.so, MCP Market, Cline, Glama)

- **Name**: NutraPlanner Recipe Analyzer. **Website**: https://nutraplanner.com/canadian-nutrient-file/connector.
  **Support / contact email**: hello@nutraplanner.com. **Icon**: `assets/nutraplanner-tile-400.png` for Cline (it asks
  for 400 x 400), `assets/nutraplanner-tile-512.png` elsewhere.
- **Short description** (fits 120): `NutraPlanner's recipe nutrition and food lookups from Health Canada's Canadian Nutrient File 2026, EN/FR.` (105)
- **Long description**: reuse the Claude description above.

## Link tags (where a visit came from)

Every link from a listing to a nutraplanner.com page carries tags naming the listing, so the site's analytics can
say where a visit came from. That matters most when the click comes from a desktop or mobile app, which sends no
referrer. The site counts only the values listed in `src/lib/attribution/ownLinkTags.ts` (NutraPlanner PR #900, live 2026-12-07) and
drops any other tag. Add a new listing's source there first.

Pattern: `?utm_source=<source>&utm_medium=listing&utm_campaign=recipe_analyzer`. Tag only links to pages, never the MCP
server URL, the privacy policy, the terms or the contact address.

| Listing | `utm_source` | Link to tag | Status |
|---|---|---|---|
| Claude Connectors Directory | `claude_directory` | Documentation: `https://nutraplanner.com/canadian-nutrient-file/connector?utm_source=claude_directory&utm_medium=listing&utm_campaign=recipe_analyzer` | Tagged edit submitted 2026-12-07 after #900 went live; in Anthropic's review, untagged listing stays live meanwhile |
| ChatGPT app | `chatgpt_directory` | `chatgpt/plugin.json` website | In review 2026-12-07; tag in the next version |
| Claude plugin bundle | `claude_directory` | `.claude-plugin/plugin.json` homepage, documentationUrl | Publish requested 2026-12-07; tag in the next version |
| Official MCP Registry | `mcp_registry` | `server.json` websiteUrl | Next registry version |
| GitHub README (this repo) | `github` | Every nutraplanner.com page link | Done (4b1b085) |
| Glama | `glama` | Website field | When claimed |
| Docker MCP Catalog | `docker_mcp_catalog` | Entry's homepage | Next PR to docker/mcp-registry |
| Gemini CLI extensions | `gemini_extensions` | — (the manifest has no website field) | n/a |

The connector's own answers are tagged by the server, not here: `utm_source` is `claude_connector`, `chatgpt_app` or
`cnf_connector` (any other client), with `utm_medium=ai_answer`, `utm_campaign=recipe_analyzer` and the tool as
`utm_content`.
