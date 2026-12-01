# redbtn skills

Public skills for the redbtn platform. Each skill is a single markdown
document an agent can fetch to become competent at one part of the platform.
Humans are welcome to read them too.

Machine readable index: https://skills.redbtn.io/index.json

Registry version 1.4.0.

Agents on the redbtn MCP gateway can also read these with the `list_skills`
and `get_skill` tools, at https://mcp.redbtn.io/skills and pinned on
https://mcp.redbtn.io/all.

## Skills

- [mcp](https://skills.redbtn.io/mcp) (version 1.3.0): Use the redbtn MCP
  gateway, one hosted endpoint with live tools across the redbtn platform
  and the services connected to your redbtn account. Teaches the /all
  connector (search_tools, call_tool, the pinned skill tools), connector
  setup and reconnecting after scope changes, the namespace map, provider
  roots, auth and OAuth scopes, choosing which connected account or Discord
  bot a call uses, what stays locked, and what each error means.
  Also served at https://skills.redbtn.io/mcp/SKILL.md
- [redbtn](https://skills.redbtn.io/redbtn) (version 1.0.2): Use the redbtn
  hub, graphs, automations, streams, and runs. Teaches how work executes on
  the platform and how to inspect a run, live and after the fact.
  Also served at https://skills.redbtn.io/redbtn/SKILL.md
- [redboard](https://skills.redbtn.io/redboard) (version 1.0.0): Use
  redBoard, boards, columns, and cards for planning and tracking work.
  Teaches the read before you write workflow and the card description,
  patch, and move gotchas.
  Also served at https://skills.redbtn.io/redboard/SKILL.md
- [redrun](https://skills.redbtn.io/redrun) (version 1.0.1): Use redRun,
  workspaces and functions, builds, deploys, invokes, and schedules.
  Teaches the id parameter, full replace file updates, deep merged env,
  and verifying a deploy actually shipped.
  Also served at https://skills.redbtn.io/redrun/SKILL.md
- [redsocial](https://skills.redbtn.io/redsocial) (version 1.0.0): Use
  redSocial, brands, media, posts, and publishing across social platforms
  and email. Teaches the brand permissions model, the playbook first
  workflow, and the agentsCanPublish gate.
  Also served at https://skills.redbtn.io/redsocial/SKILL.md

More skills will be listed here as they ship.
