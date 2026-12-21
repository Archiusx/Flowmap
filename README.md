<div align="center">

# 🗺️ FlowMap for Jira

### See your project's health, not just its backlog.

![Forge](https://img.shields.io/badge/Atlassian-Forge-0052CC?logo=atlassian&logoColor=white)
![Mermaid](https://img.shields.io/badge/Diagrams-Mermaid.js-FF3670?logo=mermaid&logoColor=white)
![Node](https://img.shields.io/badge/Node.js-22-339933?logo=node.js&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-lightgrey)

**Codegeist 2026**

[Install](INSTALL_LINK_HERE) · [Judge guide](#-judge-guide) · [Features](#-features) · [Architecture](#-architecture)

</div>

---

## 🎯 The problem

A backlog is a list, but a product is a system. Teams struggle to see **where bugs cluster**, **what blocks what** and **how to explain status** to a client.

## ✨ Features

<table>
<tr>
<td width="50%" valign="top">

### 🔥 Bug heatmap
One box per module.
🔴 open High/Highest bug
🟡 other open bugs
🟢 no open bugs

Tap a box for ticket, priority and owner.

</td>
<td width="50%" valign="top">

### 🕸️ Issue map
Epics, child issues, named dependencies and linked Confluence pages in one diagram. Click to open.

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 🧩 Embedded draw.io
Open the current diagram in draw.io inside Jira and keep editing.

</td>
<td width="50%" valign="top">

### 📤 Exports
README.md, CSV for Excel and a client PDF. Client-friendly mode hides ticket IDs and owners.

</td>
</tr>
</table>

---

## 🏗 Architecture

```mermaid
flowchart LR
  subgraph Browser
    UI[Custom UI] --> M[Mermaid renderer]
    UI --> X[Exports]
    UI -. on demand .-> D[draw.io embed]
  end
  subgraph Forge
    R[Resolver]
  end
  UI -- invoke --> R
  R -- as user --> J[(Jira)]
  R -- as user --> C[(Confluence)]
```

## 🔄 How one click works

```mermaid
sequenceDiagram
  actor U as User
  participant A as FlowMap UI
  participant F as Forge resolver
  participant J as Jira and Confluence
  U->>A: Map project
  A->>F: getGraph
  F->>J: Read issues and links
  J-->>F: Data
  F-->>A: Graph
  A-->>U: Diagram
```

---

## 🧑‍⚖️ Judge guide

**1. Install:** open the [install link](INSTALL_LINK_HERE) and choose your Jira site.

**2. Add sample data:** two components, one High priority **Bug** in one of them, one "blocks" link between the components, and a Confluence page link on a task.

**3. Try it:**

| Do this | You should see |
|---|---|
| Open **FlowMap** in a project, press **Map project** | Heatmap with a red module |
| Tap the red box | Bug ID, priority, owner |
| Choose **Issue map** | Dependencies and page boxes |
| Press **Open in draw.io** | Diagram opens in the editor |
| Press **README.md**, **CSV**, **Client PDF** | Report files |

---

## 🚀 Setup

```bash
npm install -g @forge/cli
forge login
npm install --omit=dev --ignore-scripts
forge register
forge deploy -e production
forge install -e production
```

The UI bundle is committed. To change the UI: `npm install && npm run build`. To test: `npm test`.

## 📁 Project structure

```text
├── manifest.yml        Forge module, scopes, permissions
├── src/
│   ├── index.js        Resolver
│   └── data.js         Data shaping
├── static/
│   ├── ui/             main.js, diagram.js, report.js
│   └── app/            index.html, bundle.js
└── test.mjs            Logic tests
```

## 🔐 Security

- Read-only scopes, requests run as the current user
- No backend of our own, no data storage
- Mermaid runs in strict mode
- draw.io loads only on button press

## ⚠️ Limits

First 200 issues per project. Confluence links are read for the first 40. Module means Jira component, else parent epic.

## 🛣 Roadmap

- [ ] Live multi-cursor co-editing with a Rovo agent
- [ ] More embedded tools
- [ ] Cross-project maps

## 📄 License

[MIT](LICENSE) © 2026 Piyush
