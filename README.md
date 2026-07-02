# Silicon Skills

> **🚧 Under active development — not yet complete.** This is a work in progress:
> the skills, commands, and sign-in flow may change, and some features aren't
> wired up yet. Not production-ready.

Shopping skills for **Claude Code, Cursor, Codex, and 12+ agents** — find,
compare, and look up products across hundreds of stores, right inside your agent.
Powered by the [Silicon CLI](https://github.com/silicon-store/silicon-cli).

## 1. Add the skills

```bash
npx skills add silicon-store/silicon-skills
```

One command pulls all three skills — **shop**, **compare-prices**, and
**product-lookup** — into your agent.

## 2. Sign in

```bash
silicon auth login
```

Opens a browser, ~5 seconds. Connects your Silicon account so the skills can run
through the `silicon` CLI. **No API keys.**

## 3. Use from chat

```
/silicon:shop find me a quiet mechanical keyboard under £100
/silicon:compare-prices Sony WH-1000XM5
/silicon:product-lookup https://www.example-retailer.com/product/123
```

Works with any agent that supports skills. Prefer a connector instead? Use the
[Silicon MCP](https://github.com/silicon-store/silicon-mcp).

## License

MIT
