# c⌐■■vs - Claude Instructions

## Project Overview

c⌐■■vs (cli: `ceevs`) prints executive summary receipts to physical thermal printers. It captures events via zsh hooks, Claude Code hooks, and Linear state changes, then summarizes via haiku and prints to ESC/POS thermal printers.

Receipts can be triggered by:
- terminal session end
- Claude Code session stop
- Linear issue closure
- plan completion (plans link to Linear issues)

## Key Principles

- event-based, never poll or sleep
- use zsh for all shell operations
- receipts are yours - no telemetry, no cloud, local only
- lightweight LLM summarization (haiku preferred for cost)
- thermal printer output must be readable on 58mm/80mm paper
- plans are always associated with Linear issues

## Architecture

```
capture layer          storage layer         output layer
─────────────────────────────────────────────────────────
zsh hooks        ─┐
claude hooks     ─┼──▶ ~/.receipts/ ──┬──▶ thermal printer
linear webhooks  ─┤    (JSONL)        │    (ESC/POS)
plan completion  ─┘                   └──▶ haiku/gemini
                                           (summaries)
```

## File Locations

- `~/.receipts/sessions/` - terminal session receipts
- `~/.receipts/claude/` - claude code session receipts
- `~/.receipts/linear/` - linear issue receipts
- `~/.receipts/plans/` - plan completion receipts (linked to linear)
- `~/.receipts/summaries/` - LLM summaries
- `~/.claude/scripts/receipt-*.zsh` - helper scripts
- `~/dev/ceevs/` - project source

## Receipt Format

JSONL with events:
- `session_start` - pid, tty, pwd, timestamp
- `cmd` - typed, expanded, exit, duration, pwd, timestamp
- `session_end` - timestamp
- `linear_issue` - issue_id, title, state, assignee, timestamp
- `plan_complete` - plan_name, linear_issue_id, todos, timestamp

## Linear + Plan Integration

Plans should always reference a Linear issue:

```json
{"event":"plan_start","plan_name":"add-auth","linear_issue":"LIN-123","timestamp":"..."}
{"event":"todo","content":"implement login form","status":"completed","timestamp":"..."}
{"event":"todo","content":"add JWT validation","status":"completed","timestamp":"..."}
{"event":"plan_complete","linear_issue":"LIN-123","todos_completed":2,"timestamp":"..."}
```

When a plan completes:
1. Mark associated Linear issue as done (optional)
2. Generate receipt with plan details + linked issue
3. Summarize via haiku
4. Print physical receipt

## Printer Protocol

ESC/POS commands for thermal printers:
- `\x1b\x40` - initialize
- `\x1b\x61\x01` - center align
- `\x1d\x56\x00` - full cut
- Text wrapping at 32/48 chars depending on paper width

## Commands

```
ceevs print [file]      - print receipt from session file
ceevs watch             - watch for new sessions, print on complete
ceevs feed              - feed paper and cut
ceevs status            - printer status
ceevs test              - print test receipt
ceevs list              - list recent sessions
ceevs linear [issue-id] - print receipt for linear issue
ceevs plan [name]       - print receipt for completed plan
```

## Summarization

Use haiku by default for session summaries:
- cheap, fast, good enough
- fallback to local summary (just list commands) if unavailable
- gemini as alternative option

## Don't

- don't add unnecessary dependencies
- don't require network for core functionality
- don't store receipts anywhere but local filesystem
- don't use polling - use inotify/fswatch for watch mode
- don't create plans without a Linear issue reference
