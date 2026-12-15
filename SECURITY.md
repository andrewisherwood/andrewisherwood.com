# Security Log

**Project:** andrewisherwood.com
**Initialized:** 2026-02-13T00:58:08Z
**Last Updated:** 2026-02-13T00:58:08Z

## Overview

This is an append-only log of all security findings and events, populated by:
1. Automated post-commit hook scanning
2. Manual security agent reviews

---

## Automated Findings

_(No findings yet)_

---

## Manual Reviews

_(Entries added by Security Agent via /security-audit skill)_

_(No reviews yet)_

---

## Scan Categories

### Secrets/Keys (CRITICAL)
- `SUPABASE_SERVICE_ROLE_KEY`
- `PRIVATE_KEY`
- `password=`
- `secret=`
- `api_key=`
- `token=`
- `AWS_SECRET`
- `GITHUB_TOKEN`
- `-----BEGIN.*KEY-----`

### Dangerous Functions (HIGH)
- `eval(`
- `dangerouslySetInnerHTML`
- `innerHTML`
- `document.write`
- `exec(`
- `child_process`
- `Function(`
- `setTimeout(` with string arg
- `setInterval(` with string arg

### Environment Leaks (LOW)
- `process.env.`
- `console.log`
- `console.debug`
- `console.trace`

### Security TODOs (LOW)
- `TODO.*security`
- `FIXME.*auth`
- `HACK`

### Scan — 141eca5 (2026-02-18T21:49:58Z)

**Commit:** `141eca5` | **Files scanned:** 2 | **Findings:** 7

- **LOW** `console.log` — build.js:176
- **LOW** `console.log` — build.js:228
- **LOW** `console.log` — build.js:254
- **LOW** `console.log` — build.js:282
- **LOW** `console.log` — build.js:327
- **LOW** `console.log` — build.js:333


### Scan — ebcc654 (2026-11-20T14:28:13Z)

**Commit:** `ebcc654` | **Files scanned:** 8 | **Findings:** 4

- **LOW** `console.log` — build.js:60
- **LOW** `console.log` — build.js:74
- **LOW** `console.log` — build.js:187

