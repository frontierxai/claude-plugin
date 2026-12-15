# Arcla — Claude plugin

Connect Claude to your Arcla calls and knowledge base. Claude can find and
plan your calls, read their transcripts, and prepare notes and outlines. It
can also search your organization's knowledge base and suggest additions to
it. Connecting is the
URL and nothing else: Arcla runs its own OAuth authorization server, so
there is no client id to be handed out of band and no API key to paste or
store.

## Install (Claude Code)

    claude plugin marketplace add frontierxai/claude-plugin
    claude plugin install arcla@arcla

The plugin adds the Arcla MCP server to Claude Code but does not sign you
in. Run `/mcp` and select `arcla`: your browser opens, you sign in with
Arcla, pick the organization, and approve. That is the whole flow — no
client id, no key. Tokens live in your OS credential store and refresh
automatically.

To disconnect, run `/mcp`, select `arcla` and disconnect — that removes the
tokens from this machine. A self-serve connected-apps page where you can
revoke the grant itself is not built yet (FRO-5128); until it ships, ask
Arcla support to revoke it and an operator will do so.

## Without the plugin

Adding the URL is the entire setup:

    claude mcp add --transport http arcla https://mcp.arcla.com/mcp/v1

In Claude Desktop or claude.ai, add a custom connector with that same URL.
Nothing goes in "Advanced settings".

## Staging (Arcla team)

    claude mcp add --transport http arcla-stg https://mcp-stg.arcla.com/mcp/v1

## Multiple organizations

You pick the organization on Arcla's own consent page when you connect, and
the connection is bound to the org you choose. If you belong to a single org
there is nothing to choose.

To use a different organization, reconnect: `/mcp`, disconnect `arcla`,
then connect again and pick the other org.

## Skills

The plugin also carries Arcla's chat skills, so Claude knows how to do a
whole job with the tools rather than improvising one from their
descriptions. Claude picks a skill from what you say; there is nothing to
invoke.

- **Prepare me for this call** (`call-prep`): catches up on everything on
  record for your next call, then gives a short brief: what we know, with
  where each fact came from, and what is still unknown.
- **How did I do on this call?** (`call-review`): feedback on a call that
  has started or ended, each point with a quote from the call.
- **Update the CRM** (`crm-update`): reads a call and proposes changes to
  the CRM records it touched. Needs a CRM connection in your assistant
  (for example a HubSpot or Salesforce connector).
- **Save this for the team** (`save-for-team`): turns something from a call
  into an FAQ, an objection or a competitor point for your team. It goes to
  your team's admins to approve before calls use it. Nothing is sent until
  you have seen the exact text.
- **Research this person or company** (`research`): who someone is and how
  they fit, from what is on record first and then the web, in a few
  sentences that each name their source.
- **What do I owe people?** (`follow-ups`): what your recent calls still
  have waiting (drafted follow-up emails, CRM updates, what you said you
  would do), then one call at a time. It marks an email sent only once you
  say it went out.
- **What's coming up?** (`week-ahead`): your coming meetings by day, which
  are set up in Arcla and have a prep sheet, and help getting any of them
  ready.
- **What's our history with them?** (`account-history`): what a company or
  person has said and agreed across your team's calls with them, or the
  answer to one question about it.
- **What's our answer?** (`knowledge-answer`): the team's own answer to a
  buyer's question, an objection or a competitor point, with its source.
- **Make a team outline** (`team-outline`): drafts an outline for one kind
  of call from your own points, saved as a draft after you have seen it. A
  team admin saves it.

Skills your team wrote in Arcla, and your own personal ones, are not in the
plugin: Claude gets those from the Arcla connector itself, as prompts or,
where Claude supports it, as skills.

The files under `plugin/skills/<skill-id>/SKILL.md` are **generated, never
edited by hand**: each is the released text of the same skill the Arcla
desktop chat runs, with a short preamble for assistants that do not have a
call open on screen. They are written by
`bun run --filter @frontierx/call-server docs:plugin-skills` in the Arcla
monorepo, and a test there fails when the files and the skill text disagree.
An edit here is lost on the next run; change the skill text instead.

## Tools

Every call tool is scoped to **your own calls**, org admins included —
colleagues' calls and transcripts are not reachable through this connection.
The knowledge base, competitors, objections and call outlines are shared
across the organization by design.

Members can propose additions to the knowledge base, competitors and
objections for an admin to review. Making or changing a call outline needs an
org admin. A few tools are switched on per environment, so your connection
may list fewer than the table below.

<!-- mcp-tools:start (generated from CUSTOMER_MCP_TOOLS; run `bun run --filter @frontierx/call-server docs:plugin-readme`) -->

| Tool | What it does | Reaches |
|---|---|---|
| `find_calls` | Find your calls, and your team's earlier calls with the same people: summaries and objectives only. | Your organisation |
| `get_call` | Look up one of your calls: what was said, your notes, objectives, outline, to-dos, follow-up email and prep sheet. | Your calls |
| `list_calendar_events` | See the meetings on your connected calendar, and who is invited to them. | Your calendar |
| `plan_call` | Plan a call Arcla will help with, from a calendar meeting or just a title, so it shows on your prep screen. | Your calls |
| `search_knowledge` | Search or browse your team's knowledge base: documents, facts, answers, competitors and objection handling. | Your organisation |
| `get_knowledge` | Read one document, fact, answer, competitor or objection from your knowledge base. | Your organisation |
| `get_outlines` | See your team's call outlines, or read one: its steps, objectives, coaching notes and plays. | Your organisation |
| `save_outline` | Make a new call outline for your team, as a draft, or change one a part at a time. Admins only. | Your organisation |
| `update_call` | Change one of your calls: its title, time or attendees, its outline, its objectives or its notes. | Your calls |
| `delete_call` | Remove one of your calls that has not started yet. | Your calls |
| `propose_knowledge` | Suggest an FAQ, a fact, an objection answer or a competitor talking point, for an admin to review before it is used. | Your organisation |
| `mark_follow_up_email_sent` | Record that you sent the follow-up email for one of your calls. Arcla never sends it. | Your calls |
| `list_follow_ups` | See which of your calls still have CRM updates or a follow-up email waiting. | Your calls |
| `bring_in_calls` | Bring earlier calls from your call recorder into Arcla, once you approve. | Your calls |

<!-- mcp-tools:end -->

## Try it

- *"List my calls from today, then turn the latest one into a set of tickets."*
- *"Plan my next meeting with Acme and draft an outline from our last call."*
- *"Search the knowledge base for our refund policy and summarize it."*
