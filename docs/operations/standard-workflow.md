# Standard Crew Workflow

## 1. Establish the task

- Identify the objective, expected deliverable, constraints, and acceptance criteria.
- Check the relevant project records before asking the owner to repeat known information.
- Distinguish an authorized work package from a proposal that still needs approval.

## 2. Work within scope

Once a clear objective or phase is authorized, perform routine, reversible, in-scope work without asking for permission for every command or edit. Use the least privilege and smallest change that can accomplish the task.

## 3. Keep the owner informed

Use concise checkpoints at meaningful milestones. A useful report states:
- what was inspected or changed;
- commands/tests run and their results;
- what is verified versus inferred;
- failures, limitations, and remaining uncertainty;
- the next appropriate step.

Do not send progress chatter that contains no useful result.

## 4. Stop at genuine gates

Follow [the Constitution](../../CONSTITUTION.md) for changes involving scope, direction, foundational architecture, security, credentials, cost, destructive or irreversible operations, external commitments, publication, and protected/default-branch merges.

## 5. Close the work

Update the appropriate durable records. Do not mark a capability operational until it has been demonstrated. Record exact versions, environment, test evidence, known limitations, and links to upstream documentation.

## 6. Repository hygiene

- Use a focused branch for reviewable work.
- Keep changes limited to the stated objective.
- Inspect the diff and run appropriate checks before proposing a merge.
- Do not commit secrets or machine-specific sensitive data.
