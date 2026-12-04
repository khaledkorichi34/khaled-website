# Daily publishing — ONE researched digital product per day on Etsy (shop DElisaES) AND Gumroad (korichii.gumroad.com)

**Plan change 2026-11-10 (Khaled): ONE new product per day, not 3.** The 2026-11-10 audit found 146 listings with 140 lifetime views and 1 sale (Medicare plan comparison). Spend the run on keyword research first (8-12 long-tail keywords; a keyword qualifies only with <1,500 results, 2+ competitors from different shops with 50+ views or 2+ favourites, and no listing of ours on it), then a deeper product and stronger listing. Niche by calendar: Medicare / senior health-insurance paperwork until 2026-12-07; tax season & new-year money paperwork for the same buyer 2026-12-08 to 2027-01-31; afterwards the lines that got views/sales. Price = median of competitors with views, rounded to .99, $7.99-$14.99 for a single product. 7-10 images. Also rewrite title+13 tags of ONE old same-niche listing with <5 views per day (log under "rewrites" in log.json; skip anything rewritten in the last 30 days; don't touch 4606213566 / 4607917182 before 2026-12-10). Where this file says 3 products, a daily mix, 4-5 images or $3.99-$8.99, this paragraph wins. Etsy title tip: at most 3 words may start with two capitals (e.g. HSA, FSA, IRMAA) or the update is rejected. Taxonomy tip (2026-11-24): agent sales-training products (scripts, ebooks) rank with taxonomy_id 343 like the top competitors; consumer planners stay on 12476. Agent print-marketing templates (flyers, postcards, cards) use taxonomy_id 1874 like the top competitor (2026-11-26). Niche note (2026-11-27): Social Security claiming tools (same 60+ buyer) qualify ("social security claiming calculator" 51 results, competitors 50-816 views, $8-25) and fit the Dec 8+ money-paperwork window. Niche note (2026-11-28): Medicare agent social media posts qualify ("medicare facebook posts" 11 results, competitors 145-2033 views, $10-30); taxonomy 12486; deliver editable PPTX (Canva can upload .pptx) + ready PNGs + captions. Niche note (2026-11-29): 'medicare email templates' only 3 results (competitors 165v/50v); published 60-email pack + tracker, taxonomy 343. Niche note (2026-11-30): Medicare consumer/agent keywords are now flooded or already ours; 'hospice recertification' (43 results, 27 competitors with 50-10,739 views, all PDF checklists, median $14.99) qualified — published a hospice benefit period / recert / FTF due-date tracker (Medicare hospice paperwork for RN case managers). Hospice/home-health clinician paperwork is a high-demand sibling line; avoid reproducing copyrighted scales (PPS, FAST) and 'AHIP' (trademark). Niche note (2026-12-01): agent tax-season line qualifies ('insurance agent expense tracker' 21 results, ExcelCaroline trackers 2663-4591 views at $10-18); published 11-tab agent expense/commission/1099-check/quarterly-tax workbook, taxonomy 1874. Feedback: Medigap vs MA calculator 4614670613 has 117 views, agent cheat sheet 22 - siblings of those lines are the best bets. Niche note (2026-12-02): home health clinician documentation qualifies ('homebound documentation' 29 results, competitors 52-566 views from 5+ shops, median $14.99); published homebound toolkit (PDF Letter+A4 + editable DOCX phrase bank), taxonomy 343. Next sibling candidate: 'home health recertification' (31 results, competitors 152-1445 views). Niche note (2026-12-03): 'home health recertification' (31 results, competitors 152-1449 views, all PDFs) qualified - published caseload recert tracker xlsx + 16-page PDF + DOCX at $9.99 (median of comps with 100+ views). The recert 'estimate of how much longer services are needed' was REMOVED in 2019 - never include it. Next sibling candidate: 'hospice admission checklist' (51 results, 1k-11k views, but cheap $3-7). Niche note (2026-12-04): 'hospice idg meeting' (30 results; comps 2793/2017/1547v, all PDFs) qualified - published IDG Meeting Tracker xlsx (auto agenda, 15-day review, benefit period/recert/F2F dates) + 12-page PDF + DOCX at $14.99, taxonomy 12476 (like the top comps). Next sibling candidates: 'hospice death visit checklist' (8 results, 64-268v), 'idt meeting template' (18, 602-2903v). Feedback 12-04: hospice recert 4628826004 = 6 views (only new line with views); Medicare consumer/agent launches after 11-16 mostly still 0 views - prefer the hospice/home-health clinician line. Gumroad tags must be under 20 chars. Raw GitHub URLs cannot be fetched from the sandbox (proxy 403) — verify hosting with `git ls-remote origin etsy-media` instead.

Owner: Khaled. Report to him in Arabic at the end. Shop id 57330467, USD, Spain-based seller.

## Daily mix (SUPERSEDED on 2026-11-10 — see top paragraph; kept for history)
- 2 products: caregiving / family logistics (aging parent, siblings sharing care, medication, appointments, home safety, moving a parent, hospital stay, caregiver self-care, school/family schedules, household admin).
- 1 product: New Year / Q1 planning (budget, savings challenges, goals, habit trackers, debt payoff, meal/expense planners).
- Prices: real prices $3.99–$8.99. NO inflated "was" price + big discount (EU reference-price rules).

## Quality rules (non-negotiable)
1. Check `log.json` and the shop's active listings (GET `/shops/57330467/listings/active?limit=100`, page with offset) — never repeat a product or a near-duplicate title.
2. Original content only: no copyrighted characters, trademarks, brand names, competitor copy, PLR.
3. Real, useful files: print-ready PDFs (US Letter + A4, ink-friendly, fillable lines/tables with real structure) and/or a working .xlsx with formulas you tested (open it with openpyxl / LibreOffice recalc and check values). No empty or filler pages.
4. Render every page to PNG and look at it before publishing (overflow, overlapping text, typos).
5. 4–5 listing images, 2700×2025 JPG/PNG. Image 1 = big readable text on mobile (product name + "what you get"), then page previews, what's included, how to use, sizes/FAQ.
6. English listing: title ≤140 chars (no ALL CAPS, no keyword stuffing, at most one "|" ), description with WHAT'S INSIDE / HOW IT WORKS / SIZES / NOTE (digital download, no physical item) and the line
   `• Created with the help of AI tools and checked before publishing.`
   13 tags, each ≤20 chars, comma-separated without spaces after commas. taxonomy_id 12476 (Planner Templates) unless a better digital taxonomy fits.
7. Put the buyer files in one ZIP (or upload ≤5 PDFs directly) named clearly.

## How to publish (all via Make tools, team 1232334)
1. Put each product's images + files in a folder, e.g. `media/A/…`, `media/B/…`, `media/C/…`.
2. Host them: `bash publish_media.sh media` (from this branch). It force-pushes them to branch `etsy-media` of khaledkorichi34/khaled-website and prints raw.githubusercontent.com URLs pinned to the commit SHA. (Needs push access — add the repo with access "push" first.) The sandbox cannot reach Make webhooks; Make downloads from these URLs.
3. Create draft: Make tool `s9902218_etsy_create_draft` (title, description, price, tags, taxonomy_id) → returns listing_id.
4. Images: run scenario **10019186** with `scenarios_run` (responsive true), data `{listing_id, image_url, rank, alt}` — one call per image, rank 1..n. Do calls sequentially-ish; Make returns "Too Many Requests" if hammered — wait and retry.
5. Files: scenario **10019189**, data `{listing_id, file_url, file_name}`.
6. Publish: `s9902221_etsy_set_listing_state` with state `active` (Khaled approved daily publishing of these 3 products on Oct 21 2026).
7. Verify: `s9902217_etsy_api_get` url `/listings/<id>?includes=Images` → state active, image count, then `/listings/<id>/files` (via shop path `/shops/57330467/listings/<id>/files`).
8. Append the 3 entries to `log.json` (date, listing_id, title, price, niche) and push this branch (`etsy-daily`).

## Gumroad (same 3 products, approved by Khaled Oct 22 2026)
After the Etsy listing is live, publish the same product on Gumroad through two Make scenarios (run with `scenarios_run`, responsive true):
- **10020443 "Gumroad - upload file from URL"** — data `{file_url, file_name}` (file_url = the raw.githubusercontent URL from publish_media.sh). Returns `file_url` (an s3.amazonaws.com/gumroad/attachments/... URL). Upload each buyer file separately; never reuse one upload for two products.
- **10020434 "Gumroad API"** — data `{method, path, body}` where body is a JSON string. Base URL https://api.gumroad.com is added for you.
  1. Create draft: `POST /v2/products` body `{"name","price" (cents),"description" (HTML),"custom_summary","tags" (array),"taxonomy_id":85,"draft":true,"files":[{"url":<file_url>,"display_name":...,"position":0}]}` → read `product.id` and `short_url`.
  2. Covers: `POST /v2/products/<id>/covers` body `{"url":<raw image URL>}` — first call = main cover; add 1–2 more.
  3. Check the response: files have sizes, covers present, price right. Then publish: `PUT /v2/products/<id>/enable`.
- Gumroad price = Etsy price + $1–3 (Gumroad keeps 10% + fees); keep it a real price, no fake discount. Same AI-disclosure line in the description.
- taxonomy 85 = Self Improvement > Productivity (use 164 Personal Finance for budget/money planners).
- If Gumroad returns 401 the token in Make connection "Gumroad API token" is invalid → stop Gumroad part and tell Khaled to regenerate it (Gumroad Settings > Advanced > Applications > Generate access token; Make connection uses query param `access_token`).
- Log each Gumroad product in log.json too (`"platform":"gumroad"`, id, short_url, price).

## Limits
- Don't delete listings, spend money (no Etsy Ads, no paid tools) or change shop settings.
- Never paste API keys. If an Etsy/Make connection breaks, stop and tell Khaled what to reconnect.
- If something fails mid-way, leave the listing as a draft and report it — don't publish a listing missing images or files.

## Report (Arabic, short)
For each product: English title – Etsy price + link `https://www.etsy.com/listing/<id>` – Gumroad price + short_url; anything that failed; anything that needs Khaled.
