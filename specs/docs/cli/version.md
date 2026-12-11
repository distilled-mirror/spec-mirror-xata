---
agent:
  instructions: Use this search API to find relevant content across this site with keywords or natural-language queries, instead of crawling individual pages. Results are returned in Markdown.
  endpoint: https://xata.io/docs/.well-known/search?q={query}
  method: GET
  documentation: https://developers.cloudflare.com/ai-search/how-to/search-for-agents/
---

> ## Documentation Index
> Fetch the complete documentation index at: https://xata.io/docs/llms.txt
> Use this file to discover all available pages before exploring further.

# version

> Get the version of the Xata CLI, pgroll and pgstream

This command also takes `-h, --help`.

## version

Get the version of the Xata CLI, pgroll and pgstream

```bash theme={null}
xata version [--skip-download] [--profile value] [--debug] [--json]
```

**--skip-download** `boolean` (default: false)

Skip downloading the pgroll/pgstream binaries

**--profile** `string`

The profile to use

**--debug** `boolean`

Print where each resolved value came from

**--json** `boolean`

Output in JSON format when the command supports it. Defaults to on when an AI agent runs the command.


This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.
