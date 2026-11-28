# Contributing

## Before you start

1. Enable two-factor authentication on your GitHub account.
2. Read the README of the project you will work on.
3. Read [working-agreements.md](working-agreements.md).

## From an issue to `main`

1. **Pick an issue** and assign it to yourself (and your pair). If there is no issue for the work, open one first.
2. **Create a branch** from `main`, named `type/number-description`, for example `feat/12-share-note` or `fix/31-empty-vault`.
3. **Make small commits** using [Conventional Commits](https://www.conventionalcommits.org/): `feat: share a note with the team`. When you work in a pair, add the other person as a co-author at the end of the message:

   ```
   Co-authored-by: Name <email@example.com>
   ```

4. **Open a pull request** with `Closes #number` in the description. Review your own diff first.
5. **Get one approval** from someone outside your pair, and resolve every review thread.
6. **Merge** with a merge commit. Squash and rebase merges are turned off.

## Rules

- Nobody pushes directly to `main`, not even the lead.
- Never force-push a branch someone else may have pulled.
- Keep pull requests small: around 400 changed lines at most.
- Stuck for more than an hour? Ask in `#help` on Discord.

## Reviews

Be kind and specific. Start each comment with its intent, following [Conventional Comments](https://conventionalcomments.org/):

| Prefix | Meaning |
| --- | --- |
| `blocking:` | Must change before merging |
| `suggestion:` | An improvement worth considering |
| `question:` | Something you want to understand |
| `nit:` | A small detail, never blocking |
| `praise:` | Something done well |
