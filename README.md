# MiGrain.ts

**Senior software engineer: I build backend systems that stay correct under load, and I prove it with reproducible measurements.**

6+ years of experience. TypeScript, Go, PostgreSQL, Node.js, React.

## Selected work

- **[reconcile](https://github.com/migrain-ts/reconcile)**: bank reconciliation engine (TypeScript, PostgreSQL). Matches ledger and bank lines (1:1, 1:N, N:1), flags orphans, duplicates and ambiguities, and leaves the call to a human. Benchmarked on 10M synthetic transactions: 6 min 27 s on a dev machine, recall 0.98 against ground truth, identical results after a `kill -9` of a worker.
- **[secrio](https://github.com/migrain-ts/secrio)**: local-first secrets manager (Go, SQLite). One encrypted file per vault, no server, secrets handed to a program as environment variables without touching disk or shell history. CLI plus a macOS desktop app.
- **[standing](https://github.com/migrain-ts/standing)**: multi-tenant ticketing. A Rush of 5,000 simulated buyers cannot oversell a seat, and the dashboard checks it with an independent SQL query.
- **[nudge](https://github.com/migrain-ts/nudge)**: desktop HTTP client (Electron, React). Projects are plain JSON folders you can version with git. No account, no cloud.
- **[dosecare](https://github.com/migrain-ts/dosecare)**: medication reminders for families and caregivers. Role-based authorization, DST-safe scheduling, idempotent outbox.

These are personal projects: they run locally, with synthetic or fictional data. None is a deployed product.

## Contact

[Email](mailto:lecoindavidpro@gmail.com) · [LinkedIn](https://www.linkedin.com/in/david-l-563160370/) · [Portfolio](https://dvprtfl.vercel.app/)

Latest work (November 2026): reconcile, standing, secrio, nudge.
Currently: open to senior backend roles, starting 2027 (as of December 2026).

<!-- Owner: migrain-ts. Review on: new role, project shipped, end of job search. Last reviewed: 2026-12-02 -->
