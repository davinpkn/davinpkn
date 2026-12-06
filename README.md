<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/hero-dark.svg">
  <img src="./assets/hero-light.svg" alt="Davi Oliveira — AI that ships. Not AI that demos." width="100%">
</picture>

<br>

I'm Davi Oliveira, a software engineer in Fortaleza, Brazil (UTC−3). For 5+ years
I've shipped production software — Go and TypeScript backends, React front ends,
AWS, Postgres, Elasticsearch — and lately most of my work is putting LLMs and
agents inside products that already have users.

I'm tech lead at MPLAN, building resource-optimization products, and I take
20–30 h/week of freelance work. Two things usually land on my desk: **an AI
feature that has to survive production**, and **an AI-generated MVP that stopped
scaling**.

<sub>Currently building **mvp-surgeon**, an audit CLI for AI-generated MVPs, and **copilot-starter**, a Postgres copilot template with tool permissions, cost caps and evals.</sub>

<br>

## 01 — Selected work

**[cajueiro](https://github.com/davinpkn/cajueiro)** — self-hosted AI reporting over SQL. A catalog layer decides what the model can see, Kysely compiles the query, and the result comes back as a live dashboard over MCP.
<br><sub>TypeScript · MCP · Postgres · Kysely</sub>

**[nala-db-mcp](https://github.com/davinpkn/nala-db-mcp)** — an MCP server that lets an agent query SQLite, Postgres, MySQL and SQL Server, read-only, one `DATABASE_URL` away. Run it with `bunx nala-db-mcp`
<br><sub>TypeScript · Bun · MCP · npm</sub>

**[noelle](https://github.com/davinpkn/noelle)** — an in-memory, SQL Server-compatible database for tests, written in Rust. It speaks TDS over TCP, so your real client stack connects unchanged: no container, works on ARM runners.
<br><sub>Rust · TDS · SQL Server</sub>

<br>

## 02 — Services

**Rescue an AI-built MVP.** Built with Lovable, Bolt or Cursor, and now auth is
loose, queries time out, deploys overwrite each other. I read the repo, rank what
is actually blocking you, and fix it in that order.

**Put AI inside an existing product.** A copilot over your own data, search that
understands intent, an agent that calls your internal APIs through MCP tools —
with timeouts, cost caps, logs and tests for the answers that come back wrong.

**Build the service underneath.** Go or TypeScript services, Postgres schemas and
migrations, React front ends, deployed on AWS with logs, alerts and a rollback
path.

Every engagement starts the same way: you send the repo and the failure, I read
it, and I reply with a plan, a fixed price and a date. Not a pitch.

<br>

## 03 — Stack

```text
languages   Go · TypeScript · SQL · Rust
backend     Node · Bun · Postgres · SQL Server · Elasticsearch
frontend    React · Next.js
cloud       AWS · Docker · GitHub Actions · Nix
ai          LLMs · agents · MCP · evals · cost caps
```

<br>

## 04 — Contact

Have an MVP that needs rescuing, or a feature that has to ship? Send the repo and
what is breaking.

**[davioliveira.java@gmail.com](mailto:davioliveira.java@gmail.com)** · [github.com/davinpkn](https://github.com/davinpkn)

<sub>Fortaleza, Brazil · UTC−3 · Portuguese native · English fluent · 20–30 h/week</sub>