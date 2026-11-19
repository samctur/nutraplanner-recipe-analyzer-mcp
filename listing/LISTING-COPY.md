# Listing copy

One server, one listing per directory. The text below is written to each directory's limits (counts include spaces).
**1.0.0** is the server live today (four CNF tools). **1.1.0** adds `analyze_recipe_text`; swap the marked sentence
when it is deployed, because every directory requires the text to match what the tools do.

Shared facts:

| Field | Value |
|---|---|
| Server URL | `https://nutraplanner.com/api/public/v1/cnf/mcp` (Streamable HTTP, no authentication) |
| Documentation | https://nutraplanner.com/canadian-nutrient-file/connector |
| Privacy policy | https://nutraplanner.com/policies/privacy (needs the connector lines first: see the plan) |
| Terms | https://nutraplanner.com/policies/tos |
| Support | https://nutraplanner.com/contact (plus a support email: owner to choose) |
| Icon | owner supplies a square PNG, 512 x 512; today's public mark is https://nutraplanner.com/apple-touch-icon.png |
| Developer / company | NutraPlanner, https://nutraplanner.com |

## Claude Connectors Directory (claude.ai/directory/manage → MCP connector)

- **Server name** (≤ 100): `NutraPlanner Recipe Analyzer (Canadian Nutrient File 2026)` (58)
- **One-liner** (≤ 200): `Recipe nutrition per serving and Health Canada's Canadian Nutrient File 2026 foods, in English and French. No sign-in.` (118)
- **Slug** (permanent once published): `nutraplanner-recipe-analyzer`
- **Categories** (1–5): pick the closest of the portal's list to Health, Food, Reference / Research.
- **Use cases**: nutrition per serving for a pasted recipe; look up a Canadian food's nutrients and household
  measures; what changed between CNF 2015 and 2026. **Prerequisites**: none. **Reads or writes**: reads only.
- **Authentication**: not required.
- **Data handling**: the API is our own (NutraPlanner hosts Health Canada's open data files and runs its own
  calculation). Personal health data: **no**. Sponsored content: **no**.
- **Description** (≤ 2,000), **1.0.0** (1008):

```
NutraPlanner Recipe Analyzer gives Claude Health Canada's Canadian Nutrient File (CNF) 2026, the reference food composition database for Canada, in English and French.

Paste an ingredient list and ask for nutrition per serving: Claude matches each ingredient to a CNF food, so you see exactly what was counted. You can also look up any CNF food's nutrients per 100 g and Health Canada's household measures (1 cup, 1 tbsp, 1 medium), and see which values changed between CNF 2015 and CNF 2026.

Who it is for: dietitians, nutrition students, recipe developers and home cooks who want Canadian values rather than US data.

No sign-in, no account and no key. Requests are rate-limited. NutraPlanner does not log or keep the text you send.

Values are estimates from published reference data: not a laboratory analysis, not a Nutrition Facts table and not medical advice. Contains information licensed under the Open Government Licence – Canada. NutraPlanner is not affiliated with or endorsed by Health Canada.
```

- **1.1.0** swap (1033): replace the second paragraph's first sentence with: "Paste an ingredient list and ask
  for nutrition per serving. Claude can return quick totals, or match each ingredient to a CNF food so you see exactly
  what was counted."
- **Optional, Claude only, owner's choice** (146): "Practitioners who want saved recipes, client meal plans and
  line-by-line matches can also connect NutraPlanner's signed-in practitioner connector." Keep it to this one neutral
  sentence: the Directory Policy bars software that exists "primarily as an advertising or promotional vehicle".

## ChatGPT plugin (platform.openai.com → Plugins)

The manifest text is in `chatgpt/plugin.json`; review details and test cases in `chatgpt/REVIEW.md`. Rules that shaped
it: no prices, no "free trial", no upgrade prompts, no links to checkout; and OpenAI "cannot approve plugins that
primarily function as unofficial connectors to third-party services", so the title leads with NutraPlanner's own
analyzer and the text says the data is open data we host, not "unofficial".

## Official MCP Registry (`server.json`)

- `title`: `NutraPlanner Recipe Analyzer (Canadian Nutrient File 2026)`
- `description` (≤ 100): `Recipe nutrition per serving plus Health Canada's Canadian Nutrient File 2026 (EN/FR). No sign-in.` (98)

## awesome-remote-mcp-servers (README entry, after the Glama connector exists)

```
- [NutraPlanner Recipe Analyzer](https://nutraplanner.com/canadian-nutrient-file/connector) - `https://nutraplanner.com/api/public/v1/cnf/mcp`
  <Glama connector badge for com.nutraplanner/recipe-analyzer>
  🔓 - Recipe nutrition per serving and Health Canada's Canadian Nutrient File 2026 foods, in English and French.
```

The description is 106 characters (limit 120). Copy the exact marker emoji and badge markup from the list's
CONTRIBUTING.md at the time of the PR; the account that opens the PR must have starred the repository.

## Example prompts (all directories)

1. "How many calories per serving are in this recipe? It makes 4 servings: 2 cups all-purpose flour, 1 cup 2% milk,
   2 large eggs, 2 tbsp butter." (1.1.0; on 1.0.0 Claude matches each line itself)
2. "How much sodium is in 100 g of cheddar cheese in the Canadian Nutrient File 2026?"
3. "Did the protein value for canned chickpeas change between CNF 2015 and CNF 2026?"
4. "Quelle est la teneur en fer des lentilles bouillies, selon le Fichier canadien sur les éléments nutritifs?"
5. "Match each ingredient to a CNF food and give me per-serving totals: 300 g cooked brown rice, 150 g raw broccoli,
   1 tbsp canola oil; 2 servings."
