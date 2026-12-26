---
"@cyberuni/upx": minor
---

The package moved from `@repobuddy/upx` to `@cyberuni/upx`, and the old name gets no more releases.

- Global install: run `npm rm -g @repobuddy/upx` first, then `npm i -g @cyberuni/upx`. Both install a `upx` command, so npm fails with `EEXIST` while the old one is there.
- Library use: depend on and import `@cyberuni/upx` instead of `@repobuddy/upx`.
