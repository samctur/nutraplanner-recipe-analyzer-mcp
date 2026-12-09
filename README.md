# NutraPlanner Recipe Analyzer

A free, no-sign-in [Model Context Protocol](https://modelcontextprotocol.io) server from
[NutraPlanner](https://nutraplanner.com/?utm_source=github&utm_medium=listing&utm_campaign=recipe_analyzer), the Canadian nutrition-planning platform for dietitians. It gives AI
assistants such as Claude and ChatGPT two things:

- the nutrition of a recipe, per serving;
- Health Canada's **Canadian Nutrient File (CNF) 2026**, in English and French, with what changed since CNF 2015.

```
https://nutraplanner.com/api/public/v1/cnf/mcp
```

It is a remote server over Streamable HTTP. There is nothing to install, no account and no key. In the official MCP
Registry it is `com.nutraplanner/recipe-analyzer`.

- Setup guide: [nutraplanner.com/canadian-nutrient-file/connector](https://nutraplanner.com/canadian-nutrient-file/connector?utm_source=github&utm_medium=listing&utm_campaign=recipe_analyzer)
- The same data on the web: NutraPlanner's [Canadian Nutrient File Explorer](https://nutraplanner.com/canadian-nutrient-file?utm_source=github&utm_medium=listing&utm_campaign=recipe_analyzer)
  and [recipe nutrition analyzer (web)](https://nutraplanner.com/resources/tools/recipe-analyzer?utm_source=github&utm_medium=listing&utm_campaign=recipe_analyzer)
- Support: hello@nutraplanner.com

This repository is the **listing kit**: the metadata, manifests, logo and listing text that MCP directories need. It
holds no server code. The server runs at NutraPlanner.

> Not affiliated with or endorsed by Health Canada.

**En français :** voir [En français](#en-français).

## En français

**NutraPlanner Recipe Analyzer** est un serveur [Model Context Protocol](https://modelcontextprotocol.io) gratuit,
sans connexion, de [NutraPlanner](https://nutraplanner.com/fr?utm_source=github&utm_medium=listing&utm_campaign=recipe_analyzer), la plateforme canadienne de planification nutritionnelle pour les
diététistes. Il donne aux assistants d'IA comme Claude et ChatGPT :

- la valeur nutritive d'une recette, par portion;
- le **Fichier canadien sur les éléments nutritifs (FCÉN) 2026** de Santé Canada, en français et en anglais, avec ce qui
  a changé depuis le FCÉN 2015.

```
https://nutraplanner.com/api/public/v1/cnf/mcp
```

Aucune installation, aucun compte, aucune clé. Dans Claude ou ChatGPT, ajoutez un connecteur personnalisé avec cette
adresse, sans authentification, ou ajoutez-le depuis le répertoire de l'assistant lorsque la fiche y est publiée.

Vous pouvez écrire en français : collez une liste d'ingrédients (« 2 tasses de farine », « 1 c. à soupe de beurre ») et
demandez la valeur nutritive par portion, ou cherchez un aliment du FCÉN par son nom français.

| Outil | Ce qu'il fait |
|---|---|
| `analyze_recipe_text` | Éléments nutritifs par portion d'une liste d'ingrédients collée, en français ou en anglais, avec le nombre de lignes comptées et les lignes laissées de côté. |
| `search_cnf_foods` | Trouve les aliments du FCÉN 2026 (et ceux du FCÉN 2015 retirés en 2026) par leur nom français ou anglais. |
| `get_cnf_food` | Éléments nutritifs d'un aliment pour 100 g, mesures ménagères de Santé Canada et valeurs 2015. |
| `compare_cnf_editions` | Compare un aliment dans le FCÉN 2015 et le FCÉN 2026. |
| `compute_cnf_recipe` | Totaux et valeurs par portion d'ingrédients donnés par code du FCÉN, en grammes ou en mesures ménagères. |

- Guide d'installation : [nutraplanner.com/fr/outils/connecteur-fcen](https://nutraplanner.com/fr/outils/connecteur-fcen?utm_source=github&utm_medium=listing&utm_campaign=recipe_analyzer)
- Le même calcul sur le Web : le [calculateur nutritionnel de recette](https://nutraplanner.com/fr/outils/calculateur-nutritionnel-recette?utm_source=github&utm_medium=listing&utm_campaign=recipe_analyzer) de NutraPlanner.
- Confidentialité : aucun compte, aucun témoin, aucune connexion. Nous ne journalisons ni ne conservons ce que vous
  envoyez. Pour appliquer les limites quotidiennes, `analyze_recipe_text` garde environ une journée un compte
  d'analyses et une empreinte chiffrée de chaque nom d'ingrédient, jamais les noms ni la recette. Détails (en anglais) :
  [politique de confidentialité](https://nutraplanner.com/policies/privacy).
- Soutien : hello@nutraplanner.com

Les valeurs proviennent du **Fichier canadien sur les éléments nutritifs 2026, Santé Canada**. NutraPlanner calcule
les résultats; Santé Canada ne les produit pas et ne les approuve pas. Contient des informations visées par la
[Licence du gouvernement ouvert – Canada](https://ouvert.canada.ca/fr/licence-du-gouvernement-ouvert-canada). Les
résultats sont des estimations à partir de valeurs de référence publiées : ni une analyse de laboratoire, ni un tableau
de la valeur nutritive, ni un avis médical.

> NutraPlanner n'est pas affilié à Santé Canada ni approuvé par Santé Canada.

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
NutraPlanner's [recipe nutrition analyzer (web)](https://nutraplanner.com/resources/tools/recipe-analyzer?utm_source=github&utm_medium=listing&utm_campaign=recipe_analyzer) with a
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
