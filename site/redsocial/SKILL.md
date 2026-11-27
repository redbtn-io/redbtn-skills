---
name: redsocial
description: "Use redSocial (namespace redsocial/data): brands, media, posts, and publishing across social platforms, plus the brand email program. Read this for the brand permissions model, the playbook first post workflow, how scheduling really works, and the agentsCanPublish gate that silently stops agent posts. For gateway basics and auth, read the mcp skill first at https://skills.redbtn.io/mcp."
version: 1.0.0
---

# redSocial

## What this is

redSocial runs a brand's social presence: its connected platform
accounts, its media library, its posts, and its publishing, with an
email program alongside. The namespace is `redsocial/data` on the
gateway at `https://mcp.redbtn.io/redsocial/data`.

A **brand** is an organization in the platform's directory. Everything
in this namespace happens inside one brand, and almost every call takes
the brand as `org` (its org id or slug). Start every session with
`redsocial_brands_list`. It is the entry tool on purpose: it lists the
brands you can work in **and your permissions on each one**:

- **view**: read brands, posts, media, and settings.
- **edit**: upload media, draft and edit posts, schedule.
- **publish**: send posts to platforms, mark posts published.
- **manage**: profiles, publishing settings, destructive deletes.
  Owner or admin territory.

Permissions are per brand. Being able to publish for one brand says
nothing about another, so check the list instead of assuming.

For gateway basics and auth, read the mcp skill first. This skill
teaches redSocial itself.

## The post workflow

1. **Read the playbook first.** `redsocial_brand_playbook_get` returns
   the brand's voice, audience, do and don't list, hashtag sets,
   caption length, and call to action and visual rules, written by the
   team. Captions written without it read wrong. Read it before
   `redsocial_post_create` and before any update that touches captions
   or hashtags.
2. **Get media.** Find existing media with `redsocial_assets_list`
   (its `q` searches the words inside images and videos, not just file
   names) or add new media with `redsocial_asset_upload`. Collections
   are boards of media that organize the library. To place media on a
   post in one call, `redsocial_post_set_media` uploads and attaches
   atomically.
3. **Create the post.** `redsocial_post_create` takes the media and one
   **target** per placement. A target names a format (from
   `redsocial_formats`, for example instagram.feed or tiktok.video), a
   profile, and its own caption, hashtags, and aspect. Crops are never
   drawn by hand; each derives from the target's aspect and the asset's
   focal point.
4. **Validate.** `redsocial_post_validate` checks the post against
   every target's format rules: aspect, caption and hashtag limits,
   media count, duration. Fix what it reports with
   `redsocial_post_update`.
5. **Look at it.** `redsocial_post_preview_image` returns a slide
   cropped exactly as the target will show it. Actually look before
   anything goes further. `redsocial_preview_url` mints a signed,
   read only link to the platform mockup, for showing a person.
6. **Hand it over or send it**, per the rules below.

People edit the same posts in the app at the same time. Every post
carries a `version`; pass the version from your last read as
`expectedVersion` on every `redsocial_post_update`. If the post changed
under you, the update is refused with a version conflict carrying the
current post. Re-apply your change on top of their edits and retry with
the new version. Never retry without `expectedVersion` to force it
through.

## Publishing and scheduling, exactly how they work

A post's status runs **draft, ready, scheduled, published**.

- **Publish now is always instant.** `redsocial_post_publish` sends
  each target through its platform connector immediately. There is no
  "publish later" hiding inside it. Publishing a post that was
  scheduled sends it now, and its pending schedule no longer applies.
- **A schedule is a saved state, not a publish call.** To schedule, save
  the post with status `scheduled` and a `scheduledAt` time (on create
  or with `redsocial_post_update`). The scheduler publishes it when the
  time comes.
- **To unschedule**, set the post's status back to `ready` with
  `redsocial_post_update` and clear its `scheduledAt`. A ready post
  waits for a person or an explicit publish.
- Per platform honesty: Instagram goes live directly. TikTok lands in
  the creator's TikTok inbox as a draft for them to finish, unless the
  brand turned on Direct Post. YouTube answers `not_connected` through
  this path; upload there by hand. After publishing,
  `redsocial_publish_status` reports each target's state and live URL;
  a `pending` result means videos are still processing, so check again
  shortly.
- `redsocial_queue` shows ready and scheduled posts in posting order,
  and `redsocial_grid_get` shows the profile grid as it will look.

## The gate: agentsCanPublish

Each brand has a publishing setting, **agentsCanPublish**, and it is
**off by default**. Read it with
`redsocial_brand_publish_settings_get`. While it is off:

- `redsocial_post_publish` from an agent answers 403
  `agent_publish_disabled`.
- A post an agent saved as scheduled will not fire when its time comes.

So when a scheduled post silently never goes out, or a publish is
refused, **check this setting first**, before debugging connectors,
tokens, or the scheduler. It is the most common cause by a wide margin.

Changing it takes manage permission (`redsocial_brand_publish_settings_set`)
and is the brand owner's call, not a debugging step. When agents cannot
publish for a brand, the correct end state for a finished post is
status `ready`: a person reviews and publishes it in the app.

## Drafts are the default

Never publish or schedule on a brand without the user's instruction.
Drafting, validating, previewing, and leaving a post `ready` are always
safe. Publishing and scheduling are outward facing acts on someone
else's brand; they happen when the user says so, for the post the user
means, at the time the user means.

## The email program, in one paragraph

The same namespace carries the brand's email: lists and members,
suppressions (brand wide, and there is no undo by hand), and campaigns
sent through items with an email version. It has its own agent gate,
`agentsCanSend`, also off by default, and its own settings under
`redsocial_email_settings_get`. The working habits transfer: read the
settings first, test sends before real ones (`redsocial_post_email_test`),
and treat a refusal naming the agent gate as a settings fact, not a bug.

## Conduct

- Brands list first, playbook before captions, validate before preview,
  look before you hand over.
- `expectedVersion` on every update, no exceptions.
- A refused or silent publish is a settings question first
  (agentsCanPublish, then your per brand permissions), a platform
  question second.
- Drafts by default. Publish and schedule only on the user's word.
