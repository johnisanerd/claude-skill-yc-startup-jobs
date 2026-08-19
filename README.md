# claude-skill-yc-startup-jobs

A [Claude and agent skill](https://agentskills.io/specification) for YC startup job compensation, powered by the [Wellfound Jobs API](https://apify.com/johnvc/wellfound-jobs-api?fpr=9n7kx3&fp_sid=skillrepo) on Apify. Installs in Claude Code, Cursor, and other skills-compatible agents.

## What it does

Benchmark what YC startup jobs actually pay. Wellfound is one of the few places where early-stage companies publish salary and equity on the posting itself, and this skill samples Y Combinator and top-investor postings and parses both into numbers you can average.

## Install

```bash
npx skills add johnisanerd/claude-skill-yc-startup-jobs
```

The skill lives in the `apify-yc-startup-jobs/` folder. You can also copy that folder straight into your agent's skills directory.

## Powered by

- Actor: [Wellfound Jobs API](https://apify.com/johnvc/wellfound-jobs-api?fpr=9n7kx3&fp_sid=skillrepo) (pay per event, no start fee, MCP-ready)
- Companion skill: [claude-skill-remote-startup-jobs](https://github.com/johnisanerd/claude-skill-remote-startup-jobs)

## License

MIT
