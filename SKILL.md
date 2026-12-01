# Quora / Reddit Finance, Audit and Internal Audit Research

## Purpose

Search Quora and Reddit for discussions on accounting, auditing, financial audit, internal audit, external audit, internal control, risk management, fraud, financial reporting and related topics. Use it to find real questions, practitioner experience and front-line practices for topic ideas. Read-only: no posting, no commenting, no liking, no messaging, no logging in to Quora or Reddit.

This skill was written from scratch for this user. It contains no code or scripts copied from GitHub. Search uses only Muse's built-in `browser.search` / `browser.open`; it does not depend on a Reddit or Quora API key.

## When to Use

- The user says "search Quora / Reddit for …", "see how practitioners abroad look at …", or "is anyone asking about this audit topic?"
- Finding real questions and case leads for daily Zhihu internal-audit answers, audit English learning, or audit knowledge creation.
- Keywords include, but are not limited to: accounting, auditing, internal audit, external audit, financial audit, internal control, risk management, fraud, SOX, CIA, CPA, financial reporting, cash flow, revenue recognition, audit evidence, audit sampling, walkthrough test, real estate audit.

## How to Search

### 1. Fix the English keywords first, then the Chinese gloss

English is the primary search language; Chinese is only a gloss for understanding. Prepare at least two keyword sets for the same topic, for example:

- internal audit / internal auditor / internal control
- audit evidence / audit sampling / walkthrough test
- fraud detection / misappropriation / fund misappropriation
- financial reporting / revenue recognition / cash flow

### 2. Search each platform separately; never rely on a single search

Run at least two groups of `browser.search` calls per topic:

- Reddit: first try `site:reddit.com <English keywords>`; if it returns 0 results (the search index often returns nothing for a Reddit `site:` query — verified 2026-11-30), switch to a search without `site:`, for example `reddit r/Accounting internal audit` or `reddit r/audit SOX`, then pick Reddit posts from the results. Note: unrestricted searches mostly return non-Reddit reposts and aggregators; real hot posts must be confirmed by reading the Hot list live in the browser (see 3a).
- Quora: `site:quora.com <English keywords>` (verified usable on 2026-11-30; for example, "internal audit" returned 6 Quora questions).

Add a third, unrestricted general search when useful, to find discussions that were reposted or cited elsewhere.

### 3. Preferred Reddit communities

- r/Accounting, r/Auditing, r/InternalAudit, r/Finance, r/CFA, r/FinancialCareers, r/Bookkeeping, r/tax
- Search inside the community first, then widen to the whole site. Do not start from site-wide hot posts only.

### 3a. Big Four focus (added 2026-11-30; one issue every three days — changed from every two days on 2026-11-30)

- Firms: PwC, Deloitte, EY, KPMG — collectively Big 4 / Big Four.
- Priority communities: r/Big4, r/Accounting, r/Auditing, r/InternalAudit, plus r/Finance and r/FinancialCareers.
- Keywords: Big 4, Big Four, PwC, Deloitte, EY, KPMG, combined with audit, internal audit, busy season, layoffs, salary, promotion, partner, AI audit, audit quality, independence, rotation.
- Take only hot questions and discussions from the last three days (high upvotes, many replies, or sustained discussion over several days). Older posts are background only, never the current topic.
- How to read the Hot list (verified in the first issue, 2026-12-01): `browser.open` is blocked by policy for the reddit.com domain, so read the r/Big4 and r/Accounting Hot lists live with `browser.browse`. Entering r/Big4 may trigger Reddit's "Prove your humanity" check; proceed only after it clears. Open each post to verify its posting time (GMT+8), upvote count and comment count; count only posts inside the window, and exclude posts dated outside it (for example, posts dated Dec 1 in a Nov 28–30 window).
- Read the list before choosing a topic; do not force a pre-set keyword list onto what is actually hot (verified in the first issue, 2026-12-01): in the Nov 28–30 window, the three pre-set topics — PCAOB deficiency rates / audit quality, AI replacing audit work, and partner layoffs / demotions — had no hot posts and appeared only in isolated comments. The actual hottest post was about new associates' office attendance and layoff / promotion retention (r/Accounting, 421 upvotes, 111 comments).
- Pick one topic per issue that has not been written about before (check the sent list and the Big Four log), and write it as a 500–1200 character Zhihu answer: deepen it with the audit philosophy framework (without copying its order), and close with a management insight and an actionable recommendation. Forum comments are leads only; laws and standards must be verified separately on the day, with no invented figures or article numbers and no wholesale copying of answers.

### 4. Preferred Quora topics

- Accounting, Auditing, Internal Audit, Financial Audit, Internal Control, Risk Management, Fraud
- Quora has no public search API. Use `site:quora.com` + keywords, then use `browser.open` to read the question page, its answers, answer count and follower count.

### 5. Open the source before concluding

- Search snippets alone are not verification. Open the 3–5 most relevant results with `browser.open` and confirm the title, date, original question and key points of the answers.
- Record each item's source link, publication / answer date, and answer count or upvotes. If the date is unknown, write "date not stated" — never guess.
- Separate facts, personal experience, opinions and rumours. Reddit / Quora are personal discussions, not authoritative sources for standards. For laws, standards or article numbers, verify separately; never cite a forum comment as authority.

## Output Format

Present each result as one row of a table:

| Source | Title / Question | Date | Popularity | Key points | Relevance to this user's work |
|---|---|---|---|---|---|

Then add a "Usable topics" section: list only 3–5 directly usable topic directions, one sentence each, stating which audit judgement angle each maps to (for example business substance, evidence support, decision quality, group-wide risk), without copying the framework's order.

## Hard Rules

- Read-only: no posting, no commenting, no liking, no private messages, no logging in to a Quora / Reddit account.
- No fabrication: if nothing was found, write "not found". Do not invent links, numbers or article numbers.
- No wholesale copying: summarise points and short verbatim quotes only, with the source cited; when writing a Zhihu answer, rewrite in the user's own style instead of pasting a translation.
- Do not disclose the user's personal information, company name, or details of engagements in progress. Search terms use only generic finance and audit terms.
- Respect platform rate limits: no more than 5 search calls per retrieval; read the results already returned before re-searching the same keyword with different wording.

## How It Connects to Existing Work

- Daily Zhihu internal-audit answers: use this skill to find real questions from abroad as topic leads, but topics are still decided by the existing rotation plan; the audit philosophy framework is only a deepening tool.
- Audit English: use this skill to find real contexts and expressions, but word and sentence selection must still be traceable to professional books and industry knowledge, with a source for every word and sentence.
- If no suitable result is found, say so first — "nothing usable was found this time" — and do not force a result.
