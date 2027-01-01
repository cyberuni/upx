---
title: Measurements
description: What each runner costs per call, measured rather than asserted, and why the speedup is smaller than it used to be.
---

Numbers on this page were measured on the machine and toolchain named below. **Re-run them before
quoting them.** The gap between `npx` and `upx` depends heavily on the npm version, and it has
narrowed considerably as npm has got faster.

## Method

- **Subject:** `gherkin-cli@0.2.1`, invoked as `validate a.feature` on a one-scenario file — a real
  CLI doing trivial work, so the measurement is dominated by start-up rather than by the task.
- **Sampling:** 3 discarded warm-up runs, then 21 timed runs per path; the table reports the
  **median**, with min/max as the spread.
- **Cache state:** warm. The npx cache was populated by a serial run before timing, so the `npx` rows
  are its *best* case, not a cold-start worst case.
- **Environment:** Node v26.7.0, npm 12.0.2, pnpm 12.31.0, `@cyberuni/upx` 0.4.1 installed from npm,
  Linux 6.12 (KVM, Ubuntu 24.04, 4 vCPU). Load average stayed between 0.36 and 0.84 for the run.

## Results

| Path | Median | Min–max | vs `npx` |
| --- | --- | --- | --- |
| `npx <cli>@<version>` | 484ms | 462–527ms | 1.0× |
| `npx --no-install` (cached) | 497ms | 462–528ms | 1.0× |
| `pnpm exec <cli>` | 78ms | 72–85ms | 6.2× |
| **`upx <cli>@<range>` (local hit)** | **104ms** | 97–110ms | **4.7×** |
| `upx` miss → `npx` fallback | 602ms | 584–632ms | 0.8× |
| `node_modules/.bin/<cli>` | 57ms | 53–63ms | 8.5× |
| `node -e ''` (cold-start floor) | 23ms | 20–26ms | 21.0× |

## Reading the table

**`upx` is ~4.7× faster than `npx`, not 10×.** Earlier figures for this tool claimed roughly 1s for
`npx` and a 10× win. On npm 12 a warm `npx` call is ~484ms, so the same absolute `upx` time is a much
smaller multiple. The ordering against `npx` is unchanged; the headline number is not. If you are
reading an older claim of 10×, it was measured against a slower npm.

**A miss is worse than never having tried.** The fallback path pays `upx`'s own start-up *and then*
the full `npx` cost — 602ms against 484ms for calling `npx` directly. `upx` is a win only when it
hits. Point it at ranges you know are installed; a range that usually misses is a pessimisation.

**`pnpm exec` is fast here**, 78ms median on pnpm 12.31.0, and it only works where the package is a
declared dependency. A declared dependency is still better served by the package manager than by
`upx`.

**`npx --no-install` does not help on this run.** With a warm cache, the median is 497ms against
484ms for plain `npx`, and the two spreads overlap. The cost is npm's own start-up, not the registry.

**The floor is ~57ms**, the direct `.bin` call — node's 23ms cold start plus the CLI's own load. That
is what `upx` is spending 104ms to approximate without hardcoding a path or a version.

## Where `upx`'s own 47ms goes

`upx` adds ~47ms over the direct `.bin` call: one extra node process (~23ms) plus walking ancestor
`node_modules` directories and reading the matching `package.json`.

A **global** hit costs more. Locating the global root shells out to `npm root -g`, measured at 80ms
median here — comparable to everything else `upx` does put together. That lookup is deliberately
**lazy**: it runs only after every local install has been ruled out, so a local hit never pays for
it. Before that was made lazy, every call paid a full `npm root -g` and the local-hit path measured
169ms rather than 106ms on the earlier toolchain.
