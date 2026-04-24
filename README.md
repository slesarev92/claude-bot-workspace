# Claude Bot Workspace

> File-based memory workspace template for Claude Code, optimized for Telegram bot integration.

## What is this

A workspace template for Claude Code that implements "memory on files" without external plugins or databases. One `CLAUDE.md` acts as the orchestrator, a handful of directories hold different content types, and reminders live as structured markdown files with frontmatter.

The template works two ways: locally with Claude Code (point the CLI or IDE at the directory) or through a Telegram bot such as [linuz90/claude-telegram-bot](https://github.com/linuz90/claude-telegram-bot), where the agent handles your messages and treats this directory as its long-term memory.

Nothing in this repo is specific to a given bot or scheduler — it's just a workspace layout plus one well-tuned `CLAUDE.md`. The moving parts around it (bot, scheduler, voice transcription) stay in your own infrastructure.

## Philosophy

Why files instead of plugins like `claude-mem` or external databases:

- **Transparent** — everything is visible in a normal file manager.
- **Grep-able** — ripgrep finds anything in milliseconds.
- **Git-trackable** — full change history for free.
- **No vendor lock-in** — works with any Claude Code setup.
- **Portable** — copy the folder, carry it to another machine.

## Structure

```
.
├── CLAUDE.md                 # main instructions to the agent (auto-loaded)
├── about-me.md               # your personal context (create from .example)
├── continuity.md             # rolling memory of past sessions (create from .example)
├── docs/
│   ├── protocols/
│   │   ├── reminder-trigger.md   # [REMINDER_TRIGGER] handler protocol
│   │   ├── morning-brief.md      # [MORNING_BRIEF] handler protocol
│   │   ├── weekly-report.md      # Sunday self-report (extends morning brief)
│   │   └── continuity.md         # rules for maintaining continuity.md
│   ├── formats/
│   │   └── frontmatter.md        # frontmatter schemas for all file types
│   └── external-services.md      # curl/WebFetch quick references
├── notes/                    # structured notes
├── inbox/                    # quick thoughts to process later
├── reminders/                # active reminders with frontmatter
├── projects/                 # project folders; each may have its own CLAUDE.md
└── journal/                  # daily entries
```

`CLAUDE.md` stays compact (~100 lines) by pointing at `docs/` for full protocol details — the agent reads them on-demand.

## How CLAUDE.md orchestrates behavior

The agent recognizes four classes of user messages and routes each to a different action:

1. **Save intent** ("save this", "note:", bare declarative idea) → creates a file in `notes/` or `inbox/` with frontmatter.
2. **Question** ("what did I say about X?") → ripgrep across notes, answers with source references.
3. **Reminder request** ("remind me in 2 hours") → creates a file in `reminders/` with `remind_at` frontmatter. Does **not** send the reminder itself — that's the scheduler's job.
4. **Task** ("do X for me") → acts like a normal agent using shell and file tools.

In addition, two **system triggers** drive scheduler-driven behavior:

- `[REMINDER_TRIGGER] <path>` — wakes the agent with a path to an active reminder. The agent reads the file, formulates a natural-language reminder, sends it, then flips the frontmatter to `status: sent`. For recurring reminders it also creates the next occurrence file. Full procedure: `docs/protocols/reminder-trigger.md`.
- `[MORNING_BRIEF]` — triggers a short daily brief compiled from the journal, recent notes, pending reminders, and inbox size. On Sundays, the protocol extends it with a weekly self-report (`docs/protocols/weekly-report.md`). Full procedure: `docs/protocols/morning-brief.md`.

**These triggers require an external scheduler.** No scheduler is included in this repo — you implement it as a systemd timer, cron job, or similar that scans `reminders/` once per minute and injects these trigger messages into whatever bot you use.

## Quick start

```bash
git clone https://github.com/slesarev92/claude-bot-workspace.git ~/workspace
cd ~/workspace
cp about-me.md.example about-me.md
cp continuity.md.example continuity.md
# edit about-me.md with your details
```

Then, depending on how you use it:

- **Local Claude Code**: point your Claude Code project at `~/workspace`.
- **Telegram bot** (e.g. [linuz90/claude-telegram-bot](https://github.com/linuz90/claude-telegram-bot)): set `CLAUDE_WORKING_DIR=/path/to/workspace` in the bot's `.env`.

## What you need separately

For the minimum viable setup — memory, notes, questions, saving thoughts — this workspace alone is enough. Claude Code reads `CLAUDE.md` and does the rest.

For the full experience — active reminders and morning briefs — you also need:

- **A Telegram bot built on Claude Agent SDK.** [linuz90/claude-telegram-bot](https://github.com/linuz90/claude-telegram-bot) is the reference implementation.
- **A scheduler.** A minutely cron or systemd timer that walks `reminders/`, finds files where `status: pending` and `remind_at <= now`, and either sends the reminder directly to Telegram or — cleaner — injects `[REMINDER_TRIGGER] <path>` messages into the bot through a file-watcher queue. The same scheduler fires `[MORNING_BRIEF]` once per day.

**Architectural note:** neither the scheduler nor the bot adapter is included here — they're local infrastructure and the right shape depends on your stack. A reference implementation may be published as a companion repo in the future.

## Customization

- **Tone and personality** — edit `about-me.md`.
- **Long-term memory** — edit `continuity.md` (the agent also updates it automatically when something meaningful happens).
- **Project-specific rules** — create `projects/<name>/CLAUDE.md`. It overrides the top-level `CLAUDE.md` when the agent is working inside that project.
- **Frontmatter schema** — if you change the format of notes or reminders, update the corresponding block in `CLAUDE.md` so the agent knows.

## What changed in v0.2

Refactor from v0.1 based on production use. The workspace is functionally equivalent but structured differently:

- **`CLAUDE.md` restructured via progressive disclosure** (194 → 96 lines). The orchestrator stays short; details live in `docs/`.
- **Protocol details moved to `docs/protocols/`** — `[REMINDER_TRIGGER]`, `[MORNING_BRIEF]`, `continuity.md` rules, and a new Sunday `weekly-report.md` are full protocols with step-by-step procedures the agent reads on demand.
- **Frontmatter formats moved to `docs/formats/frontmatter.md`** — single source of truth for `notes/`, `inbox/`, `journal/`, and `reminders/` schemas.
- **External services moved to `docs/external-services.md`** — curl/WebFetch quick references.
- **Hardened instructions after real-world regressions:**
  - Save block now explicitly instructs the agent to use the `Write` tool before confirming to the user. Without this, the agent occasionally replied "saved" without actually creating the file.
  - "Silence during work" rule in both trigger protocols (prevents narration leaks like "reading protocol... sending" to the user).
  - `ask_user` MCP explicitly forbidden inside `[REMINDER_TRIGGER]` (reminders are plain text, not yes/no prompts).

### Migration from v0.1

If you forked v0.1 and customized `CLAUDE.md`, the structure is different now — review your customizations against the new `docs/` layout. In particular:
- Anything you added about reminder-trigger behavior belongs in `docs/protocols/reminder-trigger.md`.
- Anything about morning brief content belongs in `docs/protocols/morning-brief.md`.
- Frontmatter tweaks belong in `docs/formats/frontmatter.md`.

The `CLAUDE.md` top-level should only point at those files, not inline the protocols.

## Credits

- Base bot: [linuz90/claude-telegram-bot](https://github.com/linuz90/claude-telegram-bot).
- Approach: inspired by treating Claude Code as a personal assistant rather than just a coding agent.
- Philosophy of file-based memory: a deliberate contrast to plugin-based solutions like `claude-mem`.

## License

MIT — free to fork, adapt, integrate. See [LICENSE](LICENSE).
