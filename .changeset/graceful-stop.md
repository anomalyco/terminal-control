---
"@kitlangton/terminal-control": patch
---

`termctrl stop` is now graceful: it sends `SIGTERM` to the session application's process group and waits up to two seconds for shutdown handlers to clean up, escalating to `SIGKILL` only if the application is still running.
