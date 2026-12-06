# Google Search rules: never violate them

Read on 2026-12-06 from Google Search Central and Search Console Help. Re-read the sources each quarter (Google adds policies: back button hijacking took effect on 15 June 2026) and update this file. There is no ranking formula; these are the rules Google publishes and enforces. Breaking them lowers ranking or removes pages from results. Before any change that adds pages, text, links, redirects, scripts or structured data, check it against this list. If a change would break a rule, do not make it: say so.

## Technical requirements (the minimum to be indexed)
- Googlebot can fetch the page (not blocked by robots.txt, no login). A robots.txt block stops crawling but the URL can still be shown: use `noindex` to keep a page out.
- The page returns HTTP 200 (a real 404 or 410 for missing pages; no soft 404s).
- The page has indexable text in a supported format.
- Meeting these does not guarantee indexing.

## Spam policies (each one can demote or remove pages, or bring a manual action)
1. **Cloaking**: showing Googlebot different content than people. Never branch on user agent, IP or referrer to change content.
2. **Sneaky redirects**: sending people somewhere other than what Googlebot saw. Redirects must be the same for everyone (the www to bare 301 is fine).
3. **Doorway pages**: many near-identical pages that exist to rank for variants and funnel to one place. Each page must serve a distinct need with its own answer.
4. **Scaled content abuse**: many pages made mainly to rank, by automation, people or both. AI use is allowed only when each page adds real value. Do not bulk-generate or bulk-translate pages without review. (Likely cause of the November 2026 drop: about 1,100 unreviewed machine-translated pages.)
5. **Thin affiliation**: affiliate or feed pages with copied text and no original value.
6. **Expired domain abuse**: do not repurpose a lapsed domain to borrow its history.
7. **Site reputation abuse**: no third-party content hosted here to exploit the site's ranking, whatever first-party oversight there is.
8. **Hidden text and links**: no text the reader cannot see (white on white, off-screen, zero size, hidden by CSS to feed search engines).
9. **Keyword stuffing**: no lists of keywords or repeated phrases that read unnaturally. `keywords` fields must never be rendered into visible or meta text as a dump.
10. **Link spam**: no bought or exchanged links, no link schemes, no footer link networks. Mark user-generated and paid links `rel="ugc"`, `nofollow` or `sponsored`.
11. **User-generated spam**: forms, comments and uploads must be moderated or kept out of the index.
12. **Hacked content, malware, unwanted software**: keep dependencies and the account secure; never ship code that injects links or content.
13. **Scraping**: no copying other sites' content, even rewritten, without adding value.
14. **Machine-generated traffic**: no automated queries to Google or rank checkers that hit Search.
15. **Misleading functionality**: a tool must do what the page says. A calculator must give correct results.
16. **Scams, fraud, legal removals**: nothing deceptive, no impersonation.
17. **Back button hijacking** (from 15 June 2026): never use `history.pushState`, `replaceState`, `popstate` or `beforeunload` tricks that stop the back button from returning to the previous page, or that insert pages into history.

## Structured data
- Markup must match the visible content of the page (what the JSON-LD says, the page says). No fake reviews or ratings, no markup for content people cannot see.
- Use only types the page really is (SoftwareApplication or WebApplication for a calculator, FAQPage only for real visible Q&A, BreadcrumbList for real breadcrumbs).
- Invalid or misleading markup can bring a structured data manual action.

## Content and ranking guidance
- People-first, original content with real depth; answer first. Would a person bookmark or share it? Do not write for search engines first.
- Trust matters most (E-E-A-T): show who runs the site, sources, review dates, corrections. Money and health pages (tax, loans, medical) need official sources and a clear not-advice line.
- Titles and headings use the words people search for; one h1; unique titles and descriptions per page; descriptions are not keyword lists.
- Crawlable links (`<a href>`), a sitemap with accurate `lastmod`, canonical URLs, hreflang only between pages that are indexable.
- Do not index translations or pages that nobody has reviewed. `noindex,follow` until a native speaker has read them.
- Page experience: HTTPS, mobile friendly, no intrusive interstitials or popups over content, ads that do not distract. Core Web Vitals at the 75th percentile: LCP 2.5 s or less, INP 200 ms or less, CLS 0.1 or less.
- Generative AI: allowed, but each page must add value for users; the spam policies also apply to Google's AI answers.

## Search Console
- **Manual actions** report: a human found a violation. Fix every instance, then request review. Check it after every large release.
- **Security issues** report: hacked or harmful content. Fix, then request review.
- Pages report (indexing), Core Web Vitals report, Enhancements (structured data), Sitemaps: check after each release that adds pages.

## Before merging a change that touches pages
1. Does every new page serve a distinct need, with its own useful text? (rules 3, 4, 13)
2. No hidden text, keyword lists, cloaking, user-agent branching, or redirects that differ by visitor? (1, 2, 8, 9)
3. No history or back-button manipulation, no popups over content? (17, page experience)
4. Structured data matches what the page shows? Nothing invented?
5. New or translated text read by a person, not bulk-published unreviewed?
6. Links are real, earned or editorial; any paid or user link is marked?
7. The tool gives correct answers (known-answer tests)?

Sources: developers.google.com/search/docs/essentials (and /technical, /spam-policies), /fundamentals/creating-helpful-content, /fundamentals/using-gen-ai-content, /appearance/page-experience, /appearance/structured-data/sd-policies, /appearance/core-web-vitals, support.google.com/webmasters/answer/9044175 (manual actions), /9044101 (security issues), developers.google.com/search/blog/2026/04/back-button-hijacking.
