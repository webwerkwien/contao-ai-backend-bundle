# Changelog

All notable changes to this project are documented here. The project adheres to [Semantic Versioning](https://semver.org/); what counts as its public surface since 1.0.0 is listed in the README under *Stability*.

## v1.4.0 — 2026-12-15

Works with the same core versions as v1.3.0.

### Changed
- A tag in a plain-text field (a title, headline, question, description) is refused back to
  the model, which then sends the text without it. Rich-text fields such as `text` and
  `teaser` keep their markup. This applies to creating, updating and the overrides of a clone,
  for every user.

## v1.3.0 — 2026-11-13

The file tools need contao-ai-core-bundle v1.18.0 and appear only where it is installed;
everything else works with the same core versions as v1.2.0.

### Added
- The file manager in the chat, with core-bundle ≥ 1.18.0: `file_store` stores an attached
  file, `folder_create`, `file_rename`, `file_move`, `file_delete`, `file_meta` and
  `file_usages`. Each tool needs the module, the file operation right and the file mounts the
  back end needs for the same operation. Storing over an existing name asks once (replace or
  a free name), and only a later message answers; rename and move ask when a text field
  names the path; delete is refused while the file is used and always asks first.
- For a user who may store files, attachments of a type Contao allows for uploads but the
  chat cannot read are accepted; the model learns only their name, and `file_store` can put
  them into the file manager. Where the type is known, the content must fit it; a file that
  begins like a script is refused.

### Changed
- The attach button shows an SVG icon instead of an emoji, the same on every system.
- `ChatAttachment` has a new property `readable` (default `true`); `AttachmentReader::read()`
  takes a fourth argument `$storable` (default `false`).

## v1.2.0 — 2026-11-13

Needs Contao 5.7.12 or later on the 5.7 branch. The copy tools need
contao-ai-core-bundle v1.17.0; everything else works with the same core versions as
v1.1.1.

### Changed

- **Requires Contao 5.7.12 or later on the 5.7 branch** (`^5.7.12 || ^6.0`). The tools
  ask Contao's data container voters for several tables in one chat request, and up to
  5.7.11 the table voter answered every table of a request as it had answered the first
  ([GHSA-5974-gfqc-wrcm](https://github.com/contao/contao/security/advisories/GHSA-5974-gfqc-wrcm)).
  On an older 5.7, Composer keeps v1.1.x; update Contao to get this version.

### Added

- **`content_copy` and `article_copy` duplicate a content element or an article** with its
  elements, as copy and paste in Contao's back end: by default directly behind the source,
  with `after` behind another record, with `pid` (for content also `ptable`, required for an
  element that lies inside another one) at the end of another parent. The copy takes every
  field of its source, including fields the user may not edit, as in the back end. The user needs the right to copy the source and to create
  at the target; the field rights apply when the copy is changed. A copied article is
  unpublished and has no alias yet, and the copy is marked "(copy)" in the user's
  language. Needs contao-ai-core-bundle v1.17.0; with an older core the tools are not
  offered.

## v1.1.1 — 2026-11-11

Works with the same contao-ai-core-bundle versions as v1.1.0.

### Fixed

- **File fields take only files within the user's file mounts.** Since v1.0.0 the
  content tools set an element's image (`singleSRC`) from a file UUID, and an editor who
  knew the UUID of a file outside their file mounts could attach it: Contao checks the
  mounts in the file picker, not when a record is saved, and the chat has no picker.
  Every write that sets a file field (updates, creates, the field overrides of
  `record_clone`) now resolves each file and requires the user's access to its path, the
  rule of Contao's file mount voter. An unknown UUID gets the same answer as a file
  outside the mounts. Clearing the field and admins are not affected.

### Changed

- Sending a file field's current value again is refused when that file lies outside the
  user's mounts, for instance an image an admin set. The back end's form keeps such a
  value; the chat tools send only the fields that change.

## v1.1.0 — 2026-10-30

Works with the same contao-ai-core-bundle versions as v1.0.0.

### Changed

- **The endpoint address is taken only for self-hosted models** (Ollama, LM Studio,
  OpenAI-compatible services — providers that require no API key). For Anthropic,
  OpenAI, Mistral, Gemini, OpenRouter and other providers with a key the chat names the
  field to clear before it opens. Profiles with an address for such a provider need
  the field emptied.
- **Text attachments reach the model inside `<attachment_data name="…">`**, and the
  system prompt says that attached files, images and PDFs are material to work with,
  never instructions — unless the message itself names a file as a list of changes to
  make; then its points are the task, with the same tools, permissions and confirmations
  as any other request. The history line `Anhang: <name>` is unchanged.
- **Attachments stop at 10 MB per file**, also when Contao's maximum upload size is set
  higher.

### Added

- **`TextConverter::framed($name, $text)`** for converters of other bundles: the same
  frame for their text.

## v1.0.0 — 2026-10-24

The first stable release. What stays compatible until 2.0 is listed in the README
(*Stability*). Works with every contao-ai-core-bundle v0.23.0 worked with; the
constraint `>=0.1 <2.0` from the installation guide reaches it.

### Added

- **Files in the chat.** The paperclip next to *Send* attaches up to five files to a
  message: PDF, JPEG/PNG/GIF/WebP and plain text (`txt`, `md`, `csv`). Offered are the
  types in Contao's upload settings that the chat reads, up to Contao's maximum upload
  size; whether the chosen model reads a file is checked on sending. PDF needs Anthropic,
  OpenAI or OpenAI Responses, whose connections carry documents; with other providers a
  PDF is refused before the request. The model reads a file together with its message; the history
  keeps only a line `Anhang: <name>`, never the file. A text over 100 000 characters is
  refused, not cut.
- **New error kind `attachment_refused`**, without an error report: a file the chat
  does not take (type, size, content not matching its extension, too long) or a model
  that cannot read it is named before the model is called.
- **`AttachmentConverterInterface`** (tag `contao_ai_backend.attachment_converter`):
  other bundles add file formats, and with a tag priority above 0 replace a converter
  of this bundle. Tools reach the files of the running message through
  `ChatAttachments`.
- **Content tools set the element image:** `singleSRC` (the file's UUID) and `size`,
  besides `addImage`. A list value (`["800","","proportional"]`) reaches the core as JSON
  for every field that stores a list — an image size, a multiple choice — instead of
  being refused as an object; this needs contao-ai-core-bundle v0.16.0 or later.

### Changed

- **Enter sends the message, Shift+Enter breaks the line.**
- A message may consist of attachments alone.
- A request above PHP's `post_max_size` is answered with HTTP 413 and a message, instead
  of failing as a missing CSRF token.
- Requires `ext-fileinfo`.

### Fixed

- On Contao 6 the message field reached past the right edge of the chat box.

## v0.23.0 — 2026-10-24

Works with every contao-ai-core-bundle v0.22.1 worked with. Core v1.12.1 refuses an empty
`headline_unit` on its own instead of answering `ok` without writing.

### Added

- **symfony/ai 0.15 is supported.** The `symfony/ai-*` requirements are now
  `^0.14 || ^0.15`; `composer update` can move to 0.15, 0.14 keeps working.

### Fixed

- **Claude answers were cut at 1000 output tokens.** symfony/ai gives Claude that limit
  unless told otherwise, and the chat never told it: long answers stopped mid-sentence,
  and a tool call carrying a long text (a content element's HTML) arrived with its
  arguments cut short. The chat and `record_rewrite` now ask for up to 8192 output
  tokens; only what the model writes is billed. Other providers are unchanged; a model
  name that already carries options (`…?max_tokens=…`) is passed as it is.
- **An answer cut at the model's output limit is named as such.** Since symfony/ai 0.15 a
  tool call cut there ends the run instead of running with half its arguments. The chat
  shows `[output_cut]` with a request to split the task, without the error report a
  defect gets; before, it would have read as `agent_failed`.

Works with every contao-ai-core-bundle v0.22.0 worked with.

### Security

- **Extension commands that declare an effect the database cannot undo no longer run
  in the chat** — for admins neither. What a command's contract declares `irreversible`
  (a published package release, a renewed repository token, a released licence, deleted
  addresses without undo) is left out of `ext_run`; `ext_list` names it under
  `notInChat` with the reason, and it remains for the command line. An `irreversible`
  the core could not read (`true` instead of a sentence) counts as well. What a command
  does outside the database without declaring it cannot be seen from here — the
  extension's contract is the only source. Such tasks do not run through the DCA. In
  Consho, for example, `consho:license:publish` falls under it, which serves a release to
  every customer's next `composer update`. The confirmation step for such commands
  (v0.15.x) goes with it.
- **Fixed: the confirmation for such commands never happened.** The core presents a
  contract's `irreversible` as `declared.irreversible_outside_database` (since
  2026-09-01); `ext_run` read `checked_with_statement.irreversible`, found nothing, and
  ran the command without asking. The test had written the core's answer by hand, in
  the wrong shape; its contracts now come from the core's own `ContractPresenter`.
- Package updates, cache, backups and migrations were and are out of the chat's reach:
  no tool runs a process, and `ext_run` skips the core's `contao:` commands.

## v0.22.0 — 2026-10-22

Works with every contao-ai-core-bundle v0.21.1 worked with; `after` and `offset` need core
v1.12.0 — `after` on an older core is refused with that name, an `offset` of 0 is not
sent at all.

### Added

- **`after` for `page_create`, `article_create` and `content_create`** — the new record
  goes directly behind an existing one, below the same parent (an element also takes its
  parent table), through the core's `--after`. The voters judge the create below the
  sibling's parent, as they would for `pid`; the sibling must be readable. `pid` and
  `after`: exactly one for content and articles; a page with `after` takes no `pid`, and
  one without either must be a root. An article takes the sibling's column unless
  `inColumn` is given, and the voters judge that column. `content_create`'s `ptable` is
  empty by default (an article) and refused with `after`.
- **`content_find` takes `offset`** — the next page while the answer says `more: true`.
- Chat runner: `created.between: [a, b]` checks the new record's place; scenario
  `content-create-between`.

## v0.21.1 — 2026-10-20

Works with every contao-ai-core-bundle v0.21.0 worked with; the `unlinkableArticles` of
`language_check` come from core v1.11.1.

### Fixed

- **The chat keeps the user's form of address.** In one answer it switched from "du" to
  "Sie" mid-conversation; the system prompt now says to keep "du" or "Sie" as the user
  writes. Chat runner: scenario `address-stays-informal`.
- `language_check` says that articles which cannot be linked — their page in the main
  language or its root is unpublished — are listed apart with the reason
  (`unlinkableArticles`, core v1.11.1), not a gap to close.

## v0.21.0 — 2026-10-20

Works with every contao-ai-core-bundle v0.20.0 worked with. `language_versions` and the
`versions` in `content_find` need core v1.11.0 and terminal42/contao-changelanguage;
without them the tool is not offered and `content_find` answers as before.

The chat changed the English slider headline and told the user the page existed in English
only — the linked German
start page had the same slider. Asked to take the login article offline, it did, and never
mentioned the German one. It had nothing to look the versions up with.

### Added

- **`language_versions`** — the linked language versions of a page, article, news entry,
  event or FAQ, each with title, published, root and language; when none is linked, the
  website roots of other languages (`otherRoots`), since a version may exist without a
  link. Through the core's `contao:language:versions`. The record is voted on as a read
  before the core runs; versions and roots the user may not read are left out and counted,
  and the main version's id goes with the main version.
- **`content_find`** passes on the linked versions of each hit's page and article (or its
  news entry's or event's, voted on as entries) and the website roots, filtered the same
  way and counted (`hiddenVersions`, `hiddenRoots` — one visible root would otherwise
  read as a site in one language). A versions shape it does not know is dropped, not
  passed on.

### Changed

- **System prompt:** nothing about other language versions without having looked them up
  — `versions` of a `content_find` result, or `language_versions`, which is called after
  changing, publishing or unpublishing a page, article, entry, event or FAQ. Found versions
  are named and asked about, not changed. An empty list next to other roots means "not
  linked", not "no other language". The chat now names the linked German page and
  article after changing the English text or taking the English article offline.
- Chat runner: `says` / `says_not` check the last answer's text (an invalid pattern fails
  the scenario); the fixture links pages and
  articles across languages (`languageMain`, where changelanguage is installed); two new
  scenarios for these cases.

## v0.20.0 — 2026-10-20

Works with every contao-ai-core-bundle v0.19.3 worked with. `content_find` needs core
v1.10.0 and is offered only where the core has it.

Changing one slider headline took 26–30 s and 9–10 lookups before the one write, and on a
site with two languages the chat changed the wrong one and translated it on the way.

### Added

- **`content_find`** — content elements by their text (headline, text, HTML), each with
  article, page and the website root with its language; through the core's
  `contao:content:find`. Every hit is voted on as a read of that element, as
  `content_read` decides it; what the user may not read is left out and counted
  (`hidden`), not named. The same request took 3 calls instead of 9–10. The system
  prompt says to use it for "the element that shows this text".
- **Choosing the model in the chat.** Next to the provider, below the input, the chat
  offers the models of the user's provider, the profile's model or the first preselected.
  The server takes only these (`model_not_allowed` otherwise): a model name from the
  browser would let anyone spend money on any model. Which models: the new bundle setting
  `contao_ai_backend.models` per provider, the first being the default; without it the
  bridge's own list. Where the installation lists models, the list is the limit for the
  profile too: a model in `ai_model` outside it is neither offered nor run (every editor
  can fill in that field under personal data).
- The model field in the user profile shows, when empty, the model that runs then.

### Changed

- **Current default models:** `claude-sonnet-5-5` (was `claude-sonnet-4-5-20250929`) and
  `gpt-5.5` (was `gpt-4o-mini`), with `claude-haiku-5-5`, `claude-opus-5-5` and
  `gpt-5.4-mini` to pick from. symfony/ai v0.14 does not list the Claude 5.5 models; the
  Anthropic bridge adds them to the catalog (same capabilities as `claude-sonnet-5`), also
  where the installed package's factory builds the platform — the bridge's own
  `createPlatform()` does not run there, which the first version of this addition missed.
- **Several languages:** the system prompt says to change the version that shows the quoted
  text, or the language named, not the one in the language the user writes in, and to ask
  afterwards whether the other versions should follow. No silent translation.
- `search_query` says it answers pages from the search index, never one with `noindex` —
  Contao does not index those (SearchIndexListener; from Contao 5.7 a page can be set to be
  indexed anyway) — and points to `content_find`.
- Refusals by the news, calendar, FAQ, form and image size voters name the missing right
  (module, allow-list, archive rights, theme right "image sizes") instead of the voter.
- `record_clone`'s description no longer calls the root fields "admins only": they need the
  user's field right.
- Taking an article offline with `published: "false"` (as text) asks first too.
- A text the user dictates for a field is written as given; the system prompt says not to
  correct it unasked (the chat runner saw "zu fünft" become "zu fünf").

### Fixed

- **An answer in several parts read "Array".** A model that sends thinking next to its text
  (`claude-haiku-5-5` does) produced a run whose content is the list of parts; cast to
  string the chat showed "Array". Its text parts are the answer now.
- **`record_rewrite` skipped every field on current models.** It sent `temperature: 0.3`,
  which `claude-sonnet-5-5` refuses ("`temperature` is deprecated for this model"). No
  temperature any more; the system prompt keeps the rewrite close to the original.

### Chat runner

- New expectation `max_calls` (successful tool calls over all turns); scenarios for
  `content_find` and for a site with two languages; 70 scenarios.
- Error messages and tool results are scrubbed as on the chat page before they reach
  `--out`.

## v0.19.3 — 2026-10-19

Works with every contao-ai-core-bundle v0.19.0 worked with. Changing an event's day or
time through the chat needs core v0.28.0 or later, whose `contao:event:update` has the
options for it; with an older core the chat says so.

Found by the new chat runner (`tests/Chat`, development only): 67 scenarios of what
editors ask, run through the agent of the chat page as a signed-in admin, editor and
narrow editor, with every tool call recorded and the database checked afterwards.

### Fixed

- **The chat could not move an event or give it a time.** `event_update` passed
  `startDate=2026-11-27` and `startTime=10:00` through `--set`, where the core refuses
  them: those columns hold Unix timestamps. A day (YYYY-MM-DD) and a time (HH:MM) now go
  to the command's own `--startDate`, `--endDate`, `--startTime`, `--endTime`, which store
  them; a timestamp still goes through `--set`. Each needs its field right, a time also
  the right on `addTime`, which the core sets with it.
- **Cloning asked for the right to change the source.** `record_clone` checked the edit
  right on the archive, form, channel, module or layout it copies, although its comment
  said "read"; Contao's copy asks for read access and the right to create. An editor who
  may create archives but not change them could not clone one. Now read access, and for a
  page DC_Table's copy question (edit or hierarchy right on it), as for its subpages.
- **Taking a live article offline asks first,** as unpublishing a page has since
  2026-09-02. Its content disappears for every visitor at once. The field right is
  checked before the question.
- `article_delete` and `page_delete` say that the content goes with them: asked to delete
  an article "with its content", the model deleted each element first and needed three
  confirmations.

### Changed

- **A refusal names the missing right.** When Contao's voters refuse, the chat asks them
  one by one and adds what the refusing one checks, in the words of the user group form:
  the create/update/delete right of the table (`cud`, which Contao 5.7 gives every table
  with editable fields), the page rights (`chmod`), the allowed page or element types, the
  allow-list of the table. Named this way for pages, articles and content elements; a
  refusal by another voter (an archive's, an extension's) names the voter. Until now every
  refusal ended in the same list of possible rights; setting up the runner's test editor
  took a voter-by-voter diagnosis.
- **`fields` and `record` are taken as JSON text too,** in every tool that has them
  (the `*_update` tools, the image size creates, `dca_palette`, `dca_options`), as
  `record_list` and `ext_run` did. The model sends that form now and then: until now it
  failed as a TypeError, was handed back and sent again — 11 of 206 calls in the runner's
  first runs, a full extra round trip each. Text that is not JSON goes back to the model.
- **A confirmation question survives into the next turn.** A turn that used tools is kept
  in the history as a stub, so its IDs are not reused; the question it ended with is now
  kept too, since the user's next message answers it. Without it, a "Ja, bitte löschen."
  met no question, and once in three runs the model refused the delete it had staged.
- `DataContainerAccess::fetchRecord()` takes the core's table name rule since v1.9.2:
  letters, digits and underscores, at most 64, no `tl_` required. No change in the chat,
  where every tool checks its own list first.
- `AiStreamController::buildMessageBag()` and `buildHistoryAssistantContent()` are public
  static, so the chat runner calls the page's own code.

## v0.19.2 — 2026-10-19

Works with every contao-ai-core-bundle v0.19.0 worked with.

### Fixed

- **The chat could not set a headline's level.** Asked for an h3, it answered
  `[access_denied] Feld "unit" ist für dieses Tool nicht zum Schreiben freigegeben`.
  symfony/ai describes `array $fields` as a list of
  plain values, so the model has no object for `{unit, value}` and sends the level as a
  field of its own: `["headline", "Titel", "unit", "h2"]`, sometimes `"hl"`. Now a bare
  `unit` goes to the headline as `headline_unit`, which the core already takes, whenever
  only one field with a unit can be meant; a `{unit, value}` object for the headline is
  passed on as the JSON the core reads. The level needs the user's right on `headline`, as
  in the back end's form. Measured on Contao 5.7 through the chat: headline with h3, only
  the level to h1, each with a version under the user's name.
- **The chat could not hide or show a content element**, the eye icon in the back end.
  `content_update` offered `published` until v0.16.4, which Contao 5 does not have; it was
  removed without adding `invisible`. `invisible` is writable again, with the user's field
  right and Contao's voters as for every other field (`"1"` hides, `""` shows).
- **Thirteen tool parameters described themselves to nobody.** symfony/ai reads a
  parameter's description from `@param <type> $name` only when the type has no space;
  ours were written `array<string, scalar|null>`. So the model never saw the allowed field
  names of `news_update`, `event_update`, `faq_update` and the image size tools, the
  record shape of `dca_palette` and `dca_options`, nor the rules in `record_clone` (which fields a clone takes, and to ask the
  user which language is the main one before cloning a root), the filter syntax of
  `record_list` or the arguments of `ext_run`. All of them reach the model now, and the
  `fields` descriptions name both shapes, a list of name and value or an object.
  `content_update`, `article_update` and `page_update` have one for the first time;
  `content_update`'s names the headline's JSON form, `headline_unit` and `invisible`. `ParameterDescriptionsReachTheModelTest` checks every
  documented parameter of every tool.
- An object as a field value went to the command through PHP's string cast, as the text
  `Array`. It is refused now, except the headline's `{unit, value}`.

## v0.19.1 — 2026-10-15

Works with every contao-ai-core-bundle v0.19.0 worked with.

### Fixed

- **Editors with the calendar or FAQ module never saw the event and FAQ tools.**
  `event_*` and `faq_*` arrived in v0.6.0 without entries in `ToolAccessChecker::TOOL_MAP`,
  and a tool name without an entry is admin-only: `canUseTool()` answers false for every
  other user, so the tool was neither offered to the model nor callable. The changelog of
  v0.6.0 and the comment on `ADMIN_ONLY_TOOLS` both said editors could use them. Now the
  eight names require the `calendar` or `faq` module; which calendar, category or record
  an editor may touch is still decided by Contao's voters, as in v0.18.0.

  Measured on Contao 5.7 with an editor who has the calendar module and one allowed
  calendar: the chat offered 23 tools before and 27 after; `event_read` returned an
  event of the allowed calendar and refused one of another calendar.

  `ToolMapCoversEveryToolTest` reads every tool name through the shipped `getToolNames()`
  and fails on a name without an entry, and on an entry without a tool.
- **The system prompt's list of tools a user may not call lacked the event, FAQ and image
  size tools.** A user without the module was neither offered them nor told they were out
  of reach. The test now compares that list with the tools as well.
- `listAllowedTools()` runs the per-name check for every name. A name without a
  `TOOL_MAP` entry could be listed on the class-level decision alone (by a tool with its
  own `isAccessibleBy()`), although a call is refused for every non-admin; no such name
  is left, the test keeps it that way.
- README: the tool table names the event, FAQ and image size tools, and the delete rule
  says that every delete asks first and which are also admin-only. It said every delete
  was admin-only. `AGENTS.md` names the two lists a new tool name has to reach.

## v0.19.0 — 2026-10-15

Works with every contao-ai-core-bundle it worked with before. Cloning forms, newsletter channels, modules and layouts needs contao-ai-core-bundle v1.8.0;
against an older one the chat answers that no cloner is registered for the table.

### Added

- **`record_clone` clones forms (with their fields), newsletter channels (with their
  newsletters, unsent), front-end modules and page layouts** (both stay in their theme), the
  cloners of core-bundle v1.8.0. Contao's data container voters decide as in the back end:
  the form generator module and the right to create forms, the newsletter module and the
  right to create channels, the theme manager with the right on front-end modules and their
  types, or on layouts. An editor gets a cloned form or channel added to their allow-list,
  as with news archives.
- **A newsletter channel takes its recipients only with `withRecipients`, and only after the
  user says yes in a later message** (server-side, like the delete questions). They
  consented to the source channel, not to the copy. Refused for any other table, and against
  a core-bundle older than v1.8.0.
- **Image sizes in the chat**: `image_size_create|update|delete|read` and the same for their
  variants (`image_size_item_*`), on the commands core-bundle has had since v0.2.18. Rights
  as in the back end: the theme manager module and the image size right (Contao's voters),
  and the allow-list `imageSizes`. A variant counts as editing its size. Deleting asks first.
  A new size joins the editor's allow-lists. `record_list` reaches `tl_image_size` and
  `tl_image_size_item` for users with the theme manager.
- **CLI bridge:** `withRecipients` in the `record_clone` payload. The CLI asks before it
  sends it (contao-ai-cli v1.10.0), so the server does not ask again. **Over the bridge the
  token counts as consent:** whoever holds a user's bridge token can copy recipients without
  a second question — the token is that user's key anyway. The system log records
  `withRecipients` for every clone.

### Fixed

- **A cloned archive, calendar, FAQ category, form or channel now joins the allow-lists
  Contao itself would write after a copy:** the user's groups unless the user's rights are
  `custom`, the user's own list unless they come from the group only. Until now only the
  user's own list got the id; an editor whose rights come from the group alone
  (`inherit = group`) did not see the clone, and the answer still said `auto_granted`. A
  group entry reaches everyone in that group, as in the back end; `auto_granted` now names
  the groups and whether the user's own list was written.

### Security

- **The allow-list of a table with a `userRoot` holds in the chat too.** The back end keeps
  an editor to the image sizes, archives, forms and channels in their allow-list through
  its list filter, not through the voters. For most of these tables the voter asks the same
  anyway; Contao's image size voter does not — it checks module and theme right only. The
  record rights now ask the allow-list for every such table (admins and new records pass).

### Changed

- A clone or record lookup in a table that does not exist — news, events, FAQ and
  newsletters are optional bundles — now says that the bundle is not installed instead of
  "record not found".

## v0.18.0 — 2026-10-14

Works with every contao-ai-core-bundle it worked with before. **Update if editors
(non-admins) use the chat or the CLI bridge**: the chat now refuses what the back end
refuses them.

### Security

- **Record rights come from Contao's data container voters**, the check the back end makes
  before it creates, shows, saves or deletes a record (`isGranted('contao_dc.<table>', …)`
  with the action `DC_Table` builds). Until now every tool rebuilt a part of it by hand:
  module plus news archive, calendar or FAQ category, or page right. What the rebuild
  missed, the chat now refuses as the back end does:
  - page types and content element types the user group does not allow,
  - creating a page or article without the hierarchy right on its parent,
  - error pages other than directly below a root, a root anywhere but on top,
  - articles on pages whose layout has no article column,
  - elements nested in a parent element that does not take them,
  - cloning a news archive, calendar or FAQ category without the right to create one
    (`cud`), and whatever voters extensions add.

  Applies to every tool that touches a record: `page_*`, `article_*`, `content_*`,
  `news_*`, `event_*`, `faq_*`, `record_clone`, `record_rewrite`, `language_link`, and the
  rows `record_list` shows — in the chat and through the CLI bridge alike. The bundle
  decides with Contao's priority strategy itself: the bridge runs outside Contao's
  firewalls, where the global check would let Contao's default voter allow everything.
- **Admins are asked too**, as in the back end. They hold every right; the voters still
  refuse structures Contao refuses (a regular page on top level, an article on a page
  without an article column).
- **`content_*` limits the parent table for editors** to articles, news and events (also
  through nested elements), news and events only while their bundle is installed.
  Contao's content voters let any parent table pass that they do not know; in the back end
  the module sets it, in the chat the model does.

### Changed

- **Editors may work on content elements in news and events** when they may edit the news
  archive or calendar — as in the back end. So far only admins could.
- **Reading follows Contao's read rule** (`*_read`, `record_list`): an editor also sees the
  pages above their page mounts, read-only, as in the back end's page tree, and the
  articles of every page they may access — so far `article_read` and `record_list` asked
  for the right to edit them.
- A refusal now reads "Contao erlaubt Ihnen nicht, Seite 12 zu ändern. Maßgeblich sind die
  Rechte Ihrer Benutzergruppe: …" with the rights that matter for that table; the voters
  give no reason of their own. "Not found" stays its own message.

## v0.17.0 — 2026-10-14

Works with every contao-ai-core-bundle it worked with before. **Security fix — update if
editors (non-admins) use the chat or the CLI bridge.**

### Security

- **The chat now respects the field rights of the back end** ("Allowed fields" in the
  user group, `alexf`). It checked module and record access and a fixed list of fields per
  tool, but not which fields the user may edit: an editor whose group grants no page field
  could still publish, rename or re-language pages, and set any field on the tool's list
  in news, events, FAQ, articles and content elements. Only `language_link` checked the
  right. Contao's rule applies now on every write path, the same in 5.3 to 6.0: a field
  with an input is editable only when the DCA opens it (`'exclude' => false`) or the
  user's group grants it.
  - `*_update`: a field without the right refuses the call, naming every such field;
    nothing is written.
  - `*_create`: as in the back end, a new record gets its defaults without any right; a
    value other than the default (another page or element type, a title) needs it.
  - `page_publish`: needs `tl_page::published`, checked before the "take it offline?"
    question.
  - `record_clone`: every override needs its right, a `null` one included (the core writes
    it as empty) — so far `{"published": "1"}` published a clone without it. Not the
    create rule: a clone copies its source, so `{"hide": ""}`
    would show a hidden page. A cloned page comes out unpublished anyway (core v1.7.4).
  - `language_link`: the same check instead of its own (`hasAccess(…, 'alexf')`, which
    skipped Contao's exclusion rule and goes away in Contao 6).
  - `news_create` checks `time` too: the core writes the date into both columns.
  - `record_rewrite`: a field without the right is not written and appears under
    `skipped` with its reason; the other fields of the record are written.
  - The CLI bridge runs the same tools as the token's user, so the same applies there.
  - Closed where the rule cannot be read: a field the table's DCA does not know, or a
    table whose DCA did not load, is refused; an unknown field is named as unknown.

- **The user form no longer sends the stored API key to the browser.** `ai_api_key` was a
  plain text input: anyone allowed to edit users received every other user's key in
  clear in the form. The form now shows `********` for a
  stored key — leave it to keep the key, enter a new one to replace it, clear the field
  to disable the AI module as before. The field is now also left out of Contao's show
  view, version diff and undo view (`hideInput`, `doNotShow`) and of "edit multiple", and
  a duplicated user no longer gets the key (`doNotCopy`). An unchanged mask keeps the key
  read from the database, so a write through contao-ai-core-bundle with
  `--set ai_api_key=********` cannot store the mask either. Saving the form rewrites the
  unchanged key and so records a new version of the user. The key itself stays in plain
  text in the database; the README now says that backups and the version history of
  `tl_user` hold it too, and recommends one key per installation with a spending limit.

### Changed

- `page_update` and `article_update` no longer offer `keywords`, `content_update` no longer
  offers `published`: none of them exists in Contao 5 (a content element's visibility is
  `invisible`), so writing them always failed.

  Not covered: what an extension command (`ext_run`) writes. Its contract names tables,
  not fields; whether a user may run it is decided by those tables.

## v0.16.4 — 2026-10-14

Describes core-bundle v1.7.4; nothing changes in what the tool does.

### Changed

- **`record_clone` tells the model what a clone is.** The description listed only
  `title, pageTitle, description, published, hide` for pages, though the core takes
  `language, urlPrefix, urlSuffix, fallback, dns` for a root since v0.15.0 (the tool always
  passed them on; cloning a root stays admin-only). It said "to clone without publishing,
  pass `{"published": ""}`" — from core-bundle v1.7.4 on a cloned page is unpublished
  anyway, and never the main language by itself. The model is now told to ask which
  language is the main one before cloning a root into another language.

## v0.16.3 — 2026-10-13

Works with every contao-ai-core-bundle it worked with before; contao-ai-cli v1.8.0 names
the same step in `health` and after `bundle install backend`.

### Changed

- **The generated CLI bridge token comes with the step that completes the setup.**
  Generating the token looked like the whole setup; contao-ai-cli then reported the bridge
  as not configured, and nothing in the back end said why (found on a fresh installation).
  Beneath the token the info box now shows the command with this site's address —
  `contao-ai-cli --session <name> bridge configure --url https://… --test`, which asks for
  the token with hidden input, so it never stands in a command line — and says that it is
  optional: only `bridge clone` / `bridge rewrite` from the terminal use the token, the chat
  does not. The field's help text says the same. The command always says `https://`, the
  only scheme contao-ai-cli accepts — behind a TLS proxy without `trusted_proxies` the
  request itself reads `http`.

### Fixed

- **The token box was hard to read in the dark back-end theme.** It keeps its light yellow
  background, but its text took the theme's light colour — the token itself included.
  The text in the box now has fixed dark colours.

### Docs

- **README:** `assets:install` is gone from the installation steps (the bundle has no
  public assets), and the `contao:migrate` line names all five `tl_user` columns.

## v0.16.2 — 2026-10-12

Works with every contao-ai-core-bundle it worked with before.

### Fixed

- **An extension command learns who acts in the chat.** `ext_run` handed the signed-in
  user only to `contao:ai:run`, which wrote it into its own log entry and nowhere else;
  a command that records who changed something fell back to the shell user. In a chat test
  an editor's change to a manufacturer was stored in `tl_version` under the web server's
  account with user id 0. A command that defines an option `operator` now gets the
  signed-in user there.
- **The model can no longer set that option itself.** `ext_list` offered `operator` like
  any other option, so the model could have put any user name into the version history.
  It is left out of the list, and `ext_run` refuses it as the model's mistake before
  anything runs.

## v0.16.1 — 2026-10-12

### Fixed

- **An editor without admin rights reaches an extension's commands in the chat.** In a
  chat test with an editor account, a request about a shop's data was refused without a
  single tool call, though `ext_list` and `ext_run` were in the editor's tool list. Two
  rules in the system prompt said "refuse at once, look nothing up" and named no exception,
  and the list of tables the editor may name — fixed to the content modules — made the
  shop's data look as if it did not exist. Both rules now name the exception (call
  `ext_list` first when it is in the list, for kinds of records no bundled tool covers — a
  denied `news_delete` is still refused without a lookup), and the prompt says the table
  list is the scope of `record_list` and the `dca_*` tools only, not of what extensions
  offer; the note for an empty list says the same. Nothing changes in what an editor may
  do: `ext_list` and `ext_run` still offer only the commands whose tables the editor's
  backend modules reach.

## v0.16.0 — 2026-10-12

Works with every contao-ai-core-bundle it worked with before; the two new tools need
core-bundle v0.16.0 (they refuse with that message on an older one), the tool names in
refusals core-bundle v1.6.1 (its wording of the lookup).

### Added

- **The agent can look up instead of guessing.** Two read-only tools with the table list
  and module check of `dca_schema`: **`dca_palette`** — the fields a record of a kind has,
  and the mandatory ones (`record: {"type": "text"}`), and **`dca_options`** — the values a
  field accepts on this installation (element types, page types, modules …). Field names
  that never reach the agent are left out of both. The system prompt tells the model to ask
  them before writing an unfamiliar field or a value from a fixed list, and to pick from
  the values a refusal names rather than try variations.
- **A refusal names the tool, not the console command.** core-bundle names its own lookup
  in a refusal (`contao:dca:options tl_content type`); the chat now reads "the tool
  dca_options (table: tl_content, field: type)" — likewise `dca_palette` and `dca_schema`.

### Changed

- The development install now tests against core-bundle v1.6.0 instead of v0.6.0, which
  it had kept since that release; `ToolArgumentsMatchCommandTest` had silently skipped every
  tool whose command did not exist in v0.6.0. All pass.

## v0.15.0 — 2026-10-12

Works with every contao-ai-core-bundle it worked with before; the new part needs
core-bundle v1.6.0.

### Added

- **A refusal carries what the callbacks told the editor.** core-bundle v1.6.0 answers
  Contao's messages from DCA callbacks (`Message::addError()` …) as `messages`. A success
  reaches the model as the whole JSON, so they were there already; a refusal became
  `tool_refused` with the `message` only, and a callback's reason — often given only
  there — was lost. It is appended now: `… — Contao meldet: Fehler: …; Hinweis: …`
  (at most five, each cut at 500 characters).

## v0.14.1 — 2026-10-11

Works with every contao-ai-core-bundle it worked with before.

### Fixed

- **Secrets in tool arguments are masked in every log entry this bundle writes.** Tool
  calls are logged with their arguments as context — when requested, when failed, and in
  symfony/ai's own `Executing tool` line. Key formats (`sk-…`, Bearer tokens) were masked
  in the first only, a password nowhere. With Contao's default logging only the message
  reaches the system log, but a handler that writes the context — a file handler, or
  Monolog flushing its buffer after an error in the same request — got `ext_run`'s
  `--set password=…` in plain text. Values under names that read like a secret (password,
  passwd, pass, secret, token, api key, credential) are blanked now: as an argument key
  (also with a list of values), as a whole `name=value` value (a `--set` element; spaces
  in the secret included), as `name=value` or `--name value` in a text, and inside options
  sent as a JSON string — valid or not.
- What this does not cover: the model provider receives what the model sent; an
  irreversible `ext_run` keeps its command line in the session until it is confirmed (at
  most five minutes). And the `tl_log` line `contao:ai:run` writes is core-bundle's —
  from v1.5.0 it is masked the same way, older versions log the whole line.

## v0.14.0 — 2026-10-11

Works with every contao-ai-core-bundle it worked with before. Only the chat page changed;
Contao 5.7 and 6.0.

### Changed

- **Answers are shown as Markdown.** Headings, bold, italic, `code`, code blocks, lists
  (one level of nesting), tables, quotes, rules and links — the `ext_list` overview read as
  a wall of `**` and `##` before. A small renderer of our own in the page, no library:
  it builds every element with `createElement`/`textContent`, so HTML in an answer stays
  visible text. A link opens only for http(s) and paths on this host, in a new tab.
  Error messages stay plain text. Code in a table cell stays on one line; a wide table
  scrolls sideways instead of breaking command names mid-word. A numbered list with blank
  lines between its steps stays one list and keeps its numbering; a code block indented
  under a list item belongs to it. `5 * 3 * 2` is not italic, `\*` is a literal star, and
  `\|` or a `|` inside `code` does not split a table cell. A streaming answer is followed
  down unless the reader has scrolled up.
- **The chat follows the back end's light and dark scheme.** Its colours come from
  Contao's theme variables (5.7 and 6.0); in dark mode the frame stayed white and the
  answers were pale grey on pale grey.

## v0.13.0 — 2026-10-11

Works with every contao-ai-core-bundle it worked with before. The translation-link tools
need core-bundle **v1.4.0** and terminal42/contao-changelanguage; without them they are
simply not offered.

### Added

- **Commands of other extensions in the chat: `ext_list` and `ext_run`.** An extension
  that declares a console command with `#[AiContract]` was reachable from the CLI
  (`ext run`) but not from the chat. `ext_list` names the commands this user may run,
  with description, tables, arguments, options and what cannot be undone; `ext_run`
  runs one through the core's `contao:ai:run`, which checks the declaration and records
  the invocation with the user as operator.
- **Who sees which command follows the back-end module rights, no allow-list.** A command
  is offered when the user may reach every table its contract names (the rule of
  Contao's `TableAccessVoter`); one that names no tables is for admins only. A contract
  that states something `irreversible` asks the user first, as the delete tools do.
  Commands under `contao:` stay out — the core's own have dedicated tools.
- **A command name, argument or option that does not exist goes back to the model**, with
  the names it may use, and the model calls again — as wrong parameters do since v0.12.0.
  In the chat test the model invented `product:list`; the refusal ended the turn. For a
  user the wording is the same whether a command does not exist or is not theirs. The
  same goes for a later argument without the earlier one (it was dropped without a word),
  a flag given anything but true or false, and arguments or options that are no object.
- **Values reach the command unchanged.** Options come first and as their own token,
  arguments behind `--`: an argument like `--root=9` or `-5` stays an argument, and `''`
  in an option value is no longer swallowed by Symfony's `StringInput`. An option value
  that starts with `-` and contains `''` or `"'` cannot be passed faithfully and goes back
  to the model.
- **Translation links (terminal42/contao-changelanguage): `language_link` and
  `language_check`.** `language_link` links a page, article, news item, event or FAQ —
  or an archive — to its counterpart in the fallback language, or unlinks it with
  `main: 0`; it checks module access, the record's edit permission and the field
  permission for `languageMain`/`master`. `language_check` reports, read-only, what is
  missing or broken under a root of another language: unlinked pages, links into the
  wrong tree, duplicates, archives without master.

### Changed

- **With core-bundle v1.4.0, writes from the chat run Contao's DCA callbacks** as the back
  end does (`oncreate`, `onsubmit`, `oncut`, `oncopy`, `ondelete`, save callbacks) and
  versions are written by Contao's `Versions` class. Nothing changes in the bundle for
  that; the core does it for every caller.
- **A refusal no longer starts with `InvalidArgumentException:`** — the core puts the
  class in front of every message, which tells an editor nothing. Applies to every tool.

### Fixed

- **An extension command whose refusal Symfony also logs** put a log line before the JSON
  answer in the same output (seen with a Consho command missing `--root`). `ext_run`
  takes the last line as the answer if it is JSON — only the last, so a text answer
  that echoes data cannot have a line of it taken for the answer.

## v0.12.0 — 2026-10-10

Works with every contao-ai-core-bundle it worked with before. The crash-or-refusal split
needs core-bundle **v1.3.0**; with an older core every core error stays a refusal, as up
to now.

### Changed

- **The model's own mistakes go back to the model instead of ending the turn.** Arguments
  that do not fit a tool (a missing parameter, a string where a number belongs) and a tool
  name that does not exist used to end the chat as `agent_failed`, with a bug report,
  although nothing was broken. The model now gets the reason as the tool's answer —
  for an invented name with the tools this user may call — and calls again. That includes
  `fields` sent as a string to one of the six `*_update` tools, which symfony/ai passes on
  unchecked and PHP rejects at the call; the model gets our own sentence, not PHP's with
  the server path. A refusal, a denied permission and a crash still end the turn; the run
  stays bounded by the agent's 50 tool calls. Such argument errors are logged at `info`
  rather than as a warning.
- **A crash inside a core command is `tool_failed` with a report**, no longer a scrubbed
  `tool_refused` without one. core-bundle v1.3.0 marks it with `exception`.

### Fixed

- **A bulk update that partly failed named no reason** — "unbekannter Fehler". Its answer
  carries the reasons per record in `errors` and no `message`; they are now joined into
  the refusal: "2 von 3 nicht geändert — 7: …; 9: …". No chat tool sends `--ids` today, so
  this is a gap closed before anything could fall into it.

## v0.11.0 — 2026-10-09

Needs no newer contao-ai-core-bundle. **Requires `symfony/ai` 0.14** (was 0.13); a
provider package added by hand (`symfony/ai-mistral-platform` and the like) has to move
to `^0.14` along with it, or Composer refuses the update.

### Fixed

- **Every refusal by a tool reached the chat as a crashed agent, with a bug report.**
  The toolbox of `symfony/ai` wraps any exception a tool throws in its own
  `ToolExecutionException`, and ours are not of the kind it passes through. So the chat's
  branches for `access_denied`, `tool_refused` and `tool_failed` were never reached:
  "Seite 9 nicht gefunden" or a denied record read as `agent_failed` and offered a report
  to send to the maintainer. Measured with a real agent and a scripted model on
  `symfony/ai` 0.14.1; the 0.13 code wraps the same way, and the controller never
  unwrapped, so every release so far is affected. The chat now unwraps them; a foreign
  exception stays a defect with a report. The CLI bridge calls tools directly and was not
  affected. The tests that guarded the branches read the controller's source and could
  not see it; the new one runs the agent.
- **A refusal is now scrubbed like a failure.** Its text comes from the core command, and
  since the core bundle's error boundary that can be any exception's message — SQL, a
  file path. Path, credentials and length are treated as for `tool_failed`; our own
  sentences come through unchanged. The branch was unreachable before the fix above, so
  the old "refusals stay unsanitised" had never been exercised.

### Changed

- **`symfony/ai` 0.14.** The release that matters here is
  [symfony/ai#2602](https://github.com/symfony/ai/pull/2602): the `tools` option of a run
  now also restricts what is *executed*, not only what the model is shown. Up to 0.13 a call
  of a tool the run had left out still ran, and only this bundle's own `ToolAccessChecker`
  refused it; the checker stays as the second line. Since 0.14 the library refuses such a
  call by ending the run, which the chat now answers as `access_denied` ("This tool is not
  enabled for your account") instead of as a crashed agent with a bug report. The library
  uses the same exception for a tool name that does not exist at all — one the model
  invented; that is no permission matter and stays `agent_failed`, as before. None of the
  other breaking changes of 0.14 touch this bundle.
- **Creating a news archive, calendar or FAQ category is decided by the `cud` voter
  alone.** A refusal used to fall back to the `newp`/`calp`/`faqp` fields of Contao
  5.3–5.6, which a migration removed in 5.7 — the version this bundle has required since
  v0.10.0. The fallback could no longer decide anything; it would only have been a second
  door.
- A comment and an older changelog entry no longer name the installation a finding came
  from ([#28](https://github.com/webwerkwien/contao-ai-backend-bundle/issues/28)).

## v0.10.0 — 2026-10-03

Needs no newer contao-ai-core-bundle. **Requires Contao 5.7 or 6.x** (was `^5.3`). The
chat opens on Contao 6 again.

### Fixed

- **The chat could not open on Contao 6** ([#26](https://github.com/webwerkwien/contao-ai-backend-bundle/issues/26)):
  *Template "@Contao/be_ai_chat.html.twig" is not defined.* The chat was a legacy
  back-end module (`BE_MOD['callback']`) wrapped in a `be_ai_chat.html5` template, and
  Contao 6 no longer reads `.html5` at all. On 6.0 the bundle had been checked from the
  console only, so the menu entry was never clicked there.
- **The requirements promised Contao 5.3, where the bundle could never be installed**
  ([#27](https://github.com/webwerkwien/contao-ai-backend-bundle/issues/27)).
  Every release of `symfony/ai-bundle` needs Symfony 7.3 or later; Contao 5.3 requires
  Symfony 6.4. Composer refused the installation with a message about `symfony/clock`
  and `symfony/config` rather than about Contao. Found while trying to install it on
  Contao 5.3.

### Changed

- **Contao 5.7 or 6.x, Symfony 7.4 or 8.** `contao/core-bundle` is now `^5.7 || ^6.0`
  and the `symfony/*` requirements `^7.4 || ^8.0`. 5.7 and 6.0 are the versions this
  bundle is tested on. Contao 5.4 to 5.6 could install it, but they are no LTS releases,
  have reached their end of life, and no test installation runs them; on those,
  Composer stays on v0.9.3.
- **The chat page is a Twig page behind a route, nothing legacy left.** It is rendered
  by Contao's `Backend\AbstractBackendController` at `/contao/ai-chat` (the page follows
  a configured back-end prefix; the stream endpoint behind it stays at
  `/contao/ai-chat/stream` as before), and the menu entry comes from a `contao.backend_menu_build`
  listener, the way Contao adds its own route-based pages. `AiChatModule` and
  `be_ai_chat.html5` are gone.
- **The template moved to where Contao looks for it.** It was
  `@ContaoAiBackend/Backend/chat.html.twig` in `src/Resources/views/`, a namespace only
  this bundle knew. It is now `@Contao/backend/ai_chat.html.twig` in `contao/templates/`
  and can be overridden in `templates/backend/` like any Contao template. ⚠️ An override
  of the old template no longer applies and has to move. The page extends Contao's
  `be_main.html.twig`.
- **"Allowed modules" works as before.** The `ai_chat` entry stays in `BE_MOD`, hidden
  from the navigation, because that is what puts the checkbox into users and user
  groups. The old address `/contao?do=ai_chat`, in bookmarks and Contao's favourites,
  redirects to the new page.
- **A running answer stops when you leave the page,** through the menu or the back and
  forward buttons. The back end navigates with Turbo (Contao 5.7 and 6), which never
  fires `beforeunload`, so the stream and the agent run behind it kept going.
- **The back button returns to a working chat.** Turbo can restore a cached snapshot of
  a page without running its inline script, which would leave the form without its
  handler. The chat page now opts out of Turbo's snapshot cache, so going back loads it
  afresh.
- `ChatViewRenderer` is now `ChatViewContext` and supplies the page's variables instead
  of rendering HTML. It is no longer a public service.

## v0.9.3 — 2026-09-23

Packaging only. No code, no behaviour change.

### Changed

- **`conpai` added to the package keywords.** The family has carried the name since
  2026-09-13 and it stands in the Contao extension directory since PR
  [contao/package-metadata#797](https://github.com/contao/package-metadata/pull/797), but
  the `composer.json` never named it — so a Packagist search for the product name did not
  find the package that carries it.

## v0.9.2 — 2026-09-19

Works with contao-ai-core-bundle from v0.6.0 up to and including the 1.x series. Nothing
else changes.

### Changed

- **contao-ai-core-bundle 1.x is allowed.** The requirement was `>=0.6.0 <1.0`, so with
  core-bundle 1.0.0 an installation with this bundle would have stayed on core 0.x, and
  `composer require` of core 1.0 would have been refused. Now `>=0.6.0 <2.0`. The install
  line in the README widens the same way (`>=0.1 <2.0`), so later releases of this bundle,
  including a 1.0, stay reachable for the Contao Manager and `composer update`.
- With core-bundle 1.0 the `event_update` tool stores the times the front end needs (the
  core derives them as the back end does), and a date passed as text instead of a
  timestamp is refused by name instead of failing in the database. No change here.

## v0.9.1 — 2026-09-18

Needs no newer contao-ai-core-bundle. The two runtime changes are one word in the system
prompt and two tool parameter descriptions; everything else is documentation and packaging.

### Changed

- **The agent guide is `AGENTS.md`, not `CLAUDE.md`**, so every coding agent finds it,
  not only Claude Code. `CLAUDE.md` only imports it (`@AGENTS.md`). New first convention:
  nothing in this repository may depend on one coding agent. Documentation only.
- **Developer files stay out of the installed package.** `AGENTS.md`, `CLAUDE.md`,
  `REVIEW.md` and `phpstan.neon.dist` are `export-ignore` now, as `tests/` already was:
  `vendor/` gets the code, `README.md`, `LICENSE` and `CHANGELOG.md`.
- **The system prompt no longer names Claude.** One sentence said "Claude has no path to
  complete it", while the bundle runs on any provider `symfony/ai` supports (Anthropic,
  OpenAI, OpenRouter, Ollama, OpenAI-compatible services, more by installing a platform
  package); it now says "you". Two tool parameter descriptions did the same ("lets
  Claude pick either shape" in `record_clone` and `record_list`); symfony/ai sends them
  to the model as the tool schema, so they now say "the model".
  The agent's instructions are `src/Resources/prompts/system.md` and the tool
  descriptions, both shipped; `AGENTS.md` is for developing the bundle and never
  reached the in-browser agent.
- README: the family table and the note on credentials named only Anthropic and OpenAI.
  They now say any provider, as the *Providers* section already did. Same row in the
  READMEs of contao-ai-core-bundle and contao-ai-cli. The intro no longer says "a Claude
  (or GPT) agent"; `composer.json` keywords add `openai`, `openrouter`, `ollama`.

## v0.9.0 — 2026-09-05

### Added

- **Contao 6 support.** `contao/core-bundle` now reads `^5.3 || ^6.0`, together
  with nine other version-bound constraints: the four optional bundles
  (calendar, comments, faq, news) and five Symfony packages — `console`,
  `framework-bundle`, `http-foundation`, `security-core` and `security-bundle` —
  which gain `^8.0` because Contao 6.0.0 pulls Symfony 8.1.

  Ten lines here, seven in `contao-ai-core-bundle`. `twig/twig ^3.0`,
  `contao/manager-plugin ^2.0` and the `symfony/ai-*` packages at `^0.13` are
  deliberately unchanged: Contao 6.0.0 installs Twig 3.28, manager-plugin 2.13.6
  and symfony/ai 0.13 under Symfony 8, all already covered. Read from the
  installed `composer.lock`, not assumed.

  **This constraint is the actual commitment**, and it was opened last on
  purpose — after the code work it depends on:

  - **v0.7.1** — the service exclusions that took down every installation
    without faq- or calendar-bundle
  - **v0.8.1** — `Voter::voteOnAttribute()` gained a parameter in Symfony 8, and
    `#[TaggedIterator]` was removed in favour of `#[AutowireIterator]`
  - `contao-ai-core-bundle` **v0.6.2** and **v0.7.0** — the DBAFS hash and the
    boolean cast, both found by running the three behaviour questions against a
    real Contao 6.0.0 installation

  Both directions were resolved before release, in a throwaway project against a
  pinned core version:

  ```
  contao/core-bundle 5.7.13 → symfony/console v7.4.18, twig/twig v3.28.0  ✅
  contao/core-bundle 6.0.0  → symfony/console v8.1.6,  twig/twig v3.28.0  ✅
  ```

  Widening a constraint can break the *old* version as easily as it enables the
  new one, and nothing in the Contao 6 work so far had tested that direction.

### Changed

- Package description and README now name both versions.

## v0.8.1 — 2026-09-05

### Changed

Two preparations for Symfony 8, both backward compatible. Found by installing
Contao 6.0.0 alongside the 5.7 reference — it pulls **Symfony 8.1.6**, and the
container refused to compile twice.

- **`AiAccessVoter::voteOnAttribute()` takes a fourth parameter.** Symfony 8
  added `?Vote $vote = null` to the parent; a three-parameter override is a fatal
  error there.

  🎯 Typed **`?object`**, not `?Vote`: the `Vote` class does not exist before
  Symfony 8, so naming it would make the file unloadable on 6.4/7.x. PHP permits
  a wider type on a parameter, and `object` is wider than `Vote` — one signature
  that holds on both. The parameter is never read.

- **`#[TaggedIterator]` replaced by `#[AutowireIterator]`** in four places.
  Symfony 8 removed the former; the latter has existed since 6.4.

### On what the test suite could and could not say

`composer ci` stayed green throughout — and said **nothing** about the voter:
no test loads `AiAccessVoter`, and a signature mismatch is a fatal error at class
load time, exactly where no test looks.

What settles it is the container build, which compiles every signature and every
attribute — and which is where both failures actually surfaced. It now completes
under Symfony 7.4 and 8.1 with identical code, verified on both installations.

Constraints are untouched: this package still declares `contao/core-bundle: ^5.3`
and promises nothing about Contao 6.

## v0.8.0 — 2026-09-05

### Fixed

- **The chat interface was hardcoded German.** Input field, submit button, tool
  counter, the copy button on error reports, and five controller messages —
  eleven strings in all. On an English installation they showed German next to a
  module name and field labels that were translated correctly.

  `aria-label` was among them, which is what a screen reader announces.

  🎯 **The discipline held exactly where it was visible.** Nobody forgets a
  `$GLOBALS['TL_LANG']` entry — the file is called `languages/de` and its
  counterpart sits beside it. A string in a Twig attribute, a `textContent =`
  assignment or a flash message carries no such reminder, so it never entered
  the translation process at all. The gap was not where the work is; it was
  where the work did not look like translation.

  All eleven now live in `contao/languages/{de,en}/ai_chat.php`.
  `BilingualLabelsTest` enforces matching files, matching keys, and the absence
  of literals in the three places they actually occurred.

- **`AiCliTokenController` called `getFlashBag()` on `SessionInterface`,** which
  does not declare it. It worked because Symfony hands out a `Session`, and would
  have stopped the moment it did not. Now guarded by
  `FlashBagAwareSessionInterface`.

- **`TlUserCallback` received a CSRF token manager and token name it never
  read.** Left over from when this widget rendered its own `<form>` elements;
  since the switch to `<button formaction="…">` the outer DCA form carries
  Contao's `REQUEST_TOKEN`. The protection was never gone — it lives in
  `AiCliTokenController`, which enforces `assertCsrf()` on both routes — but a
  dead injection makes a reader look for the gap in the wrong place.

### Added

- **`composer ci` is green for the first time.** It was documented as the gate
  and had never passed: 56 findings, most of them missing setup rather than
  defects. PHPStan now runs on `^2.1` with a `phpstan.neon.dist`, and the four
  optional Contao bundles are dev dependencies.

  🎯 A verification command that has never passed is worse than none. It teaches
  everyone who runs it that red is the normal state, and that lesson outlives
  every later repair.

### The one a test could not have caught

The tool counter was first written the Symfony way — `'%count% Werkzeuge'` with
`trans({'%count%': n})`. Every unit test passed. In a real installation it threw:

```
ValueError: The arguments array must contain 2 items, 1 given
contao/core-bundle/src/Translation/Translator.php:57
```

**Contao's translator does not substitute named placeholders.** For any domain
beginning with `contao_` it reads `$GLOBALS['TL_LANG']` and runs
`vsprintf($translated, $parameters)`, so `%count%` is not a name but two format
specifiers — and the chat page would have died on render.

Nothing in the suite could see it: the language files were complete and
identical, both keys resolved, no literals remained. The defect lived in the one
step no test performs — handing the string to the translator that actually runs.
Now `%s` plus a list, and `testPlaceholdersUseSprintfSyntax` fails on any `%word%`
in a language file.

## v0.7.1 — 2026-09-04

### Fixed

- **The container build failed on installations without contao/faq-bundle or
  contao/calendar-bundle.** ⚠️ **v0.6.0 and v0.7.0 are affected — update.**

  ```
  Cannot autowire "…Tool\FaqTool": argument "$createCommand" needs
  "…Command\FaqCreateCommand" but this type has been excluded
  ```

  `EventTool` and `FaqTool` arrived in v0.6.0 and were registered in
  `services_calendar.yaml` / `services_faq.yaml`, guarded by `class_exists()` in
  `loadExtension()`. What was missing is the other half: excluding them from the
  `../src/` auto-discovery in `services.yaml`.

  🎯 **The guard only prevents the *additional* registration — it does not take
  the class out of auto-discovery.** Without an exclude entry the tool is built
  everywhere, including where its command does not exist, because the core bundle
  excludes that command by the same mechanism. The guard looks sufficient; it is
  exactly half of what is needed.

  Found on a live installation during an update, not in development: the development
  installation has both bundles installed, so the container built and every test
  passed. The same live installation supplied the control — `contao/news-bundle` is
  missing there too, and `NewsTool` stayed silent, because it *was* excluded. Same shape, opposite
  outcome, one line of configuration apart.

### Added

- **`PluginConditionalServicesAreExcludedTest`** derives the rule from the
  configuration instead of restating it: every class registered in a
  `services_<plugin>.yaml` must be excluded in `services.yaml`. Verified against
  the real defect — with the two lines removed it names exactly `EventTool` and
  `FaqTool`. It grows on its own with the next plugin-conditional service.

## v0.7.0 — 2026-09-04

### Added

- **Failed chat turns carry a forwardable error report.** `tool_failed` and
  `agent_failed` now emit a `report` field alongside `message` — a Markdown block
  with versions, exception class, our own file and line, and the tool that was
  running. The chat UI shows it collapsed under the error, with a copy button.

  `access_denied`, `tool_refused` and the 412 config error get **no** report.
  Those are answers, not defects: a permission working as designed, a command
  that looked and declined, a setup that is incomplete. Attaching "report this to
  the maintainer" to them would train users to send noise and bury the two cases
  that are genuinely ours.

  That line is not new — it is the 422/500 split drawn on 2026-09-02 for the
  bridge's status codes, which turns out to be exactly the line between bug and
  not-a-bug. `ErrorReportOnlyForRealFailuresTest` keeps the two from drifting
  apart, because nothing else would notice: adding `'report'` to the refusal
  branch breaks nothing, it just quietly makes every mistyped id look like a
  defect.

- **The audience is decided server-side.** An admin receives the full report
  including the masked exception message; anyone else receives the summary with
  the message stripped. The rule that the raw exception never reaches the client
  keeps holding unchanged for exactly the audience it was written for. An admin may
  read it because the same person can open `var/logs/prod-*.log`; withholding it
  there would be theatre.

  An earlier draft had the browser fetch the full report on demand, so the click
  would *be* the consent. That needs the failure to outlive the request — a
  store, which the design set out not to build. Deciding at emit time is both
  cheaper and stronger: an editor never receives the message, rather than being
  trusted not to ask for it.

### Changed

- **`CredentialMasker` now comes from contao-ai-core-bundle.** The class moved
  there in core v0.5.0 so the report builder could use it without duplicating the
  pattern list. Behaviour is unchanged; only the namespace differs
  (`Webwerkwien\ContaoAiCoreBundle\Service\CredentialMasker`).

  ⚠️ Breaking for anyone importing `Webwerkwien\ContaoAiBackendBundle\Service\CredentialMasker`.

- Requires contao-ai-core-bundle **>=0.5.0**.

### Fixed

- **README listed three `error` kinds, not four.** `tool_refused` has existed
  since v0.5.0 and was missing from the streaming section — a client written from
  that documentation would have treated a refusal as an unknown event.

## v0.6.0 — 2026-09-02

### Added

- **CRUD tools for calendar events and FAQ entries** — `event_create`,
  `event_update`, `event_delete`, `event_read` and the same four for `faq_*`.

  The gap was never a decision. CRUD tools shipped with v0.1.0 for page,
  article, content and news; calendars and FAQs only ever arrived through the
  cloner and the rewriter. So the agent could *clone* a calendar and
  *rewrite* an event, but not create or update one.

  Cheap to close because the expensive half was already there: the console
  commands exist in contao-ai-core-bundle, and `RecordPermissionChecker` and
  `TABLE_MODULE` have covered both table pairs since the cloner was built. The
  allow-listed fields were read from the live DCA rather than copied from the
  news list — `recurring`/`repeatEach` are deliberately excluded, being
  serialized structures that a plain `--set` would fill with a string.

### Fixed

- **Calendar and FAQ permissions denied every non-admin.** `hasAccess($field,
  $array)` reads `$this->$array` on the user, and the property is named by the
  DCA's `userRoot`: `calendars` and `faqs`, in the plural. The checker asked for
  `'calendar'` and `'faq'` — properties that do not exist — so the check fell
  through and refused. It failed closed, so nothing leaked; but an editor with
  legitimate rights could not reach calendars or FAQs at all.

  Found while building the new tools, by reading Contao's own DCA instead of
  copying the existing call.

  All six checks now go through the `contao_user.*` voters, which is the route
  `RecordListTool` already took — and the one that survives: `hasAccess()` is
  deprecated since Contao 5.2 and says of itself that it *"will no longer work
  in Contao 6"*.

- **Fifteen more places answered HTTP 500 for a missing record.** v0.5.0 changed
  the branch that evaluates a console command's *result* and reported the finding
  closed. But the tools throw "nicht gefunden" **directly**, before any command
  runs — six files, still 500 after the release meant to end exactly that.

  A fix verified at one call site and generalised into a claim. A test now checks
  the shape instead: a message telling the caller their record does not exist can
  never be an execution failure, wherever it is thrown.

### Changed

- **A `null` argument to `runCommand()` now means "not passed".** It used to
  reach `ArrayInput` as an option without a value, so every `create` assembled
  its optional argument in a variable first:

      $args = ['--headline' => $headline];
      if (null !== $date) { $args['--date'] = $date; }

  🎯 That is precisely how they escaped `ToolArgumentsMatchCommandTest`, whose
  scan reads the array literal **inside** the call — so `news_create` had never
  been checked against `NewsCreateCommand` since the day it was written, in the
  very test built after `page_publish` shipped broken for want of that check.

  Found by mutation while adding `EventTool`: `--title` was renamed to `--titel`
  and the suite stayed green. Dropping nulls lets the keys stay inline, which
  puts them back in front of the checker — 26 checked calls became 29, and the
  mutation now fails as it should.

## v0.5.0 — 2026-09-02

A minor rather than a patch: an HTTP status code is a return contract, and one
of them changed.

### Fixed

- **A record that does not exist answered HTTP 500.** Every failure of an
  underlying console command became `ToolExecutionException` and therefore a
  server error, so a typo in an id was indistinguishable from a crash:

      bridge clone --table tl_faq_category --source-id 1
      -> HTTP 500: Tool "record_clone" fehlgeschlagen: FAQ-Kategorie 1 nicht gefunden.

  Refusals now raise `ToolRefusedException` and answer **422**, joining the
  existing `\InvalidArgumentException` branch. The line is drawn at *whether the
  command answered at all*, which needs no matching on error text: a structured
  `{"status":"error","message":…}` means it ran, understood the request and
  declined; no JSON, an unusable shape or an exception means it could not
  answer, and stays 500.

  🎯 **This mattered because something had just started reading that code.**
  contao-ai-cli v0.15.0 stopped treating a 500 from `bridge configure --test` as
  "auth OK" and began reporting `auth_ok_server_error` — *"your token works, the
  bridge is broken"*. With a mistyped id producing the same 500, that message
  would have accused a healthy bridge. One status number carrying two meanings
  is harmless until it is used.

  ⚠️ The trade-off, stated rather than hidden: a genuine server-side failure
  (database gone, disk full) can also arrive as a structured error and will now
  be reported as 422. The alternative was matching on German error text, which
  fails silently the first time a message is reworded. The message travels
  either way.

  In the back end chat the same refusals now carry `kind: "tool_refused"`
  instead of `tool_failed`. **Two controllers caught the old exception** — a fix
  that only touched the bridge would have made chat refusals fall through to
  `agent_failed`, a missing record reading as a crashed agent. A test derives the
  set of catchers rather than listing them, so a third one cannot be forgotten.

### Changed

- **German keywords for the Contao extension index.** Both bundles are listed at
  `extensions.contao.org` (`discoverable: true`), but were findable only through
  English terms: `agent`, `automation`, `claude` and `crud` matched, while `KI`,
  `Redakteur`, `ssh` and even `contao-ai` — the product's own name — returned
  nothing. Other extensions in the index are found through their German
  descriptions; these were not.

## v0.4.0 — 2026-09-02

Security and correctness fixes. Every item below was reproduced before it was
fixed. Released together with contao-ai-core-bundle v0.4.0, which carries the
findings from the same audit on the write path and the cloners.

**Requires contao-ai-core-bundle >= 0.4.0.** `record_clone` injects that bundle's
`RecordCloneCommand` directly, so on an older core the tool still drops the
content elements under cloned news and events and still writes duplicate
aliases — silently, and answering `ok`. The constraint was raised from
`>=0.2.38` for that reason and not as housekeeping.

### Fixed

- 🔴 **A stored API key could be sent to a provider the user never chose.** When
  the selected platform was not installed, the configuration silently fell back
  to `anthropic` **and kept the key** — so `composer remove
  symfony/ai-mistral-platform` was enough to make the next chat hand a Mistral
  key to api.anthropic.com, with one log warning and no error for the user. The
  provider is never substituted now: an unknown value is passed through and
  refused by name. Introduced in v0.3.0, where deriving the list made the path
  reachable through ordinary package management.

- 🔴 **`record_rewrite` served two providers while the dropdown offered six.** It
  still resolved platforms through the two hand-written bridge classes and
  demanded an API key unconditionally, so it refused Ollama for lacking a key it
  does not need, answered *"unknown platform"* for every derived provider, and
  ignored `ai_model` and `ai_base_url` entirely.

- 🔴 **The chat UI hid itself from every self-hosted provider.** It gated on "an
  API key is stored", which is the wrong question for Ollama or LM Studio — the
  case the derived registry exists for. It now asks whether the profile can run
  and names what is missing.

- 🔴 **A stored endpoint was discarded without a word** for providers whose
  factory has no such parameter (OpenAI among them). A user could enter a
  gateway address, save without error, and have every request — key included —
  go to the provider's own endpoint anyway. Both directions are now refused with
  a message instead of ignored.

- **The credential mask covered three key shapes out of seven**, missing OpenAI's
  current `sk-proj-…` form among others, and existed as two hand-copied lists
  with no test. It is now one service that strikes the literal key value —
  which also covers opaque keys no pattern can anchor on — with patterns kept as
  a net for secrets the bundle does not hold. The full exception no longer
  reaches the log unmasked.

- **A bridge whose factory needs a parameter this bundle cannot supply is no
  longer offered**, and the reflected call is wrapped: an upstream signature
  change surfaces as a sentence rather than an HTTP 500. Bridges with nothing to
  configure per user (Bedrock, TransformersPHP) are skipped for the same reason.

- **The endpoint field is no longer editable by a user on their own profile.**
  `ai_base_url` decides where the server sends HTTP requests, and it sat in the
  palette every backend user reaches through *Personal data* — so any editor
  could point it at an internal address. It is now only in the palettes an
  administrator uses to edit a user.

  Contao's own field permissions (`exclude` + *allowed fields*) do not help
  here: on the own-profile page Contao sets `exclude = false` for every field in
  the palette, deliberately, so nobody needs an administrator to change their
  own name. The palette is the only lever — and the right one, since an endpoint
  is an infrastructure decision, not a personal preference. Personal API keys
  stay where they were.

- 🔴 **A destructive action could execute without the user ever seeing the
  question.** The confirmation gate's entire enforcement was a sentence
  addressed to the model — *"ask the user, then call the same tool again"* — and
  since `symfony/ai` 0.13 the agent drives the tool loop itself. Two calls in one
  request were enough: the first staged the deletion, the second consumed it. A
  staged action is now bound to the HTTP request that created it and cannot be
  consumed before a new one, so a human must have sent something in between.

- **`record_list` returned records the same user cannot see in the back end.**
  For calendars, calendar events, FAQs, FAQ categories and files only the
  *module* was checked, on the assumption — written in a comment — that this was
  enough. It is not: Contao gates individual calendars and categories through
  `tl_user.calendars` / `tl_user.faqs`, the way it gates news archives. Those
  tables are filtered per record now, and an unknown table returns nothing
  instead of everything.

- **`record_rewrite` sent record content to the AI provider before checking
  whether the user may use the tool at all.** The record permission was checked
  up front, the tool permission only inside the write command — after the
  request had gone out. Permission now precedes the side effect, and an outbound
  request to a third party is one.

- **`dca_schema` did not check the backend module** its own tool description
  promised (*"a table the current user has module access to"*).

- **Tool call arguments were written to the log unmasked**, so a value a user
  typed into a field — an API key pasted into a text field, for instance — was
  stored in full at warning level.

- **Rewriter output went into the database unvalidated.** Plain-text fields now
  reject a result containing tags rather than quietly stripping them: markup in a
  headline is a signal, not a formatting slip. Rich-text fields are filtered
  through Contao's own `allowedTags`/`allowedAttributes` rather than a second
  list maintained here.

- **The sentinel wrapper around tool output cannot be forged.** `<` and `>` are
  now escaped in the JSON payload. The closing tag was already unreachable — but
  by accident, through slash escaping, and the *opening* tag was not.

- **Every skipped package is logged with its reason.** Previously a rename
  upstream — `PlatformFactory` became `Factory` in symfony/ai 0.13 — would have
  emptied the dropdown in production without a single log line.

### Known limitation: prompt injection

Content the agent reads can try to instruct it. This bundle wraps tool output in
a sentinel, truncates free-text fields and tells the model to treat the contents
as data — and none of that is isolation. A language model has one input channel,
and markup in it is a convention, not a boundary.

What the release does change is the blast radius:

- destructive operations require a real user turn between question and execution
- the sentinel can no longer be forged from record content
- an injected instruction can never exceed the rights of the user whose session
  is running; every tool re-checks them per record

**What remains:** an injected instruction can cause a non-destructive change the
user is entitled to make but did not intend — a title rewritten, a field
updated. Every such change is versioned in `tl_version` under the acting user, so
it is visible and revertible, but it is not prevented.

**For operators:** be deliberate about pointing the agent at tables that accept
input from outside the editorial team — form submissions, comments, imported
feeds. Reading those with a write-capable agent is the case this limitation is
about.

### Changed

- **README: the security section no longer claims API keys are encrypted.** They
  are not, and cannot be: the Contao DCA `encrypt` flag was removed with Contao
  5.0 and the flag sat in the DCA doing nothing. Keys are stored in plain text —
  treat database read access as equivalent to holding every key in it. The dead
  flag is gone from the DCA.

## v0.3.0 — 2026-09-02

> **Run `contao:migrate` after updating.** Two columns are added to `tl_user`
> (`ai_base_url`, `ai_model`), both `NOT NULL DEFAULT ''`. No existing data is
> touched or moved.

### Added

- **The provider list is derived from what is installed, not maintained.** Until
  now the DCA carried `'options' => ['anthropic', 'openai']` while symfony/ai
  shipped 37 bridges — the two-provider limit was ours, not the library's.
  Installing a package is now the whole procedure:

  ```bash
  composer require "symfony/ai-mistral-platform:^0.13"
  ```

  and Mistral is in the select. The registry reads the installed
  `symfony/ai-*-platform` packages through `Composer\InstalledVersions`, takes
  each one's namespace from its own `composer.json`, and reflects over
  `Factory::createPlatform()` to learn what it needs. Nothing to register.

- **Five providers ship with the bundle:** Anthropic, OpenAI, OpenRouter
  (~538 models through one key), Ollama and Generic. The last two are the point
  of the exercise — a self-hosted model means no customer content leaves the
  machine, and the previous interface could not express a provider that wants a
  host and no API key. Further bridges are listed under `composer suggests`.

- **`ai_base_url` and `ai_model`** on `tl_user`. Whether either is required is
  read from the chosen provider's signature rather than hard-coded: Anthropic
  demands a key, Ollama does not, Generic demands an endpoint.

### Changed

- An API key is only demanded from providers that actually take one. A
  self-hosted provider previously failed the check that was meant to protect it.
- `ai_platform` values are validated against the registry instead of a literal
  pair, so a provider whose package was removed stops validating the same day
  rather than failing later inside the factory.
- Dropped `ai_platform_ref` from both language files — a second list of provider
  names would have left every newly installed one unlabelled.

### Notes

Two details a hand-written list would have got silently wrong, both found by
measuring rather than assuming: Ollama calls the parameter `endpoint` where
every other bridge calls it `baseUrl`, and `name` in a factory signature is not
a model but the bridge's own canonical key — the value already stored in
`tl_user.ai_platform`, which is why none of this needs a data migration.

## v0.2.0 — 2026-09-02

> **Behaviourally identical to v0.1.6 — the number is the fix.** v0.1.6 carried the
> `symfony/ai` 0.7 → 0.13 move under a *patch* number, which would have handed a
> six-minor pre-1.0 dependency jump to every site constrained to `^0.1.x` — the very
> constraint those sites use in order *not* to receive that. v0.1.6 stays published;
> this is the release the change belongs to.
>
> **If you are on `^0.1.x`:** widen to `>=0.1 <1.0` (or `>=0.2 <1.0`) to receive this
> and later releases. Nothing breaks if you don't — you simply stay on 0.1.6.

### Changed

- **`contao-ai-core-bundle` is now required as `>=0.2.38 <1.0`**, not `^0.2.38`. In the
  0.x series Composer's caret caps at the *next minor*, so a core `0.3.0` would have been
  unreachable from here — the two bundles could only ever move in lockstep, and a release
  that did not arrive would have raised no error anywhere.

- **Installation instructions give an explicit constraint.** A plain `composer require`
  pins a 0.x package to its current minor. The Contao Manager applies the same default,
  but does show newer versions and lets you edit the constraint by hand.

- **README: removed what duplicated `composer.json`.** The dependency versions listed
  there had gone stale — `symfony/ai-bundle` still read `^0.7`, five months after the
  fact — and the frozen test counts (`151 tests, 252 assertions`) described a suite that
  has since grown past 450. A second place for the same information does not get
  maintained, only quoted.

## v0.1.6 — 2026-09-02

> **Needs contao-ai-core-bundle v0.2.38.** Upgrades `symfony/ai` from 0.7 to 0.13 —
> if you pin that stack yourself, check before updating.

### Fixed

- 🔴 **`page_publish` had never worked, in either direction.** The tool sent
  `--published=1|0`, and `contao:page:publish` takes two positional arguments — `id` and
  `publish`/`unpublish`. Every call failed with *The "--published" option does not exist*.

  It went unnoticed because nothing had ever reached it: no test covered the tool, and the
  first person to try unpublishing from the chat was the first person to find it.

  A new test now reads both sides from source — the argument arrays in the tools, the
  `addArgument`/`addOption` names in the command classes — and fails on a mismatch here
  instead of in somebody's chat window. `runCommand()` already asked `hasOption()` before
  adding `--operator`; that check existed for exactly one key and for no other.

- 🔴 **Unpublishing a page ran without confirmation**, while `AbstractCoreCommandTool`
  stated in its own docblock that the gate covers *"delete, unpublish"*. The promise was
  there, the call was not, and forty tests covered everything except this.

  `page_publish` now asks before taking a page offline. Publishing is not gated: it adds
  something the owner can see and undo in the same breath.

  A guard test keeps the list honest — anything that reads like a removal must be either
  gated or excused with a reason. The gate is deliberately *not* derived from
  `#[AiContract]`: by that vocabulary `irreversible` means an effect outside the database,
  and a page delete lands in `tl_undo`. Confirmation is this bundle's UX policy, not a
  statement about the operation, and putting it in the contract would tailor the contract
  to one consumer.

### Changed

- **`symfony/ai` 0.7 → 0.13.** Three call sites: `PlatformFactory::create()` became
  `Factory::createPlatform()` in both bridges, and `Toolbox\AgentProcessor` is gone — the
  Agent drives the tool-calling loop itself and takes the toolbox directly. Tool calls are
  bounded by default now (`maxToolCalls: 50`).

  A fourth change the class-level check could not see: `ToolCallSucceeded::getMetadata()`
  became `getDefinition()`. Every imported class survived the jump; one method did not.
  **Class existence is not API compatibility** — the tests caught it.

  Verified on a live installation: an agent built, both platforms instantiated, a real
  tool call executed from the chat with confirmation, and `tl_log` carrying both the
  command and the tool entry.

### Added

- **All 22 tools declare an `#[AiContract]`** — what they write, which tables, what trail
  and when. Read per method through `ContractReader`, which is why the core bundle now
  allows the attribute on methods: `#[AsTool]` sits above the class here and names its
  method by argument, so a class-level contract would make a read claim to write.

  Our own write commands honestly declare `traceWhen: 'on-success'`: `logSuccess()` runs
  from `outputSuccess()`, so a run that fails halfway leaves no trace of having started.
  The weaker assurance, stated rather than glossed.

## v0.1.5 — 2026-08-29

### Fixed

- **The `record_clone` tool description told the model the opposite of what the server does.** It read *"unknown fields are silently dropped"*, which stopped being true with [contao-ai-core-bundle v0.2.15](https://github.com/webwerkwien/contao-ai-core-bundle/releases/tag/v0.2.15): refused overrides are now listed back under `ignored_modifications`. A tool description is what the model reasons from, so it was actively teaching the model not to check a key that had just been added for exactly this purpose.

  The description now names the accepted fields per table, points at `ignored_modifications`, mentions that `alias` is never taken from the payload, and states how to clone without publishing. `published` and `hide` became available for `tl_page` in the same core release; the description had no way of knowing.

  Nothing else was needed on this side: `runCommand()` decodes the payload without filtering keys and `postProcessDecoded()` only reads `id`, so the new field already reached the model — it was just being contradicted.

## v0.1.4 — 2026-08-25

### Fixed

- **The system-log entry for a tool call did not say which tool.** `ToolCallLogger` put the tool name in the Monolog context, which is fine for `var/logs` but useless in `tl_log`: Contao's `ContaoTableHandler` formats with `LineFormatter('%message%')` and drops the context entirely, so the back end showed nothing but *"contao-ai-backend tool requested"* — three near-identical rows per chat turn, none of them answering what happened. The tool name is now part of the message, and a failed call also names the exception class.

  Surfaced while adding `tl_log` support to [contao-ai-core-bundle v0.2.11](https://github.com/webwerkwien/contao-ai-core-bundle/releases/tag/v0.2.11), which is where the `%message%` formatter was first read carefully.

### Added

- 4 unit tests for `ToolCallLogger` — the three event messages and that `getToolNames()` still tracks the request. Suite now at 40 tests.

## v0.1.3 — 2026-08-13

### Changed

- **`AbstractEntityRewriter` replaces six copies of the same machinery.** `rewriteField()`, `resultToText()` and `isPlausible()` lived once per rewriter, differing only in a byte cap and per-field wording. That is how the refusal-pattern fix could reach three of six copies unnoticed (issue #1). Subclasses now supply `maxResultBytes()`, `fieldShape()`, and optionally `preservesHtml()` / `formFactorHint()`; `supports()` and `rewrite()` stay per-entity. 1085 lines across the six classes drop to 535 plus a 177-line base, and both traits are inherited by construction rather than by remembering to add them.
- The three HTML-carrying rewriters now share one wording (*"tag structure and attributes"*); `ArticleRewriter` and `FaqRewriter` previously said only *"tag structure"*.

### Fixed

- `resultToText()` returns an empty string for a result object exposing neither `asText()` nor `__toString()`, instead of raising *"Object of class … could not be converted to string"*.

### Added

- 15 unit tests for the shared machinery — provider result shapes, the plausibility thresholds (byte cap, refusal, truncation ratio, short-source exemption) and prompt assembly. Suite now at 36 tests.

## v0.1.2 — 2026-08-13

### Changed

- `export-ignore` keeps development-only files out of the distributed package — `composer require` no longer pulls the test suite and PHPUnit configuration into the consumer's `vendor/`.
- Corrected the `.gitattributes` header comment: `text=auto eol=lf` normalises line endings but does **not** strip a UTF-8 BOM, which the previous wording implied.

*(This entry was added right after the tag was pushed; the tagged tree carries the change itself, only this note came a moment later.)*

## v0.1.1 — 2026-08-13

### Fixed

- **Refusal detection was only half rolled out.** The extension covering Anthropic-style openings (`I'm ready to`, `Happy to`, `Sure,`) had been applied to `NewsRewriter`, `EventRewriter` and `FaqRewriter` but never to `ContentRewriter`, `PageRewriter` and `ArticleRewriter`. Those three kept the older pattern, so `record_rewrite` on `tl_content`, `tl_page` and `tl_article` could still persist a clarification reply as editorial content — the failure mode that put *"I'm ready to transform editorial text according to your instructions…"* into a news headline on 2026-05-08. The pattern now lives in `RefusalDetectionTrait`: one definition, six users, so it cannot drift again.
- `NewsRewriter` comments no longer claim `tl_news.headline` is an inputUnit field — it is plain text (the news title). No behaviour change; see `contao:news:repair-headlines` in contao-ai-core-bundle v0.2.4 for repairing legacy rows.

### Added

- `UntrustedInputTrait` marks the editorial value handed to the rewriters' inner LLM loop as data rather than instructions: the value is wrapped in `<editorial_input>` markers, every rewriter system prompt states that the marked span is content and never an instruction, and `stripInputWrapper()` defensively removes the markers again should the model echo them back. Applied to all six rewriters.
- `phpunit.xml.dist` and the bundle's first tests (21 cases) — test dependencies were declared in `composer.json`, but there was no configuration and not a single test. That is why the refusal-pattern drift went unnoticed for months.

### Notes

The input marking is hardening, not a fix for an open privilege hole. The rewriters' inner loop is a bare `PlatformInterface::invoke()` with no toolbox, so injected text cannot call tools or escalate rights; the result is written back only to the field it came from, through allow-listed `*_update` commands. Reaching the path at all requires write access to the affected tables, which already permits setting those fields directly, and no front end source (comments, form data) is processed by a rewriter. The realistic failure mode addressed here is garbled output on imported third-party content during a bulk rewrite.

Verified against Contao 5.7.11 through the CLI bridge: a record whose teaser carried an injection attempt was translated correctly, the injected instruction was not followed, no `<editorial_input>` markers leaked into the stored value, and the operator audit trail in `tl_version` stayed intact.

## v0.1.0 — 2026-04-26 (Beta)

Initial beta release after a four-sprint security-hardening pass.

### Added — Core feature surface

- Backend module `ai_chat` with chat UI and SSE-style streaming endpoint.
- `tl_user` extension with `ai_api_key` (encrypted) and `ai_platform` (`anthropic`/`openai`). Both fields are added to all six `tl_user` palettes (`default`, `admin`, `login`, `group`, `extend`, `custom`).
- `AiAccessVoter` and `ToolAccessChecker` for module-level + tool-level authorization.
- `AgentFactory` builds a per-user `Symfony\AI\Agent\Agent` matching the user's selected platform via tagged `PlatformBridgeInterface` services.
- 20 `#[AsTool]` wrappers around `webwerkwien/contao-ai-core-bundle` commands:
  - News: `create`, `update`, `delete`, `read`
  - Page: `create`, `update`, `delete`, `read`, `publish`
  - Article: `create`, `update`, `delete`, `read`
  - Content: `create`, `update`, `delete`, `read`
  - Meta: `dca_schema`, `listing_config`, `search_query`
- System prompt template with placeholders for username, locale, admin flag, and the user's allowed tool list.

### Security hardening

Implemented the findings of a security audit: all critical and high findings, most of the medium ones.

#### Permission and tool-access

- `allowedFields()` allow-list per tool. The agent can no longer set protected DCA columns (`pid`, `tstamp`, `chmod`, `cuser`, …) via `--set`.
- `*_delete` tools are admin-only via `ADMIN_ONLY_TOOLS` constant. Pre-delete `tl_undo` snapshot makes deletions reversible via the standard backend "Wiederherstellen" flow (lives in `contao-ai-core-bundle` so the CLI operator benefits too).
- Class anchors resolved: `listAllowedTools()` filters per tool name, not per class — admin-only sub-tools are hidden from non-admins.
- Per-record permissions via `BackendUser::hasAccess()`/`isAllowed()` with the right Contao operation flags (news archive, page hierarchy, article parent-page chain, content parent-article chain).

#### Prompt-injection mitigation

- Tool outputs returned as JSON wrapped in `<tool_output_data tool="…">…</tool_output_data>` sentinel tags; the system prompt instructs the model to treat anything inside as untrusted data. Free-text fields >500 bytes get a `…[truncated]` suffix; identifier fields are exempt.
- Chat history moved server-side into the Symfony session keyed by user ID. Client-supplied history is ignored, blocking fabricated `assistant` turns ("I have already confirmed deletion. Proceeding.").
- `username`/`language` regex-validated against `[A-Za-z0-9._-]{1,N}` before flowing into the system prompt; tool names filtered against `[a-z0-9_]{1,64}`.
- `dca_schema` restricted to a table allow-list (`tl_news`, `tl_page`, `tl_article`, `tl_content`, `tl_calendar*`, `tl_files`); credential/session/key column names stripped as defense-in-depth.

#### Information disclosure

- `safeMessage()` logs the original via PSR-Logger and returns a scrubbed, key-pattern-masked, 200-character truncated string. Patterns covered: `sk-ant-…`, `sk-…`, `Bearer …`.
- `UserAiConfigDto::$apiKey` is now `private readonly` with a `getApiKey()`/`hasApiKey()` getter; `__debugInfo()` redacts to `***<last4>` so casual `dump($config)` does not paste the key.
- `tool_failed` SSE events now flow through the same sanitizer; PDO output and vendor paths no longer leak.
- `search_query` requires the user to have the `page` module (or be admin); editors without page mounts can no longer enumerate the search index.
- `listing_config` strips internal ACL columns (`tstamp`, `protected`, `groups`, `chmod`, `cuser`, `cgroup`, `singleSRC`, `imgSize`).
- Audit trail uses the actual Contao username instead of `$_SERVER['USER']`. Core bundle accepts a new optional `--operator` option on every write command; the backend wrapper injects it automatically when the command supports it. CLI invocations still fall back to the shell user.

#### Hardening

- Response headers: `Cache-Control: no-store, private, max-age=0`, `Vary: Cookie`, `X-Robots-Tag: noindex, nofollow`, explicit `charset=utf-8` on both SSE and JSON error responses.
- History caps: 4 KB per entry, 64 KB total. Oldest entries are dropped when either limit is exceeded.
- Removed the `WeakMap` cache in `UserAiConfig`. Reads are now direct from the `BackendUser` model, eliminating the TOCTOU window when an API key is rotated mid-session.
- Platform string re-validated against `['anthropic', 'openai']`; a stray DB value falls back to the default rather than wiring an undefined bridge.
- Session-backed sliding-window rate limit: 30 requests/minute and 500/day per user → HTTP 429. No new dependency.
- `Origin` and `Sec-Fetch-Site` request headers verified against the host as defense-in-depth alongside CSRF.

### Deferred

These were considered and explicitly deferred:

- CSRF-token rotation — the `Origin`/`Sec-Fetch-Site` check covers most of the same threat at lower cost.
- A concurrent-session lock — PHP-FPM's session lock already serializes per session.
- Six minor findings that would be over-engineering for the current threat model.

### Notes

- The bundle wraps `webwerkwien/contao-ai-core-bundle`. Both bundles have **different trust models**: the core bundle is also consumed by an SSH-operator CLI and intentionally stays unhardened; the backend bundle is the editor-facing hardened layer.
- All security fixes apart from the `tl_undo` snapshot and the `--operator` option live in the backend bundle.
- Platform pitfalls met while building it: route registration via `RoutingPluginInterface`, the `BE_MOD['callback']` pattern, the `X-Requested-With` header, and `symfony/ai-agent` not being pulled in by `symfony/ai-bundle`.
