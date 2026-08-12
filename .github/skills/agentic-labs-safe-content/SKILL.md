---
name: agentic-labs-safe-content
description: 'Disclosure rules for Agentic Labs — a PUBLIC repo published to GitHub Pages. Use before writing, editing, or committing any lab page, asset, or example, and whenever asked to scan, audit, review, sanitize, or scrub a page for internal, confidential, customer, personal, or tenant data. Defines what may never ship, the approved fictional stand-ins, and the scan procedure to run before every commit.'
---

# Safe Content for Agentic Labs

Everything in this repository is **public**. `github.com/JinLee794/AgenticLabs` is a public repo and [deploy-pages.yml](../../workflows/deploy-pages.yml) uploads the entire working tree (`path: .`) to GitHub Pages on every push to `main`. There is no private folder, no `.gitignore` escape hatch, no draft area. If it is committed, it is published.

Treat every file as a press release.

## The Rule

> Write every page as if a competitor, a customer, and a journalist will all read it — because they can.

If you cannot answer **"could this be on the Microsoft public blog?"** with a confident yes, it does not go in.

## Never Ship

These are hard stops. Do not add them, and remove them on sight.

### 1. Real customer or partner identities
- No real account, customer, partner, or prospect names — not in prose, prompts, code cards, screenshots, frontmatter, file paths, alt text, or `title` attributes.
- This holds **even when the surrounding data is invented**. "Cleveland Clinic — $1.8M ACR" is a disclosure whether or not the number is real, because the *relationship* is the sensitive part.
- No customer logos, no real industry+region+size combinations specific enough to identify one account.

### 2. Business performance data
- No revenue, ACR, MACC, consumption, pipeline, quota, attainment, forecast, win rates, headcount, or seat counts tied to anything nameable.
- No TPIDs, opportunity IDs, MSX record IDs, or account GUIDs — real or realistic-looking.

### 3. Identity and tenant identifiers
- No Teams deep links, `groupId`, channel `19:…@thread.tacv2` IDs, or `tenantId` values.
- No SharePoint or OneDrive links — especially `*-my.sharepoint.com/personal/<alias>/…`, which leaks an individual's alias and a document GUID.
- No `@microsoft.com` addresses, aliases, UPNs, object IDs, or `*.onmicrosoft.com` domains.
- No Power BI workspace, report, or dataset GUIDs. Truncate to a visual stub (`f3b1… workspace`) if you need to show URL shape.

### 4. Named individuals
- No real colleagues, managers, customers, or contacts. Use invented names for all personas and meeting attendees.
- The page author may be credited by name in a footer. That is the only exception.

### 5. Secrets
- No keys, tokens, connection strings, passwords, bearer values, client secrets, or `.env` contents. Never — not even expired, redacted, or "sample" ones.

### 6. Non-public internal material
- Nothing pre-announcement, unreleased, or under embargo.
- Nothing marked Microsoft Confidential, Highly Confidential, or Restricted.
- No embedded internal recordings, decks, or documents. Reference them by title and tell the reader to find them internally — never link or iframe.
- If a page needs a label like "Microsoft internal — sign in with your work account," that content **does not belong on a public page**. The label is the smoke; find the fire.

### 7. Local machine details
- No real filesystem paths containing a username. Use `C:\Users\<you>\…` or `/Users/you/…`.
- No hostnames, IPs, or device names.

## Approved Stand-Ins

Use Microsoft's standard fictional companies. Stay consistent within a page.

| Need | Use |
|---|---|
| Accounts | Contoso, Fabrikam, Northwind, Adatum, Woodgrove Bank, Tailspin Toys, Litware, Proseware |
| Sector flavor | Suffix them — Contoso Health, Fabrikam Bio, Northwind Pharma, Adatum Care |
| People | Invented names only (Sarah Chen, Mark Liu). Never a real colleague, even a friendly one. |
| Financials | Round, obviously illustrative numbers. Never a real figure, even rounded. |
| IDs | Visibly fake and short — `7842931`, or a truncated stub like `a7c2… reportId` |
| Paths | `C:\Users\<you>\…`, `/Users/you/…` |

Every page that shows business-shaped data carries a disclaimer above the footer:

```html
<p>All accounts, contacts, figures and dates in this guide are fictional, using
Microsoft&rsquo;s standard sample companies (Contoso, Fabrikam, Northwind, Adatum).
No real customer information appears anywhere on this page.</p>
```

## Judgement Calls

Internal *vocabulary* — MCAPS, MSX, MCEM, role taxonomy, internal toolkit names — is a gradient, not a hard stop. Most of it is discoverable in public job postings and partner material. Apply this test:

- **Names of things** (MSX, MCEM stages, role titles) — generally acceptable.
- **How things perform** (numbers, coverage, attainment, targets) — never.
- **Who is on what** (account teams, org charts, channel membership) — never.

When you are unsure, use the generic form (`your CRM`, `the reference toolkit`) — it costs the reader nothing and removes the question.

## Scan Procedure

Run this before every commit that touches a page, and whenever asked to audit a page. Report findings by severity with file and line links; do not silently edit without saying what you found.

**1. Grep for identifiers.** Regex, case-insensitive, across `**/*.{html,md,json,yml,css,svg}`:

| Class | Pattern |
|---|---|
| Email / UPN | `[\w.%+-]+@[\w.-]+\.(com\|net\|org\|io)` |
| GUIDs | `[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}` |
| Tenant surfaces | `sharepoint\|onedrive\|teams\.microsoft\.com/l/\|tenantId=\|groupId=\|thread\.tacv2\|onmicrosoft\.com` |
| Power BI | `app\.powerbi\.com\|reportId\|datasetId` |
| Secrets | `api[_-]?key\|client_?secret\|password\|Bearer \|BEGIN .*PRIVATE KEY\|ghp_\|sk-` |
| Local paths | `C:\\Users\\(?!<you>)\|/Users/(?!you)` |
| Classification | `confidential\|proprietary\|internal only\|do not share\|NDA\|restricted` |
| Money | `\$\s?\d[\d,.]*\s?(k\|K\|M\|MM\|B)?` |
| Business metrics | `\bACR\b\|MACC\|TPID\|quota\|attainment\|pipeline\|forecast\|consumption` |

**2. Review every proper noun.** Grep is blind to `Cencora` and `Illumina`. Read the prose, prompt text, code cards, `alt` text, `title` attributes, and frontmatter, and check each company or person name against the approved stand-ins table. Anything not on that list is a finding until proven fictional.

**3. Open every image.** View each asset in `assets/` — do not trust the filename. Screenshots leak account names, email subjects, dashboard figures, taskbars, and browser tabs. Check for internal program branding too.

**4. Check every external link and embed.** Any `<iframe>`, `<img src="http…">`, or `<a href>` pointing at a tenant-bound host is a finding. Also check the link *text* and `title`.

**5. Check the git history.** Removing a value from a file does not remove it from the repo. `git log -S"<value>" --oneline` finds prior commits; report them separately, since fixing them requires a history rewrite and force-push, which needs explicit approval.

## When You Find Something

1. **Report first.** Severity, file, line link, and what is exposed. Never quote the secret value back in full.
2. **Fix the file** — swap in a stand-in, strip the identifier, or drop the embed and replace it with a "find this internally" note.
3. **Flag history separately.** Say plainly that the file fix does not scrub git history or CDN caches, and ask before rewriting.
4. **For live secrets, rotation comes first.** A key that was pushed is burned. Tell the user to revoke and rotate before anything else; deleting the line is not remediation.
