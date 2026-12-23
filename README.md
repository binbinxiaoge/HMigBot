<p align="center">
  <img src="assets/hmigbot-logo.png" alt="HMigBot logo" width="280">
</p>

# HMigBot

HMigBot is a single software engineering agent that turns an issue into a tested change. It looks at how the project has handled similar cases, writes regression tests and checks its implementation in an isolated copy of the repository.

## SWE-PolyBench Verified

**295/382 resolved (77.23%)** in our local evaluation with Claude Opus 5.6 at high effort.

| Language | Resolved | Rate |
|---|---:|---:|
| Java | 50/69 | 72.46% |
| JavaScript | 70/100 | 70.00% |
| TypeScript | 78/100 | 78.00% |
| Python | 97/113 | 85.84% |
| **Overall** | **295/382** | **77.23%** |

[SWE-PolyBench leaderboard](https://amazon-science.github.io/SWE-PolyBench/)

## How the agent works

1. **Find precedent.** Read the issue, trace the affected code and inspect how related behavior has been tested. Search the repository's history at or before its base commit.
2. **Write tests.** Turn the example in the issue into an executable check. Look for similar inputs and cases that must keep working.
3. **Implement and verify.** Run the tests, revise the code and check existing behavior. Keep the tests for review and export the implementation changes as a single patch.

Each task runs in a network-disabled container. The agent uses HMigBot's shell, file viewer, editor and file creation tools. A separate evaluator grades the frozen patch. The agent receives no evaluation results.

## Results and history

[Local result summary](results/summary.json) · [Example evaluation record](results/langchain-ai__langchain-5450_result.json) · [Earlier submission](https://github.com/amazon-science/SWE-PolyBench/tree/0b2baa20cc69618828f974993677362f63ac64eb/evaluation/PBVerified/20260623_migbot_claude-opus-4-8)

This repository documents HMigBot and its results. The agent implementation is private.
