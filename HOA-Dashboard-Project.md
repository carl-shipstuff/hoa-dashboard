# HOA Financial Dashboard — Project Brief

## What It Is

A budget tracking and contractor decision tool for Manboy's HOA board.

### Core Problem It Solves

Manboy (HOA president) currently relies on slow monthly PDFs from Hawaiiana management company to understand HOA financials. He needs a daily-updated view of:
- Whether the HOA is on track financially for the year
- How much budget remains for each category
- Whether a proposed contractor job fits within remaining budget

---

## Users & Access

| Role | Access |
|------|--------|
| Board Members + Site Manager | View dashboard + add/edit line items + contractor costs |
| Property Owners (future) | Read-only public dashboard |

---

## Core Screens

### 1. Dashboard (all users)
- Top-level gauges: total annual budget remaining, reserve fund balance
- Per-category burndown bars: budget vs. actuals this year
- Quick health indicator (green/yellow/red per category)
- Reserve fund balance and trend

### 2. Contractor Decision Room (internal only)
- Given a proposed job (description + cost), show:
  - Does budget exist for this category?
  - How much remains after committing?
  - Is this a red/yellow/green decision?
- List of open/pending contractor proposals

### 3. Line Items (internal only)
- Add/edit/delete transactions
- Fields: date, description, amount, category, vendor (optional), notes
- Filter by: month, category, vendor

### 4. Monthly Report Import (internal only)
- Paste raw text, upload PDF, or paste CSV from Hawaiiana monthly report
- AI-assisted extraction of line items
- Manual review and confirm before committing to DB

---

## Data Model

### Budget Categories (set once, editable)
- Landscaping
- Pool Maintenance
- Insurance
- Reserve Fund Contributions
- Utilities
- Repairs & Maintenance
- Administrative / Management Fees
- Pest Control
- Other

### Line Item
```
id, date, description, amount, category, vendor, is_invoice, is_contractor_proposal, notes, created_by, created_at
```

### Annual Budget
```
year, category, budgeted_amount
```

### Reserve Fund
```
date, balance, notes
```

---

## Tech Stack

**Hosting:** Cloudflare (free tier)
- Pages → frontend (static, instant deploys)
- Workers → API endpoints
- D1 → SQLite database (up to 5GB free)
- Workers AI → document parsing and extraction
- Cloudflare Access → internal auth (board/site manager only)

**Frontend:** Single-page app (vanilla JS + a charting library, or React if Seslly prefers)

**Auth:**
- Phase 1: shared board PIN or per-user passwords stored in D1
- Phase 2: Cloudflare Access with board member email invites

**AI Integration (Workers AI):**
- PDF/text parsing: extract structured line items from monthly report
- Auto-categorization: map vendor descriptions → budget categories
- Anomaly detection: flag line items that are 3x monthly average
- Natural language queries: "how much have we spent on landscaping?"

---

## Roadmap

### Phase 1 — MVP (manual entry, no AI)
- [ ] Schema design + D1 setup
- [ ] Basic CRUD for line items
- [ ] Dashboard with category burndowns
- [ ] Reserve fund balance display
- [ ] Basic auth (shared PIN for internal users)
- [ ] Read-only public dashboard

### Phase 2 — AI Document Ingestion
- [ ] Workers AI integration for PDF/text parsing
- [ ] Auto-categorization of extracted line items
- [ ] Manual review workflow before DB commit
- [ ] Anomaly flagging on new entries

### Phase 3 — Contractor Decision Room
- [ ] "Propose a job" form
- [ ] Budget availability check per category
- [ ] Decision indicator (green/yellow/red)
- [ ] Proposal tracking (open/approved/rejected)

### Phase 4 — Multi-user & Public
- [ ] Per-user auth with role-based access
- [ ] Audit log (who changed what)
- [ ] Public read-only portal for owners
- [ ] Email notifications for board members

---

## What We Need From Manboy

1. **A sample monthly report** — PDF or screenshot with column names visible (redact sensitive numbers)
2. **Full list of budget categories** — the categories the HOA tracks annually
3. **Annual budget amounts** — total and per-category (even approximate)
4. **Reserve fund** — current balance and monthly contribution

---

## Cloudflare Setup Prerequisites

- [ ] Cloudflare account (Manboy or Seslly)
- [ ] D1 database created
- [ ] Workers AI enabled (free tier)
- [ ] Pages project linked to GitHub repo

---

## Open Questions

- Does the Hawaiiana report come as PDF, CSV, or email body text?
- Are contractor proposals tracked separately from actual invoices?
- Does the board want mobile access? (affects UI strategy)
- Any existing domain to use, or start with a Workers URL?
