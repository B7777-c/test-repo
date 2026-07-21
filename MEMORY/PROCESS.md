# MEMORY Process

Durable decisions live in files. Chat is capture; files are truth.

## Rules

1. **Promote decisions to files** the same session they lock — do not leave policy only in chat.
2. **Locked** means: do not re-litigate unless Chris explicitly reopens. Update the file, then act.
3. **Handoffs** must point at files, not restate the whole stack.
4. New agents: read `MEMORY/LOCKED.md` → `MEMORY/ROUTING.md` → `MEMORY/STATE.md` before planning.

## File map

| File | Role |
|------|------|
| `MEMORY/LOCKED.md` | Immutable-until-reopened decisions |
| `MEMORY/ROUTING.md` | Cursor vs Telegram / light vs deep |
| `MEMORY/COST.md` | Wallet A / Wallet B |
| `MEMORY/STATE.md` | Current ops status + next hit |
| `MEMORY/log/` | Dated handoff / session notes |
| `ACCOUNTANT/` | Scored session reviews |

## Session start (Neo)

1. Load LOCKED + ROUTING + COST + STATE.
2. Confirm channel (Cursor vs Telegram light/deep).
3. Do one job; promote any new locks before handoff.
