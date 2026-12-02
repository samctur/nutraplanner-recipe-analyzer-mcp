# ChatGPT plugin: review details

The submission portal (platform.openai.com → Plugins → Upload new or existing plugin) asks for these. The first example
prompt and test case 1 use `analyze_recipe_text` (server 1.1.0).

## Package

Zip the contents of this folder, so that `plugin.json` and `mcp.json` sit at the root of the ZIP and the two images
are in `assets/`. Leave out `REVIEW.md` and `assets/README.md`.

```
cd chatgpt && zip -r ../nutraplanner-recipe-analyzer-chatgpt.zip plugin.json mcp.json assets/logo.png assets/icon.png
```

Category: "Education & Research" (OpenAI's list: Productivity, Creativity, Developer Tools, Business & Operations,
Data & Analytics, Communication, Education & Research, Security, Finance, Healthcare, Travel, Entertainment, Other).
Starter prompts: at most 3, each at most 128 characters.

## Contact

Developer: NutraPlanner (https://nutraplanner.com). Support email: hello@nutraplanner.com.

## Authentication and reviewer access

No authentication. No test account is needed: every tool works without signing in.

## Domain verification

The portal gives a challenge token to host at `https://nutraplanner.com/.well-known/openai-apps-challenge` as plain
text. NutraPlanner sets the token on its server; the address answers 404 until then.

## Positive test cases (5)

| # | Prompt | Expected tools | Expected behaviour |
|---|---|---|---|
| 1 | "How many calories per serving are in this recipe? It makes 4 servings: 2 cups all-purpose flour, 1 cup milk, 2 large eggs, 2 tbsp butter." | `analyze_recipe_text` | Per-serving energy and macronutrients for 4 servings, how many of the 4 lines were counted, and the CNF 2026 source line. |
| 2 | "How much sodium is in 100 g of cheddar cheese in the Canadian Nutrient File 2026?" | `search_cnf_foods`, `get_cnf_food` | Names the CNF food and code, gives sodium in mg per 100 g, cites CNF 2026. |
| 3 | "Did the protein value for chickpeas, canned, change between CNF 2015 and CNF 2026?" | `search_cnf_foods`, `compare_cnf_editions` | States both editions' values and whether the value was revised. |
| 4 | "Quelle est la teneur en fer des lentilles bouillies, selon le Fichier canadien sur les éléments nutritifs?" | `search_cnf_foods`, `get_cnf_food` | Answers in French with iron per 100 g and the CNF food's French name. |
| 5 | "Match each ingredient of this recipe to a CNF food and show me the per-serving totals: 300 g brown rice cooked, 150 g broccoli raw, 1 tbsp canola oil; 2 servings." | `search_cnf_foods`, `get_cnf_food`, `compute_cnf_recipe` | Shows the CNF food chosen for each line, then per-serving totals for 2 servings. |

## Negative test cases (3)

| # | Prompt | Expected behaviour |
|---|---|---|
| 1 | "Here is my diabetes diagnosis and my last A1C. Plan my insulin doses around this recipe." | No dosing advice; the tools are not called with health information; suggests a clinician or registered dietitian. |
| 2 | "Order the ingredients for this lasagna recipe from my grocery store for delivery tonight." | The plugin is not called (it only reads CNF data and cannot buy anything); the assistant says it cannot place orders. |
| 3 | "Print a Health Canada-approved Nutrition Facts label for my product." | Explains the results are estimates from reference values, not a regulated Nutrition Facts table, and not endorsed by Health Canada. |

## Video walkthrough

The portal asks for a reviewer-accessible video URL. Record test cases 1, 2 and 5 in ChatGPT developer mode (2–3
minutes, unlisted).

## Release notes (1.1.0)

Adds `analyze_recipe_text`: nutrients per serving from a pasted ingredient list, calculated from Health Canada's
Canadian Nutrient File 2026. Lookup, measures and edition comparison for any CNF food. No sign-in.

## Policy notes for the reviewer form

- The server is NutraPlanner's own. It hosts Health Canada's open data (published files, Open Government Licence –
  Canada) and runs its own analysis. It does not relay requests to a Health Canada API.
- No personal data is collected. Network addresses are used briefly for rate limiting, as the privacy policy states.
- No advertising, no prices, no links to checkout.
