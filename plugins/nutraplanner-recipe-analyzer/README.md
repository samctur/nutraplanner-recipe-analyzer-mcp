# NutraPlanner Recipe Analyzer plugin

This plugin connects Claude to the NutraPlanner Recipe Analyzer, a free remote MCP server from
[NutraPlanner](https://nutraplanner.com) at
`https://nutraplanner.com/api/public/v1/cnf/mcp`. The server works out a recipe's nutrition per serving and looks up
foods in Health Canada's Canadian Nutrient File (CNF) 2026, in English and French. It needs no account, no key and no
sign-in.

The plugin contains two things:

- `.mcp.json`: the server's address. Claude Code and claude.ai call it over HTTPS.
- `skills/recipe-nutrition/SKILL.md`: when to use each tool, and how to report results with their source.

## Install

In Claude Code (2.1.275 or later):

```
/plugin install nutraplanner-recipe-analyzer --marketplace samctur/nutraplanner-recipe-analyzer-mcp
```

This works only for people who can read the repository, so for now (while it is private) only its collaborators.
Once the plugin is listed in Anthropic's directory, add it from claude.ai instead.

## What it sends, and to whom

The plugin runs no code on your machine. When Claude uses a tool, the tool's arguments (food words, CNF codes and
amounts, or recipe text) go to NutraPlanner's server at the address above and nowhere else. NutraPlanner does not log
or store those arguments. Your network address is used briefly to limit request rates. The
`analyze_recipe_text` tool also keeps, for about a day (at most 48 hours), a keyed digest of each ingredient name and
a count of analyses, never the names or the recipe, to enforce daily limits. Privacy policy: https://nutraplanner.com/policies/privacy

## Data

Nutrient values are from the Canadian Nutrient File, Health Canada. Contains information licensed under the Open
Government Licence – Canada. NutraPlanner is not affiliated with or endorsed by Health Canada. Results are estimates
from reference values, not a laboratory analysis and not medical advice.

## Support

hello@nutraplanner.com · setup guide: https://nutraplanner.com/canadian-nutrient-file/connector

## Licence

MIT for the plugin files (see LICENSE). The server and its data are not part of this plugin.
