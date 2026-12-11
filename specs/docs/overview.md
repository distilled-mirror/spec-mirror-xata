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

# Xata Documentation

Xata documentation

# Branch-native Postgres

Build with real production data safely. Xata gives teams instant Postgres branches, anonymized clones, and controlled schema changes for faster development workflows.

[Get started](https://xata.io/docs/quickstart.md)

[Explore branching](https://xata.io/docs/core-concepts/branching.md)

![Workflow diagram showing Production Postgres in AWS, GCP, or Azure connected to a Xata production clone and development database branches.](https://mintcdn.com/xata/W3vk-RcC5XaWRdBV/images/overview/branching-workflow.png?fit=max\&auto=format\&n=W3vk-RcC5XaWRdBV\&q=85\&s=2ede29e09a667af025047ad9b730cf6e)

Core concept

## [Branching](https://xata.io/docs/core-concepts/branching.md)

Create copy-on-write database branches in seconds without duplicating storage.

Tutorial

## [Production Clone](https://xata.io/docs/tutorials/create-production-clone.md)

Build realistic staging and development data sets with PII removed.

Guide

## [AI Agents](https://xata.io/docs/ai-agents/overview.md)

Give coding agents isolated Postgres branches for safe migrations, tests, and data work.

Core concept

## [Schema Changes](https://xata.io/docs/core-concepts/schema-changes.md)

Apply and roll back PostgreSQL schema changes with controlled migration workflows.

Reference

## [API Reference](api-reference)

Manage organizations, projects, branches, and platform resources programmatically.

Reference

## [CLI Reference](https://xata.io/docs/cli.md)

Work with auth, projects, branches, clone, roll, stream, and status commands.

Platform
Projects, branches, logs, metrics, extensions, and compute.

Read

[Open](https://xata.io/docs/platform/project.md)

Migrations
Move PostgreSQL data from AWS, GCP, Azure, Neon, Supabase, or self-hosted sources.

Read

[Open](https://xata.io/docs/migrations/overview.md)

Automations
Add Xata branches and clone workflows to CI and Kubernetes.

Read

[Open](https://xata.io/docs/automations/ga-pr.md)

AI Agents
Use Claude Code, Codex, Cursor, Copilot, and other coding agents with isolated branches.

Read

[Open](https://xata.io/docs/ai-agents/overview.md)

Integrations
Connect with Drizzle, Railway, and standard PostgreSQL tooling.

Read

[Open](https://xata.io/docs/quickstarts/drizzle.md)

Changelog
Track platform, console, and CLI updates.

Read

[Open](https://xata.io/docs/changelog.md)

Support
Get help with setup, migration, or production usage.

Contact

[Open](https://xata.io/contact-support)


This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.
