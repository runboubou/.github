# .github

This organization provides five default issue templates. Repositories with their own `.github/ISSUE_TEMPLATE` folder use their own templates instead.

- [Feature](.github/ISSUE_TEMPLATE/feature.md) records a request while we decide whether to build it.
- [Spec](.github/ISSUE_TEMPLATE/spec.md) describes the design and how to verify it before implementation.
- [Bug](.github/ISSUE_TEMPLATE/bug.md) reports broken behavior.
- [Survey](.github/ISSUE_TEMPLATE/survey.md) investigates a question that affects a decision.
- [Benchmark](.github/ISSUE_TEMPLATE/benchmark.md) measures or compares results under a fixed protocol.

## From Feature to Spec

Once we decide to build a feature, edit the same issue to keep its number and discussion. Change the issue type to `Spec`, replace `[FEATURE]` with `[SPEC]` in the title, and expand the original request using the [Spec template](.github/ISSUE_TEMPLATE/spec.md).

If we decide against it, close the Feature as **not planned** and explain why.
