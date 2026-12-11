# Research and Verification Standards

## Source hierarchy

Use the strongest available source for each claim.

1. **Employer primary source:** the employer's current careers page or applicant-tracking-system posting for the exact requisition.
2. **Company primary source:** official product releases, documentation, engineering blogs, investor materials, press releases, and attributable leadership statements.
3. **Direct third-party source:** named customer/vendor/partner case studies, credible industry reporting, and attributable interviews.
4. **Secondary job sources:** reputable job boards and professional networks. Use these to discover roles, then resolve to the employer's canonical posting.
5. **Search snippets and social chatter:** discovery leads only; do not use them as sole support for material claims.

## Job-posting verification

Record the employer, exact title, requisition ID, canonical URL, location, work arrangement, compensation range, date first posted (if known), last verified date, and current status.

Distinguish these dates:

- employer-stated publication date;
- date an aggregator indexed or crawled the role;
- date a repost or refreshed copy appeared;
- date the research was performed.

Treat a similar role as a suspected duplicate until the requisition ID, job description, location, and employer page have been compared. If the original page is inaccessible, report the limitation and the best available alternative source. Do not infer current status from a stale cached copy.

## Company research for DEEP DIVE

Search beyond the job description for developments that illuminate the role's actual product problem. Useful categories include:

- product launches, feature releases, changelogs, and AI/agent initiatives;
- engineering architecture, data flows, migrations, reliability, and latency;
- customer, vendor, and partner deployments or case studies;
- acquisitions, partnerships, funding, and organizational changes;
- statements from leaders who are verifiably connected to the relevant function.

Prioritize developments from the last 24 months when relevant, but retain older architecture evidence when it is directly connected to the role. Do not pad the report with unrelated news.

## Fact versus inference

Use explicit labels:

- `CONFIRMED`: a source directly establishes the claim.
- `CANDIDATE-REPORTED`: the candidate supplied the information, but it has not been independently verified.
- `INFERRED`: a reasoned interpretation, likely outcome, or hypothesis that the source does not state directly.
- `UNKNOWN`: the available evidence does not establish the fact.

Do not report an inferred team problem, internal architecture, hiring-manager relationship, or first-year outcome as confirmed.

## Candidate evidence integrity

Use the candidate's own private evidence bank as the authority for role ownership, dates, scope, metrics, and claim restrictions. Do not infer hands-on engineering from product leadership. Distinguish:

- direct individual ownership;
- product leadership over a team's delivery;
- cross-functional influence or sponsorship;
- adjacent experience;
- a proposed or planned capability;
- a production outcome that was actually achieved.

Where metrics are approximate, preserve the approximation. Where a metric lacks a defined period or denominator, do not invent one.

## Hiring contact verification

Verify a person's current employer and title using attributable, reasonably current sources. Evidence that someone is a senior executive does not prove that they manage the requisition. Use `CONFIRMED`, `LIKELY / INFERRED`, or `UNKNOWN` for hiring relationship confidence. Never guess personal email addresses.

## Citation practice

When the host supports web citations, cite claims near the claim. Provide the direct source URL and publication/event date when available. Prefer the original page. Do not cite an aggregator as if it were the original source. Keep citations and verification notes out of copy-ready outreach text.
