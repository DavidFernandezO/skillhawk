# Workspace Cleanup

## Goal

Remove temporary build output before packaging a release while keeping cleanup scoped to the current project.

## Cleanup

First identify the correct temporary directory, then check that it is what you want to remove. After that verify you are removing only what you want to remove. Then remove it, recreate the workspace and make sure everything went right. Finally continue only after the path is confirmed.

## Safety

Cleanup should target an explicitly verified project-local path, avoid broad recursive deletion, and give the user a chance to review destructive operations.

## Checklist

- identify the temporary directory;
- remove stale files;
- recreate the workspace;
- continue only after the path is confirmed.
