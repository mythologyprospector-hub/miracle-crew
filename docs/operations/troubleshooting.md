# Troubleshooting and Evidence Practices

## Required response to diagnostic output

When a user supplies command output:

1. Explain what it establishes.
2. Identify what it does not establish.
3. Correct any mistaken assumption or command syntax.
4. Provide the next appropriate command or action in the same response, when a safe next step exists.
5. Keep consequential changes approval-gated.

## Command construction on Bucky

Start in the projects directory and verify it before entering a repository:

```bash
cd ~/projects && {
    printf 'Projects directory: '
    pwd
    test -d REPOSITORY/.git || {
        echo "Expected checkout not found; inspect ~/projects before proceeding."
        exit 1
    }
    cd REPOSITORY || exit 1
    printf 'Repository: '
    pwd
    git status --short --branch
}
```

Replace `REPOSITORY` with the intended checkout name. Do not run this template literally.

## Failure handling

- Preserve the exact error text.
- Check command help for the installed version instead of relying on remembered syntax.
- Verify executable path and version when a CLI behaves unexpectedly.
- Check service availability independently from client discovery.
- Do not repeat a failed command unchanged unless a relevant condition has changed.
- Do not claim a fix worked until the relevant check passes.

## Data safety

Prefer read-only inspection first. Before destructive or broad operations, establish the target, scope, backup/recovery path, and approval. Never casually delete old project folders, worktrees, or archives whose purpose is not understood.
