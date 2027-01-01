---
'@cyberuni/upx': patch
---

Accept `-y` and `--yes` before the package, as `npx` does, so `npx -y <pkg>@<range>` works when `npx` is replaced with `upx`. Both exited with `unknown flag`. On a miss the flag is passed to `npx`, which then installs without asking.
