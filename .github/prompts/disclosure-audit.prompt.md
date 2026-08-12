---
mode: agent
description: 'Audit Agentic Labs pages for internal, customer, personal, or tenant data before publishing.'
tools: ['search/codebase', 'search/searchResults', 'edit/editFiles', 'runCommands', 'vision/viewImage']
---

# Disclosure Audit

Audit this repository for anything that must not be published. Follow the rules and the scan procedure in the [agentic-labs-safe-content](../skills/agentic-labs-safe-content/SKILL.md) skill — read it first.

## Scope

Audit `${input:target:Which path to audit (default: whole repo)}`. If nothing is given, audit every tracked file.

## Do

1. Run all eight identifier greps from the skill's scan procedure.
2. Read the prose, prompt text, code cards, `alt` text, `title` attributes, and frontmatter, and check every company and person name against the approved stand-ins table.
3. Open every image in `assets/` and look at it. Do not judge by filename.
4. Check every `<iframe>`, external `<img src>`, and `<a href>` for tenant-bound hosts.
5. For each confirmed finding, run `git log -S"<value>" --oneline` to see whether it is also in history.

## Report

A table first: **severity · file:line · what is exposed · fix**. Critical = customer identity, tenant/personal identifiers, secrets. Medium = internal-only material or program specifics. Low = style and consistency.

Never quote a secret's full value back — describe it and cite the line.

## Then

Fix the critical findings in place using the approved stand-ins. State clearly that file edits do not scrub git history or the Pages CDN, and list the history hits separately.

**Ask before** rewriting git history or force-pushing. If a live credential was ever committed, say up front that it must be revoked and rotated — deleting the line is not remediation.
