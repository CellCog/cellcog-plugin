# Changelog

All notable changes to the CellCog plugin will be documented in this file.

## [2.6.6] - 2026-12-26

### Devices in the core and coding skills, clips that loop

- The cellcog skill teaches `devices`, the current way to connect a computer and its
  browser profiles to a chat; the older arguments still work.
- The video skill no longer says that only one face may stand in the first frame: several
  people can talk in the same video.
- Manifest versions bumped to 2.6.6.

## [2.6.5] - 2026-12-24

### Your changes to a result file stay

- The cellcog skill says how files travel: a file whose path only stands in a message is
  uploaded too when it exists, and a result file you changed is left alone by later
  messages (SDK 2.9.1).
- The audio skill says that sound effects come as MP3 or WAV, as single sounds or as loops
  that repeat with no audible seam.
- No mode has a minimum credit balance: any chat starts with a balance above 0. The
  cellcog and deep research skills say so.
- Manifest versions bumped to 2.6.5.

## [2.6.4] - 2026-12-13

### A chat is completed only once it has stopped, and the skills teach the Core tier first

- The skills teach the tier that fits the job: Core is good enough for most jobs, coding
  and video included, and Max is for the most difficult jobs only.
- The audio and 3D skills are updated: the current default voices, sound effects from 0.5
  seconds, and 3D examples that ask for a face count.
- The README lists the fourteenth tool, cellcog_file_text.
- Manifest versions bumped to 2.6.4.

## [2.6.3] - 2026-11-25

### The README no longer lists the logo file

- The README's file tree no longer names the logo image. Nothing changes in how the plugin
  works.
- Manifest versions bumped to 2.6.3.

## [2.6.2] - 2026-11-06

### The plugin repo ships Markdown, JSON and images only

- The plugin repo now ships only Markdown, JSON and images, the file types Claude's plugin
  directory accepts. The OpenClaw entry (index.js), package.json, openclaw.plugin.json and
  the skill sync script left the repo.
- The Cursor routing rule is now rules/cellcog-routing.md (same content; Cursor reads .md
  rules from a plugin's rules/ folder).
- OpenClaw users see no change: the ClawHub package @cellcog/openclaw-plugin is still a
  code plugin, its OpenClaw files now added when it is published. README: install it with
  `openclaw plugins install clawhub:@cellcog/openclaw-plugin`.
- Manifest versions bumped to 2.6.2.

## [2.6.1] - 2026-11-01

### Core is the default tier everywhere

- Skills now teach Core as the default tier in every mode, co-work included. Pass
  `chat_tier="max"` for coding and heavy work, `chat_tier="flash"` for quick assets.
- Skills no longer say Creative has no Flash tier; every mode offers Flash, Core and Max.
- Manifest versions bumped to 2.6.1.

## [2.6.0] - 2026-10-25

### Ask CellCog to file support reports; stop a chat from the SDK; out-of-credits answers from the server

- `cellcog` and `ai-employees-cellcog` skills: when CellCog fails you or a feature is
  missing, ask the chat or your AI employee to file a support report with the details
  (what you tried, the exact error, what you expected). There is no separate support tool.
- MCP connector: the server instructions and the `cellcog_chat_create` and
  `cellcog_employee_message` descriptions teach the same: ask a chat or your AI employee
  to file the report.
- Skills that cite the DeepResearch Bench ranking now say #1 on DeepResearch Bench
  (October 2026).
- Manifest versions bumped to 2.6.0.

## [2.5.0] - 2026-10-18

### Hire AI employees from MCP and the SDK; MCP tools named to group

- `cellcog` and `ai-employees-cellcog` skills: your agent can hire an AI employee (MCP
  `cellcog_employee_hire`, SDK `hire_employee`) and then message it; every other setting
  is changed by asking the employee in a message.
- MCP tools renamed noun first so they group in a client's list: `cellcog_chat_*` and
  `cellcog_employee_*`, plus `cellcog_get_result`, `cellcog_upload` and `cellcog_account`.
  The old names keep working, unlisted, for 60 days.
- README lists the thirteen MCP tools under their new names.
- Manifest versions bumped to 2.5.0.

## [2.4.1] - 2026-10-18

### SDK or MCP, and Claude directory fixes

- `cellcog` skill: opens with how to choose: the Python SDK on a persistent machine, the
  MCP connector everywhere else (Claude.ai, Desktop, Cowork), no API key needed there.
- Claude manifest: `privacyPolicyUrl` set; the `logo` and `rules` fields Claude ignores
  removed (the Cursor and Open Plugins manifests keep them).
- Manifest versions bumped to 2.4.1.

## [2.4.0] - 2026-10-18

### AI employees

- New skill `ai-employees-cellcog`: when to hand work to an AI employee instead of a chat,
  and how to list, message, follow shifts and read results through the SDK or the MCP
  connector.
- `cellcog` skill: `get_result` (SDK 2.5.0) and a short chat or AI employee section.
- Routing rule: a one-off task goes to a chat; a project you return to over days or months
  goes to an AI employee.
- README: all twelve MCP tools, including the four AI employee tools; the skills table and
  the tree list 17 skills.
- Manifest versions bumped to 2.4.0.

## [2.3.0] - 2026-09-17

### Remote MCP connector

- New `.mcp.json` at the plugin root referencing CellCog's remote MCP server
  (`https://cellcog.ai/mcp`, streamable HTTP, OAuth sign-in with your own CellCog
  account on first use). Installing the plugin makes the connector available on every
  Claude surface (web, Desktop, Cowork, Claude Code); Cursor and other MCP clients can
  add the same URL directly.
- New `.claude-plugin/marketplace.json` so a Team / Enterprise Owner can distribute the
  plugin org-wide from Organization settings > Plugins. Members sign in individually.
- README: connector section (install paths, the six tools, where to disconnect).
- Manifest versions bumped to 2.3.0.

## [2.2.1] - 2026-07-22

### OpenClaw Package Validation Fixes

ClawHub's Plugin Inspector flagged the package (`0 errors, 1 warning` on 2.1.0);
now validates clean (`clawhub package validate .` → PASS, 0 findings).

- **`package-openclaw-entry-missing`**: `openclaw.extensions` used a legacy object
  shape (`{id, kind, skills}`) that the current schema doesn't recognize as an
  entrypoint. Per the OpenClaw SDK entry points contract, `extensions` is now an
  array of entrypoint paths (`["./index.js"]`), backed by a new minimal
  `index.js` (`definePluginEntry`, registers nothing — skills-only plugin).
- Skill directories moved to `openclaw.plugin.json#skills` (the documented
  manifest field: "Skill directories to load, relative to the plugin root").
- **`package-install-metadata-incomplete`**: added `openclaw.install`
  (`clawhubSpec`, `npmSpec`, `defaultChoice: "clawhub"`, `minHostVersion`).
- **`package-npm-pack-unavailable`**: removed `private: true` so the npm
  artifact can be packed; added `index.js` to `files`; declared `openclaw`
  peer dependency.
- Validator `reports/` output gitignored.

## [2.2.0] - 2026-07-22

### Slug Migration Wave 2 (remaining 13 skills)

The 13 remaining ClawHub skills renamed to keyword slugs (`cine-cog` → `cinematic-video-cellcog`,
`insta-cog` → `instagram-reels-tiktok-cellcog`, `tube-cog` → `youtube-video-cellcog`,
`crypto-cog` → `crypto-research-cellcog`, `news-cog` → `news-briefing-cellcog`,
`learn-cog` → `tutoring-education-cellcog`, `story-cog` → `creative-writing-cellcog`,
`think-cog` → `brainstorming-strategy-cellcog`, `travel-cog` → `travel-planning-cellcog`,
`avatar-cog` → `avatar-creation-cellcog`, `code-cog` → `coding-agent-cellcog`,
`cowork-cog` → `pair-programming-cellcog`, `project-cog` → `project-management-cellcog`).
None of these are plugin skills, but the `cellcog` hub skill's cross-references and
`sync_skills.py` strip rules updated to match. All 38 CellCog skills now follow the
`<keyword-phrase>-cellcog` formula.

- Host manifests (`.plugin/`, `.claude-plugin/`, `.cursor-plugin/`) version-bumped
  (they were still at 2.0.1 — missed in the 2.1.0 release)

## [2.1.0] - 2026-07-17

### Keyword Skill Slugs (ClawHub search migration)

All 15 capability skills renamed from short `-cog` slugs to literal-keyword slugs
(`<keyword-phrase>-cellcog`) to match ClawHub's slug-token-first search ranking.
The `cellcog` hub skill is unchanged.

| Old slug | New slug |
|---|---|
| `video-cog` | `video-generation-cellcog` |
| `image-cog` | `image-generation-cellcog` |
| `audio-cog` | `audio-generation-cellcog` |
| `music-cog` | `music-generation-cellcog` |
| `research-cog` | `deep-research-cellcog` |
| `docs-cog` | `pdf-document-generation-cellcog` |
| `slides-cog` | `presentation-slides-cellcog` |
| `spreadsheets-cog` | `excel-spreadsheet-cellcog` |
| `proto-cog` | `ui-prototype-wireframe-cellcog` |
| `3d-cog` | `3d-model-generation-cellcog` |
| `meme-cog` | `meme-generator-cellcog` |
| `diagram-cog` | `diagram-flowchart-cellcog` |
| `data-cog` | `data-analysis-cellcog` |
| `game-cog` | `game-asset-generation-cellcog` |
| `sticker-cog` | `sticker-generator-cellcog` |

- Skill directories, frontmatter `name:` fields, `package.json` skill paths, README, and `sync_skills.py` updated
- Descriptions unchanged (already keyword-optimized in 2.0.1); only leading keyword phrases front-loaded where needed
- Skill H1 titles updated to keyword names

## [2.0.1] - 2026-04-14

### Optimized Skill Descriptions

- Rewrite all 16 skill descriptions for search and agent discovery
- Lead with search-optimized terms (AI [category] powered by CellCog)
- Remove marketing copy, competitive claims, and emotional hooks
- Limit #1 DeepResearch Bench claim to cellcog hub and research-cog only
- Add subcategory keywords to parent skills for broader search coverage
- Added OpenClaw native plugin support (openclaw.plugin.json + package.json)

## [2.0.0] - 2026-04-14

### Restructured to Open Plugins Standard

Universal plugin for all conformant coding agents — Cursor, Claude Code, OpenCode, and more.

**Breaking changes:**
- Moved all components from `cellcog/` subdirectory to repo root (Open Plugins standard)
- Removed `marketplace.json` (not needed for single-plugin repos)
- Repo renamed from `cellcog-cursor-plugin` to `cellcog-plugin`

**New:**
- Added vendor-neutral manifest at `.plugin/plugin.json`
- Added Claude Code manifest at `.claude-plugin/plugin.json`
- All skills, rules, and commands are now agent-agnostic
- Recovery sections updated to universal format across all 16 skills

**Skills (16):**
- `cellcog` — Core SDK reference (create_chat, file handling, chat modes, timeouts, credits)
- `video-cog` — Video production (marketing, explainers, lipsync, cinematic)
- `image-cog` — Image generation (photos, illustrations, logos, vectors)
- `audio-cog` — Audio (speech, voiceover, sound effects, dialogue, podcasts)
- `music-cog` — Music generation (any genre, 5s to 10min, royalty-free)
- `research-cog` — Deep research with citations
- `docs-cog` — Document generation (PDF, DOCX)
- `slides-cog` — Presentations and slide decks
- `spreadsheets-cog` — Spreadsheets with formulas and charts
- `proto-cog` — UI prototypes and mockups
- `3d-cog` — 3D model generation
- `meme-cog` — Meme generation
- `diagram-cog` — Diagrams (flowcharts, architecture, mind maps)
- `data-cog` — Data analysis and visualization
- `game-cog` — Game development assets and prototypes
- `sticker-cog` — Sticker packs and custom emoji

**Also includes:**
- `/cellcog-setup` command for one-step SDK installation and authentication
- Routing rule for automatic task delegation
- CellCog Python SDK integration (`pip install -U cellcog`)

## [1.0.0] - 2026-04-12

### Initial Release

CellCog plugin for the Cursor marketplace — delegate creative, research, and document tasks to CellCog from within your coding agent.
