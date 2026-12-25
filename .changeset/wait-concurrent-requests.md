---
"@kitlangton/terminal-control": patch
---

A pending `termctrl wait` no longer blocks other commands on the session: `send`, `show`, `status`, `save`, and `stop` are served while it watches for text, a concurrent `send` can produce the output the wait is waiting for, and `termctrl list` queries sessions concurrently with a bounded wait so one session cannot stall discovery.
