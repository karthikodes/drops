# gmail-mcp: move your Gmail agent onto Google's MCP server

You commented **GMAIL**. Here's the step-by-step from the reel.

From **1 February 2027**, anything that is (or is driven by) an AI agent or AI model has to reach Gmail, Drive, Calendar and the rest of Google Workspace through Google's own MCP servers or its CLI (`gwscli`), not the REST APIs. Agents that keep calling the API directly are held to the free Standard tier limits, whatever tier you pay for, and they break Google's new terms. Normal apps with no AI in the loop keep the API.

Six steps, each checked against Google's own pages on 1 Dec 2026 (links at the bottom). Not legal advice.

---

## 1 · Check if the rule covers you

It covers you if an AI model decides what to read or do in your Google account: an inbox agent, a coding agent with a Workspace plugin, a script that pipes your emails into an LLM. It does not cover a plain script or sync with no AI in the loop. When in doubt, treat it as an agent: the terms say you may not disguise one.

## 2 · Make a sign-in that is marked as an AI agent

The MCP servers only accept OAuth clients with **Use this client for an AI-powered agent** ticked.

- **Just you, on your own Google account:** open *Personal mode onboarding* ("Quick setup for personal use") in the Google Cloud console. Pick or create a project, keep *Web application*, add your MCP client's redirect URI (for Claude: `https://claude.ai/api/mcp/auth_callback`), check that **Use this client for an AI-powered agent** is selected, agree to the User Data Policy and click Continue. It turns on the APIs and MCP services and gives you a Client ID and Client Secret.
- **A team, or several users:** turn on the MCP services first, then in *Google Auth Platform > Clients* tick **Use this client for an AI-powered agent**. If your current client can't be changed, make a new client just for the agent.

```
gcloud services enable gmailmcp.googleapis.com drivemcp.googleapis.com calendarmcp.googleapis.com --project=PROJECT_ID
```

## 3 · Point your agent at Gmail's MCP server

Add a remote MCP server in your agent (Claude, Antigravity or your own MCP client) with:

```
https://gmailmcp.googleapis.com/mcp/v1
```

and the Client ID and Secret from step 2. Drive and Calendar work the same way (`drivemcp.googleapis.com/mcp/v1`, `calendarmcp.googleapis.com/mcp/v1`). Prefer a terminal? Google's `gwscli` does the same job for agents.

## 4 · Swap the API calls for MCP tools

Gmail's server has 30 tools. The common swaps:

| Your agent did this with the API | Use this MCP tool |
|---|---|
| search the inbox | `search_threads` |
| read a thread or message | `get_thread`, `get_message` |
| write a draft reply | `create_draft`, `update_draft` |
| send or reply | `send_message`, `reply`, `forward` |
| file things | `label_message`, `label_thread`, `create_label` |

Sending, replying and forwarding ask the user to confirm first. If your MCP client can't show that confirmation form, Google's fallback endpoint (`/mcp/v1self`) works, but it has no send, reply or forward.

## 5 · Check your daily budget

- **Free (Standard tier):** 5,000 requests a day per project, reset at midnight Pacific. `search_threads` and `list_drafts` count as 10 each, so 500 searches use the whole day.
- **More than that (Scaled tier):** needs a billing account and a quota request. From **1 April 2027**, Gmail, Drive and Calendar MCP calls are billed from the first successful request: $0.10 to $0.50 per 1,000, depending on the tool (searching and reading threads are in the $0.50 bucket).

## 6 · Fix what your agent keeps

- Memory built from Workspace data (embeddings, memory indexes, user profiles, findings): delete it within **30 days**.
- When a user disconnects or revokes access: delete their data and anything derived from it.
- Never use any of it for model training, fine-tuning, evals or distillation.
- Google can cut the agent off immediately if it reasonably believes you broke these.

---

## Sources (Google's own pages)

- [Workspace AI Tools Addendum](https://workspace.google.com/terms/ai-tools/) (last modified 24 Nov 2026)
- [Configure the Google Workspace MCP servers](https://developers.google.com/workspace/guides/configure-mcp-servers)
- [Gmail API and MCP server quotas](https://developers.google.com/workspace/gmail/api/reference/quota) (tool list and costs)
- [API and MCP server pricing and billing tiers](https://developers.google.com/workspace/guides/quota-pricing)

---

*AI Without The Hype, from [@karthikodes](https://instagram.com/karthikodes).*
