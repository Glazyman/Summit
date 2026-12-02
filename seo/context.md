# Summit Mergers — SEO context

Site: https://summitmergers.com (static HTML on GitHub Pages; push to main = live)
Product: boutique BUY-SIDE M&A brokerage for owners of $2M–$50M service businesses (index.html hero)
Conversion: confidential assessment form → Formspree (index.html #contact)
Buyer: first-time seller, owner of an established service business (HVAC, access control/security, fencing, professional services, tech, healthcare services, manufacturing — index.html FAQ)
Fees: sellers pay nothing upfront or at closing; purchaser-side economics (index.html fee callout + FAQ)
Timeline claim: most deals close in 3–6 months (index.html FAQ)
Contact: info@summitmergers.com · (845) 402-6614 (index.html)
Competitors (confirmed 2026-11-17 via web search for "sell my HVAC business broker" / "how to sell an HVAC company"): BizBuySell learning center, Sunbelt Network, Synergy Business Brokers, Cowen Partners, Robbinex, Raincatcher, OffDeal, Axial forum, TruForte Business Group (FL)
Data sources connected: none (no Search Console, no Ahrefs). Volumes/positions are NOT measured.

Money pages: /sell-hvac-business.html (HVAC owners, primary funnel), /sell-and-retire.html (general retiring owners). Both use Formspree mzzvwzvb; HVAC leads carry source=hvac funnel + utm in `campaign`.
Ship mode: merge when the build passes (static site, push to main = live via GitHub Pages).

Bing Webmaster Tools: verified via msvalidate.01 meta tag in index.html <head> (NEVER remove it).
IndexNow key: 8b2f38b6f4bf481384733f5d66e576a6 (key file /8b2f38b6f4bf481384733f5d66e576a6.txt at site root, never delete or edit). After every push that changes pages, ping IndexNow (feeds Bing -> ChatGPT search): curl -s -o /dev/null -w "%{http_code}" -X POST https://api.indexnow.org/IndexNow -H "Content-Type: application/json; charset=utf-8" -d '{"host":"summitmergers.com","key":"8b2f38b6f4bf481384733f5d66e576a6","keyLocation":"https://summitmergers.com/8b2f38b6f4bf481384733f5d66e576a6.txt","urlList":["<each changed URL>"]}' (expect 200 or 202; log the code).
Google Search Console: verified via google-site-verification meta tag in index.html <head> (NEVER remove it).

## POSITIONING RULE (owner-confirmed 2026-11-17): Summit is BUY-SIDE
Summit works with buyers (PE, family offices, strategics) and is paid by the buyer at closing. That is WHY sellers pay nothing.
NEVER write that Summit "represents" owners/sellers, is a "sell-side advisor", negotiates "for you"/"on your behalf", is "on your side", or "won't let you settle for less".
DO say: connects owners with vetted buyers; brings several serious buyers to the table; keeps it confidential; coordinates offers, terms and timelines through closing; walks owners through how offers are structured; recommends owners have their own attorney and CPA review final terms.
Describing OTHER firms as "sell-side brokers that charge sellers" is fine. Testimonial wording is never edited (real client quotes).

## OFFER RULE (owner-confirmed 2026-11-17): Summit does NOT offer valuations
The conversion offer is a FREE CONFIDENTIAL BUYER CALL: a follow-up call to see if Summit has a buyer for the company and to introduce the owner to PE groups / family offices / strategic buyers.
NEVER promise a "valuation", "free valuation", "confidential assessment", "what your company is worth" or "an honest read on what it could sell for". Educational content explaining HOW HVAC companies are valued is fine.

Founder (owner-confirmed 2026-11-27): **Daniel Glazerson**, Founder (renamed from Babayov 2026-11-30). Headshot img/daniel-glazerson.jpg; Person schema @id https://summitmergers.com/about.html#daniel-glazerson; section about.html#founder. Every Article's author is this Person, and every guide shows a "By Daniel Glazerson, Founder of Summit Mergers" byline — new guides must do the same. Do NOT invent credentials, years of experience or deal counts for him.
Google Business Profile: live (category Business broker). Search Console: owner-verified; real data now readable (2026-11-27 baseline ~120 impressions/day, avg position ~60; best page = electrical, pos 17–34).

## Phrase check before every new expansion page (owner-approved 2026-12-02)
Before writing each industry or state page, check what owners actually type:
1. Google autocomplete / WebSearch "people also ask" for "sell my [industry] business", "sell a [industry] company", "how much is a [industry] company worth", "[industry] business valuation" (for states: "selling a business in [state]", "sell my business [state]"). Note whether owners say "business" or "company" and pick the URL/title accordingly.
2. Use 3-5 of those real phrases as H2s/FAQ questions on the page (only where they read naturally and the answer is cited or evidence-based).
3. Record the phrases in seo/keyword-map.csv for the page.
4. If the owner has dropped a Keyword Planner export in seo/ (name like keyword-planner-YYYY-MM-DD.md), reorder seo/expansion-queue.md by search volume before choosing the day's pages. Search Console queries with impressions still move an item to the top.
Note: no direct Keyword Planner access from the routine; volumes come only from owner exports. Never invent volumes.
