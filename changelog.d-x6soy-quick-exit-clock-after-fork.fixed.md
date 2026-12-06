- An agent that exits at once is treated as a quick exit on a host where every program start is slow. The run clock now starts after the agent forks, so the supervisor's terminal lookup and its own clock reads no longer count as the agent's run time. Before, such an exit was read as a normal run and restarted, and the session stopped only at the three-exit limit.

---

Source: [`changelog.d/x6soy-quick-exit-clock-after-fork.fixed.md`](https://github.com/sergeiwallace/ai-cli-utils/blob/main/changelog.d/x6soy-quick-exit-clock-after-fork.fixed.md). Generated from the repository; edits made here are overwritten.
