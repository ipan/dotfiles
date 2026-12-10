<!-- CODEGRAPH_START -->
## CodeGraph

In repositories indexed by CodeGraph (a `.codegraph/` directory exists at the repo root), reach for it BEFORE grep/find or reading files when you need to understand or locate code:

- **MCP tool** (when available): `codegraph_explore` answers most code questions in one call — the relevant symbols' verbatim source plus the call paths between them, including dynamic-dispatch hops grep can't follow. Name a file or symbol in the query to read its current line-numbered source. If it's listed but deferred, load it by name via tool search.
- **Shell** (always works): `codegraph explore "<symbol names or question>"` prints the same output.

If there is no `.codegraph/` directory, skip CodeGraph entirely — indexing is the user's decision.
<!-- CODEGRAPH_END -->

## Service Access

- For Jira tickets and Confluence pages, prefer the Atlassian MCP server, then the Teamwork Graph (`twg`) CLI. Do not use a web browser.
- For GitHub pull-request review workflows, GitHub Actions inspection, and `github.com` API and web access, use the `gh` CLI. Do not use a web browser.


## Build Environment Setup

- Use `uv` for Python environments, dependencies, and scripts. Prefer `uv run` and `uv add`; do not use `pip`, `python -m venv`, or manually managed virtual environments.
- Use `asdf` to install and select JDK, Maven, Ant, and Node.js versions. Follow the project's `.tool-versions` when present; do not substitute system-wide installations.
- Prefer Amazon Corretto JDK distributions when selecting a Java version, unless the project requires a different vendor.
## Obsidian imports

- Before any Obsidian import, read `Wiki/Home.md` and `Wiki/Schema.md`. Triage the source before writing it into a final vault location or indexing it.
- Triage must identify source type, topic, relevance, useful takeaways, source-backed claims versus estimates/recommendations/inference, related notes, open questions, and disposition. Do not treat source recommendations as approved decisions.
- After triage, preserve the original and follow the schema: cite substantive wiki claims to the source/section, keep routine wiki-maintenance writes inside `Wiki/`, and append a dated `Wiki/Log.md` entry when wiki pages change.
- If relevance or disposition cannot be determined from the source and vault, ask before filing. An explicit import request authorizes the import, not unverified claims or overwriting existing files.


## Markdown Files

After creating or modifying a Markdown file, always include its absolute path in the final response so it can be opened from the terminal.

## Response canary

Start every response with `Ivan`. This is a session health check; keep it in every response.
