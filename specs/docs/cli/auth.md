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

# auth

> Authenticate with Xata

Sessions are stored as profiles, so several accounts and environments can be used side by side. Commands run against the active profile unless `--profile` names another one.

Every command below also takes `-h, --help`.

* [`xata auth login`](#login) — Log in to a Xata account
* [`xata auth logout`](#logout) — Log out of the current account
* [`xata auth status`](#status) — Display active account and authentication state
* [`xata auth switch`](#switch) — Switch to a different Xata account profile
* [`xata auth list`](#list) — List all available Xata account profiles
* [`xata auth refresh`](#refresh) — Refresh the access token of the current session
* [`xata auth access-token`](#access-token) — Print the current access token
* [`xata auth refresh-token`](#refresh-token) — Print the stored refresh token, without refreshing the session

## login

Log in to a Xata account

Prints a URL and a code to authorize this machine, or stores an API key with `--api-key` for non-interactive use. The issuer, API URL, console URL and client flags log in against a deployment other than production, which is how Enterprise customers connect the CLI to a custom deployment in their own cloud. Omit them and the CLI uses the default production values.

```bash theme={null}
xata auth login [--force] [--api-key value] [--issuer value] [--api-url value] [--client-id value] [--client-secret value] [--console-url value] [--profile value] [--debug] [--json]
```

**-f, --force** `boolean` (default: false)

Force login even if already logged in, revoking the previous session

**--api-key** `string`

Log in non-interactively with an API key instead of the browser OAuth flow

**--issuer** `string`

Issuer URL for custom environment

**--api-url** `string`

API base URL for custom environment

**--client-id** `string`

Client ID for custom environment (defaults to "cli")

**--client-secret** `string`

Client secret for custom environment

**--console-url** `string`

Console URL for custom environment, used by AI features

**--profile** `string`

The profile to use

**--debug** `boolean`

Print where each resolved value came from

**--json** `boolean`

Output in JSON format when the command supports it. Defaults to on when an AI agent runs the command.

**Examples:**

```bash theme={null}
# Log in from a script or CI
xata auth login --api-key xau_...
# Log in as another profile
xata auth login --profile staging
# Log in to another deployment
xata auth login --profile staging --api-url https://api.staging.example.com
```

## logout

Log out of the current account

Revokes the session of the profile with the identity provider and removes the stored credentials. Because the CLI is a single application to the identity provider, revoking may also sign out other CLI installations that were authorized from the same browser session. Use `--local` when the identity provider is unreachable to remove the stored credentials without revoking the session. Profiles that use an API key are only removed locally; the key itself stays valid.

```bash theme={null}
xata auth logout [--yes] [--local] [--profile value] [--debug] [--json]
```

**--yes** `boolean` (default: false)

Do not ask for confirmation, assume yes.

**--local** `boolean` (default: false)

Only remove the stored credentials, do not revoke the session with the identity provider

**--profile** `string`

The profile to use

**--debug** `boolean`

Print where each resolved value came from

**--json** `boolean`

Output in JSON format when the command supports it. Defaults to on when an AI agent runs the command.

## status

Display active account and authentication state

Reads the stored session without contacting the server, so it stays fast and works offline. It reports an expiry the stored session has already passed, but it cannot see a session revoked server-side. Use `xata auth refresh` to verify against the server.

```bash theme={null}
xata auth status [--profile value] [--debug] [--json]
```

**--profile** `string`

The profile to use

**--debug** `boolean`

Print where each resolved value came from

**--json** `boolean`

Output in JSON format when the command supports it. Defaults to on when an AI agent runs the command.

## switch

Switch to a different Xata account profile

```bash theme={null}
xata auth switch [--profile value] [--debug] [--json] [<arg1>]
```

**--profile** `string`

The profile to use

**--debug** `boolean`

Print where each resolved value came from

**--json** `boolean`

Output in JSON format when the command supports it. Defaults to on when an AI agent runs the command.

**value** `string`

The profile to switch to

## list

List all available Xata account profiles

```bash theme={null}
xata auth list [--profile value] [--debug] [--json]
```

**--profile** `string`

The profile to use

**--debug** `boolean`

Print where each resolved value came from

**--json** `boolean`

Output in JSON format when the command supports it. Defaults to on when an AI agent runs the command.

**Aliases:** `xata auth ls`

## refresh

Refresh the access token of the current session

Refreshes the session even when the current access token is still valid, and stores the new one. Every command already refreshes on its own when the token is about to expire, so this is for scripts that want to fail early, or to rotate the token before a long job.

```bash theme={null}
xata auth refresh [--profile value] [--debug] [--json]
```

**--profile** `string`

The profile to use

**--debug** `boolean`

Print where each resolved value came from

**--json** `boolean`

Output in JSON format when the command supports it. Defaults to on when an AI agent runs the command.

## access-token

Print the current access token

```bash theme={null}
xata auth access-token [--profile value] [--debug] [--json]
```

**--profile** `string`

The profile to use

**--debug** `boolean`

Print where each resolved value came from

**--json** `boolean`

Output in JSON format when the command supports it. Defaults to on when an AI agent runs the command.

## refresh-token

Print the stored refresh token, without refreshing the session

```bash theme={null}
xata auth refresh-token [--profile value] [--debug] [--json]
```

**--profile** `string`

The profile to use

**--debug** `boolean`

Print where each resolved value came from

**--json** `boolean`

Output in JSON format when the command supports it. Defaults to on when an AI agent runs the command.


This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.
