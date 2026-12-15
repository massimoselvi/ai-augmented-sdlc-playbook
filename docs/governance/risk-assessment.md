# Risk Assessment

The main risks of AI assistance in software delivery, with the controls I apply. Ratings are a starting point. Adjust them to your context.

## Risk register

| Risk | Likelihood | Impact | Controls |
| --- | --- | --- | --- |
| Confidential data or secrets sent to an external service | Medium | High | Approved tools only, a data classification rule, secret scanning in CI, no secrets in prompts |
| Incorrect or insecure generated code | High | Medium to high | Mandatory human review, tests, static analysis, security scanning |
| Licensing or provenance issues in generated code | Low to medium | Medium | Use tools with code-referencing filters, follow your legal guidance |
| Over-reliance and skill erosion | Medium | Medium | Pair AI use with code review learning, rotate hard tasks to people |
| Vendor lock-in or sudden service changes | Medium | Medium | Keep prompts and workflows tool-neutral, review contracts, keep an exit plan |
| Inconsistent practice across teams | High | Low to medium | Shared guide, prompt library, a named champion per team |
| Compliance gaps (privacy, sector rules) | Low to medium | High | Involve security and legal early, document data flows |

## How to run an assessment

1. List the use cases you plan to support.
2. For each use case, note what data the tool sees and where it is processed.
3. Rate each risk above for that use case: likelihood and impact.
4. Pick controls for every risk rated medium or higher.
5. Record the decision, the owner, and a review date.

## Minimum controls for any team

- An approved tool list, with the data each tool may receive.
- Secret scanning on every repository.
- Human approval on every change before merge.
- A clear channel to report incidents or near misses.

## Review

Re-run the assessment when you adopt a new tool, when a vendor changes its terms, or at least every six months. See the [adoption guidelines](adoption-guidelines.md) for how this fits the rollout stages.
