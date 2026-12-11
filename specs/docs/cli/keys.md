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

# keys

> Create, list, and delete API keys

A user key belongs to the account that created it, an organization key to an organization. Both are printed once, when they are created.

Every command below also takes `-h, --help`.

* [`xata keys user`](#user) — Manage API keys for the current user
  * [`xata keys user list`](#user-list) — List all API keys of the current user
  * [`xata keys user create`](#user-create) — Create a new API key
  * [`xata keys user delete`](#user-delete) — Delete one or more API keys
* [`xata keys organization`](#organization) — Manage API keys for an organization
  * [`xata keys organization list`](#organization-list) — List all API keys for an organization
  * [`xata keys organization create`](#organization-create) — Create a new API key
  * [`xata keys organization delete`](#organization-delete) — Delete one or more API keys

## user

Manage API keys for the current user

### user list

List all API keys of the current user

```bash theme={null}
xata keys user list [--profile value] [--debug] [--json]
```

**--profile** `string`

The profile to use

**--debug** `boolean`

Print where each resolved value came from

**--json** `boolean`

Output in JSON format when the command supports it. Defaults to on when an AI agent runs the command.

**Aliases:** `xata keys user ls`

### user create

Create a new API key

Creates a key for the account you are logged in with. It is printed once, when it is created, and cannot be read again.

```bash theme={null}
xata keys user create [--name value] [--expiry value] [--profile value] [--debug] [--json]
```

**--name** `string`

API key name

**--expiry** `string`

Expiry, as a date or a phrase such as 'in 1 week', or 'never'

**--profile** `string`

The profile to use

**--debug** `boolean`

Print where each resolved value came from

**--json** `boolean`

Output in JSON format when the command supports it. Defaults to on when an AI agent runs the command.

**Examples:**

```bash theme={null}
# Create a key that does not expire
xata keys user create --name ci
# Create a key that expires
xata keys user create --name ci --expiry 2026-12-31
```

### user delete

Delete one or more API keys

```bash theme={null}
xata keys user delete [--profile value] [--debug] [--json] <keyId>...
```

**--profile** `string`

The profile to use

**--debug** `boolean`

Print where each resolved value came from

**--json** `boolean`

Output in JSON format when the command supports it. Defaults to on when an AI agent runs the command.

**keyId** `string`

IDs of the keys to delete

## organization

Manage API keys for an organization

**Aliases:** `xata keys org`

### organization list

List all API keys for an organization

```bash theme={null}
xata keys organization list [--organization value] [--profile value] [--debug] [--json]
```

**--organization** `string`

Organization ID

**--profile** `string`

The profile to use

**--debug** `boolean`

Print where each resolved value came from

**--json** `boolean`

Output in JSON format when the command supports it. Defaults to on when an AI agent runs the command.

**Aliases:** `xata keys organization ls`

### organization create

Create a new API key

Creates a key for an organization rather than for an account. It is printed once, when it is created, and cannot be read again.

```bash theme={null}
xata keys organization create [--organization value] [--name value] [--expiry value] [--profile value] [--debug] [--json]
```

**--organization** `string`

Organization ID

**--name** `string`

API key name

**--expiry** `string`

Expiry, as a date or a phrase such as 'in 1 week', or 'never'

**--profile** `string`

The profile to use

**--debug** `boolean`

Print where each resolved value came from

**--json** `boolean`

Output in JSON format when the command supports it. Defaults to on when an AI agent runs the command.

**Examples:**

```bash theme={null}
# Create a key for an organization
xata keys organization create --name deploy
```

### organization delete

Delete one or more API keys

```bash theme={null}
xata keys organization delete [--organization value] [--profile value] [--debug] [--json] <keyId>...
```

**--organization** `string`

Organization ID

**--profile** `string`

The profile to use

**--debug** `boolean`

Print where each resolved value came from

**--json** `boolean`

Output in JSON format when the command supports it. Defaults to on when an AI agent runs the command.

**keyId** `string`

IDs of the keys to delete


This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.
