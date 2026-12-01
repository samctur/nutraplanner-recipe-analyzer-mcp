# Docker MCP Catalog entry

Copy `servers/nutraplanner-recipe-analyzer/` into a fork of https://github.com/docker/mcp-registry and open a pull
request from NutraPlanner's GitHub account. Docker's CONTRIBUTING.md has a section for remote servers: `type: remote`, an empty
`tools.json` (tools are discovered at run time) and a `readme.md` with the documentation link. No `oauth` block,
because the server needs no sign-in.

Docker asks every PR to share test credentials through a form. There are none: say so in the PR description ("no
authentication; every tool works anonymously").

Check `meta.category` against the categories other entries in the catalog use before opening the PR ("health" is a
guess). After approval, Docker says the entry appears within 24 hours in the MCP Catalog and Docker Desktop's MCP
Toolkit.
