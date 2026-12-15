# Prompt Pattern: Code Review

Use a model as a first-pass reviewer. It catches mechanical issues so human reviewers can focus on design and intent. It does not replace a human approval.

## When to use

- Before opening a pull request, as a self-review.
- On a pull request, as an extra pass next to the human reviewer.

## Pattern

Give the model four things: the role, the context, the diff, and the output format.

```text
You are a senior engineer reviewing a change.

Context:
- Purpose of the change: <one or two sentences>
- Language and framework: <e.g. TypeScript, AWS CDK>
- Team conventions: <link or short list>

Review the diff below. Report only issues you can point to in the diff.
For each issue give: file and line, severity (blocker, major, minor),
the problem, and a suggested fix.
Check in this order: correctness, security, error handling, tests, readability.
If you find nothing in a category, say "none". Do not praise or summarize.

<diff>
```

## Tips

- Keep the diff small. Review quality drops on large changes, for people and for models.
- State the purpose. Without it the model reviews style and misses wrong behavior.
- Ask for evidence. "Point to the line" cuts invented problems.
- Run a second prompt for security only, with a narrower checklist (injection, secrets, authorization, unsafe deserialization).
- Treat every finding as a hint. Verify it before you act on it.

## Failure modes

| Failure | Mitigation |
| --- | --- |
| Confident but wrong findings | Require a line reference and check it |
| Nitpicking on style | Pass the linter rules, and ask for blockers and majors only |
| Missed project context | Add the purpose and conventions to the prompt |
| Sensitive code sent to an external service | Follow the [risk assessment](../governance/risk-assessment.md) before sharing code |
