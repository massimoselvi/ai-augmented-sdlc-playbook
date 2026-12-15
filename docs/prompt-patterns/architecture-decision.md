# Prompt Pattern: Architecture Decision

Use a model as a sparring partner when you weigh options and write a decision record. The model widens the option space and challenges assumptions. The decision stays with the team.

## When to use

- You have a problem and two or more plausible approaches.
- You need to draft an ADR and want a structured first version.

## Pattern

Work in three short steps instead of one large prompt.

### Step 1: Frame the problem

```text
I need to decide: <decision in one sentence>.

Constraints:
- <budget, team skills, deadlines, compliance>
- <existing systems that must keep working>

Quality goals, in priority order: <e.g. reliability, cost, delivery speed>.

List the realistic options, including doing nothing. Do not recommend one yet.
```

### Step 2: Challenge the options

```text
For each option, list:
- what must be true for it to be the right choice
- the main risk and how we would notice it early
- the cost of reversing the decision later

Then name the assumption most likely to be wrong.
```

### Step 3: Draft the record

```text
Draft an ADR with these sections: Context, Decision, Consequences, Alternatives considered.
Decision: <the option the team chose>.
Use only the facts above. Mark anything you inferred with "ASSUMPTION".
```

## Tips

- Pick the option yourself before step 3. Asking the model to decide hides the reasoning that the record must show.
- Remove every "ASSUMPTION" marker by confirming or deleting it before you commit the ADR.
- Keep the prompts and the final record together in the pull request so reviewers see how you got there.

## Failure modes

| Failure | Mitigation |
| --- | --- |
| Generic options that ignore constraints | Add concrete constraints in step 1 |
| Invented facts about a service or limit | Check against the official documentation |
| One-sided consequences | Ask explicitly for the cost of each option, not only the benefits |
