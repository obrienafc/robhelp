# Rody O'Brien Legal Education Help Centre

Help for the CPD platform at [learn.rodyobrien.com](https://learn.rodyobrien.com): logging in, taking seminars and downloading CPD certificates. Built with [Mintlify](https://mintlify.com).

## Editing

Read [AGENTS.md](AGENTS.md) first. Pages are `.mdx` files; the sidebar is set in `docs.json`.

## Preview

```bash
npm i -g mint
mint dev
```

Open http://localhost:3000. Run `mint validate` and `mint broken-links` before pushing.

## Publishing

Pushes to `main` deploy through the Mintlify GitHub app.
