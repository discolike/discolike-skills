# Changelog

## 1.1.8 - 2026-12-21

- Skills no longer create accounts, give package install commands, or handle API keys. Users sign up on the website and sign in through the browser.
- Skills no longer point agents to instruction files on the web.
- `feedback` gives the user the text to submit instead of a prefilled link.
- Removed `privacyPolicyUrl` from the Claude manifest. The README still links the privacy policy.
- The plugin bundles its square icon again, at `.claude-plugin/icon.png`.

## 1.1.7 - 2026-12-18

- Skills no longer state API defaults or limits, such as the match confidence cutoff or contacts run sizes; the tool descriptions carry them, so the skills stay right when a default changes. Company matching now leaves out weak guesses by default.
- Removed the `consensus` setting from troubleshooting; the API ignores it.

## 1.1.6 - 2026-12-16

- The core, billing and troubleshooting skills and the README now match `find-validated-contacts`: unverified contacts are delivered by default, and the 1 record per company charge includes supplied company lists.
- `.mcp.json` keeps only the server's type and URL.

## 1.1.5 - 2026-12-16

- Contacts runs also deliver people who fit but whose email did not validate, labelled Unverified. Set `run.include_unvalidated: false` for validated contacts only.
- `setup` and `feedback` no longer pre-approve `AskUserQuestion`; skills pre-approve only `Read` and `Grep`.
- Removed `AGENTS.md`, `.claude/CLAUDE.md` and the Cursor rule file, which the Claude plugin directory does not accept. The README has the same instructions to copy into a project.
- The plugin no longer bundles images. The Claude plugin directory refuses an update that changes text while the plugin has images.

## 1.1.4 - 2026-11-19

- Contacts runs can seed lookalikes from up to 20 LinkedIn profile URLs, and can opt in to LinkedIn contacts delivered without an email at 1 record each.
- Split DiscoLike workflows into 14 job skills that load on demand. The core skill retains access, account setup, and spending guidance and routes agents to the matching job.
- `phrase_match` terms accept `|` alternatives for plurals and synonyms: `+dental|dentists` requires either form.

## 1.1.3 - 2026-11-10

- Removed Flow 11 (managed prospecting runs). The MCP server no longer offers the prospecting tools; build lists with discovery and contacts runs (Flows 1 and 4) instead.

## 1.1.2 - 2026-11-10

- Contacts use automatic `find-contacts`, `get-contacts-run` and optional `cancel-contacts-run`, with fit text, company and per-company limits, live progress, and CRM push by contacts run ID. Only Valid and Valid Catch All contacts are delivered; no re-verification is needed.
- Contacts search is free. Every delivery bills 5 records per validated contact with a $10 per 1,000 contacts floor, plus 1 record per company delivering at least one. Repeats are billed; companies with none are free.
- Research remains in the web app and REST API, including DiscoGen BYOK. The released `POST /contacts/discover` contract is unchanged.
- `country` takes continent codes (`EUROPE`, `ASIA`, `AFRICA`, `NORTH_AMERICA`, `SOUTH_AMERICA`, `OCEANIA`, `ANTARCTICA`); `EU` means the 27 member states only.
- Flow 11: MCP prospecting delivers validated contacts automatically, with progress polling and user answers through `answer-prospecting` when a question is returned.
- Discover takes `relevance` (`MAX_RELEVANCE`, `BALANCED`, `MAX_COVERAGE`) to stop where estimated ICP fit drops too low; the skill defaults to `BALANCED` for market mapping. `variance` is deprecated; old values map onto `relevance`, and the skill no longer sets it.

## 1.1.1 - 2026-10-07

- Contacts search returns every email unverified (`email_validated` is null), and the `email_validated` filter is deprecated and now only means `has_email`. The skill no longer suggests it; it points to `has_email`, the email finder, and the in-app Verify button instead.

## 1.1.0 - 2026-10-07

- Flow 11: agentic prospecting runs (start, wait, approve, answer checkpoints, seeded runs, big-list targets, `saved_query_ids`, `chat_closed`). MCP and REST now; SDK and CLI calls need `discolike-cli` 0.5.0 or later.
- Flow 11 covers the `top_up` and `contacts_review` checkpoints and answering with `question_seq`, which "Find emails" requires.
- Flow 11 covers seeded runs (`customer_domains`, segment selection, results segments); Flow 4 points to it.
- Claude Code plugin no longer auto-approves its skills or `WebFetch` of DiscoLike hosts; both go through the normal permission prompt. The approval hook script and its tests are removed.
- Claude plugin manifest declares the privacy policy and terms of service URLs, and the plugin ships a listing icon.
- The plugin no longer ships the pinned CLI launcher, so it runs no local code. `setup` asks the user to install `discolike-cli` 0.4.1 or later themselves.
- `feedback` hands the user a prefilled GitHub issue link instead of filing through `gh`.
- README lists every service the plugin talks to and what it sends.

## 1.0.1 - 2026-09-30

- Plain `discolike` CLI calls no longer auto-approve: the CLI approval hook is gone from Claude Code, Cursor, and Codex, and no skill pre-approves `Bash`, so every shell command goes through the client's normal permission prompt. Skill and DiscoLike-docs `WebFetch` auto-approval in Claude Code stays.
- Skill no longer pre-approves `uvx --from discolike-cli` or `Write`, and its text no longer tells the agent which calls skip a permission prompt. API keys go into `DISCOLIKE_API_KEY` or `auth login --api-key` run by the user, never through chat. Signup sends only after the user confirms the exact email and name. Skills never install or run packages on their own; installs, including uv, are left to the user.
- Removed the `update` skill: it ran the latest unpinned CLI from PyPI. Update through the client's plugin manager; `setup` covers upgrading a standalone CLI.
- DiscoGen MCP tool renamed in the skill: `research-companies` (was `run-discogen`).
- Codex manifest declares `Read` and `Write` capabilities, website, privacy and terms URLs, and the icon; listing moves to Business & Operations with a 30-character subtitle.

## 1.0.0 - 2026-09-15

- Flow 10 runs on `discolike bulk companies|estimate|contacts` (checkpoint and resume, local validation, one call in flight) instead of an SDK script, and forms go in as `--params-file form.json`. Flows 1, 5, and 9 use `--domains-file` for lists. Needs `discolike-cli` 0.4.1, pinned in `bin/cli-version` (0.4.0 was yanked: it failed to start under Typer 0.27).

- Approval hooks: plain `discolike` CLI calls auto-approve in Claude Code, Cursor, and Codex. `auth`, `signup`, `llm-providers`, `search-providers`, `--base-url`, redirects, chaining, substitution, and out-of-tree paths still prompt. Read-only pipe helpers may take only the operands they need (jq and grep one, tr two, the rest none), so a bare file name has nowhere to go. Test table in `hooks/test-approve-cli.sh`; launcher tests in `hooks/test-launcher.sh`, plus `npm run test:live` to start the pinned CLI from PyPI after a pin bump.
- Skill auto-approval for this plugin's skills, plus `WebFetch` of `docs.discolike.com`, `api.discolike.com`, and the Discolike GitHub org; every other URL and `WebSearch` still prompt. Test table in `hooks/test-approve-skills.sh`.
- Pinned CLI launcher `bin/discolike` running `discolike-cli==<bin/cli-version>` via `uvx`, with a JSON error envelope when uv is missing.
- New skills: `setup`, `update`, `feedback`.
- Main skill split into `SKILL.md` plus `flows.md`, `troubleshooting.md`, `discogen.md`; added a "How to work" section and `allowed-tools`.
- Prettier configuration and `npm test` for the hook table.

## 0.1.0

- Initial release: one skill, adapters for eight agent clients.
