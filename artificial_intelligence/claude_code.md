- [File locations](#file-locations)
  * [Settings files and precedence](#settings-files-and-precedence)
  * [Managed (enterprise) files](#managed-enterprise-files)
  * [Global state in ~/.claude.json](#global-state-in-claudejson)
  * [Credentials](#credentials)
  * [Memory and instruction files](#memory-and-instruction-files)
    + [Lookup order](#lookup-order)
    + [Imports](#imports)
    + [AGENTS.md](#agentsmd)
    + [Auto memory](#auto-memory)
  * [MCP server configuration](#mcp-server-configuration)
  * [Contents of ~/.claude](#contents-of-claude)
    + [Configuration you author](#configuration-you-author)
    + [Session transcripts](#session-transcripts)
    + [Data cleaned up automatically](#data-cleaned-up-automatically)
    + [Data kept until deleted](#data-kept-until-deleted)
    + [Plugins](#plugins)
    + [Background sessions](#background-sessions)
    + [Observed but not documented](#observed-but-not-documented)
  * [Temporary files](#temporary-files)
  * [Environment variables that move files](#environment-variables-that-move-files)
  * [Retention and cleanup](#retention-and-cleanup)
  * [Sources](#sources)
____

# Claude Code

## File locations

> [!NOTE]
> Facts marked "observed" were checked on macOS with Claude Code 2.1.352 (Dec
> 2026); the docs do not state them.

### Settings files and precedence

| Scope | File | Notes |
| :- | :- | :- |
| User | `~/.claude/settings.json` | every project on the machine |
| Shared project | `.claude/settings.json` | commit to git |
| Project local | `.claude/settings.local.json` | added to global git excludes when Claude Code writes it |
| Managed | `managed-settings.json` and other managed sources | see next section |

- Precedence, highest first: managed settings, command line (`--settings
  <file-or-json>`), project local, shared project, user
  ([settings](https://code.claude.com/docs/en/settings#settings-precedence))
- most single-value keys take the highest-ranked value; most lists (e.g.
  `permissions.allow`) merge across files
  ([settings](https://code.claude.com/docs/en/settings#lists-merge-instead-of-overriding))
- environment variables are not a level in the stack; each variable/key pair
  decides which wins (e.g. `ANTHROPIC_MODEL` beats `model` from any file)
  ([settings](https://code.claude.com/docs/en/settings#settings-precedence))
- installing Claude Code creates no settings file; it writes
  `~/.claude/settings.json` when a user setting is saved (e.g. theme) and
  `.claude/settings.local.json` on "Yes, and don't ask again"
  ([settings](https://code.claude.com/docs/en/settings#find-or-create-your-settings-files))
- `~/.claude/keybindings.json` holds custom shortcuts (hot-reloaded) and
  `~/.claude/themes/*.json` holds custom colour themes
  ([claude-directory](https://code.claude.com/docs/en/claude-directory#file-reference))

### Managed (enterprise) files

File-based managed settings live in one system directory per OS. The same
directory holds `managed-settings.json`, an optional `managed-settings.d/`
drop-in directory (`*.json` merged with the main file), `managed-mcp.json` and
the managed `CLAUDE.md`
([managed-settings](https://code.claude.com/docs/en/managed-settings#where-each-mechanism-stores-the-policy),
[memory](https://code.claude.com/docs/en/memory#choose-where-to-put-claude-md-files)).

| OS | System directory |
| :- | :- |
| macOS | `/Library/Application Support/ClaudeCode/` |
| Linux | `/etc/claude-code/` |

- other managed sources
  ([managed-settings](https://code.claude.com/docs/en/managed-settings#where-each-mechanism-stores-the-policy)):
  * macOS configuration profile: preferences domain `com.anthropic.claudecode`
  * server-managed settings from claude.ai, cached in
    `~/.claude/remote-settings.json`
    ([claude-directory](https://code.claude.com/docs/en/claude-directory#kept-until-you-delete-them))
- order among managed sources, highest first: remote (server-managed), MDM
  (plist), managed settings files; by default the first source
  with a policy key wins (`managedSourcesBehavior: "merge"` combines them)
  ([managed-settings](https://code.claude.com/docs/en/managed-settings#how-claude-code-combines-managed-sources))
- MDM and file sources are read at startup and re-checked every 30 minutes
  ([managed-settings](https://code.claude.com/docs/en/managed-settings#delivery-mechanisms))

### Global state in ~/.claude.json

- `~/.claude.json` (in the home directory, not in `~/.claude/`) holds account
  details, per-project state such as trust decisions, MCP servers of user and
  local scope, and global config keys written by `/config`
  ([settings](https://code.claude.com/docs/en/settings#find-or-create-your-settings-files))
- created when a session or subcommand such as `claude auth status` starts,
  not for `--version` or `--help`
  ([claude-directory](https://code.claude.com/docs/en/claude-directory#file-reference))
- backups go to `~/.claude/backups/` on each rewrite; the five newest copies
  are kept, plus any copy that failed to parse
  ([claude-directory](https://code.claude.com/docs/en/claude-directory#cleaned-up-automatically))
  * observed file names: `~/.claude/backups/.claude.json.backup.<epoch-ms>`
  * observed: an older single `~/.claude.json.backup` also sits in the home
    directory
- moves with `CLAUDE_CONFIG_DIR`
  ([claude-directory](https://code.claude.com/docs/en/claude-directory#directory-locations))

### Credentials

| OS | Storage |
| :- | :- |
| macOS | macOS Keychain; falls back to `~/.claude/.credentials.json` (mode `0600`) when the Keychain rejects the write (e.g. locked over SSH) |
| Linux | `~/.claude/.credentials.json`, mode `0600` |

- with `CLAUDE_CONFIG_DIR` set, `.credentials.json` lives under that directory
  and the macOS Keychain entry is keyed to that directory
  ([authentication](https://code.claude.com/docs/en/authentication#credential-management))
- sensitive plugin `userConfig` options also go to the Keychain, with the
  same `.credentials.json` fallback
  ([settings-reference](https://code.claude.com/docs/en/settings-reference#pluginconfigs))
- `CLAUDE_CODE_OAUTH_TOKEN` overrides Keychain-stored credentials
  ([env-vars](https://code.claude.com/docs/en/env-vars))

### Memory and instruction files

| Scope | Location |
| :- | :- |
| Managed policy | macOS `/Library/Application Support/ClaudeCode/CLAUDE.md`; Linux `/etc/claude-code/CLAUDE.md` |
| User | `~/.claude/CLAUDE.md` (or `CLAUDE.md` in `CLAUDE_CONFIG_DIR`) |
| User rules | `~/.claude/rules/*.md` |
| Project | `./CLAUDE.md` or `./.claude/CLAUDE.md` |
| Project rules | `./.claude/rules/**/*.md` (recursive) |
| Local | `./CLAUDE.local.md` (add to `.gitignore` yourself) |

Source: [memory](https://code.claude.com/docs/en/memory#choose-where-to-put-claude-md-files),
[claude-directory](https://code.claude.com/docs/en/claude-directory#explore-the-directory).

- rules without `paths:` frontmatter load at session start; rules with
  `paths:` load when Claude touches a matching file
  ([claude-directory](https://code.claude.com/docs/en/claude-directory#explore-the-directory))
- since 2.1.347, setting `CLAUDE_CONFIG_DIR` stops `~/.claude` instructions
  from loading; add `@~/.claude/CLAUDE.md` to the new directory's `CLAUDE.md`
  and link its `rules` to keep them
  ([changelog](https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md))

#### Lookup order

- `CLAUDE.md` and `CLAUDE.local.md` load from the working directory and every
  directory above it, skipping the filesystem root
  ([memory](https://code.claude.com/docs/en/memory#how-claude-md-files-load))
- files are concatenated, highest directory first; within a directory
  `CLAUDE.local.md` comes after `CLAUDE.md`
- files in subdirectories load on demand, when Claude reads, writes or edits a
  file in that subdirectory
- `--add-dir` directories load their memory files only with
  `CLAUDE_CODE_ADDITIONAL_DIRECTORIES_CLAUDE_MD` set
  ([memory](https://code.claude.com/docs/en/memory#load-from-additional-directories))

#### Imports

- `@path/to/file` imports another file; relative paths resolve against the
  importing file; recursion is capped at four hops
  ([memory](https://code.claude.com/docs/en/memory#import-additional-files))
- imports inside code spans and fenced blocks are ignored
- an import outside the working directory (in project memory) needs a one-time
  approval; user-scope files (`~/.claude/CLAUDE.md`, `~/.claude/rules/`) skip
  the dialog

#### AGENTS.md

- since 2.1.277, Claude Code reads `AGENTS.md` (and `.claude/AGENTS.md`) when
  no `CLAUDE.md`, `.claude/CLAUDE.md` or `CLAUDE.local.md` exists in the
  working directory or above it
  ([memory](https://code.claude.com/docs/en/memory#agents-md))
- `~/.claude/CLAUDE.md`, the managed `CLAUDE.md` and `.claude/rules/` do not
  count for that check and still load alongside `AGENTS.md`
- setting **Project instructions** to `claude-md-and-agents-md` loads both;
  in settings it is `pluginConfigs."cc-plugin-agents-md@builtin".options.instructionFiles`
  ([memory](https://code.claude.com/docs/en/memory#choose-which-instruction-files-load))

#### Auto memory

- `~/.claude/projects/<project>/memory/MEMORY.md` (first 200 lines, max 25 KB,
  loaded at start) plus topic files read on demand
  ([claude-directory](https://code.claude.com/docs/en/claude-directory#explore-the-directory))
- `<project>` derives from the git repository, so worktrees and subdirectories
  share one memory directory; `autoMemoryDirectory` in settings moves it
  ([memory](https://code.claude.com/docs/en/memory#storage-location))
- subagent memory: `.claude/agent-memory/<agent>/MEMORY.md` (`memory:
  project`) or `~/.claude/agent-memory/<agent>/MEMORY.md` (`memory: user`)
  ([claude-directory](https://code.claude.com/docs/en/claude-directory#explore-the-directory))

### MCP server configuration

| Scope | Stored in | Loads in |
| :- | :- | :- |
| Local (default) | `~/.claude.json`, under `projects."<path>".mcpServers` | current project, private |
| Project | `.mcp.json` at the project root | current project, shared via git |
| User | `~/.claude.json`, top-level `mcpServers` | all projects |
| Managed | `managed-mcp.json` in the managed system directory, or the `managedMcpServers` setting | everyone it is deployed to |

Source: [mcp](https://code.claude.com/docs/en/mcp#mcp-installation-scopes),
[managed-settings](https://code.claude.com/docs/en/managed-settings#where-each-mechanism-stores-the-policy).

- a server defined twice uses the highest source: `managedMcpServers`, then
  local, project, user, plugin servers, claude.ai connectors; entries are not
  merged
  ([mcp](https://code.claude.com/docs/en/mcp#scope-hierarchy-and-precedence))
- `.mcp.json` servers need approval in interactive sessions; reset with
  `claude mcp reset-project-choices`
  ([mcp](https://code.claude.com/docs/en/mcp#project-scope))

### Contents of ~/.claude

#### Configuration you author

| Path | Holds |
| :- | :- |
| `CLAUDE.md`, `rules/` | user instructions |
| `settings.json` | user settings |
| `keybindings.json` | shortcuts (`/keybindings`) |
| `themes/*.json` | custom colour themes |
| `skills/<name>/SKILL.md` | personal skills |
| `commands/*.md` | single-file slash commands |
| `agents/*.md` | personal subagents |
| `output-styles/*.md` | output styles (read at startup) |
| `workflows/*.js` | saved dynamic workflows |
| `agent-memory/<name>/` | subagent memory (`memory: user`) |

The same names under a project's `.claude/` apply to that project only; a
project output style or workflow with the same name wins
([claude-directory](https://code.claude.com/docs/en/claude-directory#explore-the-directory)).

#### Session transcripts

- `~/.claude/projects/<project>/<session-id>.jsonl`; `<project>` is the working
  directory path with non-alphanumeric characters replaced by `-` (e.g.
  `/Users/alex/git/notes` becomes `-Users-alex-git-notes`); names over 200
  characters are truncated and get a hash suffix
  ([sessions](https://code.claude.com/docs/en/sessions#where-transcripts-are-stored))
- `CLAUDE_CODE_PROJECT_DIR_NAME` (with `CLAUDE_CONFIG_DIR`) names the
  `<project>` directory yourself
  ([sessions](https://code.claude.com/docs/en/sessions#name-the-project-directory-yourself))
- entries include messages, tool calls and results, and the system prompt and
  tool definitions sent to the model; the format is internal and changes
  between releases
  ([claude-directory](https://code.claude.com/docs/en/claude-directory#application-data))
- transcripts are plaintext, not encrypted at rest
  ([claude-directory](https://code.claude.com/docs/en/claude-directory#plaintext-storage))

#### Data cleaned up automatically

These are deleted once older than `cleanupPeriodDays`
([claude-directory](https://code.claude.com/docs/en/claude-directory#cleaned-up-automatically)).

| Path under `~/.claude/` | Holds |
| :- | :- |
| `projects/<project>/<session>.jsonl` | transcript |
| `projects/<project>/<session>/subagents/` | subagent transcripts |
| `projects/<project>/<session>/tool-results/` | large tool outputs spilled to files; full-size MCP images |
| `projects/<project>/<session>/mcp-tasks/` | state of running MCP tasks |
| `file-history/<session>/` | pre-edit snapshots for checkpoint restore (last 100 checkpoints) |
| `plans/` | plan mode files |
| `debug/` | per-session debug logs (`--debug`, `/debug`) |
| `paste-cache/` | large pastes |
| `session-env/` | per-session env saved by hooks via `CLAUDE_ENV_FILE` |
| `tasks/` | task lists, one directory per list |
| `shell-snapshots/` | shell aliases, functions and options for the Bash tool; removed on clean exit |
| `backups/` | earlier `~/.claude.json` copies |
| `uploads/<session>/` | Remote Control attachments |
| `image-cache/<session>/` | images (2.1.274 and earlier; now in the temp directory) |
| `usage-data/` | `/insights` reports |
| `feedback-bundles/`, `feedback/drafts/` | unsent feedback |
| `child-logs/` | `claude remote-control` logs (stays in `~/.claude` even with `CLAUDE_CONFIG_DIR`) |
| `skills/.trash/`, `plugins/.trash/` | items removed by claude.ai sync |
| `todos/`, `statsig/`, `logs/` | legacy, no longer written; the sweep removes them |

- `debug/` default file is `~/.claude/debug/<session-id>.txt`
  ([env-vars](https://code.claude.com/docs/en/env-vars)); observed: a
  `debug/latest` link next to it
- `shell-snapshots/` observed file names:
  `snapshot-bash-<epoch-ms>-<random>.sh`

#### Data kept until deleted

| Path under `~/.claude/` | Holds |
| :- | :- |
| `history.jsonl` | typed prompts with timestamp and project path (up arrow, `Ctrl+R`) |
| `stats-cache.json` | token and cost totals for `/usage` |
| `remote-settings.json` | cached server-managed settings |
| `remote-settings-consent.json` | approvals of server-managed hooks etc. |
| `cache/changelog.md` | changelog for `/release-notes` |
| `policy-limits.json` (+ `.stamp.json`) | cached organisation feature policy |
| `sessions/` | one file per running session (crash and concurrency detection) |
| `.credentials.json` | login (Linux, macOS fallback) |

Source: [claude-directory](https://code.claude.com/docs/en/claude-directory#kept-until-you-delete-them).

#### Plugins

The plugins root is `~/.claude/plugins` (or `CLAUDE_CODE_PLUGIN_CACHE_DIR`)
([plugins/loading](https://code.claude.com/docs/en/plugins/loading#find-plugins-on-disk)).

| Path | Holds |
| :- | :- |
| `cache/<marketplace>/<plugin>/<version>/` | installed plugin copy (`${CLAUDE_PLUGIN_ROOT}`) |
| `data/<plugin-id>/` | persistent plugin data (`${CLAUDE_PLUGIN_DATA}`) |
| `marketplaces/<name>/` | cloned marketplaces |
| `mcpb/` | extracted MCP bundles |
| `synced/` | plugins synced from claude.ai (always under `~/.claude/plugins`) |
| `installed_plugins.json`, `known_marketplaces.json` | install records |

#### Background sessions

| Path | Holds |
| :- | :- |
| `~/.claude/daemon.log` | supervisor log |
| `~/.claude/daemon/roster.json` | running background sessions |
| `~/.claude/jobs/<id>/state.json` | per-session state |
| `~/.claude/jobs/<id>/tmp/` | per-session scratch (`$CLAUDE_JOB_DIR/tmp`) |

Source: [agent-view](https://code.claude.com/docs/en/agent-view#where-state-is-stored).

#### Observed but not documented

- `~/.claude/.last-cleanup`: ISO timestamp, likely of the last retention sweep
- `~/.claude/telemetry/1p_failed_events.<id>.<id>.json`: telemetry events that
  failed to send
- `~/.claude/chrome/chrome-native-host`: native messaging host for Claude in
  Chrome; a `/private/tmp/claude-mcp-browser-bridge-<user>` socket goes with it
- `~/.claude/mcp-needs-auth-cache.json`, `~/.claude/state/`,
  `~/.claude/cache/model-catalog`
- `remote-settings.json.signature.json`, `.signature-iat.json`, `.synced-at`
  and the same signature files for `policy-limits.json`
- no `~/.claude/ide/` directory on this machine (the docs do not describe one)

### Temporary files

Claude Code keeps its own temp files under a per-user directory
([claude-directory](https://code.claude.com/docs/en/claude-directory#session-scratchpad-directory),
[env-vars](https://code.claude.com/docs/en/env-vars)):

| OS | Temp directory |
| :- | :- |
| macOS | `/private/tmp/claude-<uid>/` (base `/tmp`, not `$TMPDIR`) |
| Linux | `/tmp/claude-<uid>/`, or `$TMPDIR/claude-<uid>/` when `$TMPDIR` is set |

- `CLAUDE_CODE_TMPDIR` replaces the base; Claude Code appends
  `/claude-{uid}/`
  ([env-vars](https://code.claude.com/docs/en/env-vars))
- observed: `$TMPDIR` on this Mac is `/var/folders/.../T/`, yet Claude Code
  uses `/private/tmp/claude-501/`
- session scratchpad: a per-session directory inside the temp directory for
  Claude's intermediate files; editable without permission prompts; deleted
  with the session transcript or by the OS (e.g. reboot); `claude purge`
  leaves it alone
  ([claude-directory](https://code.claude.com/docs/en/claude-directory#session-scratchpad-directory))
  * exists only with a claude.ai login on the Anthropic API and
    `enableArtifact` not `false`
  * hooks receive its path in `scratchpad_dir`; the docs example is
    `/tmp/claude-1000/-home-user-my-project/abc123/scratchpad`
    ([hooks](https://code.claude.com/docs/en/hooks#common-input-fields))
  * observed layout on 2.1.352: `/private/tmp/claude-501/s/<12-digit-id>/scratchpad`
- pasted and attached images (after 2.1.274) go to a per-session `images/`
  directory in the temp directory
  ([claude-directory](https://code.claude.com/docs/en/claude-directory#cleaned-up-automatically))
- background Bash output is written to a file that Claude reads with `Read`
  ([interactive-mode](https://code.claude.com/docs/en/interactive-mode#how-backgrounding-works))
  * observed: `/private/tmp/claude-501/<project>/<session-id>/tasks/<task-id>.output`
- a large command's output file is copied to the session's `tool-results`
  folder in `~/.claude/projects/` (2.1.304 changelog fix)
  ([changelog](https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md))
  * observed: oversized tool output is saved as
    `~/.claude/projects/<project>/<session-id>/tool-results/<id>.txt`
- sandboxed Bash can write to the per-user temp directory and `/tmp/claude`
  by default
  ([settings-reference](https://code.claude.com/docs/en/settings-reference#sandbox-filesystem))
- the `v` key in fullscreen rendering writes the conversation to a temporary
  file and opens it in `$VISUAL` or `$EDITOR`
  ([interactive-mode](https://code.claude.com/docs/en/interactive-mode))
- background sessions get `~/.claude/jobs/<id>/tmp/` instead
  ([agent-view](https://code.claude.com/docs/en/agent-view#where-state-is-stored))

### Environment variables that move files

| Variable | Effect |
| :- | :- |
| `CLAUDE_CONFIG_DIR` | replaces `~/.claude`: settings, transcripts, plugins, `.claude.json`, credentials |
| `CLAUDE_CODE_TMPDIR` | replaces the temp base directory |
| `CLAUDE_CODE_DEBUG_LOGS_DIR` | debug log path (default `~/.claude/debug/<session-id>.txt`); debug mode must be on |
| `CLAUDE_CODE_PLUGIN_CACHE_DIR` | plugins root (default `~/.claude/plugins`) |
| `CLAUDE_CODE_PLUGIN_SEED_DIR` | read-only pre-populated plugin directories (containers) |
| `CLAUDE_CODE_PROJECT_DIR_NAME` | fixed `<project>` name under `projects/` (needs `CLAUDE_CONFIG_DIR`) |
| `CLAUDE_CODE_SKIP_PROMPT_HISTORY` | `1` skips writing transcripts and `history.jsonl` |
| `CLAUDE_ENV_FILE` | script sourced before each Bash command |
| `ANTHROPIC_CONFIG_DIR` | directory of Anthropic profiles |

Source: [env-vars](https://code.claude.com/docs/en/env-vars),
[sessions](https://code.claude.com/docs/en/sessions#where-transcripts-are-stored).

- `CLAUDE_CONFIG_DIR` and `CLAUDE_CODE_TMPDIR` are ignored in project and
  local settings `env` (since 2.1.251); set them in the shell, user or
  managed settings
  ([changelog](https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md))
- `CLAUDE_CONFIG_DIR` should be an absolute path; 2.1.352 warns when it starts
  with `~`, which is not expanded
  ([env-vars](https://code.claude.com/docs/en/env-vars),
  [changelog](https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md))
- example for a second account:
  `alias claude-work='CLAUDE_CONFIG_DIR=~/.claude-work claude'`
  ([env-vars](https://code.claude.com/docs/en/env-vars))
- `autoMemoryDirectory` (a setting, not a variable) moves auto memory
  ([memory](https://code.claude.com/docs/en/memory#storage-location))

### Retention and cleanup

- `cleanupPeriodDays` (any settings file): default `30`, minimum `1`; `0`
  fails validation, so use e.g. `3650` for long retention
  ([settings-reference](https://code.claude.com/docs/en/settings-reference#cleanupperioddays))
- the sweep runs in the background after a session starts and deletes the
  paths in [Data cleaned up automatically](#data-cleaned-up-automatically)
  plus the scratchpad; it skips `projects/<project>/memory/` unless the
  directory has been empty for the whole period
  ([claude-directory](https://code.claude.com/docs/en/claude-directory#cleaned-up-automatically))
- the sweep is skipped in `claude -p --bare` and paused when settings cannot
  be parsed
- `desktopSessionCleanupPeriodDays` gives Claude Desktop and Cowork transcripts
  an age limit (default `0`, none)
  ([settings-reference](https://code.claude.com/docs/en/settings-reference#desktopsessioncleanupperioddays))
- turn off transcript writes
  ([claude-directory](https://code.claude.com/docs/en/claude-directory#plaintext-storage)):
  * `CLAUDE_CODE_SKIP_PROMPT_HISTORY=1` (all modes)
  * `claude -p --no-session-persistence` (one run)
  * `persistSession: false` in the TypeScript Agent SDK
- `claude purge <path>` (`--dry-run`, `--yes`, `--all`, `-i`) deletes one
  project's transcripts, auto memory, `tasks/`, `debug/`, `file-history/`
  entries, its `history.jsonl` lines and its `~/.claude.json` entry; it leaves
  `shell-snapshots/`, `backups/` and the temp directory alone (before 2.1.288:
  `claude project purge`)
  ([claude-directory](https://code.claude.com/docs/en/claude-directory#clear-local-data))
- `.heapsnapshot` files from `/heapdump` hold the conversation and credentials;
  neither the sweep nor `purge` removes them
- do not delete `~/.claude.json`, `~/.claude/settings.json`,
  `~/.claude/plugins/`, `.credentials.json`, `agent-memory/`, `jobs/` or
  `daemon/`

### Sources

- [Explore the .claude directory](https://code.claude.com/docs/en/claude-directory)
- [Settings files and precedence](https://code.claude.com/docs/en/settings)
- [Settings reference](https://code.claude.com/docs/en/settings-reference)
- [Managed settings](https://code.claude.com/docs/en/managed-settings)
- [Memory](https://code.claude.com/docs/en/memory)
- [MCP](https://code.claude.com/docs/en/mcp)
- [Authentication](https://code.claude.com/docs/en/authentication#credential-management)
- [Environment variables](https://code.claude.com/docs/en/env-vars)
- [Sessions](https://code.claude.com/docs/en/sessions)
- [Hooks](https://code.claude.com/docs/en/hooks)
- [Interactive mode](https://code.claude.com/docs/en/interactive-mode)
- [Plugins: loading](https://code.claude.com/docs/en/plugins/loading)
- [Agent view](https://code.claude.com/docs/en/agent-view)
- [Data usage](https://code.claude.com/docs/en/data-usage)
- [CHANGELOG.md](https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md)
