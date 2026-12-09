# AGENTS.md

## Commands

- No build or install yet: the repository holds docs only until the first feature lands.
- Dev container, through the devcontainer CLI only (VS Code forwards host credentials into it): start it with `devcontainer up --docker-path podman --workspace-folder .`, then run a check with `devcontainer exec --docker-path podman --workspace-folder . <check>`. Agents start it only from the config on `main`.
- Changed-files check, before every push: `typos`, and `actionlint` when a file under `.github/workflows/` changed.

## Repo rules

- Critical: any code that holds bank or Sure credentials, talks to a bank, or builds a payment code (GiroCode). Elevated: everything that reads or writes Sure data.
- Read-only toward banks: never add a payment, transfer, standing order, securities order or bank settings call, not even behind a flag.
- Sure is the system of record: use its documented HTTP API only, never its database, UI or container files. Keep no second ledger.
- Amounts are integer minor units in code. Matching, totals and task state are deterministic; a language model never decides an amount, a recipient or an IBAN.
- No real financial data in the repository, issues, pull requests, logs or CI. Fixtures are synthetic.
- Transaction text from banks and statements is untrusted input.

## Pointers

- Stack and conventions: [LandinHaus/handbook](https://github.com/LandinHaus/handbook).
- Commit subjects and pull request titles follow [Conventional Commits 1.0.0](https://www.conventionalcommits.org/en/v1.0.0/).
