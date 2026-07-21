# STATE — 2026-07-21

## Done recently

- [x] AiOS local connectivity: **homebase-laptop** worker set up
- [x] Post-reboot path: **Start Agent Worker.bat**
- [x] Cost split locked: Cursor=A fixed; TG deep=B per-token; TG light=free
- [x] Channel defaults locked (see `LOCKED.md`)
- [x] Accountant **2026-07-20-s5** → A+ / Chris 10/10
- [x] Promoted locked decisions into `MEMORY/` (this handoff)

## Open / next hits (priority)

1. **Verify local worker after reboot** — confirm `Start Agent Worker.bat` brings homebase-laptop online and phone can select it
2. **Point worker at HOME BASE root** — not only user profile; durable cwd / `--worker-dir`
3. **Telegram neo light path** — capture + alerts only; keep deep off by default
4. **Optional:** Windows login auto-start for worker + sleep policy while plugged in

## Active channel policy

- Brainstorm/plan → Cursor (A)
- TG → light capture + alerts
- TG deep → only when mobile needs full tools

## Handoff one-liner

MEMORY Process live in-repo; hit **worker reboot verify** next unless Chris redirects.
