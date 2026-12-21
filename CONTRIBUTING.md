# Contributing

These defaults apply to every Nexus repository that doesn't have its own `CONTRIBUTING.md`.

## Before you start

- Read the repository's `README.md`, and `CLAUDE.md` or `AGENTS.md` if there is one. They say how to run it and test it.
- For anything bigger than a small fix, open an issue first so the approach can be agreed on.

## Making a change

1. Branch from `main` (`fix/...`, `feature/...` or `docs/...`).
2. Keep each pull request to one change. Small pull requests get reviewed faster.
3. Run the repository's tests and linters before you push.
4. Write commit messages in the imperative ("Add retry to the scraper"), with a body that says why.
5. Open a pull request and fill in the template. Code owners are asked for review automatically.

## Secrets

Never commit an API key, password, token or `.env` file. Keys live in Nexus Secrets and reach a command through
`nxs run -- <command>`. If a secret is committed by mistake, tell a maintainer right away: it has to be rotated,
not just deleted from history.

## Labels

`bug`, `feature`, `docs`, `chore`, `dependencies`, `security`, `question` and `blocked` are used the same way in
every repository.
