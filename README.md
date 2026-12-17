# DripTell

Use Claude to review a customer conversation, find the lead behind it, and decide what to do next. DripTell connects Claude to one workspace at a time. It uses the same inbox, contacts, campaigns, meetings, and permissions you use in DripTell.

## Connect your workspace

1. Install the DripTell plugin and select **Connect** for DripTell. If you already use the DripTell connector, use that connection.
2. Sign in to DripTell as an owner or manager with integration access. Check the workspace name and the destination shown on the consent screen.
3. Review the selected permissions and uncheck anything you don't need. For a first look, keep **Workspace overview** and **View conversations**.
4. Select **Connect securely**, then ask Claude which workspace is connected.

The plugin uses the [DripTell MCP server](https://app.driptell.com/api/mcp) with OAuth. Keep passwords and access tokens out of chat. Your role, channel access, record ownership, and plan limits still apply. You can revoke the connection in [MCP & AI agents](https://app.driptell.com/settings/integrations/mcp).

## Try it

- “Summarize my five most recent open WhatsApp conversations. Who is waiting on us?”
- “List open leads by stage and flag any that need a follow-up.”
- “Compare the failure counts for my last three campaigns. Keep this read-only.”
- “Draft a reply to the last question in this conversation and show me the preview.”

## What can change

With the relevant permissions, Claude can assign chats, add internal notes, update contacts and leads, organize groups and tags, and manage meeting details. Changes can trigger existing workflows. Before sending a customer reply, confirm the exact conversation and message in the preview. A reply may pause automatic responses.

Claude can prepare a campaign copy, pause a scheduled campaign, or save an inactive automation draft. Bulk sends, automation activation, and record deletion are unavailable through this integration.

[Setup guide](https://driptell.com/integrations/mcp) · [Privacy policy](https://driptell.com/privacy-policy) · [Terms](https://driptell.com/terms-and-conditions) · [Support](https://driptell.com/contact)
