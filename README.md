# c⌐■■vs

Terminal session receipts for physical receipt printers.

Every command you run, printed on thermal paper. Your shell history made tangible.

```
    the commands flow like water
    through pipes and shells and time
    but paper holds the memory
    of every single line

    a click, a whir, a ribbon
    of thermal truth unfolds
    the work you did in silence
    now physically extolled

    no cloud will hold these secrets
    no server owns your past
    just paper in your pocket
    proof that the work will last
```

## What is this?

c⌐■■vs captures work sessions and prints executive summaries to thermal receipt printers. LLM summarization (haiku/gemini) distills raw events into what was accomplished.

Print receipts when:
- a Linear issue is closed
- a plan is finished
- a Claude Code session completes
- a terminal session ends

## Receipt Template

my glasses

```
╔════════════════════════════╗
║      WORK RECEIPT          ║
║  <TIMESTAMP>               ║
╠════════════════════════════╣
║  <LINEAR_ISSUE>            ║
║  <USER>                    ║
╠════════════════════════════╣
║                            ║
║  <EXECUTIVE_SUMMARY>       ║
║                            ║
╠════════════════════════════╣
║  <METRICS>                 ║
╠════════════════════════════╣
║  <STATUS>                  ║
╚════════════════════════════╝
        ✂ - - - - - - -
```

## Architecture

```
capture                    store                    output
───────────────────────────────────────────────────────────
zsh hooks            ─┐
claude hooks         ─┼──▶  ~/.receipts/  ──┬──▶  thermal printer
linear state change  ─┤     (JSONL)         │     (ESC/POS)
plan completion      ─┘                     └──▶  haiku summary
```

## Directory Structure

```
~/.receipts/
├── sessions/     # terminal sessions
├── claude/       # claude code sessions
├── linear/       # linear issue receipts
├── plans/        # plan receipts (linked to linear)
└── summaries/    # executive summaries
```

## Commands

```zsh
ceevs print <file>     # print receipt
ceevs watch            # auto-print on triggers
ceevs linear <issue>   # print linear issue receipt
ceevs plan <name>      # print plan receipt
ceevs test             # test print
ceevs feed             # feed + cut
ceevs status           # printer status
```

## Installation

See `project.md` for full setup. Quick start:

1. Add receipt hooks to `~/.zshrc`
2. Add Claude hooks to `~/.claude/settings.json`
3. Connect thermal printer
4. `ceevs test`

## Why?

- tangible proof of work
- close a Linear issue → get a receipt
- finish a plan → get a receipt
- satisfying thermal printer sounds
- your history, on paper, in your pocket

## License

Public domain. Your history belongs to you.
