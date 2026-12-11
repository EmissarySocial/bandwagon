# Bandwagon — Notes for AI Agents

Bandwagon is an Emissary template package for musicians, installed onto a running Emissary server through a Git package adapter rather than compiled or deployed on its own. See [README.md](README.md) for the product description and install steps. Every top-level folder is one template whose folder name must equal the `templateId` inside its `template.hjson`, and the `.html` files beside it are the views its actions render.

This file lives at the repo root and is the only place to add notes. Do not create files inside a template folder.

## A bundle folder holds only source — every file in it is concatenated

`bundles:` in a `template.hjson` or `theme.hjson` declares a folder by name and a content type. Emissary's `populateBundle` then reads **every** file in that folder, skipping only subdirectories — there is no extension filter — concatenates them all, and runs the result through a minifier for that content type. A stray `AGENTS.md`, `README.md`, or editor backup is therefore fed to the CSS or JS minifier as if it were code, corrupting the served bundle. Here that means [bandwagon-search/javascript](bandwagon-search/javascript/) and [bandwagon-search/hyperscript](bandwagon-search/hyperscript/), declared in [bandwagon-search/template.hjson](bandwagon-search/template.hjson).

A theme's `resources/` folder is different — it is served as plain static files, one URL per file, not concatenated. Nothing there corrupts a bundle, but anything you drop in becomes publicly downloadable, so it is still not a place for notes.

## `extends` composes templates, and the base templates live in Emissary

A template inherits actions, states, roles, schema, and datasets from each entry in its `extends` array, and a value defined locally wins over an inherited one. `base-checkout`, `base-intent`, `base-outbox`, `base-social`, and `user-outbox` are **not in this repo** — they ship inside Emissary's `_embed/templates`, so an unexplained action or role usually comes from there. Within this repo, `bandwagon-search` is the base that `bandwagon-search-albums`, `-events`, `-news`, `-tracks`, and `-users` all extend.

## `bandwagon-common` exists only to carry shared datasets

It is `model: None` with no actions and a single placeholder state; its whole job is to define the `licenses` dataset that album and song templates inherit. Adding shared option lists there is the sanctioned pattern. Note its `templateRole: album` is inert for a `model: None` template — don't imitate it as if it were meaningful.

## Option providers are `{templateId}.{datasetName}` and resolve through inheritance

A form field like `{type:"select", path:"data.license", options:{provider:"bandwagon-album.licenses"}}` is split on the dot: Emissary loads the template named by the first segment and looks up the second in its `Datasets` map. The name must be the template the form belongs to — `bandwagon-album` — even though `licenses` is *defined* in `bandwagon-common`, because datasets are copied down at inheritance time. Providers whose names have no dot (`circles`, `syndication-targets`) are built into the server instead.

**A wrong provider name fails silently in the UI.** The lookup reports the error to the server log and returns an empty group, so the form still renders — as an empty dropdown with no visible complaint. When a select is mysteriously blank, check the provider name before anything else.

## hjson does not reject a malformed key — it silently creates a different one

hjson is deliberately lenient, so a typo in a key name is not a parse error; the field simply arrives under the wrong name and whatever read it gets a zero value. A stray quote such as `{Label":"Light Green", Value:"#aad816"}` parses cleanly into a key literally named `Label"`, leaving that entry with no `Label` at all and a blank row in the picker. Nothing warns you. After editing a `template.hjson`, confirm the change actually took effect in the rendered page rather than trusting that it parsed.

## The server caches template folders — restart before concluding an edit did nothing

Emissary loads Git and filesystem template packages into memory at startup. An edit to a `template.hjson` or an `.html` view will not appear until the server reloads that package, so a change that seems to have no effect is usually a stale copy rather than a broken template.

## Pin the htmx and hyperscript resource paths

References here resolve to `htmx-1.9.12/htmx.min.js` and `hyperscript-0.9.93/_hyperscript.min.js`. Emissary still ships legacy unversioned `htmx/` and `hyperscript/` folders holding much older engines, and pointing at one of those does not 404 — the old parser simply fails on the shared behaviors bundle and every hyperscript behavior on the page stops installing, silently. On any htmx or hyperscript upgrade, sweep this repo too, not just Emissary's `_embed`.

## An unset hyperscript `:variable` is `undefined`, not `nil`

In hyperscript 0.9.93 the `is nil` / `is not nil` operators compare against `null` only, so on a fresh element `:foo is not nil` is TRUE and an init guard written that way exits immediately and never runs. Use `exists` / `does not exist` for presence checks, or the `no` operator, which covers null, undefined, and empty together.

## `hx-swap="none"` is inherited and silently discards descendants' responses

htmx inherits `hx-swap` down the DOM, so putting `hx-swap="none"` on a container poisons every `hx-boost` or `hx-get` inside it: the request fires, the server answers 200, and htmx throws the response away with no console or server error. When a boosted link "does nothing," check its ancestor chain for an inherited `hx-swap="none"` before suspecting JavaScript. `hx-disinherit="hx-swap hx-push-url"` on the container fixes it while leaving the container's own swap behavior intact.

## `class="turboclick"` on a container is intentional

Emissary's turboclick fires its synthetic click on the element actually pressed, not on the nearest `.turboclick` ancestor, so nested links, buttons, `hx-get`s, and hyperscript `on click` handlers all still fire. Container-level turboclick is correct — don't "fix" it by moving the class onto children. If a click inside a turboclick region does nothing, the cause is almost certainly the `hx-swap` trap above.

## `css` and `cssValue` are two different trust levels — pick deliberately

Both cast a string to trusted CSS, but they earn it differently. `css` is a raw, unvalidated cast, kept for one job: emitting the band's own hand-written stylesheet in [bandwagon-outbox/stylesheet.html](bandwagon-outbox/stylesheet.html), which `header.html` places inside a `<style>` element on every visitor's page. That is safe only because `data.stylesheet` declares no format, so rosetta's no-html default strips every tag from it in the form and again on save, `</style>` included. Never give it a format that keeps tags, such as `markdown` or `unsafe-any`, and never hand `css` any other field. Emissary's `custom-css=remote` format would keep the band's CSS as written and still refuse `"</"`. `cssValue` validates a single computed property value against a conservative character allowlist and rejects `expression` and `url` spellings, returning empty rather than emitting anything unsafe. Anything your template *builds* — a concatenated gradient, an interpolated color — goes through `cssValue`, as the two tag views do with `background-image: {{$backgroundImage | cssValue }}`.

## A new funcmap helper couples this repo to a minimum Emissary version

Go's `html/template` resolves function names at **parse** time, so calling a helper that the running server's template funcmap does not define does not degrade that one expression — the entire template fails to parse and the page dies. Helpers like `cssValue` arrive in Emissary through its pinned `benpate/rosetta` dependency, so a template edit that adopts a newly added helper cannot deploy until Emissary itself ships a build carrying it. Check that the helper exists in the target server's build before using it in a template here.

## Every `type: array` in a schema needs a `maxLength`

Rosetta bounds a list's length only through the schema, never in its accessors (decided 2026-10-05; see rosetta's AGENTS.md). An array with no `maxLength` lets one form field such as `feeds.5000000` build a list of 5,000,001 items. Give every array in a template's `schema` or `socialSchema` a `maxLength` sized to its real use.

## `socialSchema` types what `socialRules` write, and its arrays are written by index

A template's `socialSchema` declares the social-only terms its rules write, such as the album's `artists` and the song's `url`; Emissary adds them to its base ActivityStreams schema. Its `schema` describes the Stream, and every rule `path` must be declared there. Beneath an array declared in `socialSchema`, write items by index (`{target:"artists.0.id", …}`) and give the array a `maxLength`: `value: []` followed by `append` fails against a typed array, although it still works for an undeclared one.

## A song federates only while its album is published

`bandwagon-song` publishes to the outbox only when `{{(.Parent "view").IsPublished}}`, and the album's `publish`, `unpublish` and `delete` actions reach each song through `with-children`. A song stays published on the site while its album is a draft, because the album lists only published songs, so the album's `unpublish` and `delete` send each song's Delete with `local:false` instead of unpublishing it. Emissary sends a Create the first time a song reaches the outbox, so a song added while the album was a draft is created, not updated, when the album is published (FUNKWHALE task 1.5).

## The album's credit is defined twice, and both copies must change together

Funkwhale 2.0 validates the `artist_credit` embedded in an album, then discards it and fetches the credit again from its `id` (FUNKWHALE §7.7). So `bandwagon-album` writes the credit in its `socialRules`, and serves it again from its `artist-credit` action through `view-json` with `rules` and `schema`. The two rule lists are separate copies of one object. Funkwhale keeps only the fetched one and compares nothing, so a change made to one copy alone breaks nothing visibly; change both together.

Two idioms in those rules are not optional. The credit starts as a whole object (`{target:"artist_credit.0", value:{…}}` in `socialRules`, `{target:"", value:{…}}` as the first rule in the action), because `joinphrase:""` and `index:0` written one field at a time beneath a typed property are dropped, and Funkwhale 2.0 fails without `joinphrase`. And list items beneath a typed array are written by index, so the action's `@context` is two rules.

## Deleting a Stream tells its followers, with no step before it

Emissary's `delete` step queues the outbox task, which sends a Delete for any Stream that followers hold, and for each child deleted with it. So a template no longer runs `unpublish` before `delete`, and neither step takes an `outbox` attribute: a state's `outbox` flag decides what followers are sent (emissary-specs PUBLICATION). `bandwagon-event` and `bandwagon-news` still unpublish first, which is harmless, and `bandwagon-album` and `bandwagon-song` do not (BUG-257).

## A profile field's format is enforced, and a stored value it refuses blocks every save

Emissary checks the `bandwagon-outbox` schema's `data` formats when a form writes them and again when `User.Save` stores the User (Emissary's `service/AGENTS.md`). A stored value that its format refuses, such as a color saved as `#abc`, makes every save of that User fail, a password reset included, until the value is repaired. Before declaring a new or stricter format here, find the stored values it would refuse (emissary-specs BUG-362 has the queries).

- **`shop-url` declares no format on purpose.** No form has written it since 2025-09, so a `url` format could only ever refuse a value that a band typed before formats were checked, such as `www.example.com`.
- **`data.stylesheet` and the `description-*` fields declare no format on purpose,** so they keep rosetta's no-html default, which strips tags and collapses line breaks. Moving the stylesheet to Emissary's `custom-css` waits on BUG-362's scan for bands that load files from other websites. A Markdown format would refuse any description holding HTML, and `edit` would drop it without a word (BUG-261, BUG-360).

## MusicBrainz IDs are stored as bare UUIDs

`data.musicbrainzReleaseId` (album), `data.musicbrainzRecordingId` (song) and `data.musicbrainzArtistId` (profile) use rosetta's `uuid` format, which keeps only the last path segment of a pasted MusicBrainz URL and lowercases it. A song's ID is a recording, not a track, whatever Picard's tag names say (MUSICBRAINZ D1, D5).


## Profile editing lives in Settings, drawn by `bandwagon-outbox`

Emissary's settings page at `/@me/settings/general` loads its Profile tabs from the user's outbox, through `base-outbox`. `bandwagon-outbox` overrides `settings-tabs.html` and the General and Images forms, and adds the Colors and Style tabs, so every band-profile field is edited there. The Edit Profile button on the band page opens that settings page, which also edits the profile links; there is no profile or links modal. Keep `base-outbox` in `bandwagon-outbox`'s own `extends`, and never ship that line to a server whose Emissary predates `base-outbox`, because an unknown `extends` halts first boot.

## The theme's startup tasks depend on Emissary's own actions

[theme.hjson](bandwagon-theme/theme.hjson) lists `startupTasks`, the rows of the first-run checklist at `/startup`. Each row is checked off in one of two ways, and neither is checked when this package loads:

- **Its `value` is recorded by a `startup-save-task` step** in some action, usually one of Emissary's admin templates. A value that no step records leaves a row that can never be checked.
- **Its `value` is a connection provider ID**, such as `GEOCODE-TILES`, and the row is checked while that connection is active. Link such a row to `/admin/connections/edit?providerId=...`.

`startupDefaultPages` names the start pages that "Add Default Content" sets after it creates `startupStreams`. Each must be a path on the website, and the anonymous one must be a page that `startupStreams` creates. Emissary's `tests/startup_test.go` checks all of this for every sibling package, so run `go test ./tests` in Emissary after editing these lists.

`startupStreams` seeds the five search pages as they are on bandwagon.fm: Discover (albums) at `/albums`, which is also the anonymous start page, then `/artists`, `/tracks`, `/events`, and `/news`. Those tokens are not free to change: every `view-sidebar.html` links to the other four by these exact paths, so a search page seeded under another token leaves its siblings' links answering 404. Each content template's `tagUrl` and the hard-coded tag links in its `view.html` point at the same paths (BUG-004382).

Only Discover is seeded at the top level, so it is the only search page in the top navigation. The other four carry `parentToken:"albums"`, which Emissary's startup reads to create them as its sub-pages; a token still resolves at the root, so `/artists` works for a sub-page. That is why those four templates list `search` in `containedBy`: Emissary refuses to place a page under a parent whose role its template does not name. A `parentToken` entry must come after its parent in the list.
