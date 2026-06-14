# Log Triage

A single-file, browser-based tool that scans log files for errors, warnings, and exceptions — and suggests what to do about each one.

Everything runs client-side. Nothing is uploaded anywhere; the file you drop in never leaves your browser.

## Features

- **Drag-and-drop or click to upload** a `.log` or `.txt` file
- **Severity detection** — flags lines containing `CRITICAL`, `FATAL`, `ERROR`, `EXCEPTION`, `WARN`/`WARNING`, and similar keywords
- **Stack trace grouping** — lines like `at ...`, `Caused by:`, and `File "..."` are grouped under the error they belong to, instead of showing as separate noise
- **Plain-language suggestions** — each flagged issue is matched against a built-in knowledge base of common problems (connection refused, timeouts, out-of-memory, null references, permission errors, missing dependencies, rate limits, and more), showing a likely cause and a suggested fix
- **Common issues summary** — groups all detected problems by type with counts, so you can spot the biggest culprits at a glance and filter the list with one click
- **Issue timeline** — a visual strip showing where problems occur across the file; click to jump to that point
- **Search and severity filters**
- **Export** — download the filtered/matched lines (with suggestions) as a `.txt` file

## Usage

### Option 1 — Open it directly
Download `log-triage.html` and open it in any modern browser (Chrome, Firefox, Edge, Safari). No installation, no build step, no server required.

### Option 2 — Host it
Since it's a static file, you can deploy it anywhere static hosting is supported:

- **GitHub Pages** — push this repo and enable Pages in the repo settings
- **Netlify / Vercel / Surge** — drag-and-drop deploy or connect the repo
- Any web server — just serve `log-triage.html`

## How detection works

Each line is checked against severity patterns (in priority order):

| Severity | Matches |
|---|---|
| Critical | `CRITICAL`, `FATAL`, `PANIC`, `EMERGENCY` |
| Error | `ERROR`, `ERR`, `EXCEPTION`, `FAIL`/`FAILED`/`FAILURE`, `TRACEBACK` |
| Warning | `WARN`/`WARNING`, `DEPRECATED`/`DEPRECATION` |

Lines that look like stack-trace continuations (indented lines, `at ...`, `Caused by:`, `File "..."`, `... N more`) are attached to the preceding flagged line rather than counted separately.

## Suggestion knowledge base

Flagged lines are also checked against a set of common error patterns, including:

- Connection refused / DNS failures / timeouts
- Out of memory
- Null or undefined references
- Permission denied / file not found / disk full
- SSL/TLS certificate issues
- Database lock contention / deadlocks
- Stack overflow / missing dependencies / syntax errors
- Rate limiting, auth failures, 404/500 errors, validation errors, deprecations

Each match shows a short title, the likely cause, and a suggested next step.

## Customizing

Everything lives in a single HTML file:

- **`SEVERITY`** — the regex patterns used to classify lines as critical/error/warning
- **`CONTINUATION_REGEX`** — the pattern used to detect stack-trace continuation lines
- **`KNOWLEDGE_BASE`** — the array of `{ id, regex, title, cause, fix }` entries used for suggestions

To tailor this for a specific framework or log format (e.g. Django, Spring Boot, Kubernetes), add new entries to `KNOWLEDGE_BASE` or adjust the severity/continuation patterns.

## License

Feel free to use, modify, and share this tool.
