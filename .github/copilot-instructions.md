# Git approval policy

- Only the user may commit or push changes to Git repositories.
- Never run `git commit`, `git commit-*`, or any equivalent command or API that creates a commit.
- Never run `git push`, `git push-*`, or any equivalent command or API that pushes commits or refs.
- Never use GitHub Actions, pull-request APIs, or any other mechanism to commit or push on the user's behalf.
- Do not suggest or prepare a commit unless the user explicitly asks for commit help; even then, stop before executing the commit.
- You may inspect repository state and history, create or edit files, and run tests.
- You may create branches or stages only when explicitly needed for the user's requested work. Branch creation and staging do not authorize committing or pushing.
