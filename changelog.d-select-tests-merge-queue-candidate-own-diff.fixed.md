- When a Mergify merge-queue candidate's test plan is refused, the summary now names the pull request that carries each refusal, such as "carried by #754, queued ahead", instead of reading as if the pull request under test caused it. The verdict is unchanged: it is the ordinary plan of the candidate's whole diff. The names come from the draft's yaml metadata block, the queued pull requests' own plans and the commits API, only for a draft opened by `mergify[bot]` on the repository itself, and a read that fails leaves them out without changing the verdict.

---

Source: [`changelog.d/select-tests-merge-queue-candidate-own-diff.fixed.md`](https://github.com/sergeiwallace/ai-cli-utils/blob/main/changelog.d/select-tests-merge-queue-candidate-own-diff.fixed.md). Generated from the repository; edits made here are overwritten.
