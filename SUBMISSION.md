# Ship Signal: Codegeist 2026 submission packet

Name: Ship Signal
Tagline: Is this release ready to ship? A 0-100 score for any Jira fix version, with every deduction explained, for people and for Rovo.
Repo (public): https://github.com/beingRealFrank/ship-signal
Video: https://youtu.be/i5vA4we5Meo
Installation link: https://beingrealfrank.github.io/ship-signal/install/
Forge app ID: a1675b47-10c8-4420-ba0c-e20207c6de82 (deployed to production, v2.0.0, installed on frankjgilroy.atlassian.net)
Category: Apps for Software Teams. Bonus awards (select both): Best Agents (rovo:agent) and Best app with Atlassian MCP (rovo:mcp).
Built with: Atlassian Forge (UI Kit, Rovo agent, Rovo MCP, Jira REST), TypeScript, React 18.

## Inspiration
Release go/no-go meetings run on gut feel and a half-read board. We wanted one number the team can trust because it shows its working.

## What it does
Ship Signal is a Jira project page plus a Rovo agent and MCP tools. Pick a fix version and it scores it 0-100 (Ready, At risk, Not ready) from six checks: open high-priority issues, flagged or blocked work, unowned issues, recently reopened issues, Confluence release notes linked, and whether remaining work fits the release date. Each check is a table row with the points it cost and linked issues. Ask Rovo "Is 2.4.0 ready to ship?" or "What is blocking 2.4.0?" and the agent answers from the same checks.

## How we built it
A Forge app with a jira:projectPage (UI Kit), a rovo:agent with conversation starters, and a rovo:mcp module exposing get-release-readiness, list-release-blockers and list-upcoming-releases. Scoring is a pure, unit-tested function. Everything runs asUser() with one read scope (read:jira-work).

## Challenges
Making every point traceable to an issue, paginating Jira search correctly, and keeping the page and the agent on identical logic.

## What's next
Confluence-based risk notes, Slack digests, per-team scoring weights.

## Try it
Demo video: https://youtu.be/i5vA4we5Meo. Install link: https://beingrealfrank.github.io/ship-signal/install/

## Testing instructions (for the judges field)
1. Open the installation link above and install Ship Signal on a Jira site you administer. No configuration, no external accounts, no API keys.
2. In any software project that has fix versions (Releases), open the project's "Ship Signal" tab. Pick a version in the dropdown to see its 0-100 score, verdict and the table of checks.
3. For Rovo: open Rovo chat, choose the "Ship Signal" agent and ask "Is 2.4.0 ready to ship?" or "What is blocking 2.4.0?" (any version name from your project). The same tools are exposed by the Rovo MCP module.
4. No data is stored and nothing leaves Atlassian. Required scope: read:jira-work only.

## How it meets the main technology requirement
Ship Signal is a Forge app (manifest, production deployment v2.0.0) built on Jira: a jira:projectPage module (UI Kit) that reads Jira projects, versions, issues, links and history through the Jira REST API, plus Rovo (rovo:agent and rovo:mcp).

## Bonus write-up
Best Agents: Ship Signal ships a Rovo agent (rovo:agent) that answers "Is 2.4.0 ready to ship?" and "What is blocking 2.4.0?" by calling three Forge actions that read live Jira data and explain every deduction.
Best app with Atlassian MCP: the same three actions are exposed as tools through a Forge rovo:mcp module (get-release-readiness, list-release-blockers, list-upcoming-releases), so any MCP-capable agent the site admin connects can call them.
The app runs entirely on Atlassian with one read scope (read:jira-work), no external egress and no data stored.
