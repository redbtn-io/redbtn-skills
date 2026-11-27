---
name: mcp
description: "Use the redbtn MCP gateway: one hosted endpoint that gives an agent live tools across the redbtn platform (browser control, computer control, workspaces, boards, streams, voice) and the services a user has connected to their redbtn account (Google, Slack, Discord, Telegram, Twitch, Stripe, Plaid, Twilio, Alpaca). Read this before calling the gateway. Never guess tool names, list them live first."
version: 1.0.1
---

# redbtn MCP Gateway

## What this is

The redbtn platform exposes its capabilities through one hosted MCP gateway at
`mcp.redbtn.io`. The gateway speaks MCP Streamable HTTP. It is organized into
namespaces, and each namespace is one product or service surface, for example
`browser/default` for Chrome control or `google/gmail` for mail. Every
namespace serves its own tool list live, and that list changes as the platform
grows.

You connect to one namespace at a time by addressing it in the URL:

    https://mcp.redbtn.io/<namespace>

For example, `https://mcp.redbtn.io/browser/default`.

## The golden rule: list first, never guess

Never guess a tool name, an argument name, or a result shape. Connect to the
namespace, call `tools/list`, read the names, descriptions, and input schemas
the server returns, and only then call tools. A tool you remember from
somewhere else may not exist here, may have been renamed, or may take
different arguments. The live catalog is the only source of truth.

This skill deliberately does not enumerate the tools, because any copied list
goes stale. It teaches the map of namespaces and the working habits instead.

## Auth

Every call needs a token from your own redbtn account, sent as a header:

    Authorization: Bearer <your-token>

Accepted token forms include a redbtn personal access token (it starts with
`rpat_`), a redbtn OAuth token (it starts with `rbt_`), a redbtn JWT, and a
raw Google access token. To get a personal
access token, sign in to your redbtn account at app.redbtn.io and create one
in your account settings. Treat it like a password.

Rules that matter:

- Your token shows you only your own data, your own connected accounts, and
  your own devices and browsers. Nothing belonging to another account is
  visible to you, and that is by design.
- A 401 almost always means the token never reached the server. Check that
  the Authorization header was actually attached to the request before you
  conclude the token is wrong or expired.
- Never put a token in a URL, never print one, never log one, and never paste
  one into a file or message you share.
- Each namespace also publishes OAuth discovery metadata at
  `https://mcp.redbtn.io/<namespace>/.well-known/oauth-protected-resource`
  if your client supports OAuth flows.

Practical note: the gateway sits behind Cloudflare. Send a normal browser
style User-Agent header with your requests, because some HTTP clients with
default library user agents get blocked at the edge.

## Browser control is not desktop control

Two namespaces sound alike and share nothing:

- `browser/default` controls a Chrome browser through the redbtn Browser
  extension. Its tools are named `browser_*`. Use it to open tabs, read
  pages, click, type, fill forms, and take screenshots of pages.
- `desktop/default` controls a whole computer, mouse, keyboard, windows, and
  desktop screenshots, through the redbtn Desktop app. Its tools are named
  `desktop_*`.

Loading one namespace gives you none of the other namespace's tools. If you
are looking for browser tools and cannot see any, you are connected to the
wrong namespace, most often `desktop/default`. Connect to `browser/default`
and call `tools/list` there. Do not wait for browser tools to appear inside
another namespace, because they never will.

How browser work flows:

1. `browser_list` returns the browsers connected under your account. When
   more than one browser is connected, every later call must name which
   browser to use.
2. `browser_tabs` lists the open tabs in that browser. Pick a tab id.
3. `browser_snapshot` returns the page as a list of elements with refs. This
   is your eyes. Use it instead of guessing coordinates.
4. `browser_click` and `browser_type` act on elements by the refs the
   snapshot returned. Snapshot again after navigation or large page changes,
   because refs go stale.

One more reading lesson: if `browser_list` returns an empty list, that means
no browser is connected and heartbeating under your account yet. It never
means the browser tools are missing. Connect the extension under the same
account and list again.

## Namespace map

This map is a guide, not gospel. The live `tools/list` in each namespace is
the truth, and new namespaces appear over time.

The platform itself:

- `redbtn/default`: the hub. Streams, graphs and automations, agents, voice,
  and platform level operations.
- `redrun/default`: workspaces and functions. Create, build, deploy, invoke,
  schedules, and logs.
- `redboard/data`: boards, columns, and cards for planning and tracking work.
- `reddeck/data`: card decks and collections.
- `atlas/data`: the Atlas data surface.
- `eliteentries/data`: Elite Entries business data.
- `become/data`: the Become fitness app data.

Browsers and computers:

- `browser/default`: Chrome control through the redbtn Browser extension.
- `desktop/default`: whole computer control through redbtn Desktop.

Google, acting on the Google accounts the user linked to their redbtn
account:

- `google/gmail`: mail, search, read, send, labels.
- `google/calendar`: calendars and events.
- `google/drive`: files, folders, Docs, and Sheets.

Chat and social:

- `slack/bot`, `slack/default`, `slack-user/default`: Slack messages and
  channels.
- `discord/bot`, `discord/default`, `discord/user`: Discord servers,
  channels, and messages.
- `telegram/bot`: Telegram messages.
- `twitch/creator`, `twitch/default`: Twitch channel and stream data.
- `redsocial/data`: redSocial: brands, media, posts, and publishing across
  social platforms and email.

Money and markets:

- `stripe/billing`, `stripe/catalog`, `stripe/checkout`,
  `stripe/customers`, `stripe/payments`, `stripe/platform`,
  `stripe/reporting`: the Stripe surfaces, split by area.
- `plaid/default`: linked bank accounts, balances, and transactions.
- `alpaca/default`: brokerage account and market data.

Phone and messaging:

- `twilio/messaging`: SMS and messaging.
- `twilio/phone-numbers`: phone number management.
- `twilio/voice`: voice calls.

## A minimal session, raw HTTP

MCP Streamable HTTP means you POST JSON-RPC messages to the namespace URL.
Keep the `Mcp-Session-Id` response header from the initialize call and send
it back on later requests. Responses may arrive as plain JSON or as a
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

If your agent framework has a native MCP client, point it at the namespace
URL with the same Authorization header and let it run this handshake for you.

## Deeper skills

This skill covers the gateway itself. Four app skills go deeper on one
product each; fetch the one for the work you are doing:

- `https://skills.redbtn.io/redbtn`: the hub. Fetch it when you are
  working with graphs, automations, streams, or runs, or inspecting what
  a run did.
- `https://skills.redbtn.io/redboard`: redBoard. Fetch it when you are
  planning or tracking work on boards, columns, and cards.
- `https://skills.redbtn.io/redrun`: redRun. Fetch it when you are
  creating, building, deploying, or invoking workspaces and functions.
- `https://skills.redbtn.io/redsocial`: redSocial. Fetch it when you are
  working with brands, media, posts, or publishing.

## When something looks missing

- Check which namespace you are connected to. Most "the tools do not exist"
  reports are a browser task attempted inside `desktop/default`, or the
  reverse.
- Call `tools/list` in the namespace you are in and read what is actually
  there before concluding anything is absent.
- An empty result from a list style tool usually means nothing is connected
  or created under your account yet, not that the platform lacks the feature.

## Conduct

- Respect rate limits. If the server tells you to slow down, slow down. Do
  not retry in a tight loop.
- Before driving a browser, take the lock with `browser_acquire_lock`, and
  release it with `browser_release_lock` when you are done, so two agents do
  not fight over one browser.
- Read before you write. List, inspect, and confirm your target before you
  change anything.
- Never print or log your token, and never include it in screenshots, files,
  or messages.
