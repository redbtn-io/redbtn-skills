---
name: redboard
description: "Use redBoard (namespace redboard/data): boards, columns, and cards for planning and tracking work. Read this for the read before you write workflow and the three card gotchas: the description field is called body, create does not reliably keep it, and a move's position default is not one to trust. For gateway basics and auth, read the mcp skill first at https://skills.redbtn.io/mcp."
version: 1.0.0
---

# redBoard

## What this is

redBoard is the platform's board system: boards hold columns, columns
hold cards, and cards carry the work. The namespace is `redboard/data`
on the gateway at `https://mcp.redbtn.io/redboard/data`, with about two
dozen tools.

Cards sit on a hierarchy ladder: **epic, then feature, then story, then
ticket**. A card's `kind` says its tier, and `parentId` hangs it under a
card that strictly outranks it. Parents can live on another board, which
is how one epic gathers work tracked in several places.

Every board has roles: viewer, member, admin, owner. Reading needs
membership; creating, editing, moving, and commenting need `member` or
higher. Boards you are not a member of are not listed and are not
reachable, and that is by design.

For gateway basics and auth, read the mcp skill first. This skill
teaches redBoard itself.

## Start by reading the board

1. `redboard_board_list` lists the boards you can see, with your role on
   each. Find the board id here.
2. `redboard_board_get` returns one board in full in a single call: its
   columns (ids, order, work in progress limits, and which column means
   done), its label palette, every live card, the member list, and your
   own role. Prefer it over calling card tools in a loop.
3. Note the label **ids** from the palette. Card calls take label ids,
   not label names.
4. `redboard_member_list` shows who is on the board and their roles.
   Check it before assigning a card, so you assign to someone who can
   actually see it.

When you only need a feed of cards, `redboard_cards_list` is the slim,
paged, time filtered list. When you need one card with its whole
discussion, `redboard_card_get` returns the card, its full comment
thread, and its attachments. `redboard_card_links` shows where a card
sits in the hierarchy: parent, ancestors, and children.

## The three card gotchas

These come from production use. They are the reason this skill exists.

**1. The description field is called `body`, everywhere.** On
`redboard_card_create` and on `redboard_card_patch`, the description
text goes in a field named `body`. There is no `description` argument;
passing one is silently ignored and the card ends up with no
description. Markdown is welcome in `body`.

**2. Create does not reliably keep the description.** Even passed
correctly as `body`, the description given at create time can fail to
land on the new card. So treat create as step one of two: create the
card, then read it back with `redboard_card_get`, and if the
description is missing, set it with `redboard_card_patch` (again, as
`body`). This two step pattern is the normal way to make a card with a
real brief, not a workaround for an edge case.

**3. Do not trust a move's default position.** `redboard_card_move`
takes a zero based `index` for the position within the target column.
The tool describes omitting `index` as appending, but in practice a
move without an explicit index can land the card at the **top** of the
column. When position matters, always pass an explicit `index`, and
re-read the board afterward to confirm where the card landed. The same
applies at creation: a new card lands at the top of its column unless
you pass `bottom: true` on create.

## Working with cards

- `redboard_card_patch` changes only the fields you pass. `labels` and
  `assignees` on a patch are complete replacement lists, not additions.
  `dueAt` takes an ISO 8601 timestamp, or null to clear it.
- Moving a card into the column marked done stamps its completion time;
  moving it back out clears that. Completion follows the column, not a
  checkbox.
- `redboard_checklist_set` ticks or unticks checklist items by id and
  merges: only the items you name change. Acceptance criteria belong on
  the checklist (seed it with `checklist` on create, a list of strings),
  not buried in the description.
- `redboard_cards_bulk` changes many cards in one call: archive, move,
  label, patch. Always run it with `dryRun: true` first; the dry run
  judges every card exactly as the real run will and writes nothing.
- Comments: `redboard_comment_list` reads the thread oldest first,
  `redboard_comment_post` adds one. Post one substantive comment with
  the evidence in it, not a stream of incremental updates.
- Attachments: `redboard_attachment_upload` attaches files to an
  existing card in one call. It takes the `boardId`, the `cardId`, and
  `files` as a list of objects with `filename` and `contentBase64`, at
  most 6 files per call, 15 MB each. `redboard_attachment_view` opens
  one back up. Uploads count against the acting account's storage
  quota, so attach what a reader needs, not everything you have.
- `redboard_activity` is the board's recent event feed: creations,
  moves, comments, assignments, dispatches.

## Dispatches, and one warning about assignees

Cards can be handed to agents. `redboard_card_run` manually triggers an
agent run on a card; `redboard_runs_list` reads the run ledger on a
card, and `redboard_dispatch_log` returns the parsed log and timeline
for dispatched runs.

One gesture to be careful with: **assigning the Red agent to a card
dispatches the card to it.** Adding `red@redbtn.io` as an assignee (on
create or on patch) is the deliberate hand off, not a cc. Do not add
Red as an assignee unless you mean to trigger that work.

Some calls accept `asRed`, which acts as the Red board member instead of
your own identity. It is honored only when your own identity is staff,
Red is a narrower identity than yours, and a board Red was not invited
to is invisible to Red. If you use it, pass it consistently for a whole
run, reads and writes alike.

## Conduct

- Read the board before you write to it, and re-read a card after every
  change to confirm the change landed. A successful response is not
  proof the field you cared about survived.
- Create, then patch the description in, then verify. Every time.
- Pass explicit positions on moves when order matters.
- One substantive comment with evidence beats five progress notes.
