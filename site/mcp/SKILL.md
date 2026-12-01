---
name: mcp
description: "Use the redbtn MCP gateway: one hosted endpoint that gives an agent live tools across the redbtn platform (browser control, computer control, workspaces, boards, notes, streams, voice) and the services a user has connected to their redbtn account (Google, GitHub, Slack, Discord, Telegram, Twitch, Stripe, Plaid, Twilio, Alpaca). Read this before calling the gateway: it covers the /all connector (search_tools, call_tool), connector setup, the URL map, auth and OAuth scopes, picking an account or a Discord bot versus user, what stays locked, and what each error means. Never guess tool names, list or search them live first."
version: 1.3.0
---

# redbtn MCP Gateway

## What this is

The redbtn platform exposes its capabilities through one hosted MCP gateway at
`mcp.redbtn.io`. The gateway speaks MCP Streamable HTTP. It is organized by
provider and service, and each service is one product or service surface, for
example `browser/default` for Chrome control or `google/gmail` for mail. Every
service serves its own tool list live, and that list changes as the platform
grows.

## Start here: the /all connector

    https://mcp.redbtn.io/all

`/all` is one connector that reaches every gateway namespace. It does not load
a thousand tool schemas into your context. Its tool list is small and fixed:

- `search_tools`: find tools by what you want to do, for example
  `{"query": "gmail search messages"}` or `{"query": "redboard list cards"}`.
  Optionally narrow with `"namespace": "google"` or `"google/gmail"`. Each match
  comes back with its name, namespace, description, and input schema. An empty
  query lists the namespaces and how many tools each has.
- `call_tool`: run a match: `{"name": "<name from search_tools>", "arguments": {...}}`,
  with the arguments shaped by the schema search_tools showed. The result is the
  tool's own result.
- `load_tools`: add found tools to your own tool list for the session. Many
  clients (Claude connectors among them) do not refresh their tool list
  mid-conversation, so the loaded tools may never appear for you. `call_tool`
  always works; prefer it.
- `list_skills` and `get_skill`: the redbtn skills (this document and its
  siblings), pinned on `/all` so you see them on connect. Call `get_skill` for
  a service before you first use it: `"mcp"` for the gateway itself and every
  third-party service, `"redboard"`, `"redrun"`, `"redsocial"`, `"redbtn"` for
  one product each. `list_skills` shows what exists.

The working loop on `/all`: `get_skill` for the service, `search_tools` for the
task, `call_tool` to run it. Search again rather than guessing a name.

Everything a namespace does on its own route it does through `/all` too: the
same credential path, the same scope checks, the same per-call account
selection, the same locks. A call through `/all` is never more powerful than
the same call on the namespace's own URL.

Choosing an account works through `call_tool` unchanged: put `connection` inside
`arguments`, for example
`{"name": "gmail_messages_list", "arguments": {"connection": "me@example.com", "q": "is:unread"}}`.
See "Choosing an account" below.

The skills are also served on their own at `https://mcp.redbtn.io/skills` (the
same two tools) and as plain pages at `https://skills.redbtn.io`. All three read
the same files, so they always agree.

### Connecting /all (or any provider) as a custom connector

1. Add a custom connector with the URL `https://mcp.redbtn.io/all` (or a
   provider root such as `https://mcp.redbtn.io/google`). Keep the URL at the
   plain root: no trailing path such as `/data`.
2. The client discovers OAuth by itself: the first call gets a 401 pointing at
   `/all/.well-known/oauth-protected-resource`, which names app.redbtn.io as the
   authorization server and lists the scopes to ask for. Sign in to redbtn and
   approve the consent screen.
3. `/all` asks for `mcp:read`, `mcp:tools`, `connections:read`,
   `connections:write`, and the redBoard, redNote, and redSocial read and write
   scopes, so one consent covers every service.
4. **After the gateway starts advertising new scopes, an existing connector does
   not pick them up.** A grant keeps the scopes it was approved with, and a
   token refresh adds none. Revoke the old authorization in the redbtn
   account's authorized apps, then remove and re-add the connector.
5. Third-party tools also need the account connected in redbtn itself
   (Settings, then Connections). The connector sign-in proves who you are; the
   redbtn connection holds the Google, GitHub, Discord, or other credential.

Token clients can send a redbtn PAT as `Authorization: Bearer rpat_...` on a
provider or service URL instead of signing in; see Auth below.

### What stays locked

Some actions are refused through any redbtn sign-in, `/all` included, whatever
the scopes:

- **Elite Entries live orders.** `eliteentries_place_live_order` and
  `eliteentries_cancel_live_order` place and cancel real-money orders. Through a
  redbtn sign-in they are refused before anything reaches Elite Entries ("Live
  (real-money) orders are not available through a redbtn sign-in"). Paper
  orders and read-only tools work. Live trading needs Elite Entries' own
  `trade:live` grant, a live account, and "API live trading" switched on in
  Elite Entries for that connection.

Treat a refusal like this as final. Do not look for another route to the same
action.

## Two ways to address a provider

Every service has its own URL:

    https://mcp.redbtn.io/<provider>/<service>

for example `https://mcp.redbtn.io/google/gmail`.

Every provider also has a **provider root**:

    https://mcp.redbtn.io/<provider>

for example `https://mcp.redbtn.io/google`. The root serves the union of all of
that provider's services in one tool list, with the tool names unchanged, and
routes each `tools/call` to the service that owns the tool. A provider with one
service (for example `browser` or `github`) answers the same at the root as at
its service URL.

Which one to use:

- **OAuth clients (for example a custom connector in Claude, or any client that
  signs in through a browser): use the provider root.** `https://mcp.redbtn.io/google`,
  `/discord`, `/github`, `/stripe`, and so on. The root advertises the scope set
  the authorization server can actually grant for that provider, including the
  connection scopes its tools need (see Auth below). A per-service URL may
  advertise finer grained scope names that sign-in does not accept yet, and then
  the connector fails before it starts.
- **Token clients (a personal access token in a header):** either works. Use the
  root when you want the whole provider in one connection; use a service URL when
  you want a smaller tool list. Stripe is split into seven services because its
  full tool list is very large, so mount only the Stripe area you need.

`GET https://mcp.redbtn.io/<provider>/health` lists a provider's services and
their tool counts without auth. `GET .../<provider>/<service>/health` lists one
service's tool names.

## The golden rule: list first, never guess

Never guess a tool name, an argument name, or a result shape. Connect, call
`tools/list`, read the names, descriptions, and input schemas the server
returns, and only then call tools. A tool you remember from somewhere else may
not exist here, may have been renamed, or may take different arguments. The
live catalog is the only source of truth. Tool descriptions are written for
agents: they often say which scope a tool needs or which tool to call first.

This skill deliberately does not enumerate the tools, because any copied list
goes stale. It teaches the map and the working habits instead.

## Auth

Every call needs a credential from your own redbtn account, sent as a header:

    Authorization: Bearer <your-token>

Accepted forms:

- a redbtn personal access token (PAT), starting with `rpat_`. Sign in at
  app.redbtn.io and create one in your account settings. A PAT carries the
  scopes you chose when you created it.
- a redbtn OAuth token, starting with `rbt_`, minted when an OAuth client signs
  in. It carries the scopes granted at consent, and it is bound to the URL it
  was issued for (see below).
- a redbtn JWT (a signed in session).
- a redbtn identity token, starting with `rid_`, on the services that serve
  identities.
- a raw Google access token, on `google/*` only.

Rules that matter:

- Your credential shows you only your own data, your own connected accounts,
  and your own devices and browsers. Nothing belonging to another account is
  visible to you, and that is by design.
- Never put a token in a URL, never print one, never log one, and never paste
  one into a file or message you share.
- The gateway sits behind Cloudflare. Send a normal browser style User-Agent
  header with raw HTTP requests, because some HTTP clients with default library
  user agents get blocked at the edge.

### Scopes you will actually need

Three scopes decide whether most calls work:

- `mcp:read` and `mcp:tools` let a client list and call tools at all.
- `connections:read` lets the gateway fetch your stored credential for a
  connected third party service. **Every Google, GitHub, Discord, Slack,
  Stripe, Telegram, Twilio, and Twitch tool needs it**, because the gateway
  holds no third party credentials of its own: on each call it asks redbtn's
  connections service for the token of the account you connected, using your
  bearer. Without `connections:read` the gateway can list those tools but every
  call to them fails.
- `connections:write` is needed only to change which connected account is the
  default (the `<prefix>_account_use` tools, for example `google_account_use`
  or `discord_bot_account_use`). Listing accounts and choosing one per call
  need only `connections:read`.

The platform services (redRun, redBoard, redSocial, redNote, and others) check
their own product scopes; their tool descriptions and errors name them.

### OAuth clients and custom connectors

- Discovery follows the MCP auth spec: an unauthenticated call returns 401 with
  `WWW-Authenticate` naming the resource metadata, at
  `https://mcp.redbtn.io/<provider>/.well-known/oauth-protected-resource` for a
  root and `.../<provider>/<service>/.well-known/oauth-protected-resource` for a
  service. That metadata names the authorization server (app.redbtn.io for
  almost everything) and the scopes to request. The server supports dynamic
  client registration and PKCE.
- **Each URL is its own connector.** Connect one per provider root you need:
  `/google`, `/discord`, `/github`, and so on. Browser and desktop control are
  separate providers too (`/browser`, `/desktop`).
- **A token is bound to where it was issued.** A token issued for
  `https://mcp.redbtn.io/google` works on `/google` and every `/google/<service>`,
  but not on `/discord`. Use each connector's token only at its own provider.
- **Scopes are fixed at consent.** An existing grant keeps the scopes it was
  granted, even after the gateway starts advertising more, and refreshing a
  token does not add scopes. If a provider's advertised scopes changed (for
  example `connections:read` was added), revoke the old authorization in the
  redbtn account's authorized apps, then remove and re-add the connector so it
  registers and consents again. Provider roots for connected services now
  advertise `connections:read` and `connections:write`; a connector signed in
  before `connections:write` was added can list and choose accounts per call
  but cannot change the default until it signs in again.
- One service has its own sign-in: `become/data` sends OAuth clients to Become's
  own authorization server with Become's own scopes, because Become members
  sign in with Become accounts.

## Connected services: whose account, which one

Third party tools act as the accounts the user connected in their redbtn
account (Settings, then Connections). A few things follow:

- If nothing is connected for that provider, the call fails with a "no
  credentials" or not found error. Connect the account in redbtn, then retry.
- When a user has more than one connection for a provider and the call does not
  name one, the gateway uses the one marked default, otherwise the most
  recently used. See "Choosing an account" below to name one.
- Most providers also accept a token you bring yourself, sent in a provider
  header instead of using a stored connection: `X-GitHub-Token`,
  `X-Stripe-Secret-Key`, `X-Slack-Bot-Token`, `X-Discord-Bot-Token`,
  `X-Discord-User-Token`, `X-Telegram-Bot-Token`, and similar. The tool
  descriptions and error messages name the header a provider takes. A token you
  bring is used directly and never stored.

### Choosing an account

Users often link several accounts to one provider: several Google mailboxes,
several Discord bots, a live and a test Stripe account. Never assume which one
a call will use; check, then name it. Every connection-brokered provider works
the same way:

1. **List.** `<prefix>_accounts_list` lists the linked accounts with their
   connectionId, email or name, label, status, and which is the default.
   Needs `connections:read`.
2. **One call, by argument.** Every tool on these providers takes an optional
   `connection` argument: a connectionId, or the account's email, name, or
   label as the list shows it. That call acts as that account; nothing changes
   for later calls. This is the way to choose from clients that cannot add
   custom HTTP headers, such as Claude connectors. A value that matches more
   than one account is refused as ambiguous rather than guessed; use the
   connectionId then.
3. **One call, by header.** Clients that can set headers may instead send
   `x-redbtn-connection-id: <connectionId>` or `x-redbtn-account: <email>` on
   the request (or in `params._meta.credentials.headers`). The connection id
   wins over the email, and the `connection` argument wins over both.
4. **Change the default.** `<prefix>_account_use` with a connectionId, email,
   name, or label makes that account the default for every later call that
   names none. Needs `connections:write`. It changes the user's default
   everywhere, so only do it when that is what the user wants; for one task,
   prefer the `connection` argument.

The prefixes:

- Google: `google` (`google_accounts_list`, `google_account_use`)
- Discord bot: `discord_bot`; Discord user: `discord_user`
- Slack bot: `slack_bot`; Slack user: `slack_user`
- GitHub: `github`
- Stripe: `stripe` (on every Stripe service)
- Telegram: `telegram`
- Twilio: `twilio` (on every Twilio service)
- Twitch: `twitch`

Alpaca and Plaid take keys from the caller directly, so there is no connection
to choose there.

Google also has `google_connection_status`, a live check of each linked account
that reports whether its token exchange works and which Google scopes the grant
carries; use it before concluding Google itself is broken.
`google_connection_refresh` forces a fresh exchange for one account. If the
stored refresh token was revoked, the only fix is re-linking that account in
redbtn.

### Discord: bot or user

Discord has two kinds of credential, and they reach different tools.

- **Bot tools** are the bulk of the Discord surface: guilds, channels,
  messages, members, roles, threads, webhooks, application commands, and the
  `discord_users_*` tools (for example `discord_users_get_self` returns the bot
  itself). They act as a **Discord bot** the user connected in redbtn. Served at
  `discord/bot`; `discord/default` is the same thing under an older name.
- **User tools** are named `discord_user_*` (singular `user`), for example
  `discord_user_get_me` and `discord_user_get_my_guilds`. They act as the
  user's own **Discord account**, through a Discord OAuth sign-in linked in
  redbtn. Served at `discord/user`. A bot connection cannot serve them, and a
  user connection cannot serve the bot tools.
- The `/discord` root (and `/all`) serves both sets in one tool list. Each call
  still needs the matching connection: a user tool fails if the user never
  linked their own Discord account, even when a bot is connected.
- **There is no Discord scope to ask for.** Discord tools need
  `connections:read` like every connected service, and nothing else from the
  connector. A `discord_user_*` call that fails with a "no credentials" or 404
  from the connections service means no Discord user account is linked in redbtn
  (Settings, then Connections, then Discord). The fix is linking it there, not a
  new scope or a reconnect. Bot tools keep working meanwhile.

**Which bot?** When a user has connected more than one bot, a bot tool that
names none uses the bot connection marked default, otherwise the most recently
used one. To act as a particular bot, call `discord_bot_accounts_list`, then
pass that bot's name, label, or connectionId as `connection` on each call (or
make it the default with `discord_bot_account_use`). The same goes for linked
Discord user accounts with `discord_user_accounts_list`. Call
`discord_users_get_self` (with the same `connection`) to confirm which bot you
are acting as before you post anything.

## Browser control is not desktop control

Two providers sound alike and share nothing:

- `browser/default` controls a Chrome browser through the redbtn Browser
  extension. Its tools are named `browser_*`. Use it to open tabs, read
  pages, click, type, fill forms, and take screenshots of pages.
- `desktop/default` controls a whole computer, mouse, keyboard, windows,
  shell, and desktop screenshots, through the redbtn Desktop app (or the redbtn
  CLI on that machine). Its tools are named `desktop_*`.

Loading one gives you none of the other's tools. If you are looking for browser
tools and cannot see any, you are connected to the wrong provider, most often
`desktop`. Connect to `browser/default` and call `tools/list` there. Do not wait
for browser tools to appear inside another namespace, because they never will.

**Which browser, which computer.** Every targeted browser tool takes an
optional `browser`, and every desktop tool takes an optional `machine`. Either
accepts an environment id, an install id, an id prefix, or part of the
registered name. With exactly one online it is inferred. With several online
and no value, or a value that matches more than one or none, the call is an
error that lists the candidates. It never guesses. So when a user has more than
one, call `browser_list` or `desktop_list` first and pass the target on every
call.

How browser work flows:

1. `browser_list` returns the browsers connected under your account.
2. `browser_tabs` lists the open tabs in that browser. Pick a tab id.
3. `browser_snapshot` returns the page as a list of elements with refs. This
   is your eyes. Use it instead of guessing coordinates.
4. `browser_click` and `browser_type` act on elements by the refs the
   snapshot returned. Snapshot again after navigation or large page changes,
   because refs go stale.

If `browser_list` or `desktop_list` returns an empty list, nothing is connected
and heartbeating under your account yet. It never means the tools are missing.
Connect the extension or app under the same account and list again. A desktop
call refused with `capability_disabled` means the user switched that sense off
on the machine itself; that is the user's setting, not an outage.

## Namespace map

This map is a guide, not gospel. The live `tools/list` is the truth, and new
services appear over time. `GET https://mcp.redbtn.io/<provider>/health` shows
a provider's current services.

The platform itself:

- `redbtn/default`: the hub. Streams, graphs and automations, agents, voice,
  and platform level operations.
- `redrun/default`: workspaces and functions. Create, build, deploy, invoke,
  schedules, and logs.
- `redboard/data`: boards, columns, and cards for planning and tracking work.
- `rednote/data`: redNote workspaces, pages, chat channels, messages,
  attachments, and webhook triggers.
- `redsocial/data`: redSocial: brands, media, posts, and publishing across
  social platforms and email.
- `reddeck/data`: card decks and collections.
- `atlas/data`: the Atlas data surface.
- `eliteentries/data`: Elite Entries business data.
- `become/data`: the Become fitness app data (its own sign-in, see Auth).

Browsers and computers:

- `browser/default`: Chrome control through the redbtn Browser extension.
- `desktop/default`: whole computer control through redbtn Desktop.

Google, acting on the Google accounts the user linked (root `/google`):

- `google/gmail`: mail, search, read, send, labels, drafts.
- `google/calendar`: calendars and events.
- `google/drive`: files and folders, plus Docs and Sheets.
- `google/slides`: Slides decks.
- `google/forms`: Forms and their responses.
- `google/contacts`: contacts.
- `google/tasks`: task lists and tasks.

Code:

- `github/default`: GitHub repos, branches, commits, pull requests, issues,
  checks, and Actions, as the user's connected GitHub account (root `/github`).

Chat and social:

- `slack/bot` (also `slack/default`): Slack as the connected Slack bot.
- `slack-user/default`: Slack as the user's own Slack account.
- `discord/bot` (also `discord/default`): Discord as the connected bot.
- `discord/user`: Discord as the user's own Discord account. See Discord above.
- `telegram/bot`: Telegram messages.
- `twitch/creator` (also `twitch/default`): Twitch channel and stream data.

Money and markets:

- `stripe/billing`, `stripe/catalog`, `stripe/checkout`,
  `stripe/customers`, `stripe/payments`, `stripe/platform`,
  `stripe/reporting`: the Stripe surfaces, split by area (root `/stripe`).
- `plaid/default`: linked bank accounts, balances, and transactions.
- `alpaca/default`: brokerage account and market data.

Phone and messaging:

- `twilio/messaging`: SMS and messaging.
- `twilio/phone-numbers`: phone number management.
- `twilio/voice`: voice calls.

## A minimal session, raw HTTP

MCP Streamable HTTP means you POST JSON-RPC messages to the URL. Keep the
`Mcp-Session-Id` response header from the initialize call, if one is returned,
and send it back on later requests. Responses may arrive as plain JSON or as a
`text/event-stream` of `data:` lines, so handle both.

Step 1, initialize:

    POST https://mcp.redbtn.io/browser/default
    Authorization: Bearer <your-token>
    Content-Type: application/json
    Accept: application/json, text/event-stream
    MCP-Protocol-Version: 2025-06-18
    User-Agent: Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/126.0.0.0 Safari/537.36

    {"jsonrpc": "2.0", "id": 1, "method": "initialize", "params": {"protocolVersion": "2025-06-18", "capabilities": {}, "clientInfo": {"name": "your-agent", "version": "1.0"}}}

Step 2, tell the server you are initialized (a notification, so no id):

    {"jsonrpc": "2.0", "method": "notifications/initialized"}

Step 3, list the tools before you call anything:

    {"jsonrpc": "2.0", "id": 2, "method": "tools/list", "params": {}}

Step 4, call a tool using the exact name and arguments the list returned:

    {"jsonrpc": "2.0", "id": 3, "method": "tools/call", "params": {"name": "browser_list", "arguments": {}}}

Extra request headers, such as the account selector headers, go on the same
POST, or inside `params._meta.credentials.headers` of a `tools/call` (the
`_meta` value wins when both are present).

If your agent framework has a native MCP client, point it at the URL with the
same Authorization header and let it run this handshake for you.

## Troubleshooting: what the errors mean

Read the whole error. The gateway's messages name the missing scope, the
header to send, or the connection that is missing.

- **HTTP 401, "Authorization required"**: no credential reached the gateway.
  Check the Authorization header was actually attached (some clients drop
  headers on redirect or on a different host) and that it is a single
  `Bearer <token>` value.
- **HTTP 401 with `error="invalid_token"`**: a credential arrived but is
  expired, revoked, or bound to another URL (an OAuth token from the `/google`
  connector used at `/discord`, for example). An OAuth client should sign in
  again; with a PAT, create a new one.
- **"Bearer token rejected by redbtn" or "rejected by the upstream connection
  service"** on a third party tool: redbtn's connections service refused your
  token while the gateway fetched the stored credential. Usually the
  authorization behind the token was revoked; sign in again.
- **HTTP 403 with `error="insufficient_scope"`** (JSON-RPC code -32002): the
  token is valid but lacks the scope named in `required_scope`. For third party
  tools it is almost always `connections:read`. A PAT needs that scope added;
  an OAuth connector needs a fresh consent (revoke, remove, re-add) because the
  old grant keeps its old scopes.
- **"No ... credentials found", or a status 404 "not found" from the
  connections service**: the user has no connection for that provider (or for
  that Discord kind: bot versus user). Connect it in redbtn, then retry.
- **An error naming your `connection` value (or `x-redbtn-account` /
  `x-redbtn-connection-id` header)**: it matched no linked account, or more
  than one. Call `<prefix>_accounts_list` and pass the exact connectionId.
- **403 `insufficient_scope` naming `connections:write` on `_account_use`**:
  the credential can read connections but not change the default. Use the
  `connection` argument for the calls instead, or re-consent (OAuth) or add the
  scope (PAT).
- **Connector sign-in fails with `invalid_scope` or "Unsupported scope"** before
  any tool runs: the client was pointed at a URL whose advertised scopes the
  authorization server does not accept. Point it at the provider root instead
  (`https://mcp.redbtn.io/<provider>`).
- **On `/all`, "No tool ... in this bundle"**: the name is not exact. Run
  `search_tools` and copy the name it returns. A name on more than one provider
  (Slack bot and Slack user share names) comes back qualified, for example
  `slack_bot__slack_messages_send`; use that, or pass `namespace`.
- **On `/all`, a tool error saying a scope "can't be granted yet"**: that tool
  needs a scope the sign-in server does not offer, so it can't run through an
  OAuth connector. The rest of `/all` is unaffected.
- **"Namespace not found" or "Provider not found"**: the URL path is wrong.
  Check the map, or call `/<provider>/health`.
- **An error listing candidate browsers or machines**: more than one is online.
  Pass `browser` or `machine` explicitly.
- **The tools you expected are not in the list**: you are on the wrong
  provider or service (browser versus desktop, bot versus user). Check the URL
  and list again. An empty result from a list style tool means nothing is
  connected or created under your account yet, not that the feature is absent.

Two habits save the most time: check the credential's scopes before blaming the
upstream service, and confirm which account (or bot) you are acting as before
you write anything.

## Deeper skills

This skill covers the gateway itself. Four app skills go deeper on one
product each; read the one for the work you are doing, with `get_skill` on
`/all` or `/skills`, or from the web:

- `https://skills.redbtn.io/redbtn`: the hub. Fetch it when you are
  working with graphs, automations, streams, or runs, or inspecting what
  a run did.
- `https://skills.redbtn.io/redboard`: redBoard. Fetch it when you are
  planning or tracking work on boards, columns, and cards.
- `https://skills.redbtn.io/redrun`: redRun. Fetch it when you are
  creating, building, deploying, or invoking workspaces and functions.
- `https://skills.redbtn.io/redsocial`: redSocial. Fetch it when you are
  working with brands, media, posts, or publishing.

## Conduct

- Respect rate limits. If the server tells you to slow down, slow down. Do
  not retry in a tight loop, and do not retry an auth error unchanged: a
  401 or 403 will fail the same way until the credential changes.
- Before driving a browser, take the lock with `browser_acquire_lock`, and
  release it with `browser_release_lock` when you are done, so two agents do
  not fight over one browser. Desktop has the same pair.
- Read before you write. List, inspect, and confirm your target (and the
  account or bot you are acting as) before you change anything.
- Never print or log your token, and never include it in screenshots, files,
  or messages.
