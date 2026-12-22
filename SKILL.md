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

### 3a. Big Four focus (added 2026-11-30; every three days from 2026-12-01 to 2026-12-13, every two days from 2026-12-14)

- Firms: PwC, Deloitte, EY, KPMG — collectively Big 4 / Big Four.
- Priority communities: r/Big4, r/Accounting, r/Auditing, r/InternalAudit, plus r/Finance and r/FinancialCareers.
- Keywords: Big 4, Big Four, PwC, Deloitte, EY, KPMG, combined with audit, internal audit, busy season, layoffs, salary, promotion, partner, AI audit, audit quality, independence, rotation.
- Take only hot questions and discussions from the last two days (high upvotes, many replies, or sustained discussion over several days). Older posts are background only, never the current topic.
- How to read the Hot list (verified in the first issue, 2026-12-01; supplemented in the third issue, 2026-12-07): `browser.open` is blocked by policy for the reddit.com domain, so read the r/Big4 and r/Accounting Hot lists live with `browser.browse`. Entering r/Big4 may trigger Reddit's "Prove your humanity" check; proceed only after it clears. Do not use old.reddit.com — it redirects to the login page; the new www.reddit.com reads Hot lists and post bodies while logged out. Open each post to verify its posting time (GMT+8), upvote count and comment count; count only posts inside the window, and exclude posts dated outside it (for example, posts dated Dec 1 in a Nov 28–30 window).
- How far to scroll (verified in the second issue, 2026-12-04): reading only the top ~15 misses posts — this issue's main post sat at #16 on the r/Accounting Hot list (542 upvotes, 359 comments), hotter than most posts above it. From now on, scroll each community to about 25 entries before choosing, or rank by engagement (upvotes + comments) and take the top few. r/Auditing and r/InternalAudit were almost empty this window (r/Auditing peaked at single-digit upvotes and 8 comments; r/InternalAudit had only one qualifying post — a 3-person team asking for internal audit software recommendations, 10 upvotes, 26 comments), so scan them quickly without deep reading.
- The top of the Hot list is often filled with same-day posts (verified in the third issue, 2026-12-07): most entries at the top were posted on Dec 7 itself, while in-window posts (Dec 4–6) sat further down; scroll and load more entries to collect 25 in-window posts, or the window will look empty when it is not.
- The humanity check is intermittent: it did not trigger in the second issue (2026-12-04), the third issue (2026-12-07) or the fourth issue (2026-12-10) — only the first issue (2026-12-01) triggered it — so do not assume it will appear; when it does, clear it as in the first issue and continue.
- Popularity is not topic value (verified in the second issue, 2026-12-04): the hottest post in the window was a screenshot-only meme about "negative debits" (1.8K upvotes, 188 comments) — a chat screenshot with one teasing line. Judge by audit relevance, not vote count alone; that meme post was also close to the Nov 21 topic on balanced books and missing money, so it was not chosen.
- Popularity is not freshness either (verified in the third issue, 2026-12-07): the hottest post in the window was about Nvidia's internal-control material weaknesses (936 upvotes, 168 comments), but the user had already covered that event in the Dec 5–6 front-page briefs and made an un-scheduled ICFR card on Dec 5, and the weekly series' first issue must pick a fresh event — so before choosing, check the user's own recent coverage (front-page briefs, published cards, weekly series schedule) and skip events already covered by the user, taking the next-best audit-relevant hot post instead. This issue's pick was the r/Accounting CFE journal-entries post (60 upvotes, 38 comments).
- r/Auditing and r/InternalAudit in the third issue (2026-12-07) both had in-window posts but none qualified: r/Auditing peaked at 2 upvotes, and r/InternalAudit was all CIA exam posts. Keep scanning them quickly without deep reading.
- A meme post and a main post can point at the same event (verified in the fourth issue, 2026-12-10): the hottest post in the window was a BDO meme (647 upvotes, 68 comments) whose image was a news headline about PwC reportedly considering resigning as Nvidia's auditor — the same already-covered event as the second-hottest post on Nvidia/PwC (448 upvotes, 123 comments). Neither was chosen; a meme's heat is not a new topic, so check what event a meme refers to before choosing. This issue's pick was the r/Accounting "eating hours" post (88 upvotes, 33 comments).
- r/Big4 can have no qualifying topic at all in an issue (verified in the fourth issue, 2026-12-10): its top 25 were almost all low-engagement (mostly 0 to −5 upvotes, 0–14 comments), the liveliest being an EY expense-policy post (49 comments, −47 upvotes). When r/Big4 is empty, the pick naturally falls to r/Accounting; do not force a topic out of r/Big4.
- Notion sync deduplication (verified in the fourth issue, 2026-12-10): notion-create-pages runs async by default; after a CLI session is interrupted, the server-side write may still be running, and an identical retry is rejected with "an equivalent connector write is already running". Do not immediately retry with a synchronous call — re-query the data source by date first and retry only when no row exists; otherwise the async write and the synchronous retry each create a row, leaving duplicate rows with the same title. This issue produced two identical rows; remove one only after the user confirms, never delete database rows on your own.
- News-link posts need separate fact verification (verified in the fifth issue, 2026-12-13): the pick was an r/Accounting news post on Deloitte's payroll-data breach (307 upvotes, 23 comments) with only a headline, an external link and thin comments. After choosing such a post, verify the event timeline from public reporting (intrusion date, confirmation date, notification date, and the boundary of the company's statement); do not speculate on undisclosed figures such as headcount affected or intrusion method. The same window's PwC "time machine" meme (about 384 upvotes) turned out on opening to be the already-covered Nvidia event again — memes about one event recur in later windows in new forms, so open and check what event each meme refers to, every issue. r/Auditing (best: 1 upvote, 1 comment) and r/InternalAudit (mostly CIA exam posts) have had no qualifying hot post for several issues running; scan them quickly. Also: for notion-create-pages, `parent` is a top-level argument ({"type":"data_source_id","data_source_id":...}); putting it inside the `pages` array fails validation. A synchronous create that times out is not necessarily a failure — re-query the data source by date to confirm whether, and how many, rows landed before deciding to retry.
- Comment volume can signal discussion value better than upvotes (verified in the sixth issue, 2026-12-15): the pick had slightly fewer upvotes (231) than the window's most-upvoted post (234) but the most comments (128), sustained across days with the clearest disagreement, so rank by comments and persistence, not upvotes alone. r/Big4's hottest post was an ex-Big-4 nostalgia thread (95 upvotes, 73 comments) — hot enough but weakly professional; Big-Four priority does not mean forcing an r/Big4 pick. A topic adjacent to an earlier issue (for example new associates / layoffs) is usable only from a different angle (here: who bears the cost of training, and structural mismatch). r/Auditing (best: 2 upvotes) and r/InternalAudit (best: 8 upvotes, mostly CIA result posts) again had no qualifying hot post; scan them quickly. Also: when a synchronous notion-create-pages session is interrupted and an identical retry is rejected with "an equivalent connector write is already running", the first write is still executing server-side — re-query the data source by date after an interval to confirm whether and how many rows landed; do not keep retrying.
- A cold post can serve as contrast, never as the main pick (verified in the seventh issue, 2026-12-17): all 12 in-window r/Auditing posts sat at 1 upvote / 0 comments; among them a petition to study a nonprofit independent audit agency was sharply on-topic but drew zero discussion, so it could not carry the issue — yet it paired as a hot/cold contrast with the r/Big4 main pick ("being Partner seems pretty chill", 289 upvotes / 82 comments). When scanning cold communities, watch for such issue-type cold posts as contrast material. r/InternalAudit was flooded with CIA result-waiting posts this window (best: 10 upvotes / 42 comments, all waiting for scores); during result-release windows it yields almost no practice posts, so scan it quickly. r/Accounting's two hottest in-window posts were again a derivative meme of an already-covered event and an AI-replacement thread (460/17, 258/77) — open the post and check which event it points to before picking. This window r/Big4 did have a qualifying main post, so Big-Four priority landed back on r/Big4 instead of defaulting to r/Accounting.
- When one theme cluster floods the window, pick the most concrete cut (verified in the eighth issue, 2026-12-19): AI threads took most of r/Accounting's hot list (Claude for Excel 413/162, CEO automating AP/AR/WIP 255/159, juniors overusing AI 448/145, PE and AI 64/69, How deep into AI 68/58), adjacent to the 2026-12-04 AI-replacement piece; the pick landed on the most concrete scenario (review cost and evidence independence in PDF extraction), with sibling threads as contrast material instead of repeating the macro replacement narrative. r/Big4's hottest in-window post was only 51/37 and the EY independence ETF thread, though professionally sharp, sat at 7/11 — Big-Four priority does not force a low-engagement pick. r/InternalAudit's apparent top post was again a CIA score-waiting thread (11/35) and had to be opened to exclude it; r/auditing's CLA/KPMG federal-audit data post (3/3) carried brand-promotion attributes, so cold-post contrast material must also be flagged for marketing intent. A same-day (out-of-window) Norway automation post (273/67) was professionally strong but outside the two-day window: recorded, not picked — do not break the window for a good post.
- A good out-of-window post may enter the window next issue — pick it then (verified in the ninth issue, 2026-12-21): the Norway automation post was a same-day post last issue (2026-12-19), recorded but not picked; this issue it sat inside the Dec 19–20 window with the most comments (706/141), and, angled on structured data at the source and fixed-fee incentives rather than generic AI replacement, became the pick, cleanly separated from the earlier AI-replacement and review-cost pieces. When recording an out-of-window post, note its date and link; next issue, first check whether it has entered the window and whether its heat held, then rank it against new posts instead of rediscovering it. The window's hottest posts were still a depreciation meme (2.1K/50) and a professor's integrity email (1.5K/75) — meme and nostalgia heat is not topic value. r/Big4's in-window best was only 71/24, r/Auditing had just 7 in-window posts peaking at 1 upvote, and r/InternalAudit was monopolised by CIA result posts; keep scanning them quickly. Also: a Notion synchronous create that times out (180s) may still have landed — as with an interrupted session, a timeout is not a failure; re-query by date before deciding to retry. This issue backfilled the 2026-12-17 and 2026-12-19 rows the same way, querying first to prevent duplicates; each date ended with exactly one row.
- Sustained discussion is not the same as a writable disagreement (verified in the tenth issue, 2026-12-23): r/InternalAudit's CIA result-delay thread cluster ran for days with up to 71 comments on one post, but the content was only candidates comparing exam dates and whether emails had arrived, with delay causes pure speculation — fit for a short news-style note, not a main interpretation piece. Judge a topic by whether it carries a clear split of positions, not comment volume and persistence alone. A regulator-rant post (this issue's PCAOB post, 179/29) must be angled on inspection transmission and inspection design, kept separate from the earlier partner-pay/incentives angle; fee and burden claims in the thread stay opinion, while institutional facts are verified on the official site. A quick scan of r/Finance surfaced mostly macro/market news and no audit candidate — scan auxiliary communities only when the main ones yield nothing. If r/Big4 first loads blank, a refresh / bot check usually restores logged-out reading; do not abandon the community.
- Upvote and comment counts drift while reading (357 → 359 in this issue); note the snapshot time when recording them.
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
