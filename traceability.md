# Traceability

## 2026-08-10 — Project bootstrap

**Goal.** Stand up a new Discourse theme for an es|public Discourse Cloud instance. No design guidelines provided yet; scope limited to research, tooling and structure.

**Research.** `discourse/all-the-themes` turned out to be an index (229 official + 246 third-party repo slugs), not code. Cloned a curated 19-theme corpus into `.reference/` for grepping real implementations.

**Key finding.** `discourse/discourse-theme-skills` ships `.claude/skills/` — Discourse's own Claude Code authoring skills (~1.7k lines covering SCSS architecture, BEM, settings schema, modifiers, transformers, CSS variables, and the Blocks API). Vendored into `.claude/skills/`, re-syncable via `bin/sync-skills`.

**Architecture decisions.**
- Full theme (`"component": false`), scaffolded from `discourse-theme-skeleton` rather than hand-rolled, to inherit upstream lint configs, CI workflows and the core-features system spec.
- SCSS split into `brand/` `app/` `blocks/` `layouts/` with `common.scss` as a rules-free import manifest, per Discourse's documented architecture.
- Blocks API (`api.renderBlocks`) preferred over plugin outlets for layout work. Discourse runs it in production on Meta and states it is the direction of travel, but it is still flagged experimental — noted as a version-pinning risk.
- Display strings live in `locales/`, functional config in `settings.yml`. Enforced by convention, not tooling.

**Environment friction.** Corporate Fortinet TLS proxy breaks corepack's npm registry fetch, so pnpm cannot be installed via `corepack enable`/`corepack install`. Working invocation is `npx pnpm@10.28.0`. macOS system Ruby 2.6 is too old for `discourse_theme`; installed Homebrew Ruby 4.0.6.

**Verification.** `pnpm lint` green across stylelint, eslint, prettier and `ember-tsc`. System specs not runnable locally (require a Discourse dev checkout); CI covers them.

**Open.** Target instance URL for `discourse_theme watch` not configured. Brand assets and category taxonomy pending.

## 2026-08-11 — Direction agreed

- **Community model:** mixed — support for public-administration customers alongside open knowledge categories.
- **Architecture:** hybrid. Blocks confined to the custom homepage; all other surfaces via SCSS + transformers over native layouts. Rationale: the Blocks API is still experimental, so the blast radius of an API change stays limited to one page that can fall back to a stock homepage.
- **Theme name:** `Espublico Theme`, block namespace `theme:espublico:*`.

## 2026-08-11 — Brand foundation

**Target.** `gestionaavanza.espublico.com` — community for esPublico's *Administración Avanzada de Gestiona* certification programme. Login-required is on, so the site cannot be inspected anonymously (403 on `/categories.json`); no visual baseline captured and category slugs unknown.

**Palette derived, not invented.** Taken from `presentaciones/assets/css/corporate.css`, `[data-brand="gestiona-avanza"]`. The cyan ramp there was sampled from the official logotype and is explicitly marked as not-to-be-adjusted.

**Accessibility finding that shaped the design.** The brand cyan `#00b4d3` scores **2.48:1 on white** — far below the 4.5:1 that WCAG 2.1 AA requires, and this forum serves public administration under RD 1112/2018. Even the darker `#00839e` misses at 4.43:1. Resolution: cyan is demoted to a fill/border/large-mark colour on light surfaces, and interactive text uses the parent Gestiona petrol `#006d85` (5.96:1). This is brand-coherent rather than a compromise — the isotype is petrol arcs wrapped around a cyan arrow, so both colours are already the mark. On the dark `#003040` surface the cyan clears AA (5.66:1) and does carry interactive text, so the brand signal is strongest exactly where it is legible.

`success` and `love` were darkened the minimum amount needed to reach 4.5:1 while preserving hue (`#00bb88`→`#008762`, `#ee0055`→`#e90053`). Every colour in both schemes is contrast-checked.

**Open.** API key or staging site — without one nothing can be verified visually and `discourse_theme watch` cannot run.

## 2026-08-11 — CI

Pushed to `gestionatools-org/discourse-theme`. Linting green; the two test jobs fail upstream.

**Template lint (fixed).** Correction to the commit message on `3e312c2`: the trigger was not a skeleton gap. `discourse/.github` #216 (2026-05-15) makes the shared workflow *skip* the template-lint step when no config is present — the skeleton passes CI precisely because it ships no `.template-lintrc.cjs`. Copying that file over from `discourse-theme-skills` is what turned the step on, and the skeleton has no `ember-template-lint` binary to run it. Deleting the file would also have fixed it; declaring the dependency was chosen instead because the homepage blocks will be `.gjs` and template lint catches accessibility defects that matter here — it rejected an alt-less `<img>` in a smoke test. Note `discourse-theme-skills` pins `@discourse/lint-configs` 2.43.0, which still exported `./template-lint`; 3.2.0 does not, so the config is self-contained.

**Redis (upstream, resolved 2026-08-11).** `backend_tests` and `system_tests` both failed at "Create and migrate database" with `Redis::CannotConnectError`, caused by `*** FATAL CONFIG FILE ERROR (Redis 8.0.2) *** Can't open the log file` during the Start redis step. Reproducible across three runs, not flaky, and nothing in this theme could influence it. It cleared on its own upstream — both jobs pass now — so the earlier "treat linting as the effective gate" conclusion no longer applies. All four checks are live.

## 2026-08-11 — Instance reconnaissance

**Access.** A Global-scope API key against PRE unblocked the taxonomy work. Note the gem stores credentials in `~/.discourse_theme`, keyed by project path — *not* in `.discourse-site`; the skeleton's `.gitignore` entry is vestigial and offered no protection. During this session the key was leaked into the chat transcript by a redaction filter that matched on hash key names, and under `api_keys` the key name is the site URL, so the value passed through. Key must be rotated.

**Taxonomy.** 35 categories, 13 top-level. Three findings reshaped the homepage design:

1. **Slugs are legacy and no longer describe their category** — id 4 "Te contamos…" is `comunidad-expertos`, id 5 "El foro del Certificado" is `grupos-de-trabajo`, id 50 "Analiza" is `analitica-datos`, id 53 "Moderadores" is `vota-tu-gestiona`. Everything is therefore keyed by numeric ID; a slug rename would silently empty a lane.
2. **Category 73's whole tree is a repository, not a forum.** 66 topics with `post_count == topic_count` exactly — not one reply in its history. Presenting it with a topic list would advertise a conversation that does not exist.
3. **Category 78 "Pósters" is the most conversational surface on the site** (5.7 replies/topic, the highest anywhere) and one of only four publicly readable categories, yet it sits buried as a subcategory of an announcements channel.

Only cat 4 and children 66, 78, 87 are public; everything else is `read_restricted`. 59 groups exist, including 33 `CAAG*` cohorts — deliberately unused, see below.

## 2026-08-11 — Custom homepage

**Scope decision.** Ricardo confirmed the five lanes, `custom_homepage`, and promoting cat 78. He also ruled out differentiating by cohort or certification status: *every member is a student*. That collapses the conditions to nothing — the only split is anonymous vs. signed in, which category permissions already enforce server-side. No `user` or `group` conditions anywhere.

**Lane shapes derive from measured use, not tree position.** News (177 topics/year) gets excerpts; forum (1.7 and 4.5 replies/topic) gets the reply count promoted as proof of life; showcase gets an image grid; library gets directory cards and *no topic list at all*.

**Layout** keys off a container query rather than the viewport, since the homepage narrows when the sidebar opens and should answer to the space it has.

**Two bugs CI caught that local lint could not.**
- `type: list` settings arrive in JavaScript as a pipe-separated **string**, not an array. The block's arg validation rejected it at registration, and that error aborted the theme's JS — which is why *seven* core-feature examples failed rather than just the homepage ones. Fixed by splitting in the initializer, where the setting enters.
- The remaining failures were `custom_homepage` working as intended: seven examples start at `/` and expect core's topic list or `#create-topic`. Narrowed with `skip_examples`, not deleted.

**Coverage gap, recorded deliberately.** `topics:read` also skips "lists topics for a category", which would pass on its own — Discourse exposes no narrower key. 19 examples drop to 10. Category listings are now unguarded by CI and need manual checking when topic-list styling changes.

**Not visually verified.** The instance is login-required and this session had no browser session; only compilation (27 theme fields, 0 errors) and CI are confirmed.

## 2026-08-12 — Real event dates in the events lane

`discourse-calendar` was installed but disabled on PRE. Enabled it, plus `sort_categories_by_event_start_date_enabled`; the other two switches (`discourse_post_event_enabled`, `display_post_event_date_on_topic_title`) were already on.

**The lane now shows a real start time where one exists.** `event_starts_at` reaches `topic_list_item` for topics carrying an `[event]` block, so the same lane renders both kinds without a second request: event date where serialized, topic date otherwise, distinguished by a `--scheduled` modifier.

**Core's date helpers cannot render future dates and this is not obvious.** `relativeAgeMedium` computes `now - date` and treats anything under one minute as "now" — a negative distance clears that threshold, so `format="medium"` renders *every* future date as "now". `format="tiny"` is better but discards the sign, making an event three days out read exactly like a topic bumped three days ago. Event dates are therefore formatted absolutely with `Intl.DateTimeFormat`, locale taken from `<html lang>` so it tracks the Discourse UI rather than the browser. `moment` was rejected despite being the plugin's own idiom: it is an allowed eslint global but carries no type declaration, so `lint:types` would break.

**Two verification mistakes worth remembering.** `discourse-calendar` was read from its standalone repo, which is stale — the plugin now lives in `discourse/discourse` under `plugins/`, where the category-settings connector has been rewritten for the form-based editor. And `sort_topics_by_event_start_date` was reported unset three times running because `/c/<slug>/<id>/show.json` errors while `/c/<id>/show.json` works, and a `jq // "unset"` default dressed the error up as an answer. The flag was set all along. Both facts underpinning the block itself were re-checked against the in-core copy and hold.

**`[event]` fails silently when malformed.** It is a *block* bbcode, so the tag must open its own line; an emoji glued in front makes it cook as plain text. `EventValidator` returns early when zero events are extracted, without adding an error, so the post saves looking fine. Both events created during this session hit exactly this. Verify against the cooked HTML (`div.discourse-post-event`), never against a successful save.

**Reference corpus is stale relative to the pinned lint config.** `@discourse/lint-configs` 3.2.0 requires the `discourse/ui-kit/*` imports and `trustHTML`; every theme in `.reference/` still uses the old `discourse/components/*`, `discourse/helpers/*` and `htmlSafe`. Copy patterns from the corpus, but let the linter arbitrate imports.

## 2026-08-15 — Topbar above the site header

**Goal.** A full-width band above the header carrying the destination links and live community figures, on the model of `community.zapier.com`.

**Placement.** Core's `above-site-header` outlet, rendered in `application.gjs` outside `<GlimmerSiteHeader>`. Normal flow above a sticky header means the band scrolls away with no offset arithmetic. Same outlet `discourse-brand-header` uses.

**Decisions.**
- The three destination links moved out of the header, where they had been hidden below `lg` since v0.10.0 for lack of room. Below `lg` the band shows figures and drops the links — the maintainer's call, against the recommendation, so the band stays recognisable as the data band at every width. Consequence accepted: the links are reachable from nowhere on a phone, fixable from admin with sidebar links if it bites.
- Members plus two 30-day windows rather than lifetime totals, which on a closed community read as an empty forum.
- `I18n.toNumber` rather than core's `number()`, which abbreviates past 999 and would render a 1,240-member community as "1.2k".
- The `/about.json` memo lives on a service, not at module scope. A module-level cache outlives every acceptance test and would pin the first response for the whole suite.

**Test cycle.** `test/acceptance/topbar-test.js` is the repository's first frontend test, which switches on a CI job that has never run here: the shared workflow builds its matrix from `Dir.glob("test/**/*.{js,gjs}")`, and `test/acceptance/` held nothing but `.gitkeep`. The suite cannot run locally — no `test` script, and it needs a Discourse checkout with Postgres, Redis and an Ember build.

**Admin-route gate.** Originally routed to manual verification, on the grounds that `visit("/admin")` drags in the admin bundle for a one-line getter. Overruled by the maintainer: it is the only behavioural branch that would otherwise ship unverified, and the figures task builds on `visible`, which composes it. The test configures a link URL first, or the band would be absent on `/admin` through `hasLinks` and the assertion would pass for the wrong reason.

## 2026-08-16 — The band settles, and main gets a gate

**Which figures.** `topics_30_days` read 9 on PROD, next to 374 members and 114 people active. A 30.5 % monthly active rate with a 9 beside it invites the reader to divide and conclude nobody writes. Partly a window artefact, mostly the wrong measure: this community lives in replies, not new threads — category 5 averages 1.7 and 4.5 replies per topic, 78 reaches 5.7, 73's whole tree has never received one. Topics count initiative; posts count participation. Swapped for messages and likes. The label says "messages", never "replies": `topics` counted `Topic.listable_topics` while `posts` is a bare `Post.where(created_at > …)`, so it includes PMs and restricted categories.

**One period lead-in.** The band mixed a lifetime total with three 30-day windows and only said so on two of them, which made active users read as an all-time figure sitting between two monthly ones — the opposite of what it measures. Now the total stands alone, a rule separates it, and "Este mes:" introduces the three windows. Active users leads the group so that when the two secondary figures stand down below `lg` the survivor renders as one contiguous run instead of stranding the lead-in.

**The links went back to the header.** Reverts the placement half of `992f280`, two days after the maintainer's call to move them out. The band keeps the figures and loses everything else, which simplified it rather than shrinking it: `lib/topbar-links.js` disappeared (it existed so two files could share one answer; with one consumer left it was indirection, not DRY), and the `--no-stats` modifier and its CSS went with it.

**Three homepage lanes were displaying wrong data, all green in CI.**
- *Library counts reported zero for the two largest trees.* `topic_count` counts direct topics only and `subcategory_count` is `null` on the preloaded site categories — it is populated by the category-list serializer, which the homepage never calls. The lane whose whole purpose is to advertise the library announced it was empty. `categoryStats()` now sums the subtree client-side from `Category.list()`, no extra request.
- *Titles double-encoded any fancy character* — "La Seu d'Urgell" rendered as "La Seu d&rsquo;Urgell". `fancy_title` arrives already cooked, and `dReplaceEmoji` escapes before substituting. Core renders `fancy_title` raw for exactly this reason; the four topic blocks now do too.
- *The category definition topic led the showcase grid* — pinned, so it sorted first, and imageless, so it opened the grid as an empty grey card. `loadCategoryTopics` drops every definition topic, filtering before the slice so lanes keep their length.

**Branch protection.** Recorded as a convention in `CLAUDE.md` and enforced nowhere, which is how PR #14 landed on main with four jobs still running. `main` now requires `linting`, `backend_tests`, `frontend_tests` and `system_tests`. Required reviews stay off (a sole maintainer cannot approve their own PR) and `enforce_admins` stays false as an escape hatch for the shared workflow this repo does not control. The trap worth remembering: `check_for_tests` builds the CI matrix from `Dir.glob`, so deleting the test files would stop a required context from ever reporting and would block every PR forever.

**Settings documentation.** The three link settings take a URL straight to `href` after a trim, so an absolute destination typed without its scheme resolves against the current page — `demo-a.example.com` becomes a 404 on this host. It had already happened once on `demo_url`. Documentation only: `validations: { url: true }` exists only inside a `type: objects` schema, and converting the three would discard the values admins have stored.

## 2026-08-17 — Homepage data, second pass

**The showcase now requires a cover image.** The lane exists so members can exhibit certification work; a card with no image exhibits nothing, and those topics were still taking a cell filled with a grey box and a picture glyph — three of six on the live instance, so half the grid read as broken. `loadCategoryTopics` gained `requireImage`, applied before the slice. Measured on category 78: 30 topics in the first page, 29 after the definition topic, 12 with a cover image — six cells against twelve candidates.

**Events split into upcoming and past.** Category 59 carries `sort_topics_by_event_start_date`, but the listing it serves is *exactly* `bumped_at` descending — verified by comparing the served order against a `bumped_at` sort. The one upcoming event led the lane only because it happened to be the most recently bumped topic; four write-ups later it would have dropped off a four-row lane entirely. The split is therefore client-side: "Próximamente" soonest-first, then "Celebrados" in recency order, each rendering nothing when empty. `fetchTopics` now loads the page unsliced, because slicing first would discard an upcoming event below the cut before it could be promoted — the exact bug the change exists to prevent.

**Emoji in excerpts.** One news excerpt in four printed `:automobile:` as words: `ExcerptParser` strips cooked HTML to text and turns emoji images back into shortcodes. Fixed with `emojiUnescape`, not the `dReplaceEmoji` used for category names — that one escapes its input first, which is right for plain text but would re-encode an excerpt that is already HTML-encoded (30 of 30 sampled carry entities) and reproduce the `&rsquo;` bug fixed the day before.

**Instance state.** PRE upgraded to 2026.8.0-latest.1. This theme became the **only** theme on the instance and therefore the default — Air Theme (id 2), the legacy `Gestiona avanza` (id 1) and the earlier id 14 install were deleted, so every push to `main` now lands on every PRE user immediately, and there is no fallback theme to switch to. That is what the green-CI-before-merge rule is protecting. The 2026-08-11 API key was revoked, which leaves `discourse_theme watch` needing a `--reset` before it can run again.

**A stray `[event]` removed.** Topic 2592, a July newsletter, carried a mistyped 2026-11-06 reference to the November congress — which has its own event in topic 2600. Two symptoms worth recognising: `display_post_event_date_on_topic_title` decorated the newsletter with an "en 3 meses" future badge in its category listing, and `/discourse-post-event/events.json` reported two site-wide events when there was one. The site-wide feed is only as clean as the `[event]` blocks in ordinary posts.

**What the six bugs have in common.** Every one of them passed CI green, because none of them broke anything — the lanes rendered fine and stated falsehoods. `javascripts/discourse/blocks/` has no test coverage at all; the acceptance tests cover the topbar and the header links only.

## 2026-08-24 — Hygiene sweep

Shipped as `theme_version` 0.16.2. Documentation and one weight, no behaviour —
the version moves so the installed theme can be told apart from 0.16.1, not
because anything on screen changed.

**`settings.yml` described a plugin state that changed twelve days earlier.** The events lane's comment said `calendar_enabled` is off and the lane is sorted by topic recency. The calendar was enabled on 2026-08-12 and the lane has read `event_starts_at` ever since — the setting's own comment contradicted the block it configures.

**Weight 600 was back.** Phase 1 of the brand audit stripped the four occurrences the theme had; the topbar reintroduced one on 2026-08-15, and `docs/superpowers/specs/2026-08-15-topbar-design.md` is where it came from — the spec's appearance table specified it. Corrected in both, or the next implementer reads the spec and puts it back.

Set to 700 rather than the 500 the design arguably means. Core serves Roboto 400 and 700 only; CSS font matching resolves a requested 600 *upward*, so the figures have been painting in the real Bold face all along and 700 changes the declaration without changing a pixel. 500 would match *downward* to 400 and flatten the figures into their labels — it is the right value only after `Roboto-Medium.woff2` is vendored, which is open decision 3.

**`docs/brand-audit.md` was still writing as of v0.5.0** with the subject pinned at `theme_version` 0.2.0, ten versions behind. Finding 5 ("every core surface outside the homepage is still stock") had stopped being true: header, nav, sidebar and topic-list are all styled now, and what remains of the finding is the topic view alone. Phase 3 gained a per-surface status table, and open decisions 1, 2 and 3b were folded into a resolved line — they were settled on 2026-08-12 and never struck off.

## 2026-08-24 — Test coverage, then the last stock surface

**Two test layers, split by what each needs.** The homepage blocks had no coverage at all, and the six data bugs of 2026-08-16/17 had all passed CI green because none of them broke anything — they rendered fine and stated falsehoods.

`test/unit/` and `test/acceptance/category-topics-test.js` (25 tests) cover the data pipeline at the function boundary. `loadCategoryTopics` takes the store as an argument rather than reaching for the service, so the whole fetch path is testable with a fake store and no network stub. The four Category-dependent functions need an application booted for `Category.list()`, so they use `acceptance` + `needs.site` — but no test there visits a route.

`test/integration/homepage-lanes-test.gjs` (7 tests) covers what only the DOM reaches: the two encoding bugs, the events split, the showcase's image requirement.

**Three harness facts, none guessable, all now written into the files.**

1. **Theme modules import from `test/` without the `javascripts/` segment.** The bundle uses `javascripts/` as the source root, so `javascripts/discourse/lib/x` compiles to `<theme>/discourse/lib/x` while `test/` sits directly under the theme root. Relative, never absolute — a bare `discourse/lib/...` collides with core's namespace, and the theme id in the root (`theme-1` in CI, 15 on PRE) is not stable.
2. **`visit("/")` does not render the theme's blocks in tests.** `custom_homepage` is applied server-side and does not reach the JS test environment; `/` is core's discovery route there. `topbar-test.js` carried a comment asserting the opposite, never verified because those tests visit `/latest` — corrected. Blocks render through `<BlockOutlet>` with `setupRenderingTest` + `withPluginApi(api.renderBlocks(...))`, core's own pattern. The vendored block skill's testing snippet is not sufficient: it shows `registerBlock` outside `withTestBlockRegistration` and never shows a render.
3. **`setupRenderingTest` runs `autoLoadModules`**, which executes the theme's own initializer, so `homepage-blocks` already has a layout before any test body runs. The tests use `main-outlet-blocks` instead. Outlet layouts *do* reset between rendering tests — core reuses one outlet fifteen times in a file.

**The lesson that cost the most.** Fixture topic ids must avoid core's category definition topics; the site fixture puts one at **11**, three times over. `loadCategoryTopics` drops those silently, the lane falls through to its empty state, and the assertion fails on a missing element that reads exactly like a rendering bug. One digit separated a passing test from five CI runs spent on emoji settings and helper contexts that were working correctly all along. Ids now sit at 900000+.

Method note, recorded because it generalises: after the first "obvious" fix failed, the next move should have been to instrument the DOM and *look*, not to try the next plausible hypothesis. Doing that at the end produced the answer in one read. `CLAUDE.md` already says it — "si el primer fix falla, detente, re-analiza el flujo completo" — and it was not applied.

**The topic view, v0.17.0.** The last stock surface of a member's session, and the close of Finding 5 and Phase 3. Deliberately small: core keeps the post stream's mechanics, the theme adds the brand layer. The topic title takes Roboto Slab at the system's 28px step — page titles are the one place the system spends Slab, so the two brand moments a member meets are the homepage and the top of a thread. Quotes go flat with a neutral hairline, *not* the cyan filo: that gesture means "active, focused or leading" and a quote is none of the three.

Two variables left unset on purpose. `--content-border-color` already resolves to `--ga-border` from `topic-list.scss` and reaches post separators too; `--d-content-background` is global, so setting it would repaint categories, search and the list at the same time.

**Confirmed on PRE by the maintainer the same day** — the only verification this surface can get, since `core_features_spec.rb` skips `topics:read` and `topics:reply` and `discourse_theme watch` is still unauthorised.

**Weight 500 turned out not to be a vendoring job.** `google/fonts` now ships only the variable `Roboto[wdth,wght].ttf`; the CSS API serves Roboto v51 sliced into ~9 `unicode-range` subsets, where the 400 and 500 URLs are the same file. `discourse-fonts` ships static Regular and Bold from an older cut that can no longer be reproduced. Mixing them would put the mismatch on precisely the weight meant to signal emphasis. Open decision 3 in the audit now states the four real options; none is taken.

**Versioning convention, made explicit:** features take the minor, fixes and chores the patch. Every release from 0.10.0 follows it except 0.16.3, which was a `feat:` given a patch — left as is, since it had already been pulled.

## 2026-08-25 — PROD parity deferred behind the category reorganisation

The standing "verify PROD category IDs" task was **not** done, by decision. A
category reorganisation is the next block of work, so diffing IDs now would
measure a map about to be redrawn. The maintainer confirms the two taxonomies
match today by eye — enough to plan against, not enough to ship ID-keyed config
on. The diff moves to where it belongs: the gate immediately before the theme
installs on PROD.

**What a reorg does and does not cost.** Discourse category IDs survive rename,
slug change and reparenting, so the long-agreed promotion of category 78 to top
level is free — it stays 78. Only create, delete + recreate and merge issue or
retire IDs.

**The exposure is PRE, not PROD.** All five homepage lanes are keyed by numeric
ID, so a reorg that touches IDs breaks the live instance's own settings, and the
theme is the only one installed there. Three failure modes, and only the first
announces itself:

| Change | Symptom |
|---|---|
| category deleted or merged | `c/<id>/l/latest` 404s, the lane shows an error |
| topics moved out, ID kept | lane renders its `<:empty>` state, silently |
| category repurposed | lane renders the wrong topics, silently |

The two silent modes are indistinguishable from a genuinely quiet category, so
neither the theme nor CI can report them. `settings.yml` now carries this table
in its header, because that is the file someone opens when a lane goes blank.
Retuning the lane settings after the reorg is unavoidable work, and PROD parity
is a by-product of that pass rather than a separate task.

Agreed order: reorganise PRE → retune the lane settings → check the five lanes
render → replicate on PROD → parity diff + PROD settings.

## 2026-08-25 — The category reorganisation, designed

Full design in `docs/superpowers/specs/2026-08-25-category-reorganisation-design.md`
(#30). **34 categories → 17 active, 10 visible top-level → 9, no new IDs.** Sixteen
categories dissolve into tags or into their parent, 71 is archived, and only 73
keeps children — kept as the deliberate exception after collapsing it was offered
twice and declined twice.

The axis moves from subcategory to tag. Three findings justify it: the three
programmes may see each other, so per-category permissions buy nothing against 59
groups; a tag crosses categories, which a póster topic needs because it is both an
arrival announcement and a library resource; and a tag survives a reorganisation
where a category-keyed lane empties in silence.

**Most of the dissolved categories already carry their tag** — `trucazo` on 13 of
62's 16 topics, `seminarios` on 46 of 67's 50, `newsletter` on 20 of 65's 28. They
were duplicating a classification the topics already had, which is the clearest
argument in the design that they are tags wearing category clothing.

**One permission widens and it does not undo cheaply.** 65 Newsletter is
read-restricted, 4 is not, so dissolving it makes 27 topics readable by everyone
who can read Noticias. Accepted by the maintainer. Deleting 65 retires its ID, so
restoring the restriction would need a new category and a second move — the exact
create-and-move the rest of the plan avoids.

**A measurement trap, recorded because it produced four wrong readings.** A
category's `latest` listing includes its subcategories' topics and pins the
definition topic first, so reading activity from the first row reports the
definition topic's age: 78 read as 4 months idle when it was 5 days, 62 as 17
months dead when it was 19 days alive. Take `topic_count` from `categories.json`,
never from a listing.

PRE goes first and PROD follows, decided after the two documents disagreed about
it. PRE is a faithful rehearsal — the taxonomies match ID for ID — and rehearsal
is what phases 3 and 4 need, since bulk tagging and topic moves cannot be undone
once the source category is deleted.

## 2026-08-26 — Phase 5: the homepage catches up with the new taxonomy

Theme code only (#31, #32). Five lanes become six; **57 tests, all green**;
`theme_version` 0.17.0 → 0.18.1.

| Change | Why |
|---|---|
| news lane → site-wide `latest` | keyed on category 4 it was 57% arrival announcements, because 4's listing carried 78's 164 topics |
| a sixth lane for "Tengo una idea" | 318 topics at 3.6 replies, the largest category on the site, and it had no heading of its own |
| `loadCategoryTopics` takes a `tag` | the showcase lane needs the póster subset of 78 once that category also holds welcome content |

`news_category_id` is deleted; `ideas_category_id` and `ideas_count` are added.
Nothing else moves, because every category anchoring a lane is renamed or
reparented rather than recreated.

**The news lane is now the one a reorganisation cannot empty**, since it no longer
names a category.

**The tag filter goes to the server, unlike `requireImage`.** That one filters the
page already fetched, which is right for it and wrong here: the póster subset is a
growing minority of 164 topics, so a page filter would show a handful of cards and
call the rest absent. The endpoint was verified against the live API before the
test was written — `c/62/l/latest.json?tags[]=markdown` returns 6 of 16. An
empty-string guard keeps an unset setting from becoming `tags: [""]`, which matches
nothing and would empty a lane silently.

**"Tengo una idea" is a second `BlockForum`, not a new component.** It was already
parameterised and its shape is what a category at 3.6 replies/topic wants. The icon
and the empty string were the two things its template hardcoded; both became args.
The forum lane deliberately does *not* also point at 18 — with a lane each, that
would print the same 318 topics twice on one page.

`loadLatestTopics` is a separate function rather than a mode of `loadCategoryTopics`,
because a falsy category id there means *the lane is switched off* and must not
touch the network. It drops definition topics too, and that matters more: a category
lane only ever met its own subtree's, while `latest` meets every one on the site
whenever a category is created or edited.

### Two Blocks API behaviours, measured here and absent from the vendored skill

Both were found the expensive way, each costing a CI run, and both are now in code
comments where they will be met again:

- **An undeclared arg aborts the entire QUnit run** with an uncaught `BlockError`,
  taking down tests that have nothing to do with blocks — 25 of 56 never ran.
  Declare a new arg inert first, then honour it.
- **Rollup hard-fails the whole theme bundle** on an import of a missing export and
  reports a compile error rather than a test failure; all 56 tests died as one
  global error. Export an empty stub before writing the implementation.

### CI is the test runner, including for the red step

There is no Discourse checkout on this machine, so QUnit only runs in
`frontend_tests` on a PR — roughly four minutes per red-green cycle, which is the
reason to batch a red push rather than go test by test. The full cycle for #31 ran
four times: compile error, global abort, a clean red of exactly 7, then green.

### Unguarded, and worth knowing

`lightbulb` was added to `svg_icons`, and **no test can guard it**: `dIcon` writes
the `d-icon-<name>` class whether or not the SVG sprite carries the symbol, so a
missing entry renders an empty box with the suite green. It joins category listings
and the topic view on the list of surfaces only the maintainer's eyes cover.

**Not done, deliberately:** the showcase lane is not wired to a tag. The capability
ships and is tested; pointing the lane at the póster tag is phase 6, once that tag
exists.

## 2026-08-26 — Phases 1 to 3 execute, and a missing icon turns out to be a frozen instance

Thirteen PRs, #30 to #42. The taxonomy work moved from design to execution on PRE:
renames and slugs, the tag vocabulary, and 800 topics tagged. Phase 4 — moving topics
and deleting categories — is where it stops, deliberately, because it is the first
step that cannot be undone.

### The bulb that was never there

The day's longest thread began as "the lightbulb icon does not render" and ended
somewhere else entirely. `svg_icons` was declared correctly, the arg was wired
correctly, the tests were green. The lane itself was absent — and so was the setting
behind it, and the entry in `svg_icons`.

**PRE was not running `main`.** A `d-compat/2026.8` branch had been cut automatically
at 01:08 UTC that morning, the first this repo ever had, and Discourse moved the
instance onto it by itself: `branch: None`, `remote_compat_ref: d-compat/2026.8`,
`commits_behind: 0`, `theme_version 0.17.0`. Perfectly up to date with a branch nobody
chose, while six PRs sat unreachable on `main`.

Three corrections came out of chasing it, each replacing something asserted too
early:

- The nightly run did not *decline to advance* the branch, it **created** it. The
  evidence for "it never advances" is the shared workflow's own source
  (`Branch #{branch} already exists on origin. Skipping.`), not the observation that
  first suggested it.
- The branch is cut for the **current** core version, not the previous one. Discourse's
  latest tag was `v2026.8.0` and PRE ran `2026.8.0-latest.1`, so there was no core
  upgrade to escape through — a fix that had been written into `CLAUDE.md` and had to
  come back out.
- Deleting the branch alone would not have held, because the next run recreates it.
  The workflow had to go with it.

`d-compat-branch.yml` is deleted. What this theme gives up is implicit protection for
an instance on older core; the explicit tool for that is `.discourse-compatibility`,
still in the repo and still empty by choice.

The lesson worth keeping is not "check which branch the instance follows". It is that
**the day a compat branch first appears, there was nothing to check the day before**.
`main` is what the instances run, right up until it silently is not.

### What measuring changed about the plan

Three things the design had asserted without evidence, checked with a Global-scope key
that was created for the purpose and revoked the same day.

**Permissions are neutral.** All fifteen dissolutions move topics between categories
with the same effective audience. `read_restricted` here does not mean what it looks
like: category 65 was limited to `Certificación`, which has **375 members against 373
registered users**. The group is the community. So the plan's headline irreversible
risk — widening read access on the 27 newsletters, "not cheaply undone" — was never a
widening at all. This also turns the case for tags over subcategories from a
reasonable assumption into a measurement: there is no confidentiality boundary between
the programmes for a subcategory to express.

**PRE and PROD are not the same data.** Category IDs match exactly, 34 against 34.
Tag counts and topic counts do not, in both directions: `caag` 40 against 15,
`analiza` 62 against 69, and category 5 holding **196 topics on PRE against 252 on
PROD**. Every other count matches, so it is one category out of step rather than a
stale copy. Phase 3 needed its own worksheet.

**The instance was configured as if tags were marginal**, and the reorganisation makes
them the primary structure. `max_tags_per_topic` was **3** — topics already carry 2–3,
so a bulk append would have exceeded the cap on roughly a hundred topics, failing
partway rather than cleanly. `max_tag_length` was 20, which truncated
`administracion-avanzada` on entry and briefly renamed it. Raised to 7 and 30.
`max_tag_search_results` is still 3, and is the likeliest reason the vocabulary had
grown to 226 tags: three suggestions while typing is how you fail to find the tag that
exists and invent another.

### Traps that only appear when you execute

**Bulk selection follows subcategories.** Category 5 still has three children, so
*select all* there reaches 307 topics rather than 199 — `administracion-avanzada`
would have landed on 102 February-campaign topics, five from Recursos compartidos and
one V9 topic. `?no_subcategories=true` is the fix. Category 5 was the only source with
children.

**The bulk dialog cannot mint a tag.** It only offers tags that already exist, and
there is no standalone "create tag" button anywhere in the admin. A tag is born by
being applied to a topic or typed into a tag group. This cost a false start on
`campana-2024`, which the dialog accepted and silently did not apply.

**`topic_count` excludes unlisted topics as well as the definition topic**, and
category 3 holds nine unlisted `expertos-espublico` talks that *select all* will not
see in phase 4. It is the only category affected; the other seventeen return exactly
`topic_count` + 1.

**Three tag variants were invisible to a plan written from canonical names** —
`app-móvil`, `seminario`, `póster` — and the maintainer found all three by reading the
live vocabulary rather than the document. A normalised sweep then turned up 11
families of near-duplicates. `búsquedas-avanzadas` is the shape of it: three spellings,
16 uses between them, and the correctly formed one has a single use.

### The constraint earning its place on day one

Category 5 finished phase 3 at **196 of 198** tagged, which is correct. The two
holdouts already carried `developers`, and `max 1 per topic` refused them a second
programme tag. In a bulk operation over 198 topics the partition held itself — 196, 2,
no overlaps — with nobody reading a row. That is the whole argument for the tag group,
demonstrated the first time it was used, and it answers the question that had been
asked that morning about what the group was for.

### Naming, and one decision reversed

Category 5 went through three names in a day: *Expertos* from the design, *Usuarios
certificados* during phase 1, and back to **Foro del certificado**. The one that
survived is the only one of the three that names the place rather than the people in
it, and the category is the general forum rather than a roster. The homepage lane
title was aligned with it, retiring one of the six placeholder strings.

The tag group was renamed too, from `Certificaciones` to **`programa-certificacion`**.
There is a *user* group called `Certificación` with 375 members; the two things in this
project that had nothing to do with each other were one letter apart. Three different
things here answer to "group" — user groups, tag groups and categories — and the
ambiguity cost real confusion twice in one day.

**`posters` is kept and cleaned rather than retired.** The design retired it into
`alumno-certificado` and minted a fresh tag for genuine pósters, arguing that stripping
leaves no way to tell a missed póster from a correctly-cleaned non-póster. The
maintainer's objection was that pósters and arrival announcements are becoming two
different kinds of post and deserve two tags — which the design wanted too, it only
declined to reuse the name. The auditability argument does not survive a *full* sweep:
removing the tag from all 158 topics in one operation and reapplying it deliberately to
the ~17 genuine ones gives the same guarantee while keeping a word the community has
used 158 times.

**Subcategories are settled as a standing rule**, and it outlives this reorganisation:
conversational surfaces stay flat, documentation categories may keep children. The test
is measurable rather than aesthetic — category 73's seven children hold 66 topics and
have never received a single reply, so there is no conversation to fragment. That
retires the residual about 73: it is not an exception to a flat tree, it is the rule
applied to a documentation category.

## 2026-08-27 — Phase 4: the tree comes down, and nothing is lost

**34 categories → 17.** The irreversible phase ran end to end on PRE and, in the event,
**deleted no topic at all**: the two candidates for the bin were archived instead. 284
topics moved in 16 operations, 17 categories deleted, six deliberate departures from the
plan.

The method that made it safe was cheap and worth reusing. **Every move was verified by
topic ID, not by count.** The source category's listing was captured before the move and
each topic located in the destination afterwards, so "nothing was lost" is a measurement
rather than an inference from arithmetic that happens to balance. It also caught the two
faults below, which no per-category count could have surfaced.

### The trap the plan did not have

Every source category's listing carries its own definition topic, and **only 4 of the 15
were pinned** — the rest sort by activity, mixed into real content. A *select all → change
category* takes it along.

That is not cosmetic, and the reason is in the theme. `definitionTopicIds()` builds its
exclusion set from `Category.list()` via each category's `topic_url`; **delete the source
category and the entry disappears, so the orphan stops being filtered** and surfaces in the
lanes as an ordinary recent topic — most visibly in the site-wide news lane. An
`Acerca de la categoría Newsletter` would have appeared in Noticias, and only after the
deletion that made it irreversible.

Reading each definition topic's id off the API and handing it over per category was cheaper
than hunting a title in a 103-row list. All 15 stayed put.

### Two Phase 3 errors that only a full sweep would find

Walking all 441 topics of category 18 after the moves turned up two faults in the bulk
tagging. `campana-2024` had been applied to category 58's 102 topics as well as category
57's 20 — 122 uses conflating two campaigns, and the tag is the *only* thing that survives
those categories being deleted. And the 20 topics arriving from 57 carried no
`administracion-avanzada`, because Phase 3 swept category 18 while they were still outside
it.

Both fixed in two operations, and **the order made them exact**: strip `campana-2024` from
everything carrying `campana-febrero-2025` and precisely the 20 remain, so the second
filter returning 20 is itself the proof that the first worked.

The generalisable lesson: *bulk-tag a destination after its inbound moves, not before.*

With the categories gone the tag became the classification, so the three were renamed to
`ideas-2024` / `ideas-2025` / `ideas-v9`, sitting alongside plain `ideas` (319 live ones).

### What the plan got right, and the one thing it missed

The headline risk never materialised. Five lanes are keyed by numeric category ID and the
fear was that a reorganisation would leave one pointing at a dead ID, rendering empty and
silently. **No theme setting was retuned and no theme code changed**, because the deletion
set and the lane set are disjoint — exactly as the *Lane safety* check had predicted the day
before.

What it missed was an access question. The permissions analysis measured the 15 dissolution
pairs and found every one neutral, but **category 3 → 14 was never in that table**. Both are
`read_restricted` to different audiences: 3 is staff, 14 is member groups. Moving nine
unlisted staff topics there would have widened who could reach them by direct link. The
maintainer's call — archive them in place, they are disused — made the question moot, and
cost the library card ten documents it was projected to gain.

### Two facts corrected

**Category listings answer 301, not an empty body.** The 2026-08-26 note claiming
`/c/<id>/l/latest.json` returns nothing was `curl` without `-L` reporting a redirect it had
not been told to follow. With `-L` the ID-only form works for top-level categories *and*
subcategories — which is the shape to use, because the slug form needs the full parent path
for a child and is itself another 301.

**The homepage is a two-column grid, not a stack of six lanes.** Above 60rem of container
width `home-main` (news, forum, ideas) and `home-side` (events) sit side by side, with
showcase and library full-width beneath. Reading the main column top to bottom yields five
lanes and looks like events has vanished. It has not; it is to the right. Worth knowing
before diagnosing the next missing lane — the last one turned out to be a frozen instance.

## 2026-08-27 — Phase 6: the poster tag becomes true, and a write costs nine thumbnails

**Goal.** Close the category reorganisation: clean the `posters` tag so it means something,
wire the showcase lane to it, and pull the stray arrival announcements into the category
that owns them.

**Measured before touching anything.** All 1,249 topics of the 17 categories over the API,
then the **full post stream** of every topic in category 78. Three of the plan's assumptions
did not survive it:

- **78 holds no poster topics.** All 149 are arrival announcements; the poster is an artifact
  *inside* them. So `posters` cannot mean "this is a poster" — it means *this announcement
  carries one*.
- **The poster comes in two formats.** Embedded as a portrait image in 17 topics, attached as
  a PDF in 36, absent in 98. The grid needs `image_url`, so **the 34 PDF-only ones can never
  appear in it**, tagged or not.
- **The `alumno-certificado` prerequisite was void.** Five topics, not three, and none would
  have been left unclassified; three were Eventos topics about the poster *contest*, where
  the tag would have been false.

**The check that made the sweep safe.** The first-post scan cannot see a poster posted in a
reply, and stripping the tag off such a topic would be a silent, unrecoverable loss of
signal. The full-thread scan answered it: **51 posters in first posts, 0 only in replies.**

**Executed.** 115 topics — 103 tag removals, 6 additions, 5 `alumno-certificado` fixes,
11 moves into 78 — each read fresh immediately before its write and re-read after. **0
failures.** `posters` went from **158 uses to 61**; category 78 from 149 topics to 160.

**The finding that will repeat on PROD.** A topic updated through `PUT /t/-/<id>.json`
**loses its `image_url` in every topic listing.** All nine topics that had a thumbnail and
received a write lost it — six of them tag-only edits — while the 49 that needed no change
kept theirs. That contrast isolates the cause: the write, not the move. The post is intact;
only the topic-level thumbnail is gone, and that is exactly what `requireImage` filters on,
so three poster-bearing topics fell out of a grid pool that is 22 instead of 25.

**A rebake does not bring it back** — tried on all three, pool unchanged. It is not inert: the
post is re-cooked and its HTML now points at an `optimized/` derivative where it pointed at
the raw S3 upload. The topic-level thumbnail stays gone.

**Two explanations of why have already been wrong** — that a rebake would fix it, and that the
casualties were topics whose image lacked an optimized derivative. The second came from
reading one topic before its rebake and comparing it against one that had never been written;
all nine casualties now show optimized derivatives and still have no thumbnail. What is
measured is the price, not the mechanism: **a write costs a topic its place in any lane that
filters on `image_url`**, and nothing tried gives it back.

**Two keys, not one.** A granular key scoped to `topics: update` cannot read: `GET
/t/<id>.json` answers 403. The first executor run failed all 115 topics at the read stage
before attempting a single write — no damage, but the run looked complete until the log was
counted rather than skimmed.

**What the posters are.** Certification deliverables, on four independent signals: 50 of 51
titles name a cohort; nobody announces themselves; the attachments say *"Evaluación final
certificación"*; and seven of the eight posters exhibited at the III Encuentro match a
certification announcement word for word by project title. The exceptions are one
self-presented poster (Estrella Fadrique, who has no announcement anywhere) and the Hackathon
deliverables, which turn out to carry no posters at all — seven of the eight have neither
image nor attachment.

**Theme.** `showcase_tag` (default `poster-evf`) narrows the grid on top of the category, sent
to the server as a `tags` param. Two integration tests: the tag reaches the request, and an
empty setting means *no filter* rather than `tags: [""]`, which would empty the lane in
silence. `theme_version` 0.19.0, merged in #45 with all five checks green.

**The tag was renamed the same afternoon.** `posters` → **`poster-evf`**, once the sweep had
shown what it marks: the certification's *evaluación final* poster, which is not the same
thing as a poster an event exhibits. The III Encuentro compilation `/t/1959` takes
`poster-congreso-2025` instead. `showcase_tag` moved with it — **a tag rename empties a
tag-filtered lane in silence**, because the request just stops matching, so the setting and
the rename have to ship together. `theme_version` 0.19.1.

**Both write routes clear the thumbnail.** The admin bulk dialog uses `PUT /topics/bulk.json`
with `append_tags`, a different endpoint from the whole-topic update, and the hope was that it
only touched tags. Tested on one pool topic with the thumbnail measured either side: the tag
landed and the thumbnail went. There is no cheap route — the cost belongs to tagging a topic,
not to the tool.

So the price was paid on purpose: `poster-congreso-2025` on the eight III Encuentro topics
took the showcase pool from **22 to 17**, five of the seven announcements having been in it.
And "pool" flatters the lane: it fetches one page, the 30 most recently active topics of the
filtered listing, so only **10 of the 17** are reachable at all. The margin over six cells is
four.
**`poster-congreso-2025` ends on one topic**, `/t/1959`, and `poster-evf` on 60, all inside
category 78. Getting there took a round trip worth keeping.

Seven announcements were tagged as congress posters first, on a title match: the eight posters
exhibited at the III Encuentro name their exhibitor and project, and seven matched an
announcement word for word. The match was real; the conclusion was wrong. It proved that *the
poster* was exhibited, not that *the topic* is a congress topic — the topic is an arrival
announcement whose poster is the evaluation deliverable, and the tag describes the topic. All
seven were reverted.

**What did not revert is the cost.** Five of the seven were in the showcase grid, every write
clears a thumbnail, and the pool went 22 → 17 and stayed there after an operation undone in
full. A tag edit is logically reversible and physically is not, so the scope of a tagging pass
has to be settled before the first write: "we can always untag it" buys back the tag, not the
card.

Still unresolved is whether a lost thumbnail returns after a day; nothing recovered within the
session.

**The lane went empty, and the instance was the reason.** Renaming the tag on PRE broke the
showcase lane even though the theme fix had merged 40 minutes earlier: **a remote theme does
not pull on merge.** PRE was still on #45, filtering by `posters`, and its theme record said
`commits_behind: 0` — true of its last check, which ran at 10:46, before the fix merged at
11:20. Zero results, no error, an empty lane, and a record claiming everything was current.

Fixed twice over: the setting written directly onto the instance
(`PUT /admin/themes/15/setting.json`), which fixes it in seconds, and then a forced pull
(`PUT /admin/themes/15.json` with `theme[remote_update]`) to bring the instance to main.
`POST /admin/themes/<id>/update.json` is a 404. Read `updated_at` next to `commits_behind`,
because the reassuring number is the one that lies.

## 2026-08-28 — The interface reaches the window edges, and the probe answered the wrong question

Ricardo asked for a full-width interface "como en esta otra comunidad",
`community.hubspot.com`. Measuring the reference first turned the task around.

**HubSpot is Discourse, and its content column is narrower than ours** — 1200px against
our 1240. Nothing about the request was really about content width. What reads as full
width there is the *chrome*: `.d-header .wrap` at `max-width: none` and the sidebar flush
to the window edge. Ours sat in a 1512px island (`--d-max-width` + `--d-sidebar-width`,
core's `calc()` on `body.has-sidebar-page .wrap`) with 204px of dead margin either side at
1920. Asked which he wanted, Ricardo picked the faithful copy — chrome to the edges,
content keeping its measure — and then asked for the three-column grid as well.

**The reference's grid needs no breakpoints.** Measuring it at three widths gave
1920 → `328/1200/328`, 1600 → `272/1200/64`, 1280 → `272/944/0`, which is
`minmax(var(--d-sidebar-width), 1fr) minmax(0, <measure>) 1fr`: the left gutter is never
allowed below the sidebar's own width, so the right gutter gives way first and the content
column narrows only after it has reached zero. It also leaves `grid-template-areas` alone —
core names two areas and the third column stays unnamed — so nothing takes ownership of
core's `below-content` row or its `sidebar-animate` transition.

**The cap is released by inheritance, not by overriding `max-width`.** `--d-max-width` is
widened to `100vw` over the chrome's subtree and restored to the measure on `#main-outlet`.
A custom property redefined on a descendant wins for that subtree outright — it is a
different element from the `:root` that declares it, so specificity never gets an opinion.
`100vw` rather than `none` because core builds the sidebar case as
`calc(var(--d-sidebar-width) + var(--d-max-width))`, and `none` inside a `calc()`
invalidates the declaration. The measure moved to its own token, `--ga-measure`, because
consumers that are not the content column keep needing a real length: the composer's
hide-preview offset, large badge cards, and `.more-topics__container`, which divides it and
held at 1079px throughout.

Verified live on PRE at 1920 / 1600 / 1280 / 390 on a listing, the homepage and a topic:
`308/1240/308`, sidebar at `left: 0`, content centred with 340px either side, six homepage
lanes and two columns intact, no horizontal overflow anywhere, and a post's reading measure
unchanged at **714px** at every width. Centring survives a sidebar toggle only from 1848px
up — measure, both gaps and two sidebar widths; below that the content sits beside the
sidebar rather than centred, which is the trade the reference makes too.

### The probe answered a different question than the one asked

Every cascade check behind #54 was run by appending a `<style>` to `<head>` from the
console. Measured that way, an equal-specificity override loses to core: `.wrap
{ max-width: none }` does not win, and neither does `body.has-sidebar-page
#main-outlet-wrapper`, which ties core's own rule at (1,1,1). That went into the design, the
comments and the commit message as a property of the instance.

It is not one. Inserting the same tie into the theme's **compiled stylesheet** with
`CSSStyleSheet.insertRule` shows it winning: `body.has-sidebar-page .wrap
{ max-width: 555px }` takes effect over core at the same (0,2,1). The theme sheet is
unlayered and is the last `<link>` on the page, which is exactly what should happen. What
loses is the injected `<style>` — later in document order still, with no `@layer` anywhere
on the page. **That mechanism is unexplained and stays unexplained**; what it cost is the
point.

So console injection is fine for prototyping geometry — the whole three-column grid was
designed that way and the compiled result matched it to the pixel — and unsafe for anything
whose outcome turns on the cascade. Corrected in #55, with the rule recorded in `CLAUDE.md`.
The extra `.wrap` on the selector stays: it was never required, but it makes the rule
independent of a load order the theme does not control.

`theme_version` 0.20.0 (#54), docs correction #55. PRE pulled and verified against the
compiled theme, not against injected CSS.

## 2026-08-28 — The category background photos come off, and the theme was never the culprit

**Goal.** Ricardo asked for a clean background on every topic in every category — no custom
background images. The first job was finding out where they came from, because the theme
does not paint one.

**It is admin data, not theme code.** The only `url()` background in this repo is the
isotype at 4 % behind an empty homepage lane (`app/mixins.scss:64`). The photos are
`uploaded_background`, set per category in admin. Core injects them at runtime from
`frontend/discourse/app/components/d-styles.gjs` as
`body.category-<fullSlug> { background-image: url(...) }` into a `<style id="d-styles">`,
and core's base serves the body background `fixed` and `cover`
(`common/base/discourse.scss:228`).

**They reach the topic view, not just the listing.** The `category` / `category-<fullSlug>`
classes come from `add-category-tag-classes.gjs`, which is rendered by discovery's
navigation **and** by `frontend/discourse/app/templates/topic.gjs:72`. With `#main-outlet`
transparent — `--d-content-background` is deliberately unset, see `app/topic.scss:20-24` —
the photo sat behind the posts themselves, not only in the margins. #54 had just widened
those margins to ~308px a side at 1920, which is why it had become conspicuous.

**Census, measured over the API before touching anything.** PRE **6 of 17** (4, 5, 14, 18,
59, 78); PROD **18 of 34**, one of them (87) carrying an `uploaded_background_dark` as well.
The six on PRE are the categories behind five of the six homepage lanes, so this was the
main path through the site rather than an edge case. On PRE the background and the logo
happened to be the *same upload id* on all six — separate fields, so clearing one leaves the
other, and the theme depends on neither: the library lane paints its swatch from
`category.color`.

**One rule rather than 24 admin edits.** `html body.category { background-image: none; }` in
`app/layout.scss`, (0,1,2) against core's (0,1,1) — it outranks rather than ties, which is
the policy #55 established after the console-injection episode and means nothing here rests
on a load order the theme does not control. A media query adds no specificity, so the dark
variant is covered by the same rule. Deleting the uploads instead would have been 6 edits on
PRE and 18 on PROD, reversible by any admin, and no protection against the next category
that acquires one.

**`commits_behind: 0` lied again, exactly as documented.** After #57 merged at 08:15:03 the
theme record still read `local_version 6a15af5` with `commits_behind: 0` — two commits
stale — because `updated_at` was 07:51. Forced `remote_update`, then verified the compiled
sheet PRE actually serves rather than the commit: `common_theme_15_463309ff….css` contains
`html body.category{background-image:none}`.

Ricardo then cleared the uploads in admin and confirmed both schemes by eye. Re-measured:
**PRE 0 of 17**. PROD still carries all 18 and will until its own pass — the rule already
neutralises them there, so the cleanup is about the record, not the render.

`theme_version` 0.20.1 (#57).

## 2026-08-28 — Page hero band: title, subtitle and a compose button above every listing

**What shipped.** A hero band — title, subtitle, and a "Hacer una pregunta" button that
opens the composer — at the top of the custom homepage and above every discovery listing:
categories, tags, `/latest`, `/top`, `/unread`. Topic pages and full-page search are
deliberately out of scope.

**Architecture.** One pure resolver, `lib/hero-content.js`, decides what the band says from
route context (category wins over tag; a bare listing falls back to generic homepage copy);
one presentational component, `components/page-hero.gjs`, renders whatever the resolver
returns. That single component is mounted twice — as a Block (`block-hero.gjs`) for the
custom homepage, which never runs the discovery route, and through the
`discovery-list-controls-above` plugin outlet (`discovery-hero.gjs`) for every listing. This
keeps the agreed split intact: Blocks confined to the homepage, outlets and SCSS everywhere
else.

**Why `discovery-list-controls-above`, and why it was `discovery-list-container-top` first.**
The outlet was the design's one declared unknown. It was first resolved to
`discovery-list-container-top` from indirect evidence — Discourse's theme-developer tutorial
documents that outlet used with `@outletArgs.category`, and `discourse-featured-tiles` renders
a tile grid into it. Both facts are true and the conclusion was still wrong: read against
`frontend/discourse/app/components/discovery/layout.gjs`, that outlet sits at line 124 **inside
`#list-area`**, below the nav tabs and below core's own New Topic button — so the band landed
mid-page with its own button duplicating an affordance a few pixels above it, and the spec asks
for a band at the *top*. `discovery-list-controls-above` (layout.gjs:56-64) sits above the whole
navigation block and carries `category`, `tag` and `toggleTagInfo`. It had been rejected earlier
for having "no evidence of carrying `category`" — which was absence of evidence read as evidence
of absence. It also drops a nesting bug for free: the old outlet declares
`@connectorTagName="span"`, so `<section>`/`<h1>`/`<p>` were nesting inside a `<span>`.

**The permission guard was got wrong, then right, and the wrong version is the lesson.**
The spec's guard was `category.permission === 1`. Hand-tracing the tests showed a fixture with
no `permission` field failing on `undefined === 1`, and that was read as a site-wide silent
failure: absence was taken to mean "the serializer didn't tell us", so the guard was changed to
defer to the global `can_create_topic` check whenever `permission` was missing. **That inverted
Discourse's own semantics and made the whole category check a no-op** — it returned true for
precisely the categories that must return false, and a test was written pinning the defect as
intended behaviour.

Core settles it, and settled it the whole time: `app/models/site.rb` writes
`category[:permission] = permission_types[:full] if allowed_topic_create&.include?(...)` with
**no `else`**, so the key is absent exactly when the user may not post there; and
`frontend/discourse/app/models/category.js` defines
`get canCreateTopic() { return this.permission === PermissionType.FULL; }`. The guard now
imports `PermissionType` from `discourse/models/permission-type` and compares strictly, with the
reasoning written into the file because the line has now been got wrong twice.

**The process lesson is the durable part: Discourse core's source is one `gh api` call away, and
"context7 has no documentation on it" is not the same as unanswerable.** Two decisions on this
branch were deferred to a manual check on PRE on exactly that reasoning, and both were wrong.
Note the frontend now lives under `frontend/discourse/app/` — the old
`app/assets/javascripts/` path 404s, which is probably what defeated earlier attempts to read it.

What genuinely cannot be read over the API stays true: `/categories.json` answers with the key's
own (admin) permissions, so **what a non-admin sees still has to be checked in a browser** — see
the outstanding checks below.

**Three checks remain outstanding, and none is covered by a test.** They need a browser
against the live instance, and this session did not open one:

1. ~~Exactly one `.page-hero` renders on the homepage.~~ **Closed by reading core, not by a
   browser:** `frontend/discourse/app/templates/discovery/custom.gjs` renders only
   `<BlockOutlet @name="homepage-blocks">` and the `custom-homepage` outlet — it never renders
   `Discovery::Layout`, so no discovery outlet can fire at `/`. The two mounts cannot collide.
2. The button is genuinely absent in a read-only category, checked with a **non-admin**
   account — the API keys can't make this check, they answer with admin permissions. Category
   3 (*Administradores*) and one of the *Recursos Analítica* tree are the candidates.
3. Legibility at 390px: title, subtitle and button, no horizontal overflow, subtitle clamped
   at two lines. Category 85 *Comparte* (414 characters of description) is the worst case.

**An admin task for the maintainer.** Four categories have no description and so render
title-only until one is written: 4 *Noticias*, 5 *Foro del Certificado*, 14 *Aula de
formación*, 59 *Eventos*. Category 3 is staff-only and 75 already has a short description.
Title-only is correct behaviour, not a bug — the band never invents filler — and writing the
text also improves the native categories page.

`theme_version` 0.25.0. Committed on `feat/page-hero-band`; not pushed, no PR opened, no
instance touched — releasing this is a separate, explicit decision for the maintainer.

## 2026-08-29 — The latest section's tests go green, three commits after the same wound

**The branch.** `feat/homepage-latest-section` / PR #71 — first increment of the homepage
redesign: a section frame, and section 1 (a site-wide *latest* list rendered with core's own
`topic-list/list`, beside a panel holding a shortcuts card and the ideas lane in compact
form). The events lane came out. `BlockNews` became `BlockLatest`; `news`/`ideas_count`
became `latest`/`panel_ideas_count`. Design and implementation landed in a prior session
(`8b42edb`); this session only closed CI.

**The symptom.** `frontend_tests` failed on three successive commits (`da9fea5`, `8b42edb`,
`a6b713b`, `6c4efba`) with an *escalating* error, each fix exposing the next:

1. `topic?.get is not a function` — the POJO fixtures the other lanes use.
2. `Cannot override the computed property url` — once real models were used, `url` is
   `@computed` on `models/topic.js` and cannot be passed to `createRecord`.
3. `Cannot read properties of undefined (reading 'length')` — a **global** error that
   aborted the run after 21 of 75 tests without naming one.

**Root cause of #3, read from core rather than guessed.** The render stack in the CI log
(`BlockLatest → TopicList → Item → PluginOutlet → posters column`) pointed at
`Topic#featuredUsers` (`models/topic.js:466`): `const posterCount = this.posters.length` —
**no null guard**, unlike its `creator` and `lastPoster` siblings a dozen lines up, which use
`this.posters?.`. The latest lane renders `<TopicList @showPosters={{true}} />`, which is the
only thing that mounts the posters column and evaluates that getter. Core's own
`topic-list-test.gjs` never passes `@showPosters`, so core never hits it and the fixture gap
is invisible upstream.

**Production was never exposed — verified, not assumed.** `GET /latest.json` on PRE
serializes `posters` as a non-empty array on all 30 topics; the topic-list serializer always
includes it. The hole was the hand-built model fixtures only.

**The fix.** `posters: []` on the shared `topic()` factory (`9f9d02d`). `featuredUsers` then
returns `[]`, the column renders empty, and the component tree is identical to the one core's
own passing tests render. CI green: **75/75 frontend**, all five checks CLEAN.

**The lesson.** The jump from POJO to "a real model" (#1) is only done when the model is
complete *for what the consumer renders*, not merely non-throwing for the last error seen —
otherwise it is the same wound in a new place, three commits running. What ended it was one
`gh api` call to read the throwing line in core; three commits of black-box iteration before
that did not. Same note as 2026-08-28: `frontend/discourse/app/` is the path, and core source
is always one call away.

`theme_version` 0.29.0. **PR #71 squash-merged itself as `a265f01`** the moment the required
checks went green — auto-merge had been armed on 2026-08-28T14:30 and CI was the only gate
left. The latest section is on `main` and bound for every PRE user on the next theme pull.
This traceability entry missed that merge by minutes and rode in on its own PR.

## 2026-08-29 — The homepage drops to the band and section 1

**The branch.** `refactor/remove-deferred-homepage-lanes`. Ricardo asked for the three
full-width lanes below section 1 to come off the homepage: **foro del certificado** (forum,
cat 5), **lo que hacen los certificados** (showcase, cat 78, tag `poster-evf`) and
**biblioteca** (library, cats 73/85/14). After #71 these were the "deferred" lanes still
rendering while sections 2 and 3 were undesigned; the redesign now says they are out.

**Scope chosen — "quitar carriles, conservar helpers".** Ricardo picked the middle option of
three: remove everything lane-specific, keep the shared plumbing.

- **Gone:** the three `renderBlocks` entries; `blocks/block-showcase.gjs` +
  `blocks/block-library.gjs` and their SCSS (+ the two `@import`s in `blocks/_index.scss`);
  settings `forum_category_id`, `forum_count`, `showcase_category_id`, `showcase_count`,
  `showcase_tag`, `library_category_ids` and their locale descriptions; strings
  `homepage.forum.title` / `.link_text`, `homepage.showcase.*`, `homepage.library.*`; the
  `showcase lane` integration module (3 tests) and the standalone `forum lane` module.
- **Kept:** `blocks/block-forum.gjs` + `block-forum.scss` — the panel's "Tengo una idea" lane
  is a `BlockForum` (compact variant, which layers on the same base rules). `lib/category-topics.js`
  untouched: `categoryStats`, `resolveCategories`, `parseCategoryIds`, and the
  `requireImage` / `tag` options of `loadCategoryTopics` stay, with their acceptance and unit
  tests, ready if a lane returns. `homepage.forum.empty` (BlockForum's `emptyText` arg
  default) and `homepage.forum.replies` (read straight from the template) stay — they are
  component contract, not lane copy, so they moved under an explaining comment.
- **about.json untouched** per the chosen option — only `theme_version` 0.29.0 → 0.30.0. But
  the `serialize_topic_excerpts` modifier is now provably dead (nothing in the theme reads a
  topic excerpt since #71 moved the latest lane to core's `TopicList`; the showcase lane it
  was long attributed to never read excerpts at all). `topic_thumbnail_sizes` likewise only
  fed the showcase grid's `image_url`. Both flagged in `block-latest.gjs` and *Pending* for a
  separate about.json pass.
- The one folded test: `forum lane`'s reply-count assertion moved into `ideas lane`, because
  the panel lane promotes reply counts too (3.6 replies/topic). Integration suite 13 → 10.

**Stale comments swept in the same commit** — they now named deleted things: `block-latest.gjs`
(the `serialize_topic_excerpts` rationale), `page-hero.gjs` (an example pointing at
`block-library`), `block-forum.gjs` (both arg comments said the component "is instantiated
twice"), `settings.yml`'s header (was "every homepage lane is keyed by category ID"; now one
lane is).

**Verification.** `npx pnpm@10.28.0 lint` green on all five (stylelint, eslint, ember-template-lint,
prettier, ember-tsc). YAML re-parsed with Homebrew Ruby. System/QUnit specs run in CI only.
No instance touched — `refactor/…` branch, PR, CI-green-before-merge as always.

`theme_version` 0.30.0. **Merged as `71f41e2` (#73)**, CI green, and the PRE pull was
forced (`remote_update: true`) the same session: `local_version` = `71f41e2`,
`last_error_text` None, settings schema down to 6. `academy_url` also fixed to `https` on
PRE via `PUT /admin/themes/15/setting.json` (instance override, survives theme updates).

## 2026-08-29 — Events comes back as "Agenda del certificado", in the panel

**The branch.** `feat/homepage-agenda-lane`. Ricardo's call as the redesign continued: bring
back the events lane #71 removed, drop it into the panel slot the "Empieza aquí" shortcuts
card held, and remove the shortcuts card. The homepage is now **three lanes** — latest
(reading column), events + ideas (panel) — plus the band.

**Restored verbatim from `40d2950`** (the commit before #71): `blocks/block-events.gjs` and
`stylesheets/blocks/block-events.scss`. The block was already built as a self-contained card
on `--ga-muted` — it used to be the lone occupant of the never-rendered `home-side` column —
so it drops into the panel with no change. `ember-tsc` confirms every import in it still
resolves against current core, `d-format-date` included; `calendar-days` is in the default
FA subset, so `svg_icons` needs nothing.

**The rename.** ES `homepage.events.title` = **"Agenda del certificado"**, EN = **"What's
on"** (Ricardo picked it over "Certification calendar"/"agenda"). `link_text` kept ("Ver
agenda" / "See the calendar") — Ricardo chose to keep the footer button, so events has a
"see all" affordance the panel's ideas lane (compact, link dropped) does not. `upcoming` /
`past` group headings restored unchanged.

**Settings.** `events_category_id` (default 59) and `events_count` (default 4, 1–10)
restored with their locale descriptions. `settings.yml` header comment now covers two
category-keyed panel lanes, not one.

**Shortcuts removed.** `blocks/block-shortcuts.gjs`, its SCSS + `@import`, `homepage.shortcuts.*`
strings, the panel test, the import. **`lib/destination-links.js` kept** — `header-links.gjs`
is still a consumer; its comment and the lib's now say the card is gone but the unit stays.
What the homepage loses: the prominent "Nueva publicación" primary button (still in the hero
band) and an on-page copy of the three header links (still in the site header). No capability
lost, one duplicated surface removed.

**Tests.** `module("panel")` became `module("events lane")` with the three restored tests
(soonest-first split, `--scheduled` date modifier, archive-alone-no-empty-heading). The
"compact forum lane drops its link" test moved into `module("ideas lane")`. The shortcuts
destinations test went with the card. Integration count 10 → 12.

**Known cosmetic gap, flagged not fixed here:** the events card carries both a `--ga-muted`
background and a border; the ideas compact card has only a border. Fixed in the follow-up
below.

**Not touched:** `discourse-calendar` (its `display_post_event_date_on_topic_title` +
`calendar_enabled` are on on PRE, so `event_starts_at` reaches the topic list — plugin
settings, not theme-settable); `serialize_topic_excerpts` / `topic_thumbnail_sizes` (still
dead, still deferred to an about.json pass).

**Verification.** `npx pnpm@10.28.0 lint` green on all five. YAML re-parsed with Homebrew
Ruby. QUnit runs in CI only.

`theme_version` 0.31.0. **Merged as `f444a16` (#74)**, CI green, PRE pull forced:
`local_version` = `f444a16`, `last_error_text` None, settings schema 8 (events restored),
`events_category_id`/`events_count` at defaults 59/4.

## 2026-08-29 — Panel lanes share one frame

**The branch.** `refactor/unify-panel-lane-cards`. Ricardo, seeing #74 on PRE: "unifica el
estilo conforme al de tengo una idea. Son secciones sin jerarquía visual. El marco ya las
identifica como independientes."

**The change.** A `panel-card` mixin in `app/mixins.scss` — `padding: --space-5`, border,
border-radius, **no background**. `block-forum.scss`'s `.--compact` and the whole of
`block-events.scss` now `@include` it instead of repeating (or diverging on) those lines.
The events card additionally drops to a `--font-0` title and `--space-2` rows, matching what
`.block-forum.--compact` already did — so the two panel lanes are now pixel-identical in
frame and density, differing only in content (events keeps its upcoming/past split and
footer link).

**What went:** `background: var(--ga-muted)` on `.block-events`, and its `--space-4` padding
(now `--space-5` via the mixin). Comments in both SCSS files that still named the removed
shortcuts card were swept.

`mixins.scss` now carries `panel-card` alongside the older `lane-card` (which is orphaned
since #73 removed showcase/library — left per "conservar helpers", noted again here).

**Verification.** `npx pnpm@10.28.0 lint` green on all five (one `scss/double-slash-comment-empty-line-before`
caught and fixed). No JS/HBS/test changes, so the DOM the integration tests assert on is
untouched. No instance touched yet.

`theme_version` 0.32.0 — the panel card visibly changes (loses its background tint, smaller
title), so it is a user-visible change. **Merged as `68bacb6` (#75)**, CI green, PRE pull
forced.

## 2026-08-29 — All three homepage lanes framed and lifted

**The branch.** `feat/frame-and-lift-homepage-lanes`. Ricardo, still iterating on PRE:
"enmarca también el espacio de últimas publicaciones y haz que los bloques tengan sombra en
el borde para destacar del fondo."

**The policy reversal, made explicit.** `app/elevation.scss` had a written rule — content
surfaces get a border, never a shadow, on purpose ("a management interface with shadows on
every card reads restless"). This overrides it *for the three homepage lanes only*: they are
the whole page, floating on the near-white `--secondary` floor with nothing else to give
them edges, and a 1px border left them lying flat in the page rather than on it. The file's
rationale paragraph is rewritten to say so; "bordes antes que sombras" still governs
everything *inside* a lane (rows, cells).

**`--ga-shadow-lane`** = the corporate `--shadow-card` verbatim (`assets/css/corporate.css`):
`0 2px 16px` petrol at 6% on light, `rgb(0 0 0 / 32%)` on dark (the petrol tint is lighter
than the `#071318` floor and would halo — same flip the overlay tokens make).

**`panel-card` → `lane-frame`.** Renamed (it now frames the reading column too, not just the
panel) and given `box-shadow: var(--ga-shadow-lane)`. `block-latest.scss` picks it up;
`block-events.scss` and `block-forum.scss` just follow the rename and get the shadow for
free.

**`block-latest.scss` also drops the list-header fill.** Site-wide the topic-list header sits
on `--ga-muted`; scoped to `.block-latest` that is set to `transparent`, because inside the
frame there is no page behind it to lift off and the other two lanes carry no fill behind
their headers. This assumes core reads `--d-topic-list-header-background-color` (the theme's
own `topic-list.scss` sets it, so it should) — if not, it is a harmless no-op and the band
stays; check on PRE.

**Not touched:** the hero band (a full-bleed band, not a lane — it already casts a `100vmax`
spread shadow); every within-lane surface stays flat.

**Verification.** `npx pnpm@10.28.0 lint` green on all five (one prettier reflow of
`elevation.scss`, auto-fixed). No JS/HBS/test changes.

`theme_version` 0.33.0. **Merged as `4b2da1e` (#76)**, CI green, PRE pull forced
(`local_version` = `4b2da1e`, `last_error_text` None). Ricardo checked it: "comprobado y OK".

## 2026-08-29 — Align the three lanes' type and spacing; fill the ideas card

**The branch.** `feat/align-lane-typography-and-fill-panel`. Ricardo: "amplía el número de
entradas de tengo una idea para que llegue hasta el final del listado de últimas
publicaciones. Comprueba que los tamaños de letra, los espaciados, etc. coinciden — da la
sensación de que hay algunas diferencias."

**The audit found four real cross-lane mismatches** (the rest — the latest table's 18px topic
links vs the panel lists' 14px rows, the ideas reply badge vs the events date — are inherent
to the components and left):

1. **Heading size.** Latest ran at `--font-up-1` (18px), events and ideas at `--font-0`
   (16px overrides). Unified: `lane-title` is now `--font-0`, the two overrides deleted. All
   three headings 16px — the frame and filo edge already carry "section", so the heading is a
   compact label and the larger step is left to the content it heads.
2. **Gap under the heading.** `block-latest` added `margin-block-start: var(--space-3)` to the
   table *on top of* `lane-header`'s own `margin-bottom` — a double gap the other two lanes
   did not have. Set to `0`.
3. **First row's top padding.** `lane-list` rows carry symmetric `padding-block`, so the ideas
   list's first row sat `--space-2` lower than the events lane's first group label. Added
   `> li:first-child { padding-top: 0 }` to `lane-list` — a mirror of the `:last-child`
   rule that was already there. Now the first row hugs the heading margin in both.
4. **Label letter-spacing.** The events `__group-title` was `0.06em` while the `__item-date`
   it is supposed to match (per its own comment) was `0.04em`. Both `0.04em` now.

**DRY fallout, no visual change:** `lane-list`'s default row padding moved from `--space-3`
to `--space-2` (both consumers already overrode to that), so `block-events` and
`block-forum` drop their `padding-block` overrides. `block-forum.--compact` is down to the
frame plus one line (the smaller row title).

**The ideas count.** `panel_ideas_count` default `5 → 10`, max `10 → 20`. This is the dial
for how far down the ideas card reaches; exact alignment with the latest list is not a static
property (different row heights, variable events card), so the setting note says to tune it
against the live page. No CSS stretch — Ricardo asked for more entries, not a taller card,
and his tolerance is "que se aproximen, no hasta el último pixel".

**Verification.** `npx pnpm@10.28.0 lint` green on all five (one
`scss/double-slash-comment-empty-line-before`, fixed). No JS/HBS/test changes.

`theme_version` 0.34.0.

## 2026-08-29 — The community-highlights bento mounts on the homepage

**The branch.** `feat/homepage-highlights-section` / PR #79 — section 2 of the redesigned
homepage: a bento of four cards, built over six SDD tasks (pure helpers, settings + strings,
the podcast and member card components, the `BlockHighlights` section, the cell wiring). This
last task mounts it — a third top-level entry in `homepage-blocks`, after the latest section —
bumps `theme_version` to **0.36.0**, and corrects the `block-latest.gjs` comment that had
called `serialize_topic_excerpts` dead weight: the content cards read `topic.excerpt`, so the
modifier is earned again (and `topic_thumbnail_sizes` feeds their `image_url`). Both stay in
about.json; the *Pending* note that wanted them dropped is overtaken.

**The four cells.** Newsletter and *novedad* are `loadLatestTaggedTopic` content cards — the
latest non-definition topic carrying `highlights_newsletter_tag` / `highlights_news_tag`.
Podcast is a thumbnail that plays a YouTube embed in place. Member is the month's most active
directory member, or a take-part CTA. Each cell has its own `<DAsyncContent>` — no combined
fetch phase — so a slow or failing fetch never blocks the others, and newsletter/podcast
resolving to the same topic is a tag-hygiene job, not a code one. The section renders iff at
least one of the three content tags is set; the member card never keeps it alive alone.

**Three facts the build established, none of them guessable:**

- **This Discourse version's directory serializer omits `time_read`.** The member composite
  (`WEIGHTS` in `lib/highlights.js`) was meant to weigh time on the platform; with `time_read`
  gone it uses `days_visited` as the stand-in. A one-line edit, deliberately not four theme
  settings — the card shows raw figures, never the score.
- **The podcast video id comes from the first post, not the topic list.** The list carries no
  post bodies, so `fetchPodcast` makes a second hop to `/t/<id>.json` and reads `data-video-id`
  off the first post's cooked HTML — Discourse's own lazy-video container, with bare-URL
  regexes as fallback. A removed or access-controlled first post just means no inline player.
- **The member card cannot be validated on PRE.** Its 30-day directory is all zeros today, so
  `memberHasActivity` is false and the card correctly shows the CTA — but the populated state
  has no live data to check against. Needs a PROD check once the theme is there, or a wait for
  PRE activity to pick up.

**Verification.** `npx pnpm@10.28.0 lint` green on all five. QUnit + system specs run in CI
only. No instance touched — the PR stays a draft for the whole-branch review; releasing this
is a separate, explicit decision for the maintainer.

`theme_version` 0.36.0.

## 2026-09-03 — Highlights: whole-branch review, restyle as a band, ship

**The branch.** `feat/homepage-highlights-section` again — from the whole-branch review
through to merge. Three PRs landed: **#79** (`51de87e`, the section), **#80** (`48a18c8`, a
`CLAUDE.md` edit), **#81** (`7d3ec21`, a colour revert). All under `theme_version` **0.36.0**
— the restyle and the fixes shipped inside the one version the feature was already carrying.

**The SDD whole-branch review** returned one Important finding — a stale header comment in
`api-initializers/homepage-blocks.gjs` still describing the page as "band and then section 1"
— plus a stack of minors. One fix wave cleared nine of them (the `:empty` collapse for the
band wrapper, `aria-hidden`+`tabindex="-1"` on the decorative avatar link, a pinned iframe
`src` in the test, a real definition-topic-filter test, a `rankTopMember` tie test, dead
`__media` DOM on the compact card, `<:loading>` slots). The tenth — the spec's `<img onerror>`
→ placeholder swap for a 404'd YouTube thumbnail — was **left unbuilt**: an `{{on "error"}}`
handler raced the rendering tests' synchronous `src` assertions. `hqdefault` is served even
for removed videos, so the miss is rare; the spec's edge-case table now says so rather than
claiming behaviour that isn't there.

**An offline preview caught a real layout bug.** `npx sass@1.80.0` compiles the whole theme
sheet (`common/common.scss` with a stub `lib/viewport` and the injected asset vars) — and
unlike corepack it fetches fine through the Fortinet proxy. Driven against a static harness
of the four cards, it showed the bento **stacking all four cards on top of each other below
40rem** and in the `--count-3`/`--count-2` layouts. Cause: the `.block-highlights__cell`
`grid-area` rules were unconditional, but `grid-template-areas` only exists inside the
`--count-4` container queries — and a `grid-area` naming an area that does not exist does
**not** fall back to `auto`, it mints implicit line names that collapse the grid. Fix
(`3775f4d`): the `grid-area` assignments moved inside the container queries that define the
areas; everywhere else the cells flow in source order down the auto-fit column.

**Section 2 restyled as a full-bleed band.** Ricardo: *"vamos a darle el mismo diseño que a
las cabeceras de las categorías … el mismo color de fondo … la misma tipografía."* So the
section dropped `lane-frame` / `lane-header` / `lane-title` and the star icon, and took the
`.page-hero` treatment instead: the `box-shadow: 0 0 0 100vmax` + `clip-path` bleed (already
proven safe inside `.homepage-blocks`' `container-type: inline-size` by the hero band itself),
`--ga-muted` surface, and the `.page-hero__title` type — Roboto Slab, `--font-up-4`
(`--font-up-2` below 40rem). A cyan `--ga-accent-surface` tint shipped in #79 and was
reverted the same day in #81 — Ricardo wanted the band to match the hero exactly, not carry
its own colour. A single `--highlights-air` custom property drives the band's `padding-block`
*and* the header's `margin-bottom`, so the air above the title, between it and the cards, and
below the cards is provably equal (`--space-12` / `--space-8` by width). No subtitle.

**`CLAUDE.md` — the shared-base BEM pattern is now blessed** (#80). "One BEM block per Ember
component" gains an explicit exception: a base block (`highlight-card`) styled once for the
shared card chrome plus a component-specific block (`highlight-content` / `-podcast` /
`-member`) on the same root. Guardrailed — it is for a genuine surface shared across
three-plus components, not a way to dodge a modifier.

**Shipped, and live on PRE.** Each merge forced a `remote_update`; `local_version` tracked
`main` (`51de87e` → `48a18c8` → `7d3ec21`), `remote_compat_ref` None throughout. The section
renders for every PRE user.

**Tag setup on PRE, Ricardo's, verified over the API:**

- The `podcast` / `newsletter` overlap the design had deferred to "tag hygiene" was real —
  all six `podcast` topics also carried `newsletter`, so both cards resolved to the same
  newest topic (2597). Ricardo normalised: no `podcast` topic carries `newsletter`. Then the
  `newsletter` tag was moved onto **2592** *"Newsletter 14 Gestiona Avanza julio 2026"* (the
  main issue) — `PUT /t/-/2592.json` with the granular `PRE_TAG_API_KEY`, `podcast` dropped
  in the same write. 2592 had no list thumbnail, so the known write-clears-`image_url` cost
  did not apply.
- **Now:** newsletter card → 2592, podcast card → 2597 (which carries the YouTube
  `data-video-id`, so the inline player works). `nueva-version-gestiona` exists but has **0
  topics**, so the *novedad* card shows "Próximamente" until a release announcement is tagged.
  The member card shows its CTA — PRE's 30-day directory is still all zeros.

**Still not verifiable on PRE:** the populated member card (no live data), and the full
manual layout pass (bento at three container widths, podcast playback end to end, the
`:empty` collapse with all three tags cleared). PROD has had nothing applied.

**Verification.** `npx pnpm@10.28.0 lint` green on all five for every PR; CI (lint + QUnit +
backend + system specs) green on each before merge.

`theme_version` 0.36.0.

## 2026-09-03 — The site header grows to 4.5em (#83)

**The ask.** Ricardo: *"me gustaría ampliar la altura del menú de la cabecera. Así destacaría
un poco más de la franja superior de datos."* Classified **bounded** — one SCSS file, no spec.

**Measured before proposing anything**, on PRE at 1440×900 with the compiled theme sheet:
strip 41px, header 52px, logotype 36.8px with 7.6px of air either side. Two facts came out of
that pass that were not in the ask and outlive it:

- **The site runs core's `uc-modernize-foundation-theme` layer**, which redeclares header
  height (`3.25em`), icon sizes and `--d-logo-height` (`2.3em`) *under* the theme, all wrapped
  in `:where(…)`. Any future override of the header is played against that layer, not against
  the core CSS one would expect to find. `:where()` adds no specificity, so a plain `.d-header`
  rule **ties at (0,1,0) and wins on order** — the theme's compiled sheet is the last unlayered
  stylesheet on the page. That is the CLAUDE.md cascade note holding up in practice, and it is
  what `discourse-central-theme` and `discourse-air` both rely on.
- **The root font size is 16px, not 13px.** Several theme comments compute their `em` values
  against 13px; the numbers they quote are wrong even where the rules do the right thing.
  `header.scss`'s old block was one of them ("Core's 2.4em resolves to ~38px").

**`--d-logo-height: 2.75em` on `:root` had never once applied.** Core redeclares it on
`.d-header .title`, which sits closer to the `<img>`, so the logotype rendered at core's
`2.3em` — 36.8px, 188px wide — rather than the 44px its own comment spent eleven lines
arguing for. Fixed by moving the declaration to the selector core uses. Same family as the
homepage's phantom container query: a rule that read correctly and did nothing.

**Shipped.** `.d-header { height: 4.5em }` and `.d-header .title { --d-logo-height: 2.75em }`,
both inside `viewport.from(sm)`. Below 640px the header carries the logo, the search field and
the user icons with no destination links to give up, and 72px over the strip's 41px would take
113px off an 844px phone — core's 52px is right there. The strip itself is untouched: it stays
level with the page floor, because `topbar.scss` rejected painting it in writing (three tones
in the top 90px compete to be read as the topmost thing), which leaves height and the header's
shadow as the only levers.

**Nothing had to follow it by hand.** Core measures `.d-header-wrap` with an observer and
writes `--header-offset`, so the sticky sidebar, the topic timeline and the composer moved
with it: 93px → 113px, and `#main-outlet` starts at exactly 113.

**Verified live on PRE**, after forcing `remote_update` (`local_version` `c05ce31` = tip of
`main`, `remote_compat_ref` None):

| viewport | strip | header | logotype | `--header-offset` | overflow |
|---|---|---|---|---|---|
| 1440 | 41px | **72px** | **44px** (225px wide) | 113px | no |
| 700 | 41px | 72px | 44px | 113px | no |
| 375 | 41px | 52px | 38.4px (`2.4em`, core's) | 93px | no |

The 700px row is the one that matters beyond the headline: it proves the gate fires at `sm`
and not at `lg`.

**The Playwright MCP server will not write outside the repo.** `.playwright-mcp/` (gitignored)
and the repo root are its only allowed paths — the scratchpad is refused outright. So the
standing "screenshot to the scratchpad" rule cannot be satisfied in one step: capture into
`.playwright-mcp/`, then move the file out. `git status` stays clean either way.

**Verification.** `npx pnpm@10.28.0 lint` green on all five steps; CI green on #83 before
auto-merge. No test covers header geometry — `core_features_spec.rb` does not reach it and
QUnit has no layout assertions — so the live measurement above is the only net this has.

`theme_version` 0.37.0.

## 2026-09-03 — Tags get an outline, an icon and a second home (#85, #86)

**The ask.** Ricardo: *"investiga qué podríamos hacer para modificar el aspecto de las
etiquetas. Ahora están subrayadas y no me gusta tal como se ve"*, then — pointing at a
reference forum — *"quiero que se muestre en ambos sitios. Debajo del título del tema me
gustaría que fueran precedidas de un flat icon de etiqueta"*. Classified **bounded** both
times: SCSS plus two outlet connectors, no spec.

**There was no underline.** All 35 stylesheets PRE serves were downloaded and real tag markup
probed against the live compiled CSS. **No `text-decoration: underline` on a tag anywhere** —
not in core's `common/base/tagging.scss`, not in the theme, not in any plugin sheet. Links sit
at `--d-link-text-decoration: none` and `.hashtag-cooked` sets `none` explicitly. The only
`underline` near anything tag-shaped is `.tag-sort-options a`, the *sort by* links on `/tags`.

What was actually there: **the theme had given tags a background but core gives them no
padding.** `--d-tag-background-color: var(--ga-muted)` with core's
`--d-tag-horizontal-padding` still at its default `0em` and no block padding either, so each
tag was a band flush against its own glyphs — measured `68.5×19.5px`, `padding: 0px`. Core's
`--d-tag-*` defaults are all "off" (`transparent`, `0px` radius, `0em` padding): **core ships
tags as plain text**, and a background is the one thing that cannot be added to them alone.

Worth keeping about the diagnosis itself: the complaint named a CSS property that was not
involved, and the property it named is the first thing anyone would grep for. Reading the
served stylesheets was what turned a wrong lead into the real geometry in one pass.

**Shipped in #85.** Outlined tags — `transparent` background, `1px solid var(--ga-border)`,
text `--ga-muted-fg`, padding `0.5em / 0.15em`, hover recolouring border and text to
`--tertiary` by overriding `--tag-text-color` (core's own hook) rather than declaring `color`
and racing core's `:visited`/`:hover` rules on specificity. A `tag` icon fronts the row under
the topic title, and the tags now repeat at the foot of the topic.

Three facts from building it that outlive it:

- **Core builds the tag row as an HTML string.** `lib/render-tags.js`, reached through the
  `d-discourse-tags` helper, returns `trustHTML(...)`, so **no template can insert anything
  into that list** — which rules out putting the icon beside the tags. It mounts in the
  `topic-category` outlet instead, a sibling of the list inside the same flex row, and
  `tagging.scss` reorders badge / icon / tags with `order`. The alternative, a connector on
  `topic-category-wrapper`, replaces core's default block and would have meant reimplementing
  the category link too.
- **An empty flex item still collects its `gap`.** That outlet's wrapper `<span>` is rendered
  whether or not anything goes into it, so an unconditional `order` would have shifted every
  topic that has no tags. Hence two `:has()` guards, and hence the icon component rendering
  *nothing* rather than an empty wrapper. Measured both ways: with the guards, an untagged row
  is pixel-identical to core.
- **`renderTags` inserts a literal comma** between tags at `tag_style: simple`
  (`.discourse-tags__tag-separator`, overridable through the `tag-separator` value
  transformer, default `","`). Between two outlined chips it reads as a typo; hidden in CSS,
  with a `gap` in its place, since the `<ul>`/`<li>` structure already carries the separation
  for a screen reader.

**Two import facts.** `tag` and `tags` are both in core's default FontAwesome subset, so **no
`svg_icons` entry was needed** — `about.json` only moved its version. And core's tag helper
now lives at `discourse/ui-kit/helpers/d-discourse-tags`; the old `discourse/helpers/
discourse-tags` path is a 404, which the vendored reference theme `discourse-topic-cards`
still imports. The new path is reachable from a theme — proven by CI, not by `lint:types`,
which validates the type layer only.

**Tests, on request.** Nine integration tests in `test/integration/topic-tags-test.gjs`, both
components rendered directly. The suite reported **119 pass, 0 fail, 0 skip**, and all nine
new tests were counted by name in the CI log rather than inferred from a green check — this
repo's documented failure mode is a run that looks complete until the log is counted. Two
carry the
decisions that are easy to undo: the icon rendering nothing for an untagged topic (the
`:has()` guards rest on it), and the foot showing the topic's *full* tag set. The second is
testable only because the double gives `visibleListTags` a value different from `tags` —
adding `mode="list"` to the helper call then renders an empty row and fails. Without that
divergence the two lists coincide, since they differ only when
`suppress_overlapping_tags_in_list` is on.

Not reachable from QUnit, and stated in the file: the `order` + `:has()` reordering and the
outlined chip itself. The theme's compiled sheet is not in the JS test bundle, so those were
measured on PRE by `insertRule` into the theme's own stylesheet — per the `CLAUDE.md` note
that a `<style>` in `<head>` is not a faithful preview.

**#86 — the metadata row had no space above it at all.** Ricardo, looking at the result:
*"Las etiquetas y la/s categoria/s debajo del título amplia el espacio. Mismo margen que
respecto a la raya inferior."* `.title-wrapper` is a wrapping flex container and core declares
no `row-gap`, so the row sat flush against the title's line box. Measured: **0px above, 16px
below**. Fixed with `row-gap: var(--space-4)` — the space belongs to the container's wrap, not
to one of its items, and that row is not always a single item.

**The first attempt at it was wrong, and the reason is the point.** It assumed the 16px below
came from core's `#topic-title { padding: 0 0 1em }`. **That padding is not in force**: three
rules target `#topic-title` in the compiled sheet and the one that wins is
`{margin:0;padding:0}` — computed `padding-bottom` is `0px`. The 16px comes from
`margin-bottom: 1em` in a different rule. Adding the padding on top produced **16 above and 32
below**, the opposite of the ask. Both halves are now declared from `--space-4`, which makes
the `margin-bottom` a no-op today and states the symmetry in one token instead of leaving it
to be inferred from a value that was not where it looked. Same family as the phantom container
query and the never-applied `--d-logo-height`: **a rule that reads correctly and is not the
one doing the work.**

**PRE pulled on its own, within 41 seconds.** Both merges were followed by a forced
`remote_update`, but the first read showed PRE already at the merge commit with `updated_at`
41s after it — Discourse Cloud is reacting to the push, not waiting for its next scheduled
check. That does not retire the standing rule, it sharpens it: the number to read is
`updated_at`, and here it was genuinely later than the commit. `remote_compat_ref` None
throughout, `last_error_text` null after both, `local_version` `895d325` then `aab3a7b`.

**`theme_version` is not in `/admin/themes/<id>.json`.** No field at the theme level carries
it — the only version keys belong to `remote_theme`. So a release is confirmed by the SHA plus
grepping the served stylesheet for the rules themselves, which is the stronger check anyway:
`--d-tag-background-color: transparent` in the live sheet is what proves the old `--ga-muted`
band is gone.

**Verification.** `npx pnpm@10.28.0 lint` green on all five steps for both PRs; CI green on
all five checks for both before merge, with #85's QUnit run counted test by test; live rules
grepped out of the compiled theme sheet on PRE after each merge.

**Open.** The reference screenshot never arrived — no attachment reached the session — so the
work assumed *"aquí"* meant the example forum, on the evidence that core renders the tag row
under the title unconditionally (`templates/topic.gjs:296`) and the theme does not hide it. If
the icon ever appears under a title with no tags beside it, that assumption was false.

`theme_version` 0.39.0.

## 2026-09-03 — The Primeros pasos onboarding set (#88)

**The ask.** Ricardo: *"quiero que me repliques los post que hay en la categoria primeros pasos
de esta comunidad. Crea post equivalentes y adaptados a esta comunidad. Publicalos con mi
cuenta"*, pointing at `forum.asana.com/c/forum-es/primerospasos/165`. Content work, not theme
work: nothing in `javascripts/` or `stylesheets/` changed, and `theme_version` did not move.

**Asana's set is six topics**, read over its JSON API and `/raw/<id>/1`. Four adapted, one
rewritten in place, one refused. Six are now live on PRE in category 78 as `RicardoPG`; the
bodies are versioned under `docs/community/primeros-pasos/`, named by topic ID, with the full
record in that directory's README. What follows is only what outlives the content itself.

**Category 78 was emptied first** — its 160 arrival announcements moved to category 5 (203 →
363). Worth noting because that is exactly the shape of the failure this repo has already paid
for twice: a lane pointed at an emptied category renders empty in silence. It did not happen
here, and the reason is checkable — `settings.yml` keys only `events_category_id` (59) and
`ideas_category_id` (18), so nothing on the homepage referenced 78.

**`topic_count` hid two thirds of category 3.** It reported 7; the listing returned 17. The
difference is 9 unlisted topics plus the definition topic — the documented gap, met again, and
the reason the move set could be decided at all. Three of those 17 were candidates and only one
moved; the traps were **`/t/6` "Guía del administrador: Primeros pasos"**, which is Discourse's
*admin* quick-start and collides with the destination category by name alone, and the nine
archived `expertos-espublico` topics, which phase 4 deliberately archived in place.

**Topic 4 was rewritten rather than duplicated.** It is wired to `/guidelines` and `/faq` by
site setting, so publishing house rules as a new topic would have left two contradicting sets of
rules — ours in the category, Discourse's stock "lugar civilizado para la discusión pública"
still served at `/faq`. Discourse sanctions the edit in its own post #2: *"Edita la primera
publicación de este tema para cambiar el contenido de la página Preguntas
frecuentes/Directrices."* Verified after: `/guidelines` 200 serving the new text, `/faq` 302 to
it, boilerplate phrase gone.

**Two site-setting findings, both of which changed what got written:**

- **`flag_post_allowed_groups` was `1|2|3`** — admins, moderators, staff. Discourse ships
  `1|2|11`, which includes trust level 1. **No ordinary member could flag anything**, so the
  reporting post was held rather than published describing a button that did not exist for its
  readers. Changed to `1|2|3|11` at Ricardo's instruction, then published.
- **Trust level 1 costs 50 topics entered, 250 posts read and 180 minutes** on this instance,
  against defaults of 5 / 30 / 10. Opening the permission was necessary and **not sufficient**:
  a new account waits weeks. The post says so instead of repeating Asana's "leyendo unos cuantos
  temas", and carries the two fallbacks. The lever for day-one flagging is those thresholds, not
  the permission.

**`/tos` is Discourse's unedited template and disclaims itself.** Topic 8 opens with
*"Cámbiame"* and states the conditions *"no regulan el uso del foro"*. Someone filled in the
company name on 2025-01-07 and left the rest. That is why the sixth post is held and why
nothing published links `/tos` — a post directing members there is worse than no post. The
draft's own warning, written before the document could be read, turned out to be the case.

**The legal and FAQ documents are readable by ID when the routes are not.** `/tos`, `/privacy`,
`/faq` and `/guidelines` all answer **403** to the granular read-only key, but `/t/4`, `/t/8`
and `/t/9` answer 200 — and the topic listing of category 3 is what yields those IDs. The route
being closed does not mean the content is unreadable; go through the topic.

**`disable_emails` is not exposed.** It is not among the 1448 settings
`/admin/site_settings.json` returns, and the login page carries no banner, so the claim in
`CLAUDE.local.md` could not be confirmed today. The email paragraph was cut from the
notifications post rather than published unverified.

**Slugs stayed out of every link.** Internal links are ID-keyed and categories are named in
bold text, because this instance's slugs are legacy: category 4 is `comunidad-expertos` and
displays as *Noticias*. A `/c/<slug>` link in member-facing copy is a rename hazard aimed at
readers rather than at maintainers.

**Not replicated, and stated in the README:** the terms of use, the personal introduction in
the welcome post (cut rather than invented), the email paragraph, and every screenshot. PROD has
had none of this applied and its category IDs do not match — 34 unreorganised categories, its
own three legal documents to inspect, and every internal link to re-key.

## 2026-09-03 — Backdating the set, and the two topics it already had (#89)

Follow-up to #88, same afternoon. Ricardo: *"los temas de primeros pasos se han publicado con
fecha actual y por eso aparecen en la lista de recientes. ¿los puedes publicar con fechas
antiguas, de cuando se creo el foro?"*

**The forum opened 2024-01-15** — topics 1 to 10 are all from that day. The five new topics
moved back to the days after it, welcome on the day itself and the guides over the two
following, in reading order. `PUT /t/<id>/change-timestamp.json` takes a Unix epoch and moves
`created_at` on **both the topic and its first post**, and `bumped_at` with them — which is
what `/latest` orders by, and therefore what made them read as news. Verified after: none of
them on page 1 of `/latest`. Topic 4 needed nothing; as Discourse's own document it was already
dated 2024-01-15.

**Looking up that date is what found the two topics the category already had**, neither of
which had been noticed while writing six posts to cover the same ground:

- **Topic 63, *Construir un debate útil*** — 4.8 KB of advice on writing in a forum,
  **authored by Ricardo in January 2024**, closed, in category 4, and **already linked from the
  stock welcome topic**. So the request *"busca un post sobre la construcción de un debate
  online y añádela"* most likely meant *find the one that exists and add it to the category* —
  and it was read as *go find an external reference and write one*. The external post (2624,
  Graham's disagreement hierarchy) had already been published by then. They turned out to be
  genuinely complementary — 63 is **how to write**, 2624 is **how to disagree** — so both stay,
  63 moved into the category, and each cites the other. Ricardo's text was not edited; only a
  `Ver también` line appended.
- **Topic 5, *¡Te damos la bienvenida a Gestiona Avanza!*** — Discourse's stock welcome,
  lightly customised, by `system`, 164 views, nearly the same title as the new 2622. Both kept
  by decision.

**Three times in one session, the place already existed.** Topic 4 (`/faq` + `/guidelines`),
topic 63, topic 5. Only the first was caught before publishing, and only because the guidelines
had to be checked for boilerplate anyway. **The cheap check that would have caught all three is
two calls** — the destination category's listing, and `/search.json?q=<title>` — and neither was
made until the third one turned up by accident. Worth doing before writing community content,
not after.

**The emoji came back out of the titles.** Published with them, copying Asana; stripped once
topic 63 surfaced, because its advice nº 3 calls emoji too informal and one category cannot
carry both conventions. The slugs never held the emoji, so no link broke — `retitle` left every
`slug` identical. Bodies still carry `:emoji:` shortcodes, which is unresolved and recorded as
such.

**A `gh` invocation to be careful with.** `gh pr create --body-file - 2>&1 | tail -2 <<'BODY'`
attaches the heredoc to `tail`, not to `gh`, so `gh` waits on stdin until the tool times out —
two minutes lost and no PR. Write the body to a file and pass its path.

`theme_version` unchanged: content and its record, no theme code.

## 2026-09-03 — Emoji out of the bodies too (#90)

Ricardo, immediately after #89: *"quita los emoji de los cuerpos también"*. The titles had been
stripped in #89 on the strength of topic 63's own advice; the bodies had been left and recorded
as an open item, which is what made it a one-line request rather than a rediscovery.

Six `:emoji:` shortcodes across three posts — `:bell:` and `:slight_smile:` in 2621, `:wave:`
and `:raised_hands:` in 2622, `:triangular_flag_on_post:` twice in 2623. The other four topics
were already clean, **Ricardo's own topic 63 included**, which is consistent: the advice against
emoji is his.

**Edited from the live raw, not from the local copies.** `GET /raw/<topic>/1` then `PUT
/posts/<id>.json` with the stripped text, so the edit could not clobber a divergence between
repo and instance. Verified across all seven topics afterwards, by regex for shortcodes and by
Unicode category `So` for literal characters: zero in titles, zero in bodies.

**Pushing to a branch with auto-merge armed is a race worth not starting.** #89 sat at 4 of 5
checks with `--auto` waiting; a push would either have joined the squash or missed it depending
on when `system_tests` finished. Waited for the merge with an `until` loop on `gh pr view`, then
branched from the new `main`. Cost about four minutes and removed the ambiguity entirely.

The held terms draft lost the emoji from its suggested title and its closing line, and keeps its
`⚠️` review markers — those are notes to whoever publishes it, not post content.

## 2026-09-03 — Renaming the welcome topic off a slug collision (#91)

Ricardo: *"renombra 2622 para que no choque con /t/5"*.

**The clash was worse than the titles suggested: the two shared a slug.** Topic 5 (Discourse's
stock welcome, `system`, category 4) and the new 2622 both resolved to
`te-damos-la-bienvenida-a-gestiona-avanza`, distinguished only by the trailing ID. Discourse
permits duplicate slugs and disambiguates by ID, so nothing was broken — but it produces two
URLs differing by one digit, which is a support question waiting to happen.

Renamed to **Empieza aquí: qué puedes hacer en la comunidad**, slug
`empieza-aqui-que-puedes-hacer-en-la-comunidad`. The new title also describes the post better
than the old one did: it is a tour of the categories plus three things to do first, not only a
greeting, and it reads correctly as the pinned first item of the category.

**Free, because nothing linked to it.** Checked before renaming — the guidelines hub links
2620, 2621, 2623 and 2624, never 2622 — so no slug-keyed link had to be rewritten. Worth the
one grep: a rename is only cheap when the inbound links are ID-keyed or absent, and this set
deliberately uses IDs everywhere else for exactly that reason.

Topic 5 keeps its `:wave:` in the title. It is outside the category, `system`-authored, and
kept as the historical welcome by decision, so the emoji pass never covered it.

## 2026-09-03 — The stock welcome topic, and a dead category hashtag in it (#92)

Ricardo: *"quita el emoji del título de /t/5"*, then *"sí, lista con negritas y apunta a Foro
del Certificado"*. Topic 5 is Discourse's stock welcome, `system`-authored, in category 4, and
had been left alone by the two earlier emoji passes because it sits outside *Primeros pasos*.

**Its title emoji came out; its body's three did not just come out.** `:speaking_head:`,
`:handshake:` and `:face_with_monocle:` opened the three "cosas que puedes hacer para empezar"
paragraphs — they were **bullet markers, not decoration**, so deleting them would have left
three loose paragraphs. They became a real `-` list instead. Verified in the cooked HTML: one
`<ul>`, three `<li>`, zero emoji images.

**And reading that body turned up a dead pointer.** It told every new member to ask in
`#sugerencias-sobre-el-sitio` — **category 2, deleted in phase 4** of the reorganisation.
Confirmed with the Global key, which sees restricted categories: the live set is
`3, 4, 5, 14, 18, 59, 73, 75, 78, 85`. **Discourse renders an invalid hashtag as plain text**
(`data-valid=false`, background and padding unset), so it did not even read as a broken link —
it read as a category name that simply led nowhere. Repointed to
`[Foro del Certificado](/c/5)`; zero `data-valid="false"` left in the cooked post.

Any hashtag written before the reorganisation is suspect the same way, and the check is one
call against the ID list above.

**The slug justification in the set's README was out of date and got corrected.** It said the
slugs are legacy and do not match the display names, citing category 4 as `comunidad-expertos`.
Measured today: 4 is `noticias`, 5 is `foro-del-certificado`, 78 is `primeros-pasos`, and
**only category 3 still mismatches** (`Administradores` → `moderadores`; 14 and 73 differ only
by accent normalisation). The ID-keyed convention stands on a better reason — **slugs get
renamed and IDs do not**: category 5 used to be `grupos-de-trabajo`, and
`/c/grupos-de-trabajo/5` still resolves *only because the ID is in the path*. A slug-only link
would have broken.

`/c/<id>` on its own works too: `/c/5` 301s to `/c/foro-del-certificado/5`. That is the form
now used in member-facing copy.

## 2026-09-03 — Auditing every hashtag and absolute link on PRE (#93)

Ricardo, after the dead hashtag in topic 5: *"revisa los hashtags de otros posts"*.

**The answer is clean: one cooked hashtag in the whole instance, and it is valid.** 5310 posts
scanned across 107 pages; the only `hashtag-cooked` anchor is `/tag/app/207` in topic 180, a
tag hashtag. The `#sugerencias-sobre-el-sitio` in topic 5 was the only dead one there has ever
been, and it was already fixed. This community barely uses category hashtags, so that was an
anomaly rather than the tip of anything.

**Two methods failed first, and both failures are worth keeping.**

- **`#slug` in a search query is a category filter, not literal text.** `q=#tengo-una-idea`
  returns 50 posts *from* that category, not the posts that mention it. It is the same
  `#category` syntax documented in the search guide, and as a hashtag detector it produces a
  100% false-positive rate.
- **Searching a dead slug as plain text finds the topics that used to live in that category.**
  `blog` alone returns **0** posts; `blog-gestiona` returns **9** — and none of the nine
  contains that string. They are the topics that were in category 66 *Blog Gestiona*, deleted
  in phase 4: **`search_data` retains the old category name and slug**. Same for
  `cafe-con-certificados` (8 topics, category 87) and `grupos-de-trabajo` (topic 180, category
  5 before its rename). Useless for finding hashtags, genuinely useful as archaeology — it
  answers "what used to be in this category" after the category is gone.

**The tool that works is `/posts.json` with `before=<id>`.** It returns 50 posts per page
**with `cooked` and `raw`**, and walks backwards over every post on the site. 107 pages, ~4
minutes at 1.15s between calls. That is the way to ask any "does this appear anywhere" question
about post content on an instance with no Data Explorer plugin — which this one does not have.

**The id in a category path is what saves a renamed link.** Measured:

| URL | result |
|---|---|
| `/c/documentacion-analiza/73` | **301** → `/c/recursos-analitica/73` |
| `/c/documentacion-analiza` | **404** |
| `/c/comunidad-expertos/4` | **301** → `/c/noticias/4` |
| `/c/comunidad-expertos` | **404** |
| `/c/analitica-datos/50` | **404** — category deleted on PRE |

`/c/<id>` alone works too, **including for subcategories**: `/c/79` → 301 →
`/c/recursos-analitica/tecnicas-y-expresiones-basicas/79`. That is what lets one link work on
both instances even though category 73's slug differs between them — `recursos-analitica` on
PRE, `documentacion-analiza` on PROD.

**Two links were fixed, and only two.** Topic 343's *Eventos* link pointed at category **27,
which exists on neither instance** — dead since before the reorganisation, repointed to
`/c/59`. Topic 2168 is the Analítica resources index and all eight of its links were absolute
PROD URLs, so every entry in a navigation index took the reader off the instance; they are now
`/c/<id>`. Eleven links, two writes.

**361 absolute PROD links remain, in 217 topics, and they should stay.** 325 of them are `/t/`
links; a random sample of 14 checked against PROD with its own key came back **14 alive, 0
dead**. They are not broken — this content was authored on PROD and PRE is a copy, so an
absolute URL is the natural artifact of pasting a link on the real site.

The reason not to clean them is a measured cost this repo already paid: **a topic write clears
its list thumbnail**, by either API route, and a rebake does not restore it. Editing 217 topics
would destroy up to 217 thumbnails irreversibly so that links which already work stop being
absolute. And PRE being a copy means new content keeps arriving with absolute links, so it is a
cleanup that never finishes. The two that were fixed earned it on different grounds: one was
genuinely dead everywhere, the other was a navigation index.

**Two numbers were reported wrong before being checked, and both are worth recording.**

- **"Eight absolute PROD links"** came from a scan that only looked at `/c/` hrefs. The real
  figure is 361. A partial scan reported as a total.
- **A sample check said "14 of 14 dead" and the truth was 14 of 14 alive.** A
  `while read … done < file` loop lost `PATH`, so `curl` never ran; every iteration returned an
  empty status code, which the comparison read as dead. The `command not found` lines in the
  output were the only clue. Re-run with `/usr/bin/curl`: zero dead. **A status-code check must
  treat an empty code as a broken check, not as a broken link.**

**And a category count in this session was wrong.** The live set was reported as
`3, 4, 5, 14, 18, 59, 73, 75, 78, 85`. **PRE has 17 categories**: the seven children of 73
(79–84, 88) were missing because `categories.json` nests children under `subcategory_list` and
the parse only read the top level. It did not change the topic-5 conclusion — category 2 is
genuinely gone — but the list was stated as fact.

**`CLAUDE.local.md` has this backwards and needs a one-line fix:** it says category 1 *Sin
categoría* exists on PRE and not on PROD. Measured today, PROD carries 35 category ids
including 1, and PRE does not have it. It is the reverse.

`theme_version` unchanged: an audit and its record, no theme code.

## 2026-09-03 — Auditing CLAUDE.local.md, and one open question closed (#94)

Ricardo: *"mira si hay más contradicciones en CLAUDE.local.md"*, then *"sí, arreglalas"*.
653 lines read; **16 corrections applied**. The file itself is gitignored, so this entry is the
only versioned record of what was wrong in it — and of the one finding that is worth more than
the tidying.

**A cleared thumbnail does not come back. Measured, finally.** The file asked twice — under the
redesign handoff and under phase 6 — *"whether it recovers after a day is still unchecked"*.
Checked a week after the writes: `/t/2611`, `/t/2574` and `/t/2550` are all still
`image_url: null`, and none has had a post since June or July, so nothing re-triggered a bake
in between. **The loss is permanent.** That closes a question carried for a week and, more
usefully, it is the argument against any mass edit of old topics: 217 of them carry absolute
PROD links, and rewriting those would cost up to 217 thumbnails for no functional gain.

**Four real contradictions — two statements that could not both be true:**

- **Phase 6 was both done and pending.** One section said *"all six phases done, phase 6 ran on
  2026-08-27"*; a *Pending* bullet said *"phase 6 is admin work in PRE and is Ricardo's"*.
- **The redesign had both not started and shipped.** A handoff section said *"started, nothing
  decided… no code until Ricardo approves a design"* and tabled **six** lanes, while *Pending*
  and *Homepage sections* described the **three** lanes live since 2026-08-29.
- **Category 3 had 7, 17 and 8/18 topics** in three places. Each was true on its day: the first
  is `topic_count`, the second and third the listing, measured at different times. Not a real
  divergence but it reads as one, so the file now states the mechanism at the census and says
  which number is which. Today: `topic_count` 6, listing 16.
- **`/c/<id>/show.json` was "the working endpoint" and also a 403.** True of the route and of
  the granular read-only key respectively, but ninety lines apart, and the caveat is the half
  that bites.

**Nine stale-to-wrong claims**, the notable ones being a merged PR still described as pending
(`feat/homepage-agenda-lane`, with `theme_version` since moved 0.31.0 → 0.39.0); every category
count in two tables; two items deferred *to* a homepage lane that #73 had already deleted; a
"22 topics for 6 cells" figure contradicted by a "17" seventeen lines earlier; PROD described
as 34 categories when it has 35; and a cross-reference pointing *below* at a note that is
*above*.

**Two of the file's own recommendations had never been applied**, and both were re-verified
rather than assumed: `PRE_WRITE_API_KEY` is still in `.env.local` a week after *"the line can
go"*, and `PRE_DISCOURSE_API_USERNAME` / `PRE_DISCOURSE_URL` are still duplicated — harmless
while the values match, but that is the exact shape of the collision that has bitten twice.

**Added while there:** the granular read-only key also 403s on `/tos`, `/privacy`, `/faq`,
`/guidelines` and `/u/<username>.json`, **but `/t/<id>.json` answers 200** — a closed route does
not mean unreadable content, and that is how the legal documents were read, through the topic
ids category 3's listing supplies.

**Method note.** Every edit was an explicit anchor replacement with an assertion that the
anchor appeared exactly once, so a drifted anchor fails loudly instead of editing the wrong
passage. Sixteen for sixteen, and a `grep` afterwards confirmed no anchor was left behind.

`theme_version` unchanged.

## 2026-09-03 — Closing the two `.env.local` items (#95)

Ricardo: *"quita la línea de PRE_WRITE_API_KEY y las duplicadas"*. These are the two
recommendations #94 recorded as having been written down and never applied. `.env.local` is
gitignored, so this is the versioned record that they are now done.

**`PRE_WRITE_API_KEY` deleted.** Verified dead first, because **deleting a line with a live key
is unrecoverable** — Discourse never shows an API key's value again after creation. Probed
403 on `/t/4.json`, `/categories.json` and `/session/current.json`, against the read-only key
returning **200** on the same two endpoints as a control. That control is the part that matters:
403 alone could have been a proxy, a bad username or a URL typo; 403 beside a 200 on the same
request shape isolates it to the key.

**Both duplicated names deduplicated.** `PRE_DISCOURSE_API_USERNAME` and `PRE_DISCOURSE_URL`
were confirmed byte-identical by **comparing SHA-256 digests of the values, not by printing
them** — the same discipline the file already prescribes for telling duplicated keys apart. The
**last** occurrence of each was kept, so the effective value under `source` is unchanged
whatever the digests had said.

`.env.local` now holds **eight** assignments — three `PROD_*` and five `PRE_*` — with no name
twice. *(Corrected: this said nine, three and six. The count was written from the summary
rather than recounted from the file, which is the third miscounted figure of the day; see
the note in #97.)*
All four surviving keys re-probed by capability afterwards: 200 across the board, and
`/admin/themes/15.json` still answers 200 through the Global key, which is what confirms the
deduplicated URL and username pair still resolves.

A copy of the pre-edit file is in the session scratchpad at mode 600. It is a credentials file,
so it stays out of the repo — `.env.local.bak` and `.env.bak` are both gitignored here, which
was checked before choosing where to put it.

`theme_version` unchanged.

## 2026-09-03 — What PROD actually looks like, before any migration plan (#97)

Ricardo: *"replicaremos los posts en PRODUCCIÓN cuando procedamos a la migración. ¿qué queda
pendiente?"* — asked before designing the plan, which is the right order. Measured over PROD's
granular read-only key rather than assumed. No writes to PROD.

**PROD's terms of service are the same self-disclaiming template, and they are live.** `/t/8`
on PROD opens with *"Cámbiame"* and states that the conditions *"no regulan el uso del foro"*.
This was found on PRE first and assumed to be a pre-production artifact. **It is not.** The real
community's `/tos` disclaims itself, and has since long before any of this work. That is the
single finding here that matters independently of the migration.

`/t/9` (privacy) carries no placeholder markers. `/t/4` on PROD is still **Discourse's default
guidelines** — "un lugar civilizado para la discusión pública" — exactly as PRE's was.

**The onboarding set has no destination on PROD.** There is no *Primeros pasos* category.
PROD's 78 is *"Nuevos usuarios certificados · Pósters"*, a **subcategory of 4**, with 164
topics — the pre-reorganisation state PRE left behind. So replication requires a taxonomy
decision first: replay phase 4 there (rename 78, promote it, move its 164 announcements into 5),
or create a new category and leave 78 alone. Not a content decision, and it gates everything
else.

**Every category name the posts cite in prose differs on PROD:**

| in the posts (PRE) | on PROD | id |
|---|---|---|
| Foro del Certificado | **El** foro del Certificado | 5 |
| Eventos | Eventos **certificación** | 59 |
| Comparte | Recursos y proyectos compartidos (0 topics) | 85 |
| Noticias | Te contamos… | 4 |
| Tengo una idea | Tengo una idea, but a **subcategory** | 18 |

**The ID-keyed links survive and the prose does not** — which is the whole argument for the
ID-keying convention, met from the other side. `/c/5`, `/c/59` and `/t/-/4` resolve on both
instances; the bold names have to be retouched one by one.

**PROD's granular key cannot reach admin routes**, so four things the posts depend on are
unverified there: `/admin/site_settings.json` → **404**, `/u/<username>.json` → **403**,
`/admin/users/list/staff.json` → **404**.

- `flag_post_allowed_groups` — the reporting post is only true if trust level 1 can flag. On
  PRE it was staff-only and had to be opened.
- `tl1_requires_topics_entered` / `_read_posts` / `_time_spent_mins` — that post quotes 50 / 250
  / 180, which are **PRE's** numbers.
- whether mail leaves the instance — the notifications post shipped without its email paragraph
  precisely because this could not be verified.
- Ricardo's profile — the welcome post's introduction was built from his PRE `title`.

An admin-scoped PROD key, or the admin UI, is needed for all four. **`/t/<id>.json` does read**
with the granular key, same as on PRE, which is how the four documents above were inspected.

**What replays unchanged:** the in-place rewrite of `/t/4`, since PROD's is still the stock
document wired to `/faq` and `/guidelines`; and both decisions about `/t/5` and `/t/63`, which
exist on PROD with the same IDs and both in category 4.

**Still open besides the taxonomy:** the terms themselves, which no one should draft but
esPublico's legal criterion; PROD's own creation date, before repeating the backdating (PRE's
2024-01-15 may not apply); who publishes, since the current PROD key cannot write; and the fact
that PROD has had **nothing** applied — not the theme, not the reorganisation, not the category
background cleanup. The posts are the small part.

**Credentials hygiene.** The pre-edit copy of `.env.local` made in #95 was deleted from the
session scratchpad once the four surviving keys had been re-probed at 200. A backup of a
credentials file is worth making for an irreversible edit and worth removing the moment the
edit is verified; leaving one in a temp directory outlives the session that owns it.

**A third miscounted figure, same day.** `.env.local` was reported as holding **nine**
assignments — "three `PROD_*` and six `PRE_*`" — in the summary, in #95's entry and in
`CLAUDE.local.md`. It holds **eight**: three `PROD_*` and five `PRE_*`. The number was written
from the running summary instead of recounted from the file, which is the same failure as the
"eight absolute links" that were 361 and the sample that read 14 alive as 14 dead. All three
were arithmetic or parsing done once and then quoted, never re-derived. **Quote a figure only
from the command that produced it, in the message that produces it.**

## 2026-09-07 — Custom sidebar sections below Categories and Tags (#103)

**Goal.** Move "Recursos de apoyo" to the end of the rail, after Categorías and Etiquetas.

**The order is not configurable, and three separate places had to be read to be sure of it.**
Core hardcodes it in `frontend/discourse/app/components/sidebar/user/sections.gjs`: the whole
`.sidebar-custom-sections` wrapper — the Community section *and* every user-made one — renders
before `<CategoriesSection>` and `<TagsSection>`. `SidebarSectionsController#index` orders
`section_type IS NOT NULL DESC, public DESC, title ASC`, which only orders custom sections among
themselves. And the rail's drag-and-drop is link-level: `dDragAndDropTarget accepts="sidebar-link"`,
with no section-level target anywhere. So this is CSS or it is nothing.

**`display: contents` is what makes it reachable.** `.sidebar-sections` is `display: flex;
flex-direction: column` (core `common/base/sidebar.scss`), but the custom sections are one level
down inside a wrapper, so they are not flex items and cannot take an `order`. Dropping the
wrapper's box promotes them. Nothing is lost with it: core's `sidebar-custom-section.scss` is
descendant selectors only — no padding, no border, no gap — and every one still matches, because
`display: contents` removes a box, not a node.

**The selector keys off `:not([data-section-name="community"])`, not the slug.** Community is
core's own navigation (Latest, Groups, Users, Admin) and belongs on top; everything else is a
shortcut list and goes below the forum's own index. A section renamed, added or deleted later
needs no change here. `data-section-name` is `section.slug` for a custom section
(`sidebar/common/custom-section.gjs`), which is exactly the value that would have made a
slug-keyed rule fragile.

**A border had to move with it.** Core zeroes the hairline under
`.sidebar-sections > .sidebar-section-wrapper:last-child`. That is a DOM selector and `order` is
visual, so the moved section — now the last one seen — would draw a rule under the final row of
the rail, and the section it displaced would have none. Corrected in both directions, with a
`:has()` guard so a user whose only custom section is Community keeps core's behaviour untouched.
Specificity is (0,6,0) against core's (0,3,0), so it wins outright rather than relying on the
theme sheet being last — which is the safer of the two, per the cascade note in `CLAUDE.md`.

**The section was `public: false` and only Ricardo could see it.** `/sidebar_sections.json`
filters `where("public OR user_id = ?", current_user.id)`, so the reorder would have been visible
to exactly one account. Made public at his instruction with
`PUT /sidebar_sections/3.json`, sending `title`, `public` and **the full `links` array with ids**:
`SidebarSectionUpdater` assigns `sidebar_urls_attributes` from whatever arrives and re-derives
link order from that array, so an omitted link would have jumped to the front. `public` is
permitted for admins only. Reversible with a single `public: false`.

**What making it public costs, recorded because it is not obvious.** Its two links point at
categories **73** and **75**, both `read_restricted`. Core does **not** permission-filter the
links of a custom section — they are arbitrary URLs, not category section links — so every user
on PRE now sees both rótulos and anyone outside those groups gets an access error on click. Put
to Ricardo with the alternative (move the two destinations into the Categorías section, which
does filter); his call was to leave it: *"PRE está a salvo"*.

**The pull was forced, not assumed.** A remote theme does not pull on merge. After #103 landed,
`PUT /admin/themes/15.json` with `remote_update: true`, then re-read the record:
`local_version` = `remote_version` = `dc75ad7`, `remote_compat_ref: None`, and — the field that
actually settles it — `updated_at` **after** the merge. `commits_behind: 0` on its own would have
said the same thing before the pull and meant nothing.

**Verified by eye on PRE**, which is the only net there is: `core_features_spec.rb` does not cover
the rail. `theme_version` 0.39.0 → 0.40.0.

## 2026-09-11 — The genre reorganisation merged, and a third programme room (#125, #126)

**#125 merged**: the genre reorganisation as executed on PRE — 17 categories → 19, 259
topics moved, 0 lost, six new `bin/categories-*` scripts and the spec's *as executed*
record. Docs and tooling only; `theme_version` stayed at 0.57.0 and no theme file changed,
so PRE had nothing to recompile. `bin/categories-verify` re-run from merged `main`: green.

Then a third room, on the same logic and the same afternoon.

**Category 91 "Gestiona for Developers"**, `foro-gestiona-for-developers`, walled to
`Developers` + `AdminDevelopers`, cyan `00b4d2` with black text, born empty because the
programme has not started posting. Instance state only — again no theme code.

**The wall needed a group that did not exist.** The other two rooms each wall to a single
programme group; developers had only the cohorts `Developers01`–`04` and the 3-strong
`AdminDevelopers`. Three options were put to Ricardo and he chose the umbrella group, which
is what makes the third room a replica rather than a special case — five permission rows
would have worked today and cost a category edit per future promotion.

**The union is 49 people, not 62.** 16+14+17+15 is a sum of memberships and 13 developers
repeat a promotion. `CLAUDE.local.md` carried 62 as a headcount, in the sentence recording
that these people hold no permission on category 75; the fault is real, the figure was a
sum. Corrected there.

Two measurements removed the remaining doubt: **all 49 are already in `Certificación`**, so
room 89 changed for nobody, and **all 3 of `AdminDevelopers` are already inside the union**,
so its permission row is redundant today — asserted anyway, because the team is not the
student body and a programme manager who never took a promotion would otherwise be locked
out of the room.

**`Developers` (id 98) is derived, so it is deliberately not self-service** — no
`public_admission`, `public_exit` or `allow_membership_requests`. A member who could leave
it would lose the room while still sitting in a cohort, silently.
**`primary_group` is off**, the one deviation from `Certificación`'s shape: all 49 already
have that as their primary group, and a second one would rewrite the flair and title of 49
people as a side effect of a permissions change. Membership is an invariant, not a capture:
`bin/groups-sync-developers` re-derives it on every run and the verifier asserts equality.
Both print counts only — usernames never reach a log line or the repo.

**The slug was set at creation, not repaired afterwards**, which is the cheap version of the
lesson 89 and 90 paid for: there is no window in which the collision exists. For this name
the `foro-` prefix is convention rather than repair — `gestiona-for-developers` collides
with nothing — but the bare `developers` would have taken the 15-use tag of that name.
Measured after creation: `#developers` still returns its 15 topics in categories 4 and 5.

**Red step first, as the script's own docstring prescribes.** The two new assertions were
watched failing — `room developers has not been created`, `group Developers does not exist`
— and nothing else, which is also what proved the rest of the target state had not drifted.
Green after execution.

Two corrections made to my own work before committing: a predicted category id (`91`) was
written into the spec table before the category existed and was held as a placeholder until
measured; and an unmeasured claim about how Discourse treats a `permissions[...]` key naming
a non-existent group was reworded into the guard it justifies, rather than stated as fact.

**Category 75 "Recursos Developers" is untouched** and its permission fault is now adjacent
rather than fixed: the 49 have full access to their forum and none at all to their own
resources category. Still Ricardo's call, still listed among the three permission faults.
**The walls remain unverified from a non-admin account** — now three rooms, one sign-in.

## 2026-09-11 — The analytics topics, moved by tag (#128)

**27 topics into room 90, the tag `analítica` deleted, 0 thumbnails lost, both verifiers
green.** Instance state only; no theme code.

The request was to move every topic tagged `analítica` into category 90 and strip the tag.
Measuring the set first was what made it a decision rather than an accident: **the tag is a
subject tag and the 28 topics were mostly other genres talking about analytics** — 11
arrival announcements in the plaza, 5 ideas, 4 news items, 3 training threads, 1 archived
staff topic, and 4 actual analytics threads. Moving them inverts the genre-over-subject
principle the same reorganisation had just executed, and restricts all of them to the 82
people in `Analiza`. Ricardo was shown that breakdown and the two verifiers it would turn
red, and chose the full set. Executed, and the verifiers' expectations updated to the new
approved state rather than worked around.

Two silent core mechanics, both caught before they cost anything:

- **`remove_tags` in `PUT /topics/bulk.json` strips every tag** from every topic in the
  list, whatever you name — `apply_tag_revision(t, [])`. The operation that subtracts one
  named tag is `manage_tags` with `remove_tag_ids`. Reading `lib/topics_bulk_action.rb`
  before the first call is the only reason the 28 kept `alumno-certificado`,
  `administracion-avanzada` and the rest.
- **A category's definition topic cannot be moved and the API says it moved.**
  `Topic#changed_to_category` opens with `return true if ... Category.exists?(topic_id: id)`,
  so the bulk response listed `/t/2168` among the ids it changed while it stayed in category
  73. Caught by counting the destination, not by reading the response. **The changed-id list
  is not proof the change happened** — the same shape as `commits_behind: 0`.

`bin/tags-remove-from-topics` is new and carries both lessons: it refuses to write when any
topic in the list has a list thumbnail (permanent cost, always deliberate), and it verifies
by comparing each topic's resulting tag set against the prior-state capture minus the removed
tag.

Because all 28 moved, "remove the tag only from the ones that move" was all of them, so
`analítica` hit 0 uses and was deleted with its synonym: the vocabulary rule is nothing below
three uses, and a tag classifying nothing is not an exception. Vocabulary 104 → 103, module
group "Analítica de datos" down to two members.

One accent bug in my own measuring, worth not repeating: the first scan for the tag matched
`anali`/`análi` and **missed `analítica`**, whose accent falls on the í. Normalise before
matching, or a tag hides in plain sight.

**A follow-up the same session: 90 cannot become 73's parent.** Ricardo asked for
"Recursos Analítica" to hang under "Analítica de datos". `PUT /categories/73.json` answers
422 for two independent reasons and changes nothing: `max_category_nesting` is 2 (core
default; 73 has seven children, so it cannot become one), and every group with access to a
subcategory must also have access to the parent — `administradores`, `AdminAnaliza` and
`AdminDevelopers` reach 73's children while 90 is walled to `Analiza` alone.

**The nesting setting is `hidden: true`**, so the admin API cannot reach it, exactly like
`enable_passkeys`. Ricardo's call was to ask Discourse Cloud for `max_category_nesting = 3`;
it is now the third ask on that pending ticket, and `bin/categories-reparent 73 90` is the
single command to run once it lands. The permission half is fixable from here and was left
alone on purpose — it would widen who sees the analytics forum with no benefit until then.

It did surface a fourth permission fault, unasked: **`AdminAnaliza`, five people, cannot see
the forum of the programme they administer.**

## 2026-09-11 — Header links to the three programme rooms (#129)

**The header's Academy / Demo Gestiona / Primeros pasos became the three programme rooms,
which now hang under category 5 as its subcategories; search collapses behind the
magnifier.** Spec `docs/superpowers/specs/2026-09-11-cabecera-salas-design.md`, plan
`docs/superpowers/plans/2026-09-11-cabecera-salas.md`. `theme_version` 0.58.0.

Every decision was Ricardo's, and each rested on a measurement read from core rather than
remembered: nesting is `height_of_ancestors + 1 + depth_of_descendants <= 2`, so the rooms
fit under 5 and **73 under 90 no longer can** (four levels) — the `max_category_nesting`
ask to Discourse Cloud is withdrawn; parent permissions compare group *presence*, not
level, so the programme groups sit on 5 read-only; `/site.json` carries every category, so
the header needs no permission logic — a member sees exactly the rooms in their own
`site.categories`.

Three things measurement changed mid-flight:

- **`search_experience` is a themeable site setting** — the admin API refuses it with 422.
  It moved from the instance script to `about.json`, which had pinned `search_field` since
  `8ae817b`. That travels to PROD, but not to PRE: core never overwrites a theme site
  setting the theme already has, so PRE is set once through the API after the pull.
- **A sidebar default reaches no current member without the backfill.** Core seeds each
  user's sidebar once, at signup. Sent with `update_existing_user=true`.
- **The verifier's red step caught Ricardo's own edits to 73's tree**, made in admin while
  the spec was being written. The staff log pinned the time and the changes; he confirmed
  them; 73 is re-baselined and its children now asserted.

And three that reading core caught before they cost anything: the theme's search field
declaration (above); sidebar link icons never reach the SVG sprite, so the new links use
icons from core's default subset; and `needs.site` replaces the category list, so the
acceptance test appends the rooms to core's fixture rather than substituting for it.

TDD through CI: 7 of 173 red — the new header tests and one topbar test — then green.

## 2026-09-12 — The Academy link had no icon (#130)

`book-open` is not in core's default icon subset: it carries `book` and
`book-open-reader`. The sidebar link rendered with no icon at all — silently, exactly as
the note about `SvgSprite.all_icons` never reading sidebar links said it would.

**The check that should have caught it was wrong in a way worth remembering**: a
`grep -w "book-open"` against the vendored `icons.md` matched, because a hyphen is a word
boundary and the file contains `book`. Its apparent success is also why the planned "check
the five icons rendering on PRE" step never ran. Ricardo caught it by eye the next morning.

Fixed to `book` and verified where the sprite actually exists — in the page, injected by
JS, so `curl` of the HTML finds no sprite URL at all: 364 symbols, `book`, `desktop`,
`flag` present, `book-open` absent.

`bin/forum-rooms-apply` now **enforces** the icon of every link it owns rather than setting
it only at creation, so the next bad icon is fixed by a re-run rather than by hand.

## 2026-09-12 — A growing underline on the header links (#131)

Ricardo asked for a bar that grows under a header link on hover, pointing at
devcommunity.amd.com. **That site runs Discourse too** — its container is `d-header-wrap` —
so its header links are the same surface as ours, which made the reference measurable
rather than approximate.

Measured there with a pointer, after removing the consent overlay locally (it intercepts
every hover): a 2px `::after`, absolutely positioned at `bottom: 0` with a 9.6px inset,
`transform: scaleX(0)` to `scaleX(1)`, origin centred, `transform 0.25s ease-in-out`.

Ours copies the shape and keeps the system's own motion: `--ga-duration-base` (200ms) with
`--ga-ease`. That is a deliberate departure from motion.scss's own note that hover belongs
on `--ga-duration-fast` — the bar crosses the whole label, and 120ms reads as a flicker.
The colour stays on the fast step. `currentcolor` lets the bar inherit the link's tint
rather than restating it. Reduced motion needs nothing: motion.scss already covers
`*::after` globally.

## 2026-09-12 — The header menu was small print (#PR)

Ricardo found the header links undersized and asked for a little more weight too, again
pointing at devcommunity.amd.com as the balanced reference. Measured there properly this
time — the first probe had grabbed the "Skip to main content" link and reported its 16px as
if it were the menu's: **AMD's nav links are 16px at weight 400**, body size and regular,
on an 80px bar with a 43px logo. Ours were 13.93px (`--font-down-1`) on a 72px bar with a
44px logo, which is where the imbalance came from.

**The extra weight he asked for does not exist in this theme, and saying so mattered more
than shipping something.** The instance serves Roboto in 400 and 700 only
(`Roboto-Regular.woff2`, `Roboto-Bold.woff2`), so `font-weight: 500` falls back to 400 by
CSS font matching. Two screenshots of the header at 16px/400 and 16px/500 came out
**byte-identical** — the fastest possible proof, and the reason the option was withdrawn
rather than shipped as a no-op. A genuine medium would mean vendoring
`Roboto-Medium.woff2` into `assets/`; offered, and declined for now.

Seven variants were rendered on PRE's real header and sent as screenshots: 13.93/400,
16/400, 16/500, 15/500, 16/700, 15/400 and 16/400 with 0.012em tracking. Ricardo chose
**16px / 400**, AMD's own values. The menu grows 449px → 512px and still clears the logo
and the icons at 1024px.

## 2026-09-12 — Un cuadrado de fecha en cada fila de la agenda (#133)

Ricardo pidió que los hitos de "Agenda del certificado" se vieran como la sección
*upcoming events* de devcommunity.amd.com — **la tercera vez que ese sitio sirve de
referencia esta semana, y sigue siendo medible en lugar de aproximado porque también corre
Discourse**.

Medido allí, no deducido: `.upcoming-events-list` monta cada fila como chip + contenido.
Chip de 40×40 con `border-radius: 4px`, fondo blanco y borde gris de 1px; dentro, mes
abreviado en mayúsculas a 10.56px sobre el día en negrita a 13.93px. A la derecha, título a
**una** línea con `-webkit-line-clamp: 1` y una línea secundaria gris a 12.13px con la hora
o el rango ("All day", "October 12 – 15, 2026"). Filas con `padding: 8px` y `gap: 8px`, sin
separadores.

**Lo que decidió el diseño no fue la referencia, sino los datos.** En la categoría 59 sólo
**1 de 30** temas lleva `event_starts_at` (el IV Congreso, 5-nov 09:00–17:00): los otros 29
son crónicas y anuncios sin fecha de evento. Un chip reservado a los eventos reales habría
dejado el carril con una fila vestida y el resto desnudas. Ricardo eligió chip en todas las
filas, con la fecha de publicación detrás de las crónicas, y pidió respetar toda la
estructura — grupos Próximos/Anteriores, separadores, pie — cambiando sólo el hito:
cuadrado con la fecha y el título, sin línea secundaria.

Eso deja el `--scheduled` cargando todo el peso semántico: **es lo único que separa "esto
ocurre el día 5" de "esto se publicó el día 7"**. Antes teñía un texto; ahora tiñe el borde
y el día del chip en `--tertiary` (petrol en claro, cian de marca en oscuro, AA en ambos).

**Medido en PRE contra la hoja compilada del tema**, con `CSSStyleSheet.insertRule` sobre
`/login` — no con un `<style>` en `<head>`, por la razón ya registrada. Chip 46×46 (2.75rem
más el borde), filas de 46–63px, carril de 382px, y a 320, 360 y 400px de ancho **ningún
título recortado ni desbordado**. La hoja viva es la 0.60.0, así que la inyección declaró
`flex-direction: row` de forma explícita para simular el estado final, donde la declaración
`column` de la regla vieja ya no existe.

**Dos líneas y no la única de AMD**: el panel es estrecho y a una línea se parte a media
palabra el título más largo de la categoría ("Reconocimientos que reflejan el valor de una
gran comunidad"), que a dos cabe entero incluso a 320px.

`dFormatDate` se queda sin consumidor y sale del fichero: **no tiene ningún formato que
devuelva el mes y el día por separado**, y sus formatos relativos ya estaban descartados
para fechas futuras. El chip los saca de `Intl.DateTimeFormat`, con el locale de
`<html lang>` como antes.

TDD por CI, que aquí es el único corredor de QUnit: 2 de 175 en rojo con el mensaje correcto
—`Element .block-events__item-date-month should exist`, en los dos tests nuevos y sin
errores globales— y después 175/175 en verde. Las dos fechas de prueba se construyen con
componentes locales al mediodía en vez de con una cadena UTC, para que el mes y el día no
puedan bailar un día según la zona horaria del runner.

`theme_version` 0.61.0. Fusionado como `2a5de6f`, con pull forzado en PRE el mismo minuto:
`local_version` = `remote_version` = `2a5de6f`, `remote_compat_ref: None`, `updated_at`
17:51 UTC. **Queda por ver con sesión iniciada** — el carril sólo existe para quien ha
entrado — y ahí la pregunta abierta es si el chip neutro de las crónicas se lee como fecha
del acto o como fecha de publicación.

## 2026-09-13 — Los hitos de la agenda, a tamaño de cuerpo (#135)

Ricardo vio el chip en PRE y pidió subir el tamaño de letra de los hitos. `--font-down-1`
(13.93px) a `--font-0` (16px), solo en la agenda.

**El hallazgo que decidió el tamaño: subir la letra no alarga el carril.** La altura de cada
fila la fija el **chip de 46px**, no el título — dos líneas incluso a 18.4px miden 44px y
caben dentro. Medido en PRE contra la hoja compilada, el carril mide **382px a 13.9, 16 y
18.4px por igual**. La primera lectura de ese 382 repetido pareció un error de medición y no
lo era; perseguirlo hasta entenderlo es lo que convirtió un número sospechoso en el
argumento.

**Los anchos del panel se derivan del grid, no se adivinan**, y conviene tenerlos escritos:
la sección 1 reparte `minmax(0, 1.85fr) minmax(0, 1fr)` con `gap: var(--space-5)`, así que
el panel mide **428px** con el contenedor a 1240 (ventana 1920 con sidebar) y **324px** con
el contenedor a 944 (ventana 1280 con sidebar). Por debajo de 896px de contenedor la sección
se apila y el panel pasa a ancho completo. Las medidas anteriores a 320/360/400 eran
aproximaciones razonables; estas son los dos anchos que la página produce de verdad.

A 428px no se recorta ningún título. A 324px el clamp de dos líneas corta **uno de los
cuatro** — el más largo de la categoría — y deja dos tercios.

**`--font-up-1` (18.4px) se descartó midiéndolo, no por criterio**: no gana nada en altura,
pone los cuatro títulos a dos líneas a 324px (el carril se vuelve un muro uniforme) y es el
tamaño de los enlaces de la columna de lectura (`--d-topic-list-title-font-size`), con lo que
el panel competiría con ella.

**El carril de ideas se queda en `--font-down-1` a propósito**, por decisión de Ricardo, para
ver primero este en PRE. Los dos comparten marco y hasta ahora compartían tipo, así que el
panel queda desparejo en su mitad inferior mientras tanto. Igualarlos cuesta **3,1px por fila
a 324px y 6px a 428px** — sobre las 10 filas de `panel_ideas_count`, 31px y 60px — porque
ahí manda el texto y no hay chip que fije la altura. Medido con los títulos reales de la
categoría 18, que llegan a 108 caracteres; un fixture de títulos cortos habría subestimado
todas esas cifras.

Sin ciclo rojo: no hay comportamiento nuevo y los tests no miran tipografía — la hoja
compilada no se carga en QUnit, así que el tamaño no es observable ahí. La comprobación es el
ojo de Ricardo en PRE.

`theme_version` 0.62.0, fusionado como `0306487`, pull forzado y verificado el mismo minuto:
`local_version` = `remote_version` = `0306487`, `updated_at` 10:28 UTC.

## 2026-09-13 — Ideas a tamaño de cuerpo, nueve filas y un nombre nuevo (#137)

Con la agenda ya a 16px en PRE, Ricardo pidió subir también el carril de ideas, **compensar
la altura** y renombrar la sección a "Últimas ideas registradas".

**La compensación salió exacta, y ese es el dato que conviene guardar: nueve filas a 16px
miden lo mismo que diez a 13.93px.** Medido en PRE contra la hoja compilada, con los títulos
reales de la categoría 18: **611px → 611px** en un panel de 324px y **524px → 520px** en uno
de 428px. Así que `panel_ideas_count` 10 → 9 devuelve el panel a la altura que ya tenía, sin
tocar nada más.

**Los dos carriles del panel no cuestan lo mismo, y el motivo es estructural.** En la agenda
la altura de cada fila la fija el chip de 46px, así que subir la letra fue gratis. Aquí la
fija el texto, y cada fila crece 3–6px. Cualquier cambio tipográfico futuro en el panel se
lee con esa asimetría delante.

**Medir con títulos reales no fue un adorno.** La categoría 18 tiene títulos de hasta 108
caracteres; un fixture de títulos cortos habría dado un crecimiento por fila mucho menor y la
compensación habría salido mal. Se midieron doce títulos traídos de la API, incluido uno que
empieza por `##34567 -`.

**`panel_ideas_count` no tenía override en PRE**, así que bajar el default del tema llegó
solo: tras el pull la instancia lee 9, `overridden: None`. Merece decirlo porque este fichero
advierte justo de lo contrario — un setting escrito a mano sobre la instancia se convierte en
override y deja de seguir al tema. Comprobar cuál de los dos casos es, antes de cambiar un
default, es la diferencia entre un cambio que viaja y uno que no.

**El renombrado tiene un motivo, no es cosmético**: "Tengo una idea" era una invitación
puesta sobre un carril que lista lo que **otros ya han escrito**. "Últimas ideas registradas"
describe lo que hay. En inglés quedó "Latest ideas posted" — **esa traducción es mía, solo se
especificó el español**. `link_text` ("Comparte tu idea") conserva la invitación, que es lo
que sí necesita el enlace. Ningún test tocó fondo: todos parten de la clave i18n, y el único
texto asertado del carril es su mensaje de vacío.

Dos comentarios se quedaban mintiendo con el cambio y se corrigieron en el mismo PR: el de
`block-events.scss` decía que ideas seguía en `--font-down-1`, y el de `block-forum.gjs`
nombraba "Tengo una idea" al contar su historia — ahora dice "la franja de ideas", que
sobrevive a cualquier renombrado futuro.

`theme_version` 0.63.0, fusionado como `1a0a77c`, pull forzado y verificado: `local_version`
= `remote_version` = `1a0a77c`, `updated_at` 12:38 UTC, `panel_ideas_count` = 9.

## 2026-09-13 — El carril de ideas pasa a mostrar lo registrado (#139)

Ricardo pidió una etiqueta `idea-registrada` y que el carril muestre los temas que la llevan.
Etiqueta creada (id 293), nueve temas etiquetados, `ideas_tag` como ajuste nuevo y el filtro
aplicado **en servidor**: `loadCategoryTopics` ya traía la opción, así que selecciona sobre
los 527 temas de la categoría y no sobre la única página que el carril descarga. Un filtro
en cliente habría mostrado solo las ideas registradas que estuvieran entre los 30 temas con
actividad más reciente.

**El orden importaba y se acordó antes de tocar nada**: etiquetar primero, filtrar después.
Al revés, el carril habría quedado vacío en la home —en el único tema instalado, sin error—
hasta que alguien etiquetase. Con nueve etiquetados y `panel_ideas_count` en 9, el carril
llena desde el primer día.

### El incidente: 13 etiquetas basura y nueve temas despojados

**Lo peor de la sesión, y la parte que hay que recordar.** Las etiquetas que devuelve
`/t/<id>.json` son **objetos** `{id, name, slug}`, no cadenas. Añadir una obliga a reenviar
el conjunto entero (el `PUT` reemplaza, no añade), y reenviar esos objetos a través de
`urlencode(..., doseq=True)` los serializa con `str()`. Discourse **aceptó** el resultado
como nombre de etiqueta, truncado a 30 caracteres: `id:-59-name:-mejoras-slug:-mej`. Devolvió
**200** nueve veces.

Resultado: el vocabulario pasó de 104 a 117, y los nueve temas perdieron sus etiquetas reales
—`mejoras`, `expedientes`, `padrón`, `administracion-avanzada`…— conservándose solo
`idea-registrada`.

**Se reparó entero**: los nueve temas tienen otra vez sus etiquetas originales más la nueva,
las 13 basura están borradas, el vocabulario volvió a **104** exacto y `bin/tags-verify` está
en PASS. Tres cosas hicieron posible la reparación, y son la lección:

- **El script defectuoso había impreso el estado previo de cada tema antes de escribir.** Esa
  captura, hecha por costumbre y no por previsión, es la única razón de que la restauración
  fuera exacta en vez de reconstruida de memoria. Captura siempre el estado anterior por tema
  antes de una escritura masiva.
- **El 200 no dice nada.** Hay que releer los nombres tema por tema después de escribir. El
  recuento de etiquetas por tema era incluso correcto; solo los nombres delataban el estropicio.
- **Hubo un aviso y se leyó mal.** Minutos antes, un `Counter` sobre esas mismas etiquetas
  había petado con `TypeError: unhashable type: 'dict'`. Se trató como una molestia de
  parseo en vez de como lo que era: un hecho sobre la forma del dato.

Guardado en memoria como `discourse-tags-come-back-as-objects`.

### Dos mecánicas que vuelven a confirmarse

- **No hay endpoint para crear una etiqueta.** Se crea nombrándola en un grupo desechable
  (`POST /tag_groups.json` con `tag_names[]`, **sin** `permissions`, que da 500) y borrando el
  grupo después: eso destruye las membresías, no las etiquetas. El primer intento murió en el
  shell (`failed to change group ID`, por una sustitución de comando anidada) **después** de
  que la API hubiera creado el grupo, así que el reintento tuvo que ser idempotente: comprobar
  antes de crear, y barrer grupos `tmp-` colgados.
- **Un arg no declarado tumba la suite entera de QUnit**, no el test. Por eso el paso rojo
  declaró `tag` inerte y el fallo salió informativo: **175 pass / 1 fail**, el único fallo la
  aserción nueva. Sin esa declaración previa el rojo no habría dicho nada.

### Lo que se ha cambiado a peor, a sabiendas

El carril de ideas era **el único hueco del panel que no podía quedarse vacío** (la categoría
18 responde siempre). Ahora depende de una etiqueta, y **una etiqueta que deje de existir lo
vacía en silencio**: el listado responde 200 sin temas, indistinguible de una categoría vacía.
Está escrito en la nota del propio ajuste. Si se renombra `idea-registrada` en la instancia,
hay que mover `ideas_tag` en la misma pasada — mismo modo de fallo que ya cargó `showcase_tag`.

Etiquetar no costó miniaturas: **ningún tema de la categoría 18 tiene `image_url`**, medido
antes de escribir.

`theme_version` 0.64.0, fusionado como `e1922b4`, pull forzado y verificado: `local_version` =
`remote_version` = `e1922b4`, `updated_at` 13:03 UTC, `ideas_tag` = `idea-registrada` y
`panel_ideas_count` = 9, ambos siguiendo al tema sin override.

## 2026-09-13 — `idea-registrada` restringida a staff

Estado de instancia, sin tocar el tema. En Discourse el permiso de una etiqueta no vive en la
etiqueta: vive en un **grupo de etiquetas**. Creado "Estado de idea" (id 14) con
`permissions = {"3": 1, "0": 3}` — staff puede aplicarla, todos los demás solo verla y
filtrar por ella. La etiqueta ya reporta `staff: true`, sigue con 9 usos y
`bin/tags-verify` sigue en PASS.

**`everyone` lleva lectura explícita (3), no ausencia**, y es deliberado: el carril filtra por
la etiqueta en el servidor, así que si los no-staff no pudieran verla el carril podría
quedárseles vacío justo a quienes va dirigido. Omitir el 0 habría sido el error silencioso
fácil.

Dos hechos que corrigen o amplían lo que había escrito:

- **`permissions` sí se acepta — en JSON.** La nota que arrastrábamos decía que enviarlo da
  500, y era cierta para `application/x-www-form-urlencoded`, que fue como se creó el grupo
  desechable de la etiqueta. Como `Content-Type: application/json` el `POST /tag_groups.json`
  respondió **200 a la primera**, con los permisos ya puestos. La nota de `CLAUDE.local.md`
  ("Send no `permissions` parameter") merece ese matiz.
- **Los grupos automáticos tienen el nombre traducido, así que hay que resolverlos por id.**
  Aquí son `administradores`(1), `moderadores`(2) y **`personal`(3), que es *staff*, 14
  personas**. `/g/staff.json` y `/g/admins.json` responden **404**: los nombres canónicos
  ingleses no existen en esta instancia. El listado que sí los devuelve todos es
  `/groups/search.json` — `/groups.json` solo sacó el id 1, y `/admin/groups.json` no devuelve
  JSON. Asumir "staff = 3" habría acertado por convención, pero un permiso mal puesto deja la
  etiqueta abierta o bloquea a todo el mundo, así que se comprobó.

El nombre del grupo se eligió para no ensombrecer nada: `#estado-de-idea` no colisiona con
ninguna etiqueta ni categoría, comprobado antes de crearlo. Llamarlo como la etiqueta habría
sido justo el fallo que ya se pagó con `#configuracion` y con `#eventos`.

**Sin comprobar, y no se puede desde aquí**: que un miembro no-staff vea la etiqueta y no
pueda aplicarla. La API responde con los permisos de la clave, que es de administrador — el
mismo hueco que arrastran las salas 89/90/91 y `hero_default_category_id`. Hace falta una
sesión con una cuenta normal.

## 2026-09-14 — Menos rayas en los carriles de la home (#PR)

`theme_version` 0.65.0. Solo SCSS, tres ficheros y un mixin compartido.

Ricardo: *«entre los eventos no quiero que añadas una raya de separación. Con el espaciado es
suficiente. Es sobrecarga visual»*, y la raya bajo el título de **Agenda del certificado** y
**Tengo una idea** fuera, la de **Últimas publicaciones** dentro.

Tres cortes:

- **`lane-list` pierde los separadores entre filas**, así que los pierden la agenda y las
  ideas a la vez. Es lo que se decidió al preguntar: las dos tarjetas van apiladas en el mismo
  panel y comparten tipo de fila, de modo que dejar una rayada y la otra no se habría leído
  como incoherencia y no como jerarquía. El parámetro no existe — ningún consumidor quería
  conservarlas, y un `$separators` que nadie pasa es código muerto.
- **El espaciado de fila sube `--space-2` → `--space-3`**, de 16px a 24px entre filas. Sin
  raya el aire es lo único que separa, y no podía quedarse igual. **Cuesta altura y es
  aritmética, no estimación**: el relleno interior de una lista de N filas pasa de `16N−16` a
  `24N−24`, o sea **+8px por cada fila menos una** — con `panel_ideas_count` en 9 son 64px
  más en el carril de ideas. El dial, si el panel desborda la columna de lectura, sigue siendo
  ese ajuste.
- **`lane-header` gana `$rule`, apagado por defecto.** Solo `block-latest` lo enciende, y por
  una razón concreta: su contenido es la tabla de core, que abre con su propia fila de
  cabecera, y sin la raya el título del carril y las etiquetas de columna se apilan como un
  solo bloque de rótulos. La agenda y las ideas abren directamente en filas. Donde no hay
  raya, el hueco sube un paso (`--space-4` en lugar de `--space-3` + `--space-2`).

De propina, y por la misma lógica, **la raya entre los grupos PRÓXIMOS y PASADOS de la agenda
también sale** — el rótulo en mayúsculas ya marcaba el límite. Queda `margin-top: --space-5`.

El filo lateral (`border-inline-start`) se queda en los tres. Es el que dice «esto es una
sección»; la raya inferior lo repetía por segunda vez en cada uno de tres carriles ya
enmarcados, que es justo la sobrecarga que Ricardo señaló.

**Sin comprobar desde aquí:** cómo queda la altura del panel contra la columna de lectura.
Las cifras de arriba son del relleno, que es determinista, no del render — y este fichero ya
guarda tres afirmaciones hechas desde los tokens que la medición en PRE contradijo. Se ve al
tirar de PRE.

## 2026-09-14 — La fila de la agenda toma el modelo de AMD (#PR)

`theme_version` 0.66.0. Solo el carril de eventos: componente, SCSS y tres tests.

Ricardo pidió replicar `devcommunity.amd.com` en **Agenda del certificado** y solo ahí —
título en color sólido justificado arriba a la altura del cuadrado, y debajo en menor tamaño
y gris la fecha, la hora o el rango si el evento dura más de un día.

**La referencia se midió, no se miró.** Con Playwright sobre el widget
`upcoming-events-list`: cuadrado de 42px, columna de contenido **alineada arriba** con él
(`topDelta: 0`), nombre en negro sólido a 16px, y bajo él el tiempo a **12,13px** en
`rgb(97,97,97)`. Sus textos son `All day` o `October 12 – 15, 2026`.

**El choque con nuestros datos es lo que decidió el diseño.** El widget de AMD lista solo
eventos reales, así que todas sus filas tienen hora o rango. Medido sobre la categoría 59:
**1 de 30 topics lleva `[event]`** — el IV Congreso, y de un solo día. Las otras 29 son
crónicas sin hora ni rango. Ricardo eligió, sobre las tres opciones que se le plantearon,
**la fecha de publicación** para esas filas: misma forma en todas, y no añade engaño nuevo
porque el cuadrado ya venía mostrando esa misma fecha. Y eligió **una línea de título como
AMD**, revirtiendo las dos líneas que el carril tenía.

**`Intl.formatRange` construye las tres formas y no hace falta ni una cadena en `locales/`.**
Verificado en navegador antes de confiar en ello:

```
es  5 de noviembre de 2026, 10:00–18:00   12–15 de octubre de 2026   14 de julio de 2026
en  November 5, 2026, 10:00 AM – 6:00 PM  October 12 – 15, 2026      July 14, 2026
```

El rango inglés sale idéntico al de AMD sin pedirlo. Un `"x – y"` a mano no habría colapsado
las partes comunes por locale.

**La rama multi-día no existe en la instancia**, así que los tests son lo único que la
sostiene — de ahí que se añadieran tres, y que asserten por partes y no contra la cadena
entera: los separadores y el reloj de 12/24 horas los pone el ICU del runner, que este repo
no fija.

**La medición encontró un fallo que la lectura no.** Compilado el SCSS de la rama con
dart-sass y metido en la hoja del tema de PRE con `insertRule` (nunca un `<style>` añadido —
ya está recordado por qué), la columna de contenido resultó ser un flex item sin `flex`, o
sea a fit-content, **y su línea más ancha es la fecha gris, no el título**: con 322px
disponibles el título se quedaba en 213 y se truncaba mucho antes de lo necesario. **La fecha
estaba decidiendo cuánto título se leía.** Con `flex: 1 1 auto` el título pasa a 328px a
428 de panel y a 224 a 324.

Medido después del arreglo, a los dos anchos que el grid produce de verdad: `titleTop −
chipTop = 0`, filas de 46px (las fija el cuadrado, no el texto), ninguna línea gris parte en
dos, y la sección se queda en **386px** — la línea de fecha no cuesta altura.

**Para compilar SCSS de este repo en local hacen falta dos stubs**, y merece la pena
recordarlo: `lib/viewport` lo aporta el core de Discourse y no está en el árbol, y las
variables de asset (`$roboto-slab-regular`, `$isotipo`) las inyecta Discourse al compilar.
Con un `_viewport.scss` de mentira y `$isotipo: "data:,"` compila un fichero de entrada que
importe solo `app/mixins` y el bloque que interese.

**Una desviación deliberada de AMD**: el título se queda en `font-weight: 700` donde el suyo
va a 400. El carril de ideas comparte panel justo debajo y pone sus títulos en negrita; una
columna de títulos normales sobre otra de negritas se lee como dos niveles, no como una
lista. Se dijo al reportar, por si Ricardo prefiere lo contrario.

## 2026-09-14 — Un píxel bajo el título del evento, y fuera "Ver agenda" (#PR)

`theme_version` 0.67.0. Dos cambios pequeños en la agenda, ambos pedidos tras ver el carril
en PRE ("visto y conforme" al modelo de AMD).

**El píxel es literal y no un token.** `margin-block-start: 1px` en `__item-when`: las dos
líneas viven en la misma columna flex y lo que faltaba era el pelo de aire que impide que la
fecha toque los descendentes del título. El token más pequeño (`--space-1`, 4px) es cuatro
veces eso y ya se lee como hueco. Medido en PRE con la hoja del tema: el hueco pasa de **0 a
1px**, la fila **sigue a 46px** porque la fija el cuadrado, y la columna de contenido va de
36 a 37.

**El enlace "Ver agenda" sale del initializer, no del bloque.** Basta con no pasar `linkUrl`:
el `{{#if @linkUrl}}` del pie deja de renderizar. `BlockEvents` conserva el arg — el carril de
últimas publicaciones sigue pasando el suyo — así que recuperar el botón son dos líneas en
`homepage-blocks.gjs` y no un cambio en el bloque. Es el mismo criterio de "quitar carriles,
conservar helpers" de #73.

**Las cadenas `events.link_text` se quedan en `en.yml` y `es.yml`, comentadas.** Sin uso hoy,
pero si alguien las borra y luego reactiva el botón, lo que sale es una clave cruda. El
comentario lo dice en el fichero para que no haya que deducirlo.

## 2026-09-14 — Últimas publicaciones pierde su raya y su "Ver todas" (#PR)

`theme_version` 0.68.0. Cierra la limpieza de los tres carriles que empezó esta mañana.

**La raya bajo el título era la última que quedaba, y se conservaba por un argumento que la
medición no sostiene.** Se dejó un release más sobre la base de que la tabla de core abre con
su propia fila de cabecera y, sin la raya, el título del carril y las etiquetas de columna se
apilarían como un solo bloque de rótulos. Medido en PRE con la hoja del tema una vez quitada:
**no se apilan.** Los separan 20px de aire y tres diferencias simultáneas —

| | título del carril | cabecera de la tabla |
|---|---|---|
| tamaño | 16px | 13,93px |
| peso | 700 | 400 |
| color | `rgb(17,33,39)` | `rgb(38,73,86)` |

**`lane-header` vuelve a no tener parámetro.** `$rule` existía para un solo consumidor y ya no
lo usa nadie; dejarlo habría sido una rama muerta con un comentario explicando un caso que no
existe. El mixin queda otra vez en una sola forma, sin filo y sin raya, con los 20px que
sostienen la jerarquía del título.

**"Ver todas" sale del initializer, igual que "Ver agenda" en #146** — pero ojo a la
diferencia de forma: en `BlockLatest` el botón vive **dentro de la cabecera**, no en un pie,
así que al quitarlo el `justify-content: space-between` del header deja de tener efecto
visible (un solo hijo). No estorba y se queda: el arg sigue declarado y reponer el botón son
dos líneas en `homepage-blocks.gjs`.

Las cadenas `latest.link_text` se conservan comentadas en los dos locales, por el mismo motivo
que las de la agenda: borrarlas y reactivar el botón después mostraría una clave cruda.

Con esto, los tres carriles de la home tienen exactamente el mismo chrome de título: ninguno.

## 2026-09-17 — Migración PROD, S6: ajustes, salas cerradas y `Developers` oculto (#148)

Registro completo en la spec `2026-09-13-migracion-silenciosa-design.md`, *As executed* → S6.

- **Reparación de S5b:** `reset-bump-date` en `/t/2359`, `2364`, `2365`, `2366`; fuera de la
  primera página de `/latest`.
- **Ajustes:** búsqueda mínima 6 → 3, autocompletado de tags 3 → 5; en 4, 5, 14 y 18 sin cierre
  automático ni peaje de dos tags. PRE sigue cerrando a 720 h: divergencia por decisión.
- **Salas en PROD 90/91/92**, de primer nivel y solo para `administradores`. Un id por encima de
  PRE, y el 92 significa otra cosa en cada instancia.
- **Desviación del plan:** `Developers` (101, 49 personas) nació visible solo para staff, porque
  PROD tiene el directorio de grupos activo. `bin/groups-sync-developers --hidden`; T2 lo hace
  público al abrir la sala 92.

## 2026-09-17 — Migración PROD: T1 cerrada (#148)

Cuatro verificadores en verde (selftest, `tags-verify` en PRE y PROD, `categories-verify` en PRE).
Criterios medidos en PROD: cobertura **814/1 313 (62,00 %)** por rastreo nuevo; los tres filtros de
grupo bajo el tope coinciden exactamente con la unión rastreada; `#caag` y `#posters` siguen
filtrando; búsqueda de tres letras 200; cero tags basura. **Incumplido por decisión:** 99 tags bajo 3
usos, porque T1 no borra tags. Factura de miniaturas: 1 pagada de 217 presupuestadas. Siete
desviaciones del plan, listadas en la spec (*T1 closed*).

## 2026-10-01 — Migración PROD, T2 ejecutada: categorías

Registro completo en la spec `2026-09-13-migracion-silenciosa-design.md`, *As executed* → T2.

PROD en modo solo lectura con escritura para el staff (`isStaffWritesOnly`) durante toda la sesión,
ya en Discourse 2026.10.0. Antes de escribir, 16 temas posteriores a la captura entraron en las
decisiones por la regla de T2 con dos excepciones de Ricardo (2711 → 5, 2728 → 4). Salas 90/91/92
bajo 5 «Foro del Certificado»; 736 temas movidos en diez listas, verificados por id, **0 de 137
miniaturas perdidas**, ningún bump. `/t/2683` movido a 85 con el sí explícito de Ricardo y la
encuesta cerrada. 15 sobrantes cerradas a `moderadores`, 86 y 85 «Comparte» solo administradores,
93/94 creadas bajo 85, slugs antiguos con 301. `categories-verify` PROD verde sin PENDING;
`tags-verify` verde en las dos instancias. Pendiente para T3: la sesión de un no-admin, que es lo
único que mide el coste de E1, E3 y E4.

## 2026-10-01 — Migración PROD, T3: el theme es el de por defecto en PROD

Registro completo en la spec `2026-09-13-migracion-silenciosa-design.md`, *As executed* → T3 (S9–S13
y *After the flip*).

S9 descartó en PRE la fuga de `theme_site_settings` (theme sonda con control positivo vía
`preview_theme_id`). Herramientas nuevas: `theme-verify` (los diez ajustes contra datos reales,
campos 2/4 por nombre), `theme-apply` (instala oculto) y `chrome-apply` (barra lateral y textos del
login; un enlace se borra con `_destroy`, omitirlo lo conserva y lo recoloca). Theme **14** instalado
oculto, barra lateral y textos aplicados, sesión no-admin validada por Ricardo (el compositor, en
PRE: PROD sigue en modo solo-staff, que solo CDCK puede levantar), hero renombrado (#150) y **cambio
de theme: Air (2) → 14**. Después: el congreso volvió a la agenda (un `[event]` pegado a un emoji
nunca se cocinó en PROD), y «Primeros pasos» recibió «Empieza aquí», cuatro guías (fechadas en
junio a petición de Ricardo para no aparecer en recientes), /t/4 reescrito y /t/63.
Pendiente: S14 (revocar la key Global de PROD), grupo de staff para `idea-registrada`, y los dos
enlaces a categorías cerradas en «Recursos de apoyo».

## 2026-10-02 — Migración PROD: T3 cerrada, migración terminada

Registro en la spec, *As executed* → *T3 · Closed*. Grupo de etiquetas **11 «Estado de idea»** en PROD
con `idea-registrada`, solo staff la aplica (los permisos solo entran como JSON con enteros; por
formulario, 500). S12 punto 3 comprobado a nivel de datos: `Certificación` tiene permiso completo en
la 5. Las 17 categorías vaciadas las borró Ricardo; temas 1 y 2 desinstalados (la vuelta atrás ya es
reinstalar Air). La key Global de PROD se revocó y **Ricardo deshizo la revocación y rotó la
credencial**: ahora `PROD_DISCOURSE_API_KEY` llega al admin y no existe `PROD_DISCOURSE_GLOBAL_API_KEY`.
Con ella se borraron los siete componentes huérfanos de Air: PROD tiene un único tema, el 14. Ese mismo día, en la portada y las categorías: sin etiquetas en
«Últimas publicaciones» (#157) y sin descripciones en las listas de subcategorías (#158).

## 2026-10-05 — Instruction-file reorganisation

Separated stable instructions from dated operational references and history. Retained original supplied files in the delivery archive; no live repository or instance was changed. Private extracted documentation is excluded from Git. Live state and older unresolved items require verification before execution.

## 2026-10-05 — Docebo login integration discovery

Reviewed official Docebo and Discourse documentation: both support LTI 1.3; Docebo also provides outbound OAuth2 authorization. Read-only PROD checks confirmed an existing configured LTI integration, local login enabled, and invite-only registration. Discourse LTI supports one LMS, so replacing the current platform versus coexistence must be clarified before changing authentication. OAuth2 remains an alternative pending verification of the learner profile endpoint. No instance settings or theme code changed.

Follow-up after Ricardo identified `academy.espublico.com` as Docebo: public read-only checks found a live `/mod/lti/auth.php` endpoint (the Moodle LTI path), a `MoodleSession` cookie on `/entrada/`, and 404 responses for Docebo's `/api-browser/` and `/oauth2/authorize`. The configured Discourse LTI appears to target a Moodle-based Academy at that domain. Confirm with Ricardo whether Docebo runs behind this frontend or uses a different tenant before changing settings.

Ricardo confirmed the Discourse LTI settings belong to the former Moodle LMS and asked to remove them. On PROD, saved the six prior LTI values in the Git-ignored, mode-0600 `.env.lti-legacy-rollback-20261005T081600Z.json`; disabled LTI and email trust, then cleared the endpoint, client IDs, issuer, and public key. A fresh site-settings read confirmed LTI disabled and all four connection fields empty. PRE's admin site-settings endpoint returned 404 with the available credentials, so no PRE settings changed. New Docebo connection awaits confirmation of the active platform endpoint and placement (course, general menu, or both).

## 2026-10-05 — Sidebar parity: PRE aligned with PROD

Ricardo changed PROD's sidebar by hand; replicated on PRE over the API after a read-only diff of both instances (theme settings matched apart from the expected room IDs). On PRE: deleted the public custom section «Recursos de apoyo» (id 3, links to categories 73/75, absent on PROD); set the maintainer account's sidebar to PROD's tags and categories (4, 5, 14, 18, 59, 73, 75 — IDs verified identical on both); and set `default_navigation_menu_tags` to PROD's `newsletter|podcast|webinars|nueva-version-gestiona` with `update_existing_user=true`, which backfills existing users in a background job. Spot check of six recent PRE users: four carry the tags; two have no sidebar tags or categories at all, which reads as never-customised sidebars that fall back to defaults rather than a failed backfill — not verified in the UI. Prior state captured in the session scratchpad only. No theme code changed.

## 2026-10-05 — Login landing and a matching /login (PR #168, theme 1.3.0)

Replaced core's login-required splash with a theme landing through the `login-required` wrapper outlet (layout A: centred hero at the forum measure, "Qué encontrarás dentro", "¿No puedes acceder?"), and gave /login the same frame: `static-login` hides the header as core does on the splash, a shared `LoginLogo` sits at the top of the card through `login-before-modal-body`, a quiet "Volver" link in its corner, the help under it through `below-login-page`. Copy lives in theme locales; the two exits come from new settings `access_contact_email` and `certification_url`. Passkey button hidden on mobile too (still provisional: `enable_passkeys` needs Discourse Cloud; request drafted).

Before coding, a read-only PROD→PRE diff: login texts and theme commit matched; only `interface_color_selector=disabled` was copied to PRE, by agreement; wider drift (AI features, default categories, category order) left as a separate task. Verified on PRE through a temporary theme tracking the branch (made default, then removed, theme 15 restored); Ricardo iterated the design there and signed in himself. Final review by a fresh reviewer: two Important fixed (login flash held to the card width; integration test restores settings), seven Minor deferred and listed in the PR history.

Found after merge: PRE runs core 2026.8.0 and PROD 2026.10.0, and /login renders different markup on each (`#email-login-link` vs `#one-time-code-link`), so a layout verified on PRE is not proof for PROD; the core version is now a row in `docs/operations/environment-reconciliation.md`. On PROD, confirmed with Ricardo, the "Forum" logo and its dark variant were re-uploaded cropped (600×80 → 355×80; 41% of the canvas was transparent on the right, pulling the centred logo left); prior URLs kept in the session scratchpad. Measured centred to 0px on both screens, both schemes, 1440 and 390.

Pending: passkeys request to Discourse Cloud; PRE core upgrade to 2026.10; a Spanish site text for "Email me a one-time login code"; `logo_small` still uses the uncropped file.

## 2026-10-05 — Academy SSO from the landing; /login is the form only (PR #170, theme 1.4.0)

Ricardo enabled OAuth2 against Academy (Docebo, `espublico.gestiona.academy`) on PROD; local logins stay on for now. On /login the provider's button pulled the right-hand column back under the 32rem card with a stray divider, and brought the passkey button back with it, since the provisional rule only held while passkeys were the sole alternative. Decision: Academy first, the form as the alternative, and Academy only once the data is reconciled.

The landing now launches the provider directly through core's `LoginMethod.doLogin()` (label from `oauth2_button_title`) with a quieter "Acceder con usuario y contraseña" to /login; without a provider it keeps the single button, and with local logins off the form link disappears. /login hides every external button and the right-hand column while the form is present, replacing both provisional passkey rules. Verified on PRE with a temporary theme and OAuth2 enabled render-only (no secret; a captured `POST /auth/oauth2_basic` carried the CSRF token, then aborted); PRE's theme default and OAuth2 settings restored. After the merge Ricardo confirmed the SSO end to end on PROD.

Also on PROD: `js.code_login.email_me_code` set to "Envíame un código de acceso por correo" (core had no Spanish string). Passkey disabling requested from Discourse by Ricardo, awaiting confirmation. Open items moved to the private `docs/operations/pending.md`.

## 2026-10-05 — Branded email template

**Goal.** One design for every outgoing email ahead of the weekly digest, matching the forum: neutral-50 floor, white card with the 3px cyan edge, Roboto Slab titles, petrol actions, brand dark scheme.

**Decision.** Email style is site configuration, not theme, so `email/template.html` + `email/style.css` are kept here as source of truth and pushed per instance through `/admin/customize/email_style`. Core inlines the CSS field *prepended* to existing styles, which forces `!important`, first-rule-wins ordering, no `@media`, and — because inline `!important` locks dark mode out — colours in the template's `<style>` rather than the CSS field. Details in `docs/operations/email-style.md`.

**Applied.** PRE and PROD, plus `email_accent_bg_color` / `email_link_color` → `#006D87`. PROD's prior state was core default. Verified on a real PROD digest preview in light, dark and at 390px; fixed the "Nuevo para ti" counters wrapping under their icons. Notifications not yet seen rendered.

Same day, site settings outside the theme: the signature tagline (copied by hand from `site_description`) was dropped from the template at the maintainer's request. The maintainer then rewrote `site_description` / `short_site_description` on PROD; the "Gestióna" typo was fixed and both values copied to PRE.

Same day, later: documented how core schedules the digest (per user, on absence; no fixed send time) in `docs/operations/email-style.md`, with PROD's aggregate subscription counts. Drafted, not published, the PROD announcement of the Academy SSO in Noticias, stating that the Academy and forum email must match — consistent with `oauth2_email_verified: true` and `invite_only: true`, under which a mismatch cannot fall back to creating an account.

## 2026-10-05 — Tag vocabulary depuration on PROD

PROD had kept the full long tail that PRE pruned on 2026-09-04 (its merges and accent synonyms had been carried over, the deletions had not). Reviewed with the maintainer in blocks of five, most evident first — typos, duplicates, mis-tags, terms already in the topic's title or body — and applied over the API: **210 → 149 base tags, tags with ≤2 uses 101 → 40**. Merges went through synonyms (raw SQL, no topic revision), so the old names keep filtering. Every touched topic's tags were captured beforehand; afterwards no thumbnail was lost, no topic was bumped and no protected topic was touched.

Learned: deleting a base tag deletes its synonyms; unlinking a synonym that shares its accented base's slug fails with 422, and is unnecessary because posting the synonym to the new target re-targets it. Decided: `forum` marks topics about the platform itself (retagging is pending), `ideas-v9` stays, and the remaining low-use tags are coherent subject tags to keep and assign to module groups. Details in the private `docs/operations/search-and-tags.md`.

## 2026-10-05/06 — Tag structure, news card ordering, PRE mirrored

Continued the PROD tag work with the maintainer, block by block: generic tags that repeat their category were deleted (`ideas`-as-category, `formación`, `evento`), as were those with no shared meaning; `forum` now marks topics about the platform. Event editions: the Encuentro de Expertos (I–III, Zaragoza) is the same series as the Congreso Gestiona Avanza, so all of it carries `congreso-gestiona`; the spring formativos carry `evento-segovia` / `evento-jaen`. `poster-evf` and `alumno-certificado` now coincide exactly on the certification announcements. Versions: `novedades` removed; `v9`/`v10` by date, and every one of them also carries `version-gestiona`. `administracion-avanzada` removed from topics already in its own subcategory. PROD ends at 135 base tags (210 at the start). No thumbnail lost, nothing left bumped.

The highlights cards (podcast, newsletter, news) now show the newest-created topic rather than the last bumped one (PR #176, theme 1.4.1): with `version-gestiona` widened, a late reply had put an older release in the news card. Before the change, a read-only PROD→PRE diff found nothing affecting the cards.

New rule from the maintainer: PRE mirrors PROD's structure, never its content. PRE's tag vocabulary, synonyms and tag groups were rebuilt to match PROD exactly (135 tags, 79 synonyms), recorded in `docs/operations/environment-reconciliation.md`.

Measured on the way: deleting a base tag deletes its synonyms; unlinking a synonym that shares its accented base's slug fails with 422, and posting it to a new target re-targets it instead; tag listings page at 30; an empty `tags[]` on a topic PUT is ignored (clearing needs an explicit empty value); a 429 mid read-modify-write can wipe tags unless the read is guarded; a tag write bumped two non-wiki topics in a category with `all_topics_wiki`, repaired with `reset-bump-date`. Also found and restored: `main` had lost its branch protection.

## 2026-10-07 — Tag review of «Tengo una idea» on PROD; PRE's empty tags purged by core

Reviewed the tags of the 447 topics in «Tengo una idea» with the maintainer, block by block, on PROD over the API. Removed the tags that classified the channel rather than the content — `ideas` (it repeats the category), `administracion-avanzada` (on every non-campaign idea) and `version-gestiona` on feedback ideas (`v9`/`v10` kept). Subjects added from the campaign module codes and, for the rest, from each topic's text; new tags `avisos-alertas`, `notificaciones` and `función-interventora`. New rule: `tramitación-reglada` is redundant next to `tareas-regladas`. One topic that was not an idea moved to «Comparte». Every write was guarded by a fresh read; no thumbnail lost, no topic bumped, protected topics untouched.

Found on the way: 49 tags created empty on PRE to mirror PROD had been deleted by core's daily `automatically_clean_unused_tags` job. Turned the setting off on PRE only (a deliberate difference, recorded in `docs/operations/environment-reconciliation.md`) and recreated the tags and synonyms; PRE and PROD verified identical afterwards (129 tags, 82 synonyms, 11 groups). No theme code changed.

## 2026-10-08 — Tag review of «Foro del Certificado» on PROD

Reviewed the 338 topics of the certification forum (cat 5 and its rooms) with the maintainer. Technical topics posted at the forum's root moved into Admin.Avanzada, leaving the root for community posts. The `ideas` tag, which mixed improvement proposals with consultations and bug reports, was resolved by moving the 38 pure proposals into «Tengo una idea» and removing the tag everywhere; topics left without a subject received one. A member's tool moved to «Comparte» by the maintainer's call, and a duplicate re-post was closed with a link to the original. Every write was guarded by a fresh read; verified afterwards that no topic was bumped and no thumbnail changed. A second pass removed the version-news, programme and training tags that did not describe the content (`version-gestiona` on version feedback, `administracion-avanzada`, `academy` outside training topics) and tagged the remaining bare topics. No theme code changed.

## 2026-10-08 — Forum follow-up and low-use tag review on PROD

Continued with the maintainer after the forum review. Tags that repeated a room or marked the kind of post rather than its subject were removed (`analiza` inside the Analítica room, `incidencia`, misapplied `expertos-espublico` and `debate-técnico`). The low-use tail was reviewed tag by tag: six tags without a shared meaning deleted, five merged as synonyms of the tag that covers them (so old names keep filtering), and several coherent subject tags extended to the topics that discuss them — `anonimizacion` (re-created), `función-interventora`, `anexos`, `pagos`, `anticipos`, `extranjeros`. Every write guarded by a fresh read; no topic bumped, no thumbnail changed. The same structure replayed on PRE; both instances verified identical at 117 base tags, 88 synonyms and 11 groups. No theme code changed.


## 2026-10-09 — Community-wide review of topic placement and tagging on PROD

Extended the forum review to the whole community with the maintainer. No topic is left untagged except a handful of pure analytics techniques in a private library, by decision. Misplaced topics moved to the category that matches their kind (member resources into the Comparte subcategories, version feedback threads into the certification forum, event chronicles into Eventos, a single seminar into the training room); the Anuncios category was dissolved into Noticias; outdated or test topics soft-deleted. Tags that repeated their category or marked the kind of post were removed (`analiza` across the analytics resource library, `ideas` on release notes, `sesión-online` duplicating `webinars`), and `ideas` and `expertos-espublico` were deleted on both instances. Release notes now carry a version tag consistently, and a past information session was unpinned. Every write guarded by a fresh read and throttled after hitting the API rate limit; bumps on wiki topics restored with `reset-bump-date`; no thumbnail changed. PROD and PRE share the same 115 base tags. No theme code changed.

## 2026-10-09 — Tag-group redesign on PROD and PRE

Every tag now belongs to a group, in two layers: subject groups that follow Gestiona's menu sections (Inicio, Atención a la ciudadanía, Registro electrónico, Tramitación administrativa, Gestión económica, Aplicaciones y servicios, Configuración, Analítica, plus cross-cutting topics), and non-subject groups for events, community posts, training, Gestiona version and idea campaigns, alongside the existing staff-only groups. The certification-programme group was dissolved and its three tags deleted, since the category already states the programme. A new group was named «Eventos y encuentros» so its slug does not collide with the `eventos` category on the `#` filter. `tags_listed_by_group` enabled so /tags shows the vocabulary by group. PROD and PRE verified identical: 112 tags, 16 groups. The theme's tag settings (`idea-registrada`, `podcast`, `newsletter`, `version-gestiona`) are unaffected. No theme code changed.

## 2026-10-09 — "Primeros pasos" becomes "Centro de ayuda" (PR #186, theme 1.5.0)

Category 78 was renamed to **Centro de ayuda**, slug `centro-de-ayuda`, on PROD and PRE through `PUT /categories/78.json`. The change touched only `name` and `slug`; permissions were left as they were. Discourse created the permalink `c/primeros-pasos/78` → category 78 on its own, so old links that include the id answer 301. A bare `/c/primeros-pasos` answers 404, and a search found no posts linking to it.

The category is now the forum's general help section, so the sidebar row that links to it no longer stops at trust level 1. The `getting_started_max_trust_level` setting was removed; neither instance overrode it. The icon changed from `rocket` to `circle-question`, and the row's label still comes from the category name.

Pending on PRE, to show Ricardo before reconciling: category 78 there has `create` for everyone (PROD has `see`), plus a different description and position. Separately, the full site-settings diff shows broad plugin and default-category differences between the instances that predate this change.

## 2026-10-09 — PRE reconciled for the poster carousel

Before building the Comparte poster carousel, PRE was diffed against PROD. The surfaces that matter to it are now aligned: the Topic List Thumbnails component that the maintainer installed on PROD is now installed on PRE too, with the same default settings, and Comparte has the same three subcategories on both instances (their ids differ). Theme ids no longer line up between the instances, so themes are mapped by name. PRE did not hold a single `poster-evf` topic with an image inside Comparte, so it received a minimal test seed agreed with the maintainer: 12, 3 and 2 image posters across the three subcategories (full strip, exactly the minimum, below the minimum) plus four PDF posters carrying only their title and author. Seed topics whose title already existed on PRE carry a "(muestra)" suffix. Three images had to be uploaded again under a different hash, because PRE matched them to restored uploads that point at the unreachable S3 store. The wider site-settings diff (plugins, environment) was left for a separate reconciliation.

## 2026-10-09 — Poster carousel shipped (PR #187, theme 1.6.0) and PROD's new domain

The Comparte poster carousel was merged: certified users' `poster-evf` posters with an image, newest first, 12 at most, above the topic list of Comparte and each of its subcategories, with core's lightbox on the image and the title linking to the topic. CI caught what the review did not — an `@ember/object/internals` import that themes cannot resolve and that would have taken down the theme's whole JavaScript — and the lightbox anchors now carry the poster size so core does not preload every full image on render. PRE pulled the merge and its `poster_carousel_category_ids` was set to its own Comparte ids (85|93|83|92). The same day the team moved PROD to `https://forum.gestionavanza.com`; the old host answers 301, so API calls must target the new one.

## 2026-10-09 — Poster images backfilled on PROD; list thumbnails switched off

Most certified-user posters in Comparte had been posted as PDF attachments, which Discourse does not thumbnail, so the new carousel could only show 39 of 178. With the maintainer's approval, the first page of each poster PDF was rendered to JPG and appended as an image to its topic's first post, keeping the PDF link: one pilot topic, then a batch of 43. Every edit captured the prior raw first (kept outside the repo) and was followed by a check of `/latest`; none of the 44 topics was bumped and all 44 now carry an image, taking the carousel's pool to 83. Left out on purpose: a 12-slide landscape presentation tagged as a poster, and 92 topics that hold no poster file at all. Separately, the Topic List Thumbnails component on both instances was set to `default_thumbnail_mode = none`: in `grid` mode it put thumbnails on every topic list, including the homepage's latest lane, and the agreed rule is that images appear only for posters, only in the carousel.

## 2026-10-09 — Homepage panel: certified users replace registered ideas (theme 1.7.0)

The panel's second card, "Últimas ideas registradas", now lists the newest certification posters as "Últimos usuarios certificados": `poster-evf` topics from Comparte and its subcategories, newest first by creation date, titles only (PDF-only posters included), with a footer link to Comparte's own About topic (`/t/2360` on both instances, read from the category rather than configured). `BlockForum` lost its only caller and was replaced by `BlockCertified`; `ideas_category_id`, `panel_ideas_count` and `ideas_tag` were removed (neither instance overrode them) in favour of `certified_category_id` and `certified_count`, reusing `poster_carousel_tag`. Subcategories stay restricted per programme group, so each member sees only the posters of their own programmes.

Before the change, PROD was diffed against PRE (read-only). Theme commit, theme settings (apart from the ids that differ by design), tags and sidebar matched. On the maintainer's instruction, PRE received PROD's permissions for six categories: Aula, Foro, Comparte, Eventos and Tengo una idea became open to everyone, as on PROD, and Sin categoría became admin-only. Prior state was captured outside the repo, and every value was re-read afterwards and matches. The broad site-settings diff (plugins, auth, core 2026.8 vs 2026.10) is still left for a separate reconciliation.

## 2026-10-09 — Panel lane redesigned and renamed "Recursos compartidos" (theme 1.8.0)

At the maintainer's request the lane was redesigned to match the page: each row now copies the events lane above it, with a 2.75rem chip carrying the certificate icon in `--tertiary`, a one-line bold title, and a grey line holding the programme (the poster's subcategory) and the posting date. There are no avatars, because tutors and staff publish the posters on the certified user's behalf. The title became "Recursos compartidos" with the `share` icon. Six rows still match the old panel height (measured with PROD's compiled CSS). PROD→PRE was re-checked before the change; the theme surfaces stayed aligned.
## 2026-10-09 — Poster carousel follow-ups (theme 1.8.1) and PRE settings reconciled

The follow-ups deferred from the carousel review shipped: the image link now names its action ("Ampliar póster: …") over a decorative image, so a screen reader hears each title once; the scroll buttons follow track resizes and only re-render when their state changes; a click that lands before core's lightbox has loaded no longer opens the bare image file; `poster_carousel_min` has a maximum. The TRAMADOC topic, a landscape slide deck tagged as a poster, got its cover as an image after the maintainer agreed, without a bump. PRE's site settings were brought in line with PROD for the 22 interface and behaviour differences the maintainer approved (homepage, category page style, title, digest sizes, default category subscriptions, sidebar defaults mapped to PRE's own room ids, and the like); plugin, environment and secret settings were left as they are. On PROD, `digest_suppress_categories` lost a reference to a category that no longer exists. Work ran in a separate worktree because another session was using the main checkout at the same time.

## 2026-10-09 — Panel lane chip: medal icon, centred on its text (theme 1.9.1)

At the maintainer's request the row chip now shows `medal` in place of `certificate`; `medal` was added to `svg_icons`. The chip is also centred vertically on the title and grey line. When top-aligned, its 44px box sat about 4px off the centre of the ~37px text column, which is two lines at a 428px panel and wraps to three at 324px; centred, the offset measured 0px at both widths with PROD's compiled CSS.

## 2026-10-09 — Panel lane: medal heads the lane, rows behind the brand edge (theme 1.10.0)

At the maintainer's request the medal moved from every row to the lane heading, replacing `share`. Rows lost their chip: each is now a one-line bold title over a grey line ("Administración Avanzada · 8 oct 2026", short month so it fits at the panel's narrowest width), set behind the 3px `--ga-edge` rule, the brand's signature edge that clears 3:1 on both surfaces. The maintainer chose this over hairline separators with a category badge. Before the change PROD→PRE was re-checked and the theme surfaces matched. The row is about 7px shorter, so `certified_count` (6) needs re-measuring against the live page.

## 2026-10-09 — Panel lane shows 7 rows (theme 1.10.1)

Without the chip each row is fixed-height, so the lane's height no longer depends on the panel width. Measured with PROD's compiled CSS: 6 rows come to 476px, 7 to 538px and 8 to 599px. The ideas lane it replaced measured 520px at a 428px panel and 611px at 324px. `certified_count` went from 6 to 7 at the maintainer's request; neither instance overrode it.

## 2026-10-09 — Panel lane rule matches the heading medal (theme 1.10.2)

At the maintainer's request the rows' 3px rule now uses `--ga-mark`, the brand cyan of the medal in the lane heading, in place of `--ga-edge` (a darker cyan on light surfaces). The rule is decorative, like the icon, so the 3:1 contrast floor that `--ga-edge` exists to meet does not apply.

## 2026-10-09 — Events lane chip centred on its text (theme 1.10.3)

At the maintainer's request the events lane's date chip is now centred vertically on the title and date, as the panel's other lane already was. Top-aligned, the centre of the 46px chip sat 4.4px off the centre of the ~37px text column; centred, the offset measured 0px at 428px and 324px with PROD's compiled CSS. PROD→PRE was re-checked first and the theme surfaces matched.

## 2026-10-13 — Café con certificados moved to the events lane; one write-up dated by its event

Content-only work on PROD, at the maintainer's request; no theme change. The six monthly "Café con certificados" topics (January–September 2026) moved from Foro del certificado to Eventos so they show in the "Agenda del certificado" lane; the cancellation notice and the original announcement stayed where they were. A Hackathon vote topic moved the other way. None of the moves bumped a topic. Eventos carries `auto_close_hours: 720`, but no new close timer appeared on the one open topic, which already had its own. The Hackathon topic's creation date was moved one day (`change-timestamp` shifts every reply by the same interval) so it sorts ahead of the April café, and an `[event]` block (15–17 April 2026, no reminders) was added to its first post so the lane shows the event's dates rather than the posting date. Editing the first post did not bump it. Prior state of every topic touched was captured in gitignored files.

## 2026-10-13 — Sidebar help row aligned with the other sections (PR #201, theme 1.11.1)

"Centro de ayuda" renders in the `before-sidebar-sections` outlet, *before* `.sidebar-sections`, so on the desktop rail it missed core's inline padding (`--sidebar-section-wrapper-padding`, inline part `--space-2`) and sat 8px left of Community: icon at x=8 against 16, measured on PRE. The fix scopes `padding-inline: var(--space-2)` to `.sidebar-wrapper`, core's own scope for that padding; the mobile hamburger zeroes it and the row already lined up there, so an unscoped rule would have pushed it 8px right. Verified by injection on PRE (desktop 16/16, mobile 17/17); PROD on core 2026.10 defines the same variable. The PROD→PRE diff run first showed sidebar sections, colour schemes and theme settings aligned; the broad site-settings difference (plugins, logos, auth) is unrelated and still open.

## 2026-10-13/14 — Featured member card: from a weighted composite to the forum's own ranking (PRs #202–#204, theme 1.14.0)

Three steps, each at the maintainer's request. #202 moved the composite's weights to posts 0.35 / likes 0.5 / days 0.15. #203 dropped admins and moderators before ranking, on the directory's `admin`/`moderator` flags: on PROD's 30-day directory 13 of 51 rows were staff, including the top three. #204 then replaced the composite altogether, because it named a different member from the sidebar's "Ranking usuarios": the card now shows the leader of the gamification leaderboard (`/leaderboard/<id>.json?period=<highlights_member_period>`, new setting `highlights_member_leaderboard_id`, default 1), leads its figures with the ranking score, and still reads posts, likes and days from the directory row for that username (matched exactly, because the directory's `name` filter also returns the viewer's own row). `WEIGHTS`, `rankTopMember`, `withoutStaff` and `memberHasActivity` are gone. Staff stay off through the leaderboard's own `excluded_groups_ids` (1, 2, 3); a non-staff viewer's directory payload could not be checked, so the flags were not kept as a second guard. Both instances pulled `5b523af`; PRE's card was checked on the page and matches its leaderboard.

**Two things learned.** `gh pr checks --watch` exits at once when the checks have not registered yet, which looks like a pass; the loop has to wait for `system_tests` to appear and for nothing to be pending. And the Fortinet proxy re-signed PRE for a few hours on 2026-10-13 with a CA in no macOS keychain, so curl and Playwright both refused it; the theme update to PRE waited rather than going out over `curl -k` with an API key.

## 2026-10-14 — Gamification scores live per leaderboard since core's April 2026 change

A date-range ranking (November 2025 to October 2026) needed SQL, run through a temporary Data Explorer query on PROD that was deleted afterwards. Summing `gamification_scores` gave roughly half of what the leaderboard shows, and that table holds nothing after 2026-04-28. The cause is core commit `848c19ae48` (PR #39062, merged 2026-04-23): scores are now calculated per leaderboard into `gamification_leaderboard_scores`, which is what the leaderboard's materialised views (`gamification_leaderboard_cache_<id>_<period>`) read, and the old table is no longer written to and will be dropped. A query over the new table with the leaderboard's own user filters reproduced the yearly figures exactly. Any future custom-range ranking should read `gamification_leaderboard_scores` filtered by `leaderboard_id`.

## 2026-10-14 — Staff manual published on PROD

Content-only work on PROD at the maintainer's request; no theme change. Eleven topics published as `RicardoPG` in category 3 *Administradores* (permission: group `personal` only), tagged `forum`: an index pinned in the category plus ten numbered guides — the three tag-driven highlight cards (`podcast`, `newsletter`, `version-gestiona`), the featured-member card with the gamification scoring as configured on PROD, certification announcements and posters (`poster-evf` in Comparte, image required for the carousel), sharing resources, `[event]` topics for the events lane, idea management (`idea-registrada`), and adding a Centro de ayuda guide (backdate + close). Written from the theme code and live PROD reads; drafts kept outside the repo because the manual is internal. Verified: every internal link resolves, the example `[event]` block sits in a code fence and created no event, anonymous access answers 403. Noted while writing: `podcast`, `newsletter`, `version-gestiona` and `forum` sat in the *Etiquetas internas* group, usable by `admins` only, so the four moderator-only staff accounts could not apply them. At the maintainer's request the group's permission moved from `admins` to `staff` (everyone keeps see-only) on PROD (group 10) and PRE (group 16, still named «USO INTERNO» there, same seven tags); prior state captured outside the repo, and the manual's notes updated to match.

## 2026-10-14 — Member export, events lane scope, staff manual out of Latest

Operational work on PROD at the maintainer's request; read-only except for the backdating below; no theme change.

**Member export for group administration.** One CSV of every human account (399: the count of `nivel_de_confianza_0`, after dropping system and bot ids ≤ 0) with profile data, role and status columns, and one yes/no column per manual group (42). Sources: `/admin/users/list/{active,new,staff,suspended,silenced}.json` unioned by id, `/groups/<name>/members.json` per group, and user fields from `/directory_items.json?user_field_ids=…` — for an admin key the directory returns the private fields too, which avoids ~400 `/u/<username>.json` calls (that path hit the API rate limit and died on a connection reset after ten minutes; three accounts absent from the directory still take the per-profile fallback). Verified: each group's yes count equals its `user_count`. The files sit under the gitignored `backup/` and are never committed; one version includes the private identity fields, at the maintainer's explicit request.

**The homepage events lane is not gated on `[event]`.** `BlockEvents` loads every topic in category 59; `[event]` only decides whether a topic is promoted to the upcoming group. A plain announcement in Eventos therefore still lands in the past group — first, being the most recent — whenever upcoming events leave slots free (one upcoming event on PROD today, so three slots). There is no per-topic opt-out; if one is needed, a tag-based exclusion in the block is the candidate (a design change: PRE reconciliation first).

**Staff manual removed from Latest.** The eleven manual topics (/t/2774–2784) led `/latest` for staff. Unlisting would not help: `TopicQuery` keeps unlisted topics in listings for anyone with `can_see_unlisted_topics?`. Backdated instead with `PUT /t/<id>/change-timestamp`. A first pass to 2024-01-15 hid them but ranked them among the category's oldest; at the maintainer's request they were moved to 2026-01-02 09:01–09:11 UTC — just after the category's newest other topic (2026-01-01), so they read as its most recent, while `/latest` page 1 reached back only to 2026-10-02 and ~460 topics were bumped after that date. Index newest, then guides 1→10, so the category keeps reading order; the index stays pinned in the category. Both listings sort by `bumped_at`, so "newest in the category" and "off the top of Latest" can only both hold with a date older than the forum's recent activity. `TopicTimestampChanger` resets `bumped_at` from the backdated posts and creates no notification. Verified after each pass: none on page 1 of `/latest`; the category lists the manual first, in order. Prior timestamps captured under `backup/`.

## 2026-12-01 — Documentation categories out of the homepage latest list

At the maintainer's request, "Últimas publicaciones" on the homepage stops showing topics from Recursos Developers (75) and Recursos Analítica (73), subcategories included; on PROD they were 8 of the lane's 8 rows. New setting `latest_excluded_category_ids` (default `75|73`); `loadLatestTopics` walks `parent_category_id`, so PROD's twelve subcategories under 75 (95–106, absent on PRE) and any added later are covered. Core ignores `exclude_category_ids` on `/latest` (measured on PRE: the listing came back unchanged), hence the client-side filter, reading up to three pages so the lane still fills. `/latest` and category listings are unchanged. `theme_version` 1.15.0, PR #208.

**PRE reconciliation skipped by the maintainer's decision.** The read-only PROD→PRE diff was run and listed (the twelve subcategories, eleven tags, the internal tag group's name, one subcategory name); the maintainer chose to adjust PROD directly and leave PRE as it is. PRE still lacks those differences and runs core 2026.8 against PROD's 2026.12.

**Verified on PROD.** After the merge, a forced `remote_update` on theme 14 moved it to `12ee861`, with the new setting at `75|73`. Replaying the block's filter over PROD's `/latest?order=created` gives 0 documentation topics out of 8 (before: 8 of 8). Not checked in a browser: the Playwright MCP server failed to connect this session.

**Noted.** The PROD API key in `.env.local` had stopped working (`invalid_access`) and was renewed by the maintainer. A parallel `pnpm lint` hung in `ember-tsc` for over 30 minutes with no CPU use; run on its own it finished cleanly.
