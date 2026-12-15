# Adoption Guidelines

A staged way to introduce AI tools into an engineering team without losing quality or trust.

## Principles

1. People are accountable. The author of a change owns it, whoever or whatever drafted it.
2. Review is not optional. AI-assisted changes get the same review as any other change.
3. Start small, measure, then widen.
4. Be transparent. Teams say when AI helped, so reviewers know where to look harder.

## Stages

### 1. Pilot (4 to 6 weeks)

- Pick one team and two or three low-risk use cases, such as test generation, documentation, and code explanation.
- Agree on baseline measures before you start: lead time, review time, defect rate, and developer sentiment.
- Use approved tools only, with a data policy in place (see [risk assessment](risk-assessment.md)).

### 2. Evaluate

- Compare the measures with the baseline. Read the developer feedback, not only the numbers.
- Decide per use case: keep, change, or stop.
- Use the [evaluation criteria](../tool-evaluation/evaluation-criteria.md) if you compare tools.

### 3. Expand

- Add teams one at a time. Reuse the pilot team's prompts and lessons.
- Publish a short team guide: allowed tools, allowed data, and review rules.
- Name a champion in each team who collects feedback.

### 4. Operate

- Review the policy every quarter. Tools and risks change quickly.
- Keep a shared library of prompts that work. Retire the ones that do not.
- Track incidents and near misses, and share what you learn.

## Team rules of thumb

- Never paste secrets, credentials, or personal data into a tool that is not approved for them.
- Do not merge code you cannot explain.
- Add or keep tests for AI-assisted code. Do not use the model to write the tests for its own code without a human check.
- Mention AI assistance in the pull request description when it shaped the change in a significant way.

## Signs it is going wrong

- Review times rise because changes get larger.
- Defects rise in areas with heavy AI use.
- Developers stop reading generated code closely.

When you see these, slow down, tighten review rules, and retrain on the patterns above.
