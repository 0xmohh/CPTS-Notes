---
name: PublishNotes
version: 1.0.0
description: "Review a notes repo, summarize what changed, scan out any secrets, then commit and push to publish it. Built for the CPTS-Notes Quartz site but works on any git-backed notes repo. USE WHEN publish my notes, review and publish, push my notes, publish the notes, ship my notes, update the notes site, scan notes for secrets, redact and publish, summarize and publish. NOT FOR writing new note content from scratch, deploying non-notes apps, or managing secrets outside a notes repo."
metadata:
  short-description: "Review notes, summarize changes, strip secrets, then commit and push to publish."
---

# PublishNotes

Takes a notes repo from "I wrote some notes" to "it's live," with a hard secret-scan gate before anything leaves the machine.

## When to run

User says publish / ship / push / update my notes, or asks to review-and-publish. Default target: the CPTS-Notes repo (Quartz site, branch `v4`, live at `https://0xmohh.github.io/CPTS-Notes/`). If the current working dir is a different git repo of notes, use that instead.

## Steps

Run in order. Do not skip the secret scan, and never push when the scan is unresolved.

### 1. Locate the repo

```bash
git rev-parse --show-toplevel   # confirm you are in a git repo; cd to its root
git status -sb                  # what changed, what branch
```

If nothing changed, tell the user and stop.

### 2. Review

- Read the changed/new markdown (`git diff` + untracked files).
- If it is a Quartz site (has `quartz.config.ts`), build it to catch broken links and bad markdown:

```bash
npm ci 2>/dev/null; npx quartz build 2>&1 | grep -iE 'broken|not found|unresolved|error' | grep -v 'tracked by git'
```

A clean build with no link errors is the pass bar. Report any broken wikilinks and fix obvious ones (folder-name/link mismatches) before publishing.

### 2.5 Strip personal study annotations

These notes often come from a personal Obsidian vault and carry first-person study annotations that are not meant for the public site: the collapsible "You wrote / Gap / Why" self-correction callouts, and first-person lab asides like `[!error]- Workaround` ("In the exercise, I did not have permission..."). Remove them before publishing. Keep all real teaching content — commands, tables, mermaid diagrams, and impersonal callouts (`[!tip]`, `[!note]`, `[!IMPORTANT]`, GTFOBins notes).

Drop any `>`-blockquote callout block that contains a first-person study marker (`You wrote`, `I did not`, `I took`, `In the exercise`, `beyond Root`):

```bash
# Run per changed/new markdown file; review the diff after.
awk '
/^>/ { buf = buf $0 "\n"; inblk=1; next }
{ if (inblk) { if (buf !~ /You wrote|I did not|I took|In the exercise|beyond Root/) printf "%s", buf; buf=""; inblk=0 } print }
END { if (inblk && buf !~ /You wrote|I did not|I took|In the exercise|beyond Root/) printf "%s", buf }
' "$f" > "$f.tmp" && mv "$f.tmp" "$f"
```

Scan once more by eye for any remaining first-person aside the pattern missed (`I changed`, `LOL`, `my `). When unsure whether a note is personal or teaching content, ask before deleting.

### 3. Summarize

One short list: each file added or changed, and in a few words what it is. This is the review the user reads before the push and the basis for the commit message.

### 4. Secret scan — HARD GATE

Scan every staged/changed/untracked note before committing. This is the whole point of the skill: a pushed secret is public and must be assumed compromised even after deletion.

```bash
git add -A
# Scan what is about to be committed
git diff --cached -- . | grep -nEi \
  'api[_-]?key|api[_-]?token|secret|passw(or)?d|BEGIN [A-Z ]*PRIVATE KEY|AKIA[0-9A-Z]{16}|ghp_[0-9A-Za-z]{30,}|xox[baprs]-[0-9A-Za-z-]+|eyJ[A-Za-z0-9_-]{10,}\.[A-Za-z0-9_-]{10,}\.' \
  | grep -vE '<TOKEN>|<your-|example|placeholder|rockyou'
```

Classify each hit:
- **Placeholder / teaching example** (`<TOKEN>`, `<IP>`, `sa:`, `admin:admin`, a cracked-hash demo, a payload in a writeup) → safe, leave it.
- **Real secret** (an actual key, token, live password, private key) → **redact it**: replace the value with `<REDACTED>` or a `<PLACEHOLDER>` in the file, re-stage, re-scan.

If any real secret is found, STOP, show the user the file and line, redact, and re-run the scan. Do not proceed to push until the scan is clean. If unsure whether a hit is real, treat it as real and ask the user.

A dedicated scanner, if installed, is a good second pass — run it but do not depend on it:

```bash
command -v gitleaks >/dev/null && gitleaks protect --staged --no-banner 2>/dev/null
command -v trufflehog >/dev/null && trufflehog git file://. --since-commit HEAD --only-verified 2>/dev/null
```

### 5. Publish

Only after a clean scan.

```bash
git commit -m "notes: <summary from step 3>"
git push origin "$(git rev-parse --abbrev-ref HEAD)"
```

Pushing is the publish — for the Quartz site it triggers the GitHub Pages deploy workflow. Report the commit range and the live URL (`https://0xmohh.github.io/CPTS-Notes/`), and note the page is live in ~1-2 min once Pages finishes.

## Guardrails

- Never `git push --force`. Never push to `main`/`master` of someone else's repo.
- The secret scan runs on every publish, no exceptions, even when the user says "just push it."
- Build output (`public/`) stays out of commits — it is gitignored; do not add it.
- If `npm`/`npx quartz` is missing, skip the build step but still do review, scan, and publish.
