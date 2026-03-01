# SEO Reporting Template

## Tracking Setup Checklist

Complete before the first report is due. Everything else is built on this foundation.

### Google Search Console
- [ ] Property verified (domain property preferred over URL prefix)
- [ ] XML sitemap submitted
- [ ] Coverage errors reviewed and resolved (or documented)
- [ ] Performance baseline captured (date range: last 3 months if site is established)
- [ ] Agency/consultant access granted (Owner or Full User level)

### Google Analytics 4
- [ ] GA4 property created and connected to site
- [ ] GA4 linked to Google Search Console (enables organic search data in GA4)
- [ ] Goals / conversion events configured:
  - [ ] Form submissions (Contact, Quote, Booking)
  - [ ] Phone click events
  - [ ] Call tracking numbers installed (if applicable)
  - [ ] Purchase events (e-commerce)
- [ ] Filters applied: exclude internal traffic (client's own IP range)

### Rank Tracker
*(Use one — do not mix data from multiple trackers mid-engagement)*
- [ ] Keywords entered (Money keywords first, then supporting terms)
- [ ] Target location set correctly (city, state, or national — match the campaign)
- [ ] Desktop and mobile tracking enabled (Google predominantly uses mobile-first indexing)
- [ ] Competitor tracking enabled (rank the same keywords for 2–3 named competitors)
- Recommended tools: Semrush, Ahrefs, Mangools (SERPWatcher)

### Google Business Profile (Local SEO)
- [ ] GBP claimed and verified
- [ ] Primary category accurate
- [ ] All services listed
- [ ] Business description includes primary keyword naturally
- [ ] Photos uploaded (minimum 5; add new photos monthly)
- [ ] GBP connected to Search Console (via Google account)

---

## Monthly Report Structure

### Report 1: Baseline (Month 0 / Pre-Work)
Run this before making any changes to establish a true baseline.

| Metric | Baseline Value | Date Captured |
|--------|--------------|---------------|
| Organic sessions (last 90 days) | | |
| Organic conversions (last 90 days) | | |
| Top 10 organic keywords (by clicks) | | |
| Average position for primary keyword | | |
| Domain Authority / Domain Rating *(one-time competitive benchmark only — not a monthly KPI)* | | |
| Total indexed pages | | |
| Search Console Coverage: Valid pages | | |
| Search Console Coverage: Errors | | |

---

### Ongoing Monthly KPIs

#### Organic Traffic

| Metric | This Month | Last Month | 3-Month Avg | YoY Change |
|--------|-----------|-----------|------------|-----------|
| Organic sessions | | | | |
| Organic users | | | | |
| Pages per session | | | | |
| Avg session duration | | | | |
| Bounce rate | | | | |

**What to watch:**
- Consistent month-on-month growth is healthy; a flat line after 6 months signals a strategy issue
- Sudden drops: check Search Console for manual actions, coverage errors, or algorithm update dates
- Bounce rate alone is not meaningful — evaluate it alongside conversion rate and session duration

#### Keyword Rankings

Track 10–20 primary keywords (Money keywords first). Report on:

| Keyword | Target URL | Position This Month | Position Last Month | Change | Search Volume |
|---------|-----------|--------------------|--------------------|--------|---------------|
| | | | | | |

**Bands to report on:**
- Position 1–3: Featured positions — protect these
- Position 4–10: Page 1 — monitor for opportunity to push into top 3
- Position 11–20: Page 2 — these are the priority improvement targets
- Position 21+: Long-term plays; flag if dropping, not if stable

#### Click-Through Rate (CTR)

Pull from Search Console > Performance > Pages tab.

| Page | Impressions | Clicks | CTR | Avg. Position |
|------|-----------|--------|-----|--------------|
| Homepage | | | | |
| [Service page 1] | | | | |
| [Service page 2] | | | | |

**CTR benchmarks (2026):**
- Position 1: ~15–20% (lower than historical due to AI Overviews and ads above)
- Position 2–3: 8–12%
- Position 4–5: 4–7%
- Position 6–10: 1–4%
- Position 11+: Under 1%

**Low CTR, high impressions = title/meta description problem.** Fix the snippet, not the ranking.

#### Conversions (Organic Channel Only)

| Conversion Type | This Month | Last Month | Conversion Rate | Notes |
|-----------------|-----------|-----------|----------------|-------|
| Form submissions | | | | |
| Phone click-to-call | | | | |
| Purchases (e-com) | | | | |
| Total organic conversions | | | | |
| Cost per organic conversion | | | *(SEO retainer ÷ conversions)* | |

**This is the metric that matters to the client.** Traffic growth without conversion growth is a vanity story.

#### Google Business Profile (Local SEO)

Pull from GBP Insights monthly.

| Metric | This Month | Last Month |
|--------|-----------|-----------|
| Profile views | | |
| Search impressions | | |
| Direction requests | | |
| Phone calls | | |
| Website clicks | | |
| Review count (total) | | |
| Average star rating | | |

#### Technical Health

Check monthly; flag issues immediately when found.

| Check | Status | Notes |
|-------|--------|-------|
| Search Console coverage errors | | |
| Manual actions | | |
| Core Web Vitals (pass/fail) | | |
| Mobile usability errors | | |
| Sitemap submitted and indexed | | |
| Pages indexed vs pages expected | | |

---

## What NOT to Report

### Vanity Metrics to Avoid

**Domain Authority / DR scores**
- Useful as a rough competitive benchmark; useless as a monthly KPI
- Changes slowly and does not correlate with traffic or conversions
- Report quarterly at most; never as a headline metric

**Total backlinks count**
- Raw number of backlinks is not meaningful — quality matters, not quantity
- One link from a relevant industry publication beats 1,000 from directories
- Report on new quality links acquired, not total count

**Keyword density**
- Not a ranking factor. Do not report on it. Do not even check it.

**"Google ranking for our business name"**
- Branded rankings are not SEO — they're brand recognition
- Exclude branded terms from organic KPI reporting

**Social media metrics**
- Outside the SEO scope; keep reports focused

---

## Red Flag Indicators

Act immediately when any of these appear:

### Traffic Drops
- **Organic sessions drop >20% month-on-month** — Check for:
  1. Google algorithm update (check Google Search Central blog and industry trackers for update dates)
  2. Manual action in Search Console (Security & Manual Actions)
  3. Accidental noindex tag added to key pages
  4. Sitemap broken or pages de-indexed
  5. Site downtime during the reporting period

### Ranking Crashes
- **Primary keyword drops 10+ positions suddenly** — Check for:
  1. New competitor with strong content or link profile
  2. Algorithm update affecting your category
  3. Page content accidentally modified or deleted
  4. Duplicate content introduced (same content on a new URL)

### CTR Collapse
- **CTR drops without position change** — Check for:
  1. AI Overview appearing above your result (reduces CTR even for position 1)
  2. Competitor's featured snippet taking position zero
  3. SERP feature (map pack, ads) expanding above organic
  4. Title tag / meta description accidentally changed or stripped

### Coverage Issues
- **Indexed pages count drops suddenly** — Check for:
  1. Robots.txt accidentally blocking crawl
  2. Noindex meta tag added sitewide (common after CMS updates)
  3. Canonical tags pointing to wrong URLs
  4. Redirect chains broken

### Conversion Rate Drop (Without Traffic Drop)
- **Traffic stable but leads dropping** — Check for:
  1. Form not submitting (test it)
  2. Phone tracking number broken
  3. Page design changed (A/B test interference)
  4. Landing page content changed

---

## Reporting Cadence

| Report Type | Frequency | Audience | Format |
|-------------|-----------|---------|--------|
| Full monthly report | Monthly | Client | Summary doc + data tables |
| Rankings snapshot | Weekly (first 3 months) | Internal | Quick email or Slack |
| Technical health check | Monthly | Internal | Checklist |
| Quarterly strategy review | Every 3 months | Client | Meeting + updated plan |
| Annual performance review | Yearly | Client | Full report + next 12-month strategy |

**Monthly report timing:** Deliver in the first 5 business days of each month covering the previous full month. Never report on partial months.
