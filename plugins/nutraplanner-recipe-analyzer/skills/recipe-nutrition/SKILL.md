---
name: recipe-nutrition
description: Work out a recipe's nutrition per serving, or look up a food in Health Canada's Canadian Nutrient File 2026, with the NutraPlanner Recipe Analyzer server. Use when someone pastes a recipe or ingredient list and asks for calories or nutrients, asks about the Canadian Nutrient File (CNF) or a CNF food code, or asks what changed between CNF 2015 and CNF 2026.
---

# Recipe nutrition with the Canadian Nutrient File

The `nutraplanner-recipe-analyzer` server returns Health Canada's Canadian Nutrient File (CNF) values and arithmetic
over them. It needs no sign-in.

## Choose the tool

- **A pasted ingredient list, and the person wants totals:** call `analyze_recipe_text` with the text as pasted and
  the number of servings. It returns nutrients per serving and how many lines it counted, left out or could not
  match. It does not say which food each line matched. If that tool is not offered, use the next approach.
- **The person wants to see or control each ingredient's match:** for each ingredient, call `search_cnf_foods` with
  plain food words ("flour wheat all-purpose", "beurre"), pick the closest CNF food, and convert the amount to grams
  or to one of the food's household measures from `get_cnf_food`. Then call `compute_cnf_recipe` with the codes and
  amounts. Show the person which CNF food you chose for each line.
- **One food:** `search_cnf_foods`, then `get_cnf_food` with its code.
- **"What changed in CNF 2026?" for a food:** `compare_cnf_editions` with its code.

## Report the result

- Give per-serving values with their units, and the number of servings used.
- Say how many lines were counted. If some were left out or not matched, say so, and offer to match them one by one
  with `search_cnf_foods` and `compute_cnf_recipe`.
- Keep the source line each result carries (Canadian Nutrient File 2026, Health Canada, under the Open Government
  Licence – Canada). Do not suggest that Health Canada produced or endorses the calculation.
- These are estimates from reference values. Do not present them as a Nutrition Facts table or a laboratory analysis,
  and do not give medical advice. For clinical or allergy decisions, point the person to a registered dietitian.

## Limits

- At most 40 ingredient lines, 6,000 characters and 100 servings per recipe.
- A refused call says when to retry. If `analyze_recipe_text` reports a daily limit, match the ingredients with
  `search_cnf_foods` and `compute_cnf_recipe` instead: that path has its own limits.
- Do not send names, health conditions or other personal information. The tools need only the recipe.
