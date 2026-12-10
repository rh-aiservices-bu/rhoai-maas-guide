---
name: audit-jira
description: Assess every Jira issue referenced in this guide against its live status via the Atlassian MCP, then update the guide mentions accordingly (reword, add, or remove).
argument-hint: "[--check-only] [--keys KEY1,KEY2]"
allowed-tools: Bash(grep *), Bash(python3 *), Bash(curl *), Bash(jq *), Bash(sort *), Bash(uniq *), Bash(head *), Bash(cat *), Bash(security *), Read, Grep, Glob, Edit, Write
---

# Audit Jira References in the Guide

Every Jira key cited in the guide is a claim about a defect, RFE, or docs request. Jiras move: they get closed, migrated (RHOAIENG -> RHAI), or fixed in a release the guide already documents. This skill re-checks every reference against live Jira and updates the guide text so a reader is never told an issue is open when it is closed, or pointed at a ticket that no longer carries the story.

## Scope

Default: every Jira key in the guide's content tree. Override with `--keys RHOAIENG-68589,RHOAIENG-93962`.

This site (Antora, AsciiDoc): audit `content/modules/ROOT/pages/` (and ` partials/`, `attachments/`, `nav.adoc` if present). Manifests and scripts mention Jiras only in comments; audit those too but treat comments as informational - edit only when they misstate status.

Key pattern: `(RHOAIENG|RHAI|CONNLINK|OSSM|OCPBUGS|OCPSTRAT)-[0-9]+` and their `link:https://redhat.atlassian.net/browse/KEY[KEY^]` macros.

## Phase 1: Inventory

List every match with file and line:

```bash
grep -rnEo '(RHOAIENG|RHAI|CONNLINK|OSSM|OCPBUGS|OCPSTRAT)-[0-9]+' content/ scripts/ |
  sort -u
```

Deduplicate keys. For each key, record every mention site (the same key can appear in a known-issue block, a changelog entry, and a references list - `changelog.adoc` entries are historical and never edited by this skill).

## Phase 2: Fetch live status

Use the Atlassian MCP `getJiraIssue` tool:

```
mcp__atlassian__getJiraIssue
  cloudId: https://redhat.atlassian.net
  issueIdOrKey: RHOAIENG-68589
  view: evidence
```

`view: evidence` returns `status`, `resolution`, `issuelinks`, `Target Version` custom field, and comment count. The response `data.key` is the **canonical key**: Jira migrated the RHOAIENG project to RHAI, so `RHOAIENG-68589` returns `key: RHAI-110781`. Record: canonical key, status name, statusCategory (Done / In Progress / To Do), resolution (if any), Target Version / fix version.

If the tool is not mounted, use the authenticated MCP HTTP endpoint directly (the token lives in the user's Claude Code keychain, `Claude Code-credentials`; this repo's `.claude/settings.local.json` already allows `mcp__atlassian__getJiraIssue`):

```bash
TOK=$(security find-generic-password -s 'Claude Code-credentials' -w | \
  python3 -c "import json,sys; d=json.load(sys.stdin); \
    print([v['accessToken'] for v in d['mcpOAuth'].values() if 'atlassian' in v.get('serverName','') and v.get('accessToken')][-1])")
SESSION=$(curl -s -D - -o /dev/null -X POST https://mcp.atlassian.com/v2/mcp \
  -H "Authorization: Bearer $TOK" -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -d '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2025-03-26","capabilities":{},"clientInfo":{"name":"jira-audit","version":"1.0"}}}' \
  | grep -i '^mcp-session-id' | tr -d '\r' | awk '{print $2}')
# then per key: tools/call getJiraIssue with header "mcp-session-id: $SESSION",
# payload {"name":"getJiraIssue","arguments":{"cloudId":"https://redhat.atlassian.net","issueIdOrKey":"KEY","view":"evidence"}}
```

Batch thoughtfully: one call per key, rate-limit friendly (34 keys is fine; do not parallelize past ~5 concurrent).

## Phase 3: Compare against guide wording

For each mention site, read the surrounding block and classify the guide's claim:

| Guide says | Live status | Verdict |
|---|---|---|
| "Tracked as", "open", "is being tracked", "no workaround yet" | Closed / Resolved (Done) | STALE - reword |
| "Fixed in X" or "was tracked" | Closed | OK |
| "Fixed in X" | Reopened / In Progress | STALE - reword or flag |
| Any status claim | Moved/rekeyed (canonical key differs) | UPDATE if it blocks the reader; links auto-redirect on the web, MCP users should get the canonical key in the audit report |
| Docs-request/RFE still open | Open | OK |
| Known-issue block whose issue is closed with fix shipped in a version the guide covers | Done | STALE - reword to past tense + "Fixed in <version>" when the fix version is in the guide's supported range |

Never edit `changelog.adoc`: it is a per-PR historical record.

## Phase 4: Report

One row per key, sorted by verdict then key:

```
KEY (now CANONICAL-KEY) | status | resolution | target ver | verdict | sites: file:line xN
```

Then a per-verdict action list. `--check-only` stops here.

## Phase 5: Apply edits

Rules (conservative - a wrong mention is worse than an old one):

1. **Keep the Jira link.** Links are the provenance of a known issue; closed issues stay linked. Removing a mention is only correct when the guide's claim has become false in a way that misdirects the reader (e.g. "there is no workaround, tracked in X" when X shipped a fix and the workaround section is now obsolete).
2. **Reword tense, not history.** "Tracked as link:...[KEY^]" -> "link:...[KEY^], fixed in <version/release>". Keep the Symptoms block. If the workaround is no longer needed on supported versions, say so in the Workaround section instead of deleting it.
3. **Version-conditional issues stay.** An issue closed with fix in 3.6 does not invalidate a 3.4/3.5 known-issue block; it gets a sentence naming the fixed version.
4. **Ask before destructive removal.** Deleting a whole known-issue section or a references-list entry requires user confirmation. Rewording never does.
5. **No speculative fixes.** Only reword what the live Jira status proves. If resolution is ambiguous (Closed with no resolution, status Done but "Cannot Reproduce"), leave the text and flag it in the report.
6. **AGENTS.md rules apply.** AsciiDoc link macro stays `link:https://redhat.atlassian.net/browse/KEY[KEY^]`; external links keep the `^`. Use the one-line admonition forms. Add a `changelog.adoc` entry for the update in the usual format (separate step - do not fabricate a PR number; leave a placeholder and say so). If a page changed, rebuild: `antora generate site.yml --stacktrace` and fix any broken xrefs before finishing.

After content edits, report the diff summary next to the audit table.
