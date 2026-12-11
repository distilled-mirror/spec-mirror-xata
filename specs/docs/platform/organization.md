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

# Organizations

> Collaborate with your team in a shared organization

## What is an Organization?

An organization is a hierarchical structure that supports multiple projects, each with their own database and branches. You can invite members to an organization and projects, and this is the entity you are billed on.

Each member is either an Admin or an Editor. Admins manage the organization, including its members, billing and API keys; Editors work with its projects and branches. See [Organization roles](https://xata.io/docs/platform/organization-roles.md) for what each role can do.

![Organization overview interface](https://mintcdn.com/xata/PDDxPY9xptrEGBCP/images/platform/organization.png?fit=max\&auto=format\&n=PDDxPY9xptrEGBCP\&q=85\&s=8c6dc3416156fde7d5f3a46466b4114c)

## Create an Organization

Set up your organization to start collaborating with your team and managing multiple projects.

![Create organization interface](https://mintcdn.com/xata/PDDxPY9xptrEGBCP/images/platform/organization-create.png?fit=max\&auto=format\&n=PDDxPY9xptrEGBCP\&q=85\&s=705b068133e492fb23ee12d09cda6ec1)

### From the CLI

Use the Xata CLI to create organizations programmatically:

```bash theme={null}
# Create a new organization
xata organization create --name "My Company"
```

For more CLI commands, see the [CLI Reference](https://xata.io/docs/cli/organization.md).

## Invite Members

Admins add team members to your organization by sending invitation emails. Each invitation sets the role the new member holds once they accept, **Editor** by default. See [Organization roles](https://xata.io/docs/platform/organization-roles.md) for how to choose or change a role.

![Invite members interface](https://mintcdn.com/xata/PDDxPY9xptrEGBCP/images/platform/organization-invite-members.png?fit=max\&auto=format\&n=PDDxPY9xptrEGBCP\&q=85\&s=07493f80faece810fe5632dd1163c90b)

### Managing Invitations

You can manage organization invitations through the Console, CLI and API. Every member can list and view invitations; sending, resending and deleting them requires Admin:

* **Send invitations**: Invite users by email to join your organization as an Admin or an Editor
* **List invitations**: View all pending and expired invitations with filtering options
* **View invitation details**: Get information about a specific invitation
* **Resend invitations**: Send a fresh invitation email with an extended expiration time
* **Delete invitations**: Cancel an existing invitation

## Organization API Keys

Manage API keys at the organization level for team-wide access and permissions.

![Organization API keys interface](https://mintcdn.com/xata/PDDxPY9xptrEGBCP/images/platform/organization-api-key.png?fit=max\&auto=format\&n=PDDxPY9xptrEGBCP\&q=85\&s=7a72f1c0648755b2d01f00e99a1ed23f)

Organization API keys provide centralized access control across all projects and branches within your organization. These keys can be scoped to specific projects, branches, or functionality levels.

Only Admins can create, list and delete organization API keys. An organization API key acts with Admin access, limited by its scopes.

For more detailed information about API key management, see [Account API Keys](https://xata.io/docs/platform/api-key.md).

## Billing

Manage billing and usage across your entire organization with centralized cost tracking and allocation.

![Organization billing interface](https://mintcdn.com/xata/PDDxPY9xptrEGBCP/images/platform/organization-billing.png?fit=max\&auto=format\&n=PDDxPY9xptrEGBCP\&q=85\&s=c50d6e7bdc6b9aa115aa516f09aa9536)

Organization billing allows you to view both upcoming and historic invoices. Only Admins can view and change billing.

## Request Organization Deletion

Admins can submit a deletion request for an organization through the API. This flags the organization for deletion. Once accepted, the organization is immediately inaccessible.

```bash theme={null}
curl -X POST https://api.xata.tech/organizations/{organizationID}/deletion-request \
  -H "Authorization: Bearer $XATA_API_KEY"
```

A successful request returns `202 Accepted`.

> [!NOTE]
>
> The request is rejected with `409 Conflict` if the organization still has active projects or outstanding invoices. Delete or transfer all projects and settle outstanding invoices before requesting deletion.

This endpoint requires an API key with the `org:delete` scope. See [API Keys](https://xata.io/docs/platform/api-key.md) for details on scoping.

For the immediate destructive variant, use the `DELETE /organizations/{organizationID}` endpoint, or the CLI:

```bash theme={null}
xata organization delete --organization <id>
```


This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.
