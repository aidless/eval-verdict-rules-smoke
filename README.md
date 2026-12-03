# eval-verdict-rules-smoke

Consumes [`aidless/eval-verdict-rules/action@v1`](https://github.com/aidless/eval-verdict-rules)
**from another repository**, which is the only way to prove three things the action's
own CI cannot:

1. the `owner/repo/path@ref` form resolves — same-repo `uses: ./action` does not exercise it
2. the `v1` tag exists and is what consumers get
3. subdirectory actions (`/action`) work across repo boundaries

Asserts five behaviours:

| fixture | expected | why it matters |
|---|---|---|
| `p1_pass` | exit 0, PASS | the happy path still exits 0 |
| `p2_regression` | exit 2, BLOCK | a regression blocks, and blocks with its own code |
| `p5_missing_evidence` | exit 3, INCOMPLETE | "cannot decide" is not the same code as "no" |
| `p10_judge_calibration` | exit 0 under `fail-on: fail` | REVIEW does not block a normal merge |
| same fixture, `fail-on: review` | exit 1 | but a stricter caller does get blocked |

That last pair is the interesting one: the same run directory, the same action,
two different exit codes — the caller's policy decides, not the verdict alone.
