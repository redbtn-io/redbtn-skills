# redbtn-skills

Source for [skills.redbtn.io](https://skills.redbtn.io), the public skill
registry for the redbtn platform. Each skill is a single markdown document
that any agent can fetch to become competent at one part of the platform.

## Layout

- `site/index.html`: the registry home page.
- `site/index.md`: the same index in markdown, for agents.
- `site/index.json`: the machine readable index (name, description, url,
  version per skill).
- `site/<skill>/SKILL.md`: one folder per skill. The skill is served at
  `/<skill>` and at `/<skill>/SKILL.md`.
- `nginx.conf`: the static server config used in production.

## Adding a skill

1. Create `site/<skill>/SKILL.md` with YAML frontmatter (`name`,
   `description`, `version`).
2. Add an entry to `site/index.json`, `site/index.md`, and `site/index.html`.
3. If the skill name needs its own server rule, copy the `/mcp` locations in
   `nginx.conf` for the new path (the generic rule is: serve
   `/<skill>/SKILL.md` as `text/markdown` at both `/<skill>` and
   `/<skill>/SKILL.md`).
4. Commit, push, and pull the new files on the host. The server reads the
   working tree, so a pull is the deploy. If `nginx.conf` changed, recreate
   the container so it picks up the new config.

## Production

- Host: the fleet hub (alphaServer), container `redbtn-skills`
  (nginx:alpine), serving this repo's `site/` directory read only on port
  8091.
- Routing: redRouter route for `skills.redbtn.io` in the `redrun:route:`
  namespace, backend `http://192.168.1.10:8091`, the same pattern as
  models.redbtn.io.
- DNS: `skills.redbtn.io` CNAME to the fleet Cloudflare tunnel, proxied,
  matching the wildcard subdomain pattern.
- Content rules: public means public. No tokens, no internal paths, no
  fleet internals in anything under `site/`.
