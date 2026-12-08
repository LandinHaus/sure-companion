# sure-extensions

sure-extensions runs beside a self-hosted [Sure](https://github.com/we-promise/sure) and adds what a German household needs on top of it. It turns an incoming reimbursement into a task with a GiroCode (EPC QR) you scan in your banking app, and closes the task once the transfer shows up. It also imports statements that no bank connection covers, and sends alerts and scheduled reports through ntfy or email.

Sure stays the ledger. sure-extensions talks to it only through Sure's documented API and keeps a small database of its own for tasks, rules and import cursors.

## Status

Planned. Nothing here is ready to run yet; the first features are planned in the issues of this repository.

## Principles

- **Read-only toward banks.** No payment, transfer, standing order or securities order exists in the code. A GiroCode only pre-fills a transfer that you check and authorize yourself in your banking app.
- **One instance per Sure.** Each Sure deployment gets its own sure-extensions with its own credentials, database and notification target, so data never crosses between people.
- **Deterministic money.** Amounts, matches and totals come from code, never from a language model. A model may explain or summarize a report.
- **Your data stays home.** No telemetry, no cloud service of its own. Financial data never enters this repository, its issues or CI: tests use synthetic data only.

sure-extensions is an independent project, not affiliated with or endorsed by the Sure project.

## License

[MIT](LICENSE)
