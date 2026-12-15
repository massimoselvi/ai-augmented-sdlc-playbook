# Tool Evaluation Criteria

A weighted checklist for comparing AI development tools. Score each criterion from 0 to 5, multiply by the weight, and add up. Change the weights to fit your context, but set them before you look at any tool.

## Criteria

| Criterion | Weight | What to check |
| --- | --- | --- |
| Security and data handling | 5 | Where data is processed, retention, training on your data, audit logs, SSO |
| Output quality on your stack | 4 | Results on a fixed set of real tasks in your languages and frameworks |
| Workflow integration | 3 | IDE, CLI, pull request, and CI support; fit with how the team already works |
| Context awareness | 3 | Repository-level context, configurable instructions, ability to follow team conventions |
| Admin and governance | 3 | Seat management, policy controls, usage reporting |
| Cost | 2 | Price per seat and per usage, predictable billing |
| Vendor stability and portability | 2 | Roadmap, support, contract terms, ease of switching |
| Developer experience | 2 | Speed, reliability, how often people turn it off |

## Method

1. Define 10 to 15 representative tasks from your own backlog: bug fixes, tests, refactors, documentation.
2. Run each candidate on the same tasks, with the same reviewers.
3. Score the output on correctness, review effort, and time saved.
4. Score the remaining criteria from documentation, a trial, and a security review.
5. Compute the weighted total and write a short recommendation with the main trade-offs.

## Rules

- A score of 0 on security and data handling disqualifies a tool, whatever the total.
- Use a blind review for output quality where you can: reviewers do not know which tool produced which result.
- Re-run the evaluation when a tool ships a major change. Results age fast.

## Template

```markdown
| Criterion | Weight | Score (0-5) | Weighted | Notes |
| --- | --- | --- | --- | --- |
| Security and data handling | 5 | | | |
| Output quality on your stack | 4 | | | |
| ... | | | | |
| Total | | | | |
```
