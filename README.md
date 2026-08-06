<p align="center">
  <img src="assets/hmigbot-logo.png" alt="HMigBot logo" width="320">
</p>

# HMigBot

HMigBot is a single autonomous software-engineering agent evaluated on
SWE-PolyBench Verified with Claude Opus 4.8.

## Verified Result

**196/382 resolved (51.31%)**

| Language | Resolved | Rate |
|---|---:|---:|
| Python | 70/113 | 61.95% |
| TypeScript | 53/100 | 53.00% |
| JavaScript | 43/100 | 43.00% |
| Java | 30/69 | 43.48% |

| Task category | Resolved | Rate |
|---|---:|---:|
| Bug Fix | 156/299 | 52.17% |
| Feature | 35/70 | 50.00% |
| Refactoring | 5/13 | 38.46% |

The submitted prediction set contains one final patch per instance. The
unchanged patch for `langchain-ai__langchain-5450` was re-evaluated after
resolving evaluation-environment dependency compatibility and passed its one
F2P and four P2P tests, producing the final verified total above.

## System Overview

HMigBot combines a single-agent free workflow with repository search, patch
editing, persistent scratchpad state, task-intent routing, structured Feature
planning, compile/test feedback when available, and guarded termination and
rollback behavior.

## Public Artifacts

- [SWE-PolyBench Verified leaderboard](https://amazon-science.github.io/SWE-PolyBench/)
- [Merged submission pull request](https://github.com/amazon-science/SWE-PolyBench/pull/37)
- [Official submission package](https://github.com/amazon-science/SWE-PolyBench/tree/submission/evaluation/PBVerified/20260623_migbot_claude-opus-4-8)
- [Machine-readable result summary](results/summary.json)
- [`langchain-ai__langchain-5450` verification result](results/langchain-ai__langchain-5450_result.json)

The complete submitted predictions, trajectories, evaluation results, metrics,
and temporal-history isolation audit are preserved in the official submission
package. This repository is the public result and project-information page;
the agent implementation is not released as open source.
