# ARC Skill Pack

Agent skills that run in production on ARC, our self-hosted multi-agent system. Every skill here ships with its receipts: A/B numbers, method, and the experiments that failed. If we parked it, the README says why.

## Ponytail (lazy-code decision ladder)

Upstream: [DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail) (MIT). We install the upstream skill verbatim and keep our measured overlay notes separate.

The ladder: does this need to exist → stdlib → native platform feature → installed dependency → one line → minimum code that works. Safety floor: never cut validation, error handling, security, or accessibility.

### Our measurements (2026-12-17)

Same build task, same acceptance tests, cost from our spend ledger:

| Arm | Result | Ledger cost vs baseline |
|---|---|---|
| Ladder off (baseline) | Pass | — |
| Ladder full (upstream default) | Invalid run — model reached for a disallowed tool, no code returned | n/a |
| Ladder ultra | Pass, equal quality | 29.5% cheaper (n=1) |

Honest caveats: n=1 on the ultra arm, and the full arm needs a rerun with the reply-only instruction fixed (3 samples per arm planned). Direction matches upstream's published benchmarks (22–26% cost reduction); we wire it default-on for build jobs only if savings hold at ≥15% across the rerun.

### Negative result we keep published

Our first "Ponytail" test measured the wrong lever: narration compression (terse prose, the Caveman pattern) instead of the decision ladder. Result: 8.74% savings on evidence-heavy jobs, below our 15% gate — parked. Compression and the ladder are different tools; they stack, they don't substitute.

## How we publish

- Nothing lands here without a scored production receipt behind it.
- Numbers first, adjectives last. Method stated plainly enough to reproduce.
- Upstream code redistributes under its own license with attribution.

## Get it installed

Free repos prove it works. Provisioned installs with safe defaults and cost transparency: https://shop.arcsyndicate.dev
