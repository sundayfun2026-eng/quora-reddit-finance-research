# quora-reddit-finance-research

Search Quora and Reddit for discussions on accounting, auditing, financial audit, internal audit, external audit, internal control, risk management, fraud, SOX, CIA, CPA, financial reporting and cash flow — and turn what practitioners are actually asking about into usable research and topic leads.

The name says "finance", but the scope is the whole finance–audit–internal audit field: financial audit, internal audit, internal control, risk management and fraud, not finance alone.

## What this skill does

- Searches Quora and Reddit for finance, accounting and audit discussions, in English.
- Prioritises practitioner communities: r/Accounting, r/Auditing, r/InternalAudit, r/Finance, r/CFA, r/FinancialCareers, r/Bookkeeping, r/tax, and Quora topics such as Accounting, Auditing, Internal Audit, Financial Audit, Internal Control, Risk Management and Fraud.
- Opens the original post or question before concluding — snippets alone do not count as verification.
- Returns a table (source, title/question, date, popularity, key points, relevance) plus 3–5 usable topic directions.

## What it does not do

- No posting, commenting, liking, private messaging or logging in to Quora or Reddit. Read-only.
- No API key needed. It uses only Muse's built-in web search and page reading.
- No wholesale copying of answers, no invented links, numbers or article numbers. Forum posts are personal discussion, not authoritative sources for laws or standards — anything about regulations or standards must be verified separately.

## Files

- `SKILL.md` — the skill itself: when to use it, how to search each platform, preferred communities and topics, output format and hard rules.

## Usage

Ask Muse, for example:

- "Search Quora / Reddit for internal audit"
- "See how practitioners abroad look at fraud detection"
- "Is anyone asking about SOX internal control on Reddit?"

## Note on the Reddit `site:` search

A `site:reddit.com` search often returns 0 results in the search index (verified 2026-11-30). The skill falls back to a search without `site:`, for example `reddit r/Accounting internal audit`, and then picks Reddit posts from the results. The Quora `site:quora.com` search works directly.
