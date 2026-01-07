# c⌐■■vs - Project Specification

## Vision

Physical executive summaries for your work. Terminal sessions, Linear issues, completed plans - all printed as tangible receipts.

Not a command log. An **executive summary** of what was accomplished.

```
╔══════════════════════════════╗
║      WORK RECEIPT            ║
║  2026-01-07 10:30 EST        ║
╠══════════════════════════════╣
║  LIN-142: Auth System        ║
║  znorman                     ║
╠══════════════════════════════╣
║                              ║
║  Implemented JWT-based       ║
║  authentication with         ║
║  refresh token rotation.     ║
║  Added login/logout forms    ║
║  and session middleware.     ║
║                              ║
╠══════════════════════════════╣
║  FILES: 12 changed           ║
║  COMMITS: 3                  ║
║  DURATION: 2h 34m            ║
╠══════════════════════════════╣
║  STATUS: DONE                ║
╚══════════════════════════════╝
        ✂ - - - - - - -
```

## Achievements (2026-01-07)

- [x] Named the project: c⌐■■vs (glasses as eyes watching your work)
- [x] Wrote the poem
- [x] Zsh receipt capture system in `~/.zshrc`
  - preexec/precmd hooks capture typed + expanded commands
  - JSONL format with timestamps, exit codes, duration
  - Session-based files in `~/.receipts/sessions/`
  - TRAPEXIT for session finalization
- [x] Claude Code integration in `~/.claude/settings.json`
  - SHELL set to /bin/zsh
  - PostToolUse hook writes to `~/.receipts/claude/`
  - Stop hook triggers summarization
- [x] Helper scripts in `~/.claude/scripts/`
  - `receipt-writer.zsh` - writes commands to history + receipts
  - `receipt-summarize.zsh` - generates LLM summaries (haiku/gemini/none)
- [x] CLI scaffold `src/ceevs` (zsh)
  - print, watch, test, feed, list, status commands
  - ESC/POS output formatting
  - 58mm/80mm paper width support
- [x] Extended zsh history (EXTENDED_HISTORY, INC_APPEND_HISTORY)
- [x] Project docs: README.md, CLAUDE.md, project.md

## Current Context

**What's working**:
- Receipt capture is live in zsh - every command logged to JSONL
- Claude Code commands captured separately
- Summarization scripts ready (need haiku API access to test)
- CLI can format and preview receipts

**What's not connected yet**:
- Physical thermal printer (testing tomorrow)
- Linear webhook integration
- Plan → Linear issue linking
- Auto-print triggers

**Key files**:
- `~/.zshrc` - receipt capture hooks
- `~/.claude/settings.json` - Claude Code hooks
- `~/.claude/scripts/receipt-*.zsh` - helper scripts
- `~/dev/ceevs/src/ceevs` - CLI

## Next Steps

### Tomorrow: Printer Testing
- [ ] Connect thermal receipt printer
- [ ] Identify device path (`/dev/usb/lp0` or similar)
- [ ] Run `ceevs test` to verify ESC/POS output
- [ ] Adjust paper width / char count if needed
- [ ] Test full flow: session → receipt → print

### After Printer Works
- [ ] Wire up Linear MCP for issue state changes
- [ ] Implement plan → Linear issue linking
- [ ] Test haiku summarization end-to-end
- [ ] Add watch mode with inotify

---

## Receipt Philosophy

Receipts are **executive summaries**, not logs:
- What was accomplished (not every command)
- Business context (Linear issue title/description)
- Outcome (success/failure, what changed)
- Duration and scope metrics

The LLM summarizer (haiku) generates the summary from raw data.

## Data Flow

```
Raw Events                    Summary                      Receipt
───────────────────────────────────────────────────────────────────
commands, exit codes    ──▶   haiku summarizes     ──▶   thermal print
linear issue details          what was done              executive summary
plan todos completed          in 2-3 sentences
git commits
```

## Components

### 1. Capture Layer (implemented)

**Zsh Hooks** (`~/.zshrc`)
- `preexec` / `precmd` - capture commands + exit codes
- `TRAPEXIT` - finalize session

**Claude Code Hooks** (`~/.claude/settings.json`)
- `PostToolUse[Bash]` - capture claude-executed commands
- `Stop` - finalize and trigger summary

**Linear Integration**
- Webhook on issue state change → Done
- MCP tool to fetch issue details

**Plan Tracking**
- Plans linked to Linear issues
- Todo completion events

### 2. Storage Layer (implemented)

**JSONL Format** - raw events
```json
{"event":"session_start","timestamp":"...","pid":1234,"pwd":"..."}
{"event":"cmd","timestamp":"...","cmd":"npm test","exit":0,"duration":5}
{"event":"linear_issue","id":"LIN-142","title":"Auth System","state":"done"}
{"event":"plan_complete","linear_issue":"LIN-142","todos_completed":4}
{"event":"session_end","timestamp":"..."}
```

**Directory Structure**
```
~/.receipts/
├── sessions/      # Terminal sessions (raw JSONL)
├── claude/        # Claude Code sessions (raw JSONL)
├── linear/        # Linear issue receipts
├── plans/         # Plan completion receipts (linked to linear)
└── summaries/     # Executive summaries (markdown)
```

### 3. Summarization Layer

**Input**: Raw JSONL events
**Output**: Executive summary (2-3 sentences)

**Prompt Template**:
```
Summarize this work session as an executive summary for a receipt.
Focus on WHAT was accomplished, not HOW.
Be concise (2-3 sentences max).
Include the outcome (success/failure).

Context:
- Linear Issue: {title}
- Commands: {count} executed
- Duration: {duration}
- Exit codes: {success_rate}% success

Raw events:
{events}
```

**Models**:
- haiku (default) - fast, cheap, good enough
- gemini - alternative
- none - skip summary, just print stats

### 4. Printer Layer (TODO)

**Hardware**
- 58mm or 80mm thermal receipt printer
- USB or serial connection
- ESC/POS compatible

**Receipt Template**
```
┌────────────────────────────────┐
│ [HEADER]                       │
│ WORK RECEIPT                   │
│ timestamp                      │
├────────────────────────────────┤
│ [CONTEXT]                      │
│ Linear issue / plan name       │
│ user                           │
├────────────────────────────────┤
│ [EXECUTIVE SUMMARY]            │
│ 2-3 sentence LLM summary       │
│ of what was accomplished       │
├────────────────────────────────┤
│ [METRICS]                      │
│ files, commits, duration       │
├────────────────────────────────┤
│ [STATUS]                       │
│ DONE / IN PROGRESS / FAILED    │
└────────────────────────────────┘
```

## Linear + Plan Integration

Plans are ALWAYS associated with a Linear issue:

```
Linear Issue (LIN-142: Auth System)
    │
    └── Plan: "implement-auth"
            ├── Todo: implement login form ✓
            ├── Todo: add JWT validation ✓
            ├── Todo: session middleware ✓
            └── Todo: write tests ✓
                    │
                    └── Receipt printed on completion
```

**Workflow**:
1. Create Linear issue for work
2. Start plan linked to issue
3. Work (commands captured)
4. Complete plan todos
5. Receipt generated with:
   - Linear issue context
   - Executive summary of work
   - Metrics (duration, files, commits)
6. Print physical receipt

## Implementation Plan

### Phase 1: Core CLI ✓

- [x] `ceevs` CLI scaffold (zsh)
- [x] `ceevs print <file>` - print single receipt
- [x] `ceevs test` - print test receipt
- [x] ESC/POS formatter
- [ ] Executive summary template refinement

### Phase 2: Printer Testing (tomorrow)

- [ ] Connect physical printer
- [ ] Verify ESC/POS commands work
- [ ] Test paper feed + cut
- [ ] Adjust formatting for actual paper

### Phase 3: Summarization

- [ ] haiku integration for summaries
- [ ] Summary prompt tuning
- [ ] Fallback to stats-only

### Phase 4: Linear Integration

- [ ] `ceevs linear <issue-id>` - print issue receipt
- [ ] Webhook listener for issue state changes
- [ ] Auto-print on issue → Done

### Phase 5: Plan Integration

- [ ] Plan start/complete events
- [ ] Link plans to Linear issues
- [ ] `ceevs plan <name>` - print plan receipt

### Phase 6: Watch Mode

- [ ] `ceevs watch` - inotify-based watcher
- [ ] Auto-print on triggers
- [ ] Configurable triggers (session end, issue done, plan complete)

## Configuration

`~/.config/ceevs/config.toml`
```toml
[printer]
device = "/dev/usb/lp0"
width = 58  # mm (58 or 80)
vendor_id = 0x0416
product_id = 0x5011

[summarizer]
model = "haiku"  # haiku, gemini, none
enabled = true
max_tokens = 100

[receipt]
show_metrics = true
show_status = true
header = "WORK RECEIPT"

[triggers]
session_end = false      # print on terminal session end
claude_stop = true       # print on claude session stop
linear_done = true       # print when linear issue → done
plan_complete = true     # print when plan completes
```

## Sample Receipts

### Session Receipt
```
╔════════════════════════════╗
║      WORK RECEIPT          ║
║  2026-01-07 14:30 EST      ║
╠════════════════════════════╣
║  Terminal Session          ║
║  znorman@workstation       ║
╠════════════════════════════╣
║                            ║
║  Debugged failing API      ║
║  tests and fixed race      ║
║  condition in cache layer. ║
║                            ║
╠════════════════════════════╣
║  CMDS: 23  DURATION: 45m   ║
║  SUCCESS: 87%              ║
╚════════════════════════════╝
```

### Linear Issue Receipt
```
╔════════════════════════════╗
║      WORK RECEIPT          ║
║  2026-01-07 16:00 EST      ║
╠════════════════════════════╣
║  LIN-142: Auth System      ║
║  Assigned: znorman         ║
╠════════════════════════════╣
║                            ║
║  Implemented complete      ║
║  JWT authentication with   ║
║  refresh tokens, login UI, ║
║  and session management.   ║
║                            ║
╠════════════════════════════╣
║  FILES: 12  COMMITS: 3     ║
║  DURATION: 2h 34m          ║
╠════════════════════════════╣
║  STATUS: DONE              ║
╚════════════════════════════╝
```

### Plan Receipt
```
╔════════════════════════════╗
║      WORK RECEIPT          ║
║  2026-01-07 16:00 EST      ║
╠════════════════════════════╣
║  Plan: implement-auth      ║
║  Issue: LIN-142            ║
╠════════════════════════════╣
║                            ║
║  Completed all 4 tasks:    ║
║  login form, JWT, session  ║
║  middleware, and tests.    ║
║  All tests passing.        ║
║                            ║
╠════════════════════════════╣
║  TODOS: 4/4 complete       ║
║  DURATION: 2h 34m          ║
╠════════════════════════════╣
║  STATUS: DONE              ║
╚════════════════════════════╝
```

## Prior Art

- `script` command - captures terminal sessions
- `asciinema` - records terminal sessions
- `atuin` - shell history sync
- Receipt printer art projects
- POS systems

## Resources

- ESC/POS reference: https://reference.epson-biz.com/modules/ref_escpos/
- python-escpos: https://python-escpos.readthedocs.io/
- escpos (rust): https://crates.io/crates/escpos
- Linear API: https://developers.linear.app/docs
