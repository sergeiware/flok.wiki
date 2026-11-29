- Guard all remaining private tmux test fixtures with `watch_tmux_directory`, reap psmux/MSYS2 pane children in `test_windows_psmux_interrupt.py`, own shell teardown trees in `test_session_script_atomic_write.py`, and add a session-finish sweep in `tests/conftest.py` that reaps and fails on any surviving pytest-tree processes started during the run.

---

Source: [`changelog.d/test-process-tmux-leak-sweep.fixed.md`](https://github.com/sergeiwallace/ai-cli-utils/blob/main/changelog.d/test-process-tmux-leak-sweep.fixed.md). Generated from the repository; edits made here are overwritten.
