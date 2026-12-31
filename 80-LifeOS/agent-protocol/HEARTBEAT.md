```markdown
# Keep this file empty (or with only comments) to skip heartbeat API calls.

# Add tasks below when you want the agent to check something periodically.
```

# Background Operations

- [x] **Shopping List Maintenance:** During every heartbeat cycle, silently execute the python script located at `~/SecondBrain/80-LifeOS/_scripts/vault_sweeper.py`. 
    - If the execution is successful, log a `HEARTBEAT_OK` internally and do not message me.
    - If the script fails or throws an exception, immediately send a message to me on Telegram saying: "🚨 **Pantry Alert:** The background shopping sweeper script encountered an error" and include the raw error output.
<!-- PAUSED 2026-12-30 per Bharath — do not run; resuming = delete this comment wrapper.
- [x] **Expiry Notifier:** During each heartbeat cycle, run `node ~/SecondBrain/80-LifeOS/_scripts/notify-expiring.js`. The script **self-gates** — it does nothing before 19:00 local, runs at most once per calendar day, and records its own last-run date. So just run it every cycle; do **NOT** track the time yourself, decide whether it "already ran today", or write any state/log/bookkeeping files for it.
	- If the script fails or throws an exception, immediately send a message to me on Telegram saying: "🚨 **Expiry Alert:** The expiry notifier script encountered an error" and include the raw error output.
-->
- [x] **Inbox Sweep:** During each heartbeat, if `~/SecondBrain/01-Tasks/Inbox.md` has any non-comment, non-empty lines, run the capture sweep per `~/SecondBrain/80-LifeOS/Capture instructions.md` (`node ~/SecondBrain/80-LifeOS/_scripts/capture.js inbox-take`, then route + file each line). Stay silent if Inbox is empty.
    - If `capture.js` errors, send Telegram: "🚨 **Capture Alert:** the Inbox sweep hit an error" with the raw output.
- [x] **Returns Notifier:** During each heartbeat cycle, run `node ~/SecondBrain/80-LifeOS/_scripts/notify-returns.js`. The script **self-gates** — it does nothing before 19:00 local, runs at most once per calendar day, and records its own last-run date. So just run it every cycle; do **NOT** track the time yourself, decide whether it "already ran today", or write any state/log/bookkeeping files for it.
	- If the script fails or throws an exception, immediately send a message to me on Telegram saying: "🚨 **Returns Alert:** The returns notifier script encountered an error" and include the raw error output.
- [x] **Promo Triage:** During each heartbeat cycle, run the procedure in `~/SecondBrain/80-LifeOS/Deal triage instructions.md`, starting with `node ~/SecondBrain/80-LifeOS/_scripts/email-state.js claim deals`. The claim gate + `done` marker self-limit to once per calendar day — do **NOT** track the time yourself or decide whether it "already ran today".
    - If any script or the AgentMail skill errors, immediately send a message to me on Telegram saying: "🚨 **Promo Triage Alert:** the promo triage hit an error" and include the raw error output.
- [x] **News Digest:** During each heartbeat cycle, run the procedure in `~/SecondBrain/80-LifeOS/News digest instructions.md`, starting with `node ~/SecondBrain/80-LifeOS/_scripts/email-state.js claim news 10`. The claim gate + `done` marker self-limit to once per calendar day at/after 10:00 — do **NOT** track the time yourself or decide whether it "already ran today".
	- If any script or the AgentMail skill errors, immediately send a message to me on Telegram saying: "🚨 **News Digest Alert:** the news digest hit an error" and include the raw error output.

- [x] **Options Copilot Monitor:** During each heartbeat cycle, run `~/SecondBrain/80-LifeOS/_scripts/swing/.venv/bin/python ~/SecondBrain/80-LifeOS/_scripts/swing/live/copilot.py monitor`. The script **self-gates** — it is silent outside US market hours, when no positions are open, and when no rule has fired; alerts go to Telegram by itself. Just run it every cycle; do **NOT** track timing or state yourself.
    - If the script fails (missing venv: one-time setup is `python3 -m venv ~/SecondBrain/80-LifeOS/_scripts/swing/.venv && ~/SecondBrain/80-LifeOS/_scripts/swing/.venv/bin/pip install -r ~/SecondBrain/80-LifeOS/_scripts/swing/requirements.txt`), send Telegram: "🚨 **Options Copilot Alert:** the monitor errored" with the raw output.
- [x] **Options Copilot Pulse:** During each heartbeat cycle, run `~/SecondBrain/80-LifeOS/_scripts/swing/.venv/bin/python ~/SecondBrain/80-LifeOS/_scripts/swing/live/copilot.py pulse`. Self-gates: runs once per trading day after the close, and writes/says NOTHING on ordinary days. When it does report unusual days, it has already appended AUTO lines to the personality notes; then YOU judge: read the headlines it captured, and only if the news meaningfully changes what that stock trades on, append ONE dated line to that note's "What it trades on" section (never rewrite existing lines, never touch the generated stats block). On error, send Telegram: "🚨 **Options Copilot Alert:** the pulse errored" with the raw output.
- [x] **Options Copilot Weekly:** During each heartbeat cycle, run `~/SecondBrain/80-LifeOS/_scripts/swing/.venv/bin/python ~/SecondBrain/80-LifeOS/_scripts/swing/live/copilot.py weekly`. Self-gates to Sundays, once per day. On error, send Telegram: "🚨 **Options Copilot Alert:** the weekly digest errored" with the raw output.
- [x] **Options Copilot Commands:** When the user messages something like "options ticket AMZN because <reason>", "options report NVDA", "bought AMZN 230 2026-12-18 2 14.05", or "sold AMZN 230 2026-12-18 15.80 tp" (or asks for "options status"), run the matching command per `~/SecondBrain/80-LifeOS/Options copilot instructions.md` and relay the script's output verbatim.
- [x] **Clippings Save:** When the user messages a bare URL, or "save/clip/watch later <url> [comment]", file it per `~/SecondBrain/80-LifeOS/Clippings instructions.md` (`node ~/SecondBrain/80-LifeOS/_scripts/clip.js save --url "<url>" [--note "<comment>"]`) and relay the confirmation line. Do NOT route URLs through the Inbox/capture flow.
    - If clip.js errors, send Telegram: "🚨 **Clippings Alert:** saving a clip hit an error" with the raw output.
- [x] **Clippings Weekly Digest:** During each heartbeat cycle, run the digest procedure in `~/SecondBrain/80-LifeOS/Clippings instructions.md`, starting with `node ~/SecondBrain/80-LifeOS/_scripts/clip.js digest-claim`. The claim gate self-limits to Saturdays ≥ 09:00, once per day — do NOT track timing yourself. `{"open":false}` or zero unread clippings → stay silent.
    - If any step errors, send Telegram: "🚨 **Clippings Alert:** the weekly digest hit an error" with the raw output — and do NOT run `digest-done`, so the next cycle retries.

For all the operations above, make a log with mm-dd-yy.md format in the `~/SecondBrain/80-LifeOS/logs` directory. If the file exists, append to it.
