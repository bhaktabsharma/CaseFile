# CASEFILE — Security & Pentesting Knowledgebase

[![Live Site](https://img.shields.io/badge/Live%20Site-GitHub%20Pages-2ea44f)](https://bhaktabsharma.github.io/CaseFile/)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

A static security knowledgebase for penetration testing, bug bounty methodologies, payloads, and forensics notes. **No admin panel, no login, no backend** — every topic is a plain `.md` file managed directly on GitHub and rendered client-side.

## Live Website

- **[View Live Website](https://bhaktabsharma.github.io/CaseFile/)**

## Structure

All write-ups live as plain Markdown files under `content/`:

```text
content/<category-path>/<topic>.md
```

- **979 topics** indexed across 16 categories
- **56+ topics fully written** with original tool commands, payloads, and step-by-step methodologies (Active Directory attack chains, SQL injection per-database cheat sheets, SMB/DNS/SMTP/RDP/SNMP enumeration, Docker/container escapes, and more)
- Remaining indexed topics are structured stubs ready to be filled in via GitHub's web editor

## Editing & Adding Write-ups

1. Open any topic on the live site and click **Edit on GitHub** (or **Create this entry** for an empty stub), or edit `content/<folder>/<file>.md` directly in the repository.
2. Write standard Markdown (headers, code blocks, tables, lists, task checkboxes).
3. Commit to `main` — GitHub Pages redeploys automatically.

To scaffold a new topic or category locally:

```bash
python3 tools/add_page.py --list-categories
python3 tools/add_page.py --category "🕸️ Pentesting Web" --title "GraphQL Batching Attacks"
python3 tools/add_page.py --parent-slug pentesting-web-sql-injection --title "Blind SQLi Automation"
python3 tools/add_page.py --new-category "Wireless Pentesting"
```

## Running Locally

```bash
python3 -m http.server 8000
# visit http://localhost:8000
```

A local HTTP server is required because the viewer fetches `.md` files via `fetch()`, which browsers block over `file://`.

## Deploying to GitHub Pages

1. Push to `main`.
2. Open **Settings → Pages → Source** → **Deploy from a branch** → `main` → `/ (root)`.
3. Update `assets/js/config.js` if you fork the repository to your own username.

## Project Structure

```text
index.html                — static viewer (no login, no backend)
assets/css/style.css      — styling
assets/js/nav-data.js     — category, topic, and path index
assets/js/config.js       — GitHub repository URL for Edit/Create links
assets/js/app.js          — client-side routing, search, and Markdown fetching
assets/js/markdown.js     — lightweight built-in Markdown renderer
content/<paths>/*.md      — topic write-ups
tools/add_page.py         — helper script for adding topics and categories
```

## License

MIT. See [LICENSE](LICENSE).
