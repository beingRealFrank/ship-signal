# Ship Signal

> ## Install
> **[Install Ship Signal on your Jira site](https://developer.atlassian.com/console/install/a1675b47-10c8-4420-ba0c-e20207c6de82?signature=AYABeMCquzof5z2xEJziIpErxIMAAAADAAdhd3Mta21zAEthcm46YXdzOmttczp1cy13ZXN0LTI6NzA5NTg3ODM1MjQzOmtleS83MDVlZDY3MC1mNTdjLTQxYjUtOWY5Yi1lM2YyZGNjMTQ2ZTcAuAECAQB4CxqLTo9l4lqXuFjNim1xJM%2Bp%2F3TVP9xHS2BrU5DRRucBJxF7Gikt1DCl0Pa9dNch9wAAAH4wfAYJKoZIhvcNAQcGoG8wbQIBADBoBgkqhkiG9w0BBwEwHgYJYIZIAWUDBAEuMBEEDMfMu6x6CYEDtkKEUgIBEIA7xneBgD61AEhUz3NfwudXgIQmL9TwtfpCroM%2Fa7TgZXn5Jcy0WUUov%2FF7dOULrV68Ftz%2FySYWvc2atsEAB2F3cy1rbXMAS2Fybjphd3M6a21zOmV1LXdlc3QtMTo3MDk1ODc4MzUyNDM6a2V5LzQ2MzBjZTZiLTAwYzMtNGRlMi04NzdiLTYyN2UyMDYwZTVjYwC4AQICAHi9bVMAkme4qVQX1fQHo6ePw3H40A7cGfz7yrmSfBWMXgGrH91%2Fu%2FaoU22M8wDwNME9AAAAfjB8BgkqhkiG9w0BBwagbzBtAgEAMGgGCSqGSIb3DQEHATAeBglghkgBZQMEAS4wEQQMFatGPvksHCOMbFJyAgEQgDslGGBdlIC3EifmtzyB%2Fb7iutUIvZvmfT8P7k0GZpE%2F2hi%2F6Ta5VHnYOeUVSpfziyAKEH7QqA7yny6dywAHYXdzLWttcwBLYXJuOmF3czprbXM6dXMtZWFzdC0xOjcwOTU4NzgzNTI0MzprZXkvNmMxMjBiYTAtNGNkNS00OTg1LWI4MmUtNDBhMDQ5NTJjYzU3ALgBAgIAeDYASx0XCjkny4iLV6vz%2BKtEGSGT6kdt0QRpkn6D%2FlVEASrtXzLVDF7FSMnYT0Ix2ecAAAB%2BMHwGCSqGSIb3DQEHBqBvMG0CAQAwaAYJKoZIhvcNAQcBMB4GCWCGSAFlAwQBLjARBAy3NwHHarc47YUFaA8CARCAO6V7KqY9g25hFfHW%2B0JjfbMtT3MG4ukW8ks%2FrY7R%2BULFzEUYYPkwtpePzy0qN%2FUbxRDWP0KSayOMG0%2BcAgAAAAAMAAAQAAAAAAAAAAAAAAAAAMza4J8Cbx7FcIoY%2F1VSRWz%2F%2F%2F%2F%2FAAAAAQAAAAAAAAAAAAAAAQAAADKGdHTO6wbG%2Bmxr7WxAjHI50%2BGe4j0HK5%2BtgRKhkMPTrssl62H4j26MLcYANsf6FudZDM9Vpv5QOWgqXkZdRB0bBU0%3D&product=jira)**
> Open the link while signed in as a Jira site admin, choose your site, and approve (one read scope, `read:jira-work`). No configuration or API keys. Then open any software project, go to the **Ship Signal** tab, and pick a version. Full link, in case the button does not render:
> `https://developer.atlassian.com/console/install/a1675b47-10c8-4420-ba0c-e20207c6de82?signature=AYABeMCquzof5z2xEJziIpErxIMAAAADAAdhd3Mta21zAEthcm46YXdzOmttczp1cy13ZXN0LTI6NzA5NTg3ODM1MjQzOmtleS83MDVlZDY3MC1mNTdjLTQxYjUtOWY5Yi1lM2YyZGNjMTQ2ZTcAuAECAQB4CxqLTo9l4lqXuFjNim1xJM%2Bp%2F3TVP9xHS2BrU5DRRucBJxF7Gikt1DCl0Pa9dNch9wAAAH4wfAYJKoZIhvcNAQcGoG8wbQIBADBoBgkqhkiG9w0BBwEwHgYJYIZIAWUDBAEuMBEEDMfMu6x6CYEDtkKEUgIBEIA7xneBgD61AEhUz3NfwudXgIQmL9TwtfpCroM%2Fa7TgZXn5Jcy0WUUov%2FF7dOULrV68Ftz%2FySYWvc2atsEAB2F3cy1rbXMAS2Fybjphd3M6a21zOmV1LXdlc3QtMTo3MDk1ODc4MzUyNDM6a2V5LzQ2MzBjZTZiLTAwYzMtNGRlMi04NzdiLTYyN2UyMDYwZTVjYwC4AQICAHi9bVMAkme4qVQX1fQHo6ePw3H40A7cGfz7yrmSfBWMXgGrH91%2Fu%2FaoU22M8wDwNME9AAAAfjB8BgkqhkiG9w0BBwagbzBtAgEAMGgGCSqGSIb3DQEHATAeBglghkgBZQMEAS4wEQQMFatGPvksHCOMbFJyAgEQgDslGGBdlIC3EifmtzyB%2Fb7iutUIvZvmfT8P7k0GZpE%2F2hi%2F6Ta5VHnYOeUVSpfziyAKEH7QqA7yny6dywAHYXdzLWttcwBLYXJuOmF3czprbXM6dXMtZWFzdC0xOjcwOTU4NzgzNTI0MzprZXkvNmMxMjBiYTAtNGNkNS00OTg1LWI4MmUtNDBhMDQ5NTJjYzU3ALgBAgIAeDYASx0XCjkny4iLV6vz%2BKtEGSGT6kdt0QRpkn6D%2FlVEASrtXzLVDF7FSMnYT0Ix2ecAAAB%2BMHwGCSqGSIb3DQEHBqBvMG0CAQAwaAYJKoZIhvcNAQcBMB4GCWCGSAFlAwQBLjARBAy3NwHHarc47YUFaA8CARCAO6V7KqY9g25hFfHW%2B0JjfbMtT3MG4ukW8ks%2FrY7R%2BULFzEUYYPkwtpePzy0qN%2FUbxRDWP0KSayOMG0%2BcAgAAAAAMAAAQAAAAAAAAAAAAAAAAAMza4J8Cbx7FcIoY%2F1VSRWz%2F%2F%2F%2F%2FAAAAAQAAAAAAAAAAAAAAAQAAADKGdHTO6wbG%2Bmxr7WxAjHI50%2BGe4j0HK5%2BtgRKhkMPTrssl62H4j26MLcYANsf6FudZDM9Vpv5QOWgqXkZdRB0bBU0%3D&product=jira`
> Demo video: https://youtu.be/x9SoWhpZD3o


**Is this release ready to ship?** Ship Signal answers that for any Jira fix version, using the
context your team already has in Jira and Confluence, and it shows its working.

It is a Forge app with two surfaces:

1. **A Jira project page** (UI Kit). It lists the project's unreleased versions, scores the selected one from
   0 to 100, gives a verdict (*Ready*, *At risk* or *Not ready*), and shows a table of every check with the
   points it cost and the issues behind it, each linked.
2. **Rovo MCP tools** (`rovo:mcp` module). The same checks are exposed as tools, so a Rovo agent (or any
   MCP-compatible client the site admin connects) can answer "Is 2.4 ready to ship?" or "What's blocking 2.4?".

## How readiness is scored

The score starts at 100. Each check removes points, and each one has a cap so a single problem can't hide
the others. Every deduction is shown with its reason.

| Check | Deduction |
|---|---|
| Open high-priority issues (Highest, High, Blocker, Critical) | -10 each, max -30 |
| Flagged issues, issues blocking open work, or issues blocked by unresolved issues | -8 each, max -25 |
| Open issues with no assignee | -3 each, max -15 |
| Issues reopened in the last 14 days (resolution cleared) | -5 each, max -10 |
| No Confluence release-notes page linked to the version | -10 |
| Schedule risk: past the release date with work open, or ≤7 days left with >25% open | -10 |

**Verdict:** *Ready* at 85+ with no open high-priority issues, *At risk* at 60+, otherwise *Not ready*.

The release-notes check looks for a Confluence (`/wiki/`) link in the version's remote links, then in the version
description.

## Rovo MCP tools

| Tool | Inputs | Returns |
|---|---|---|
| `get-release-readiness` | `projectKey`, `version` (name or id) | Score, verdict and every check as text |
| `list-release-blockers` | `projectKey`, `version` | Each blocking issue with assignee and reason |
| `list-upcoming-releases` | `projectKey` | Each unreleased version with verdict, score and open count |

Example prompts for a Rovo agent that has these tools:

- "Is SHIP version 2.4.0 ready to ship?"
- "What's blocking the 2.4.0 release in SHIP, and who owns each blocker?"
- "Which upcoming SHIP releases are at risk?"

All Jira calls run **as the invoking user** (`asUser()`), so the page and the tools only see what that person can
already see. The only scope is `read:jira-work`. The app never writes to Jira.

## Install

**One-click install on your Jira Cloud site:** [Install Ship Signal](https://developer.atlassian.com/console/install/a1675b47-10c8-4420-ba0c-e20207c6de82?signature=AYABeMCquzof5z2xEJziIpErxIMAAAADAAdhd3Mta21zAEthcm46YXdzOmttczp1cy13ZXN0LTI6NzA5NTg3ODM1MjQzOmtleS83MDVlZDY3MC1mNTdjLTQxYjUtOWY5Yi1lM2YyZGNjMTQ2ZTcAuAECAQB4CxqLTo9l4lqXuFjNim1xJM%2Bp%2F3TVP9xHS2BrU5DRRucBJxF7Gikt1DCl0Pa9dNch9wAAAH4wfAYJKoZIhvcNAQcGoG8wbQIBADBoBgkqhkiG9w0BBwEwHgYJYIZIAWUDBAEuMBEEDMfMu6x6CYEDtkKEUgIBEIA7xneBgD61AEhUz3NfwudXgIQmL9TwtfpCroM%2Fa7TgZXn5Jcy0WUUov%2FF7dOULrV68Ftz%2FySYWvc2atsEAB2F3cy1rbXMAS2Fybjphd3M6a21zOmV1LXdlc3QtMTo3MDk1ODc4MzUyNDM6a2V5LzQ2MzBjZTZiLTAwYzMtNGRlMi04NzdiLTYyN2UyMDYwZTVjYwC4AQICAHi9bVMAkme4qVQX1fQHo6ePw3H40A7cGfz7yrmSfBWMXgGrH91%2Fu%2FaoU22M8wDwNME9AAAAfjB8BgkqhkiG9w0BBwagbzBtAgEAMGgGCSqGSIb3DQEHATAeBglghkgBZQMEAS4wEQQMFatGPvksHCOMbFJyAgEQgDslGGBdlIC3EifmtzyB%2Fb7iutUIvZvmfT8P7k0GZpE%2F2hi%2F6Ta5VHnYOeUVSpfziyAKEH7QqA7yny6dywAHYXdzLWttcwBLYXJuOmF3czprbXM6dXMtZWFzdC0xOjcwOTU4NzgzNTI0MzprZXkvNmMxMjBiYTAtNGNkNS00OTg1LWI4MmUtNDBhMDQ5NTJjYzU3ALgBAgIAeDYASx0XCjkny4iLV6vz%2BKtEGSGT6kdt0QRpkn6D%2FlVEASrtXzLVDF7FSMnYT0Ix2ecAAAB%2BMHwGCSqGSIb3DQEHBqBvMG0CAQAwaAYJKoZIhvcNAQcBMB4GCWCGSAFlAwQBLjARBAy3NwHHarc47YUFaA8CARCAO6V7KqY9g25hFfHW%2B0JjfbMtT3MG4ukW8ks%2FrY7R%2BULFzEUYYPkwtpePzy0qN%2FUbxRDWP0KSayOMG0%2BcAgAAAAAMAAAQAAAAAAAAAAAAAAAAAMza4J8Cbx7FcIoY%2F1VSRWz%2F%2F%2F%2F%2FAAAAAQAAAAAAAAAAAAAAAQAAADKGdHTO6wbG%2Bmxr7WxAjHI50%2BGe4j0HK5%2BtgRKhkMPTrssl62H4j26MLcYANsf6FudZDM9Vpv5QOWgqXkZdRB0bBU0%3D&product=jira)

To build and deploy it yourself instead:

```bash
npm install
npm test            # scoring unit tests
npm run typecheck
forge deploy -e development
forge install --site <your-site>.atlassian.net --product jira -e development
```

Then open a Jira project and choose **Ship Signal** in the project sidebar. To use the tools, create a custom
agent in Rovo Studio, add the *Ship Signal* tools from **Connected apps**, and publish it.

## Code

- `src/core/readiness.ts`: pure scoring logic, unit-tested in `src/core/readiness.test.ts`
- `src/core/jira.ts`: gathers versions, issues, links, flags, reopen history and release-notes links
- `src/resolvers.ts`: backend for the project page
- `src/mcp.ts`: the Rovo MCP tool handlers
- `src/frontend/index.tsx`: the UI Kit project page

## License

MIT. See [LICENSE](LICENSE).
