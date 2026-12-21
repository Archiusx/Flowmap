# FlowMap for Jira

**One click turns a Jira project into an interactive map of epics, issues, dependencies and linked Confluence pages.**

Built on Atlassian Forge for Codegeist 2026.

## The problem
A backlog is a list, but work is a network. Which issue blocks which, what belongs to which epic and where the spec lives are spread across many screens.

## What it does
- **Map project**: reads the current project and draws it with Mermaid.js
- Shows parent/child hierarchy, issue links (with their names) and linked Confluence pages
- Colours boxes by status category: to do, in progress, done
- Click a box to open the issue or page
- Filter dependencies, pages and done work; switch direction; zoom and fit
- **Copy Mermaid** to paste the diagram source into docs or a README

## For judges: try it in 3 minutes

**Install:** INSTALL_LINK_HERE (open it and choose your Jira site; add Confluence for real page titles).

**Sample data** (in any Jira project):
1. Create one epic with three child tasks.
2. On one task, add a "blocks" link to another.
3. On one task, add a web link to a Confluence page URL.
4. Move one task to Done and one to In Progress.

**Test:**

| Step | Expected result |
|---|---|
| Open the project, choose **FlowMap**, press **Map project** | Epic and tasks appear with arrows; the status line shows counts |
| Look at the "blocks" pair | Dotted arrow labelled "blocks" |
| Look at the linked task | Yellow Confluence page box attached |
| Untick **Done** | The done task disappears |
| Switch to **Top to bottom**, then **Fit** | Layout changes and fits the width |
| Click any box | The issue or page opens |
| Press **Copy Mermaid** | Button shows "Copied", or the source appears to copy by hand |

## Heatmap, embedded tool and exports
- **Bug heatmap**: one box per module (Jira component, else parent epic). Red means an open High or Highest bug, yellow any open bug, green none. Tap for ticket IDs, priority and assignee
- **Open in draw.io**: edit the current diagram in an embedded draw.io, no extra install
- **Export**: README.md, CSV for Excel, and a client PDF. Client-friendly mode hides ticket IDs and assignees in README and CSV
- **Refresh every minute** keeps the view up to date

Judge check: give a task a High priority Bug in one component, press **Map project**, tap the red box, then try each export button.

## Architecture
```mermaid
flowchart LR
  U[Jira project page<br/>Custom UI] -- invoke --> R[Forge resolver]
  R -- asUser --> J[Jira REST API]
  R -- asUser --> C[Confluence REST API]
  R -- graph data --> U
  U --> M[Bundled Mermaid renderer]
```

## Security and privacy
- Read-only scopes: `read:jira-work`, `read:page:confluence`
- Requests run as the current user, so people see only what they may already see
- No backend of our own, no CDN, no data storage
- draw.io (`embed.diagrams.net`) loads only when you press the button; the diagram is passed to it in your browser
- Mermaid runs with `securityLevel: strict`; the only relaxed CSP rule is inline styles, which Mermaid needs

## Setup
Needs Node.js 22+, the Forge CLI and an Atlassian developer site.

```bash
npm install -g @forge/cli
forge login
npm install
forge register          # writes your own app id into manifest.yml
forge deploy
forge install           # choose Jira and enter your-site.atlassian.net
forge install           # optional: again for Confluence, for real page titles
```
Then open a Jira project, choose **FlowMap** in the project navigation and press **Map project**.

The UI bundle (`static/app/bundle.js`) is committed, so no build step is needed. After editing `static/ui/`, run `npm run build`.

### Android (Termux)
`pkg install nodejs-lts git unzip`, then follow the steps above. No Docker or tunnel is used. If `npm install` fails on an optional native package, use `npm install --omit=dev --ignore-scripts`.

## Tests
`npm test` checks the diagram builder and Confluence link parsing.

## Project layout
| Path | Purpose |
|---|---|
| `manifest.yml` | Forge module, scopes, runtime |
| `src/` | Resolver and data shaping |
| `static/ui/` | UI source |
| `static/app/` | Deployed UI |

## Limits
- First 200 issues per project
- Confluence links are read for the first 40 of those issues
- Only links between issues in the same project are drawn

## Roadmap
Cross-project maps, more embedded tools, live multi-cursor co-editing with a Rovo agent.

## License
MIT
