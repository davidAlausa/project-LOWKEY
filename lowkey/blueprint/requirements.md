# LOWKEY - v1 Requirements

> The exact detail for each feature. Numbers match `blueprint/build-plan.md`. Feature specs copy from this file word for word.

## How v1 works
LOWKEY has one price engine with two front doors: the website for people, and an MCP connector so Claude or ChatGPT can use it. Both give the same answer.

**On the website:**
1. **Landing:** the visitor arrives at the search bar ("Paste a link or type an item", destination country, optional "Where are you staying?" city). Underneath, a feed rotates through real LOWKEY finds for their country (picked from their location), e.g. "Levi's 501: Dublin €110 vs Tokyo €78 👀". Tapping one opens it.
2. **Search:** the server works out the exact item (from the link's page or the typed text), then searches prices as if in Ireland and as if in the destination city.
3. **Match and price:** it looks for the exact same item on each side and takes the lowest new, in-stock price. If the match is unclear, it asks "Is this the same item?" before giving a verdict. If there's no good match, it says so. It then converts to € with today's rate plus the card fee. For full-verdict countries it also applies the tax-free refund and import allowance.
4. **Result:** two Would You Rather cards (stacked on mobile, side by side on desktop). Each shows only the item and its price. The verdict sits between them: LOWKEY 👀, MIDKEY 🦦 or HIGHKEY 😒. An info button shows the rate, card fee, tax and true-cost breakdown. **Price-only countries** show both prices and "Tax and refunds not checked yet" instead of a verdict.
5. **Undercard:** the verdict-based buy button, thumbs up/down, and "This is not the same item". Good ratings feed the landing rotation.

**In an AI assistant (after adding the LOWKEY connector):**
1. You ask: "I'm in Tokyo in March. Should I wait and buy Levi's 501s there?"
2. The assistant sends LOWKEY the item, Dublin and Tokyo.
3. LOWKEY sends back both prices, card fee, tax refund, whether it's an exact match, and when it checked. If the match is unclear, it sends the details for you to confirm instead of a verdict.
4. The assistant answers: "Wait. You'd save about €30 after card fees," with a link to the full LOWKEY result.

## v1 features (in build order)
All of these are v1. They are grouped into three milestones so there is something working and testable at the end of each one.

### Milestone A. The engine (nothing to show yet, but everything rests on it)
1. **Scaffold check and app shell** – confirm the Next.js + Tailwind scaffold runs. Add a layout with header, footer (disclaimer + affiliate notice).
   - Home page renders on mobile and desktop.
   - Footer shows "Prices are estimates, not financial advice. Some links are affiliate links."
2. **Appwrite setup and collections** – create the Appwrite Cloud project and database, and connect with the `node-appwrite` SDK from server routes. Create only the `tax_rules` collection here. Every other collection is created by the first feature that needs it: `fx_rates` (3), `comparisons` (5), `api_usage` (14), `eval_runs` (15), `affiliate_clicks` (19), `ratings` and `match_reports` (20), `featured` (22). Seed `tax_rules` for Japan, UK, USA, South Korea and Ireland's €430 import allowance, each with an official source link and date checked. Add a country config with code, currency, cities and level (`full` or `price_only`).
   - The app can read and write `tax_rules` from an API route.
   - Japan, UK, USA and South Korea are `full`. The other countries on SerpAPI's Google Shopping list are `price_only`.
   - A country without checked tax rules can't be set to `full`.
3. **Exchange rates** – fetch daily rates from Frankfurter and cache them in `fx_rates`. Add a helper `toEuro(amount, currency, cardFee)`.
   - Rates refresh at most once a day.
   - The card fee presets (0%, 1.5%, 2.75%) apply correctly.
   - Every supported country's currency has a rate. If one doesn't, that country is hidden.
4. **Item understanding** – for a link, fetch the page and read its product data (schema.org JSON-LD, falling back to Gemini Flash). For text, have Gemini normalise it to brand + model + variant.
   - Returns `{brand, model, variant, category}` for 8 of 10 test links (Uniqlo, Levi's, Nike, Zara, a camera lens).
5. **Price search (SerpAPI)** – query Google Shopping with `gl`/`location` for Ireland and for the destination. Cache results in `comparisons` for 7 days.
   - The same query within 7 days makes no new paid search.
   - Destination results are in the destination currency.
   - No results gives "We couldn't find this there", never a guess.
6. **Like-for-like matching** – score candidates against the item (brand, model, variant). Gemini helps compare the details. Mark each match as `exact`, `unclear` or `none`.
   - `exact` = same product code, or same brand, model and version. Anything less is `unclear` or `none`.
   - `unclear` returns both photos and the differences found, with no verdict.
   - `none` returns "We couldn't find this exact item in <city>".
   - Price used = the lowest for a new, in-stock item. Used items and resellers are left out where they can be spotted.
   - Lens kit vs body-only style mismatches are rejected in tests.
7. **True cost and verdict** – convert, add the card fee, subtract the tax-free refund if spend ≥ minimum, and flag the import allowance. Output the verdict and € difference.
   - LOWKEY 👀 = at least 5% cheaper abroad. MIDKEY 🦦 = less than 5% either way. HIGHKEY 😒 = at least 5% dearer abroad. Thresholds are tunable in config.
   - `price_only` countries return prices, card fee and € difference, with no verdict and no tax figures.
8. **Compare API (the shared engine)** – one `compare(item, home, destination, city?, cardFee?)` function behind a JSON route (`/api/compare`). The website and the AI connector both call it, so they always give the same answer.
   - Returns both prices (local currency + €), card fee, tax refund, import note, verdict, the country's level, the match level (`exact`, `unclear` or `none`), shop names and a `checked_at` date. There is no verdict unless the match is `exact` or the person confirmed it. Verdict and tax are empty for `price_only` countries.
   - Same input twice within 7 days uses the cache.
   - A person's "Yes, same item" only affects their own result. It never turns the saved match into `exact` for everyone.
9. **20-item match test** – run 20 real items (jeans, trainers, a lens, a fishing reel, Uniqlo basics…) through `/api/compare` for Ireland → Japan and check each match by hand. Save the results as a test set.
   - At least 15 of 20 matched correctly before building the UI. If not, fix matching first.
   - None of the 20 gives a verdict on the wrong item. "Couldn't find it" is fine, a wrong `exact` match is not.
   - Then run 10 items each for the UK, USA and South Korea. Any that gets fewer than 7 right launches as `price_only`.

### Milestone B. Two front doors: the website and the AI connector
10. **Search form** – link/text input, destination country + optional city (full-verdict countries listed first, the rest under "Price only"), and a card type picker remembered in local storage.
   - Validates input. Remembers the last choices.
11. **Would You Rather result UI** – two cards showing only the item photo, name and price (local + €). Stacked vertically on mobile (your item on top), side by side on desktop. Your card is neutral. The destination card is filled with the LOWKEY / MIDKEY / HIGHKEY colour from the palette chosen in `/prototype`. The verdict and emoji sit between the cards.
   - The verdict reads correctly without colour (word + emoji).
   - An unclear match shows both photos, "Is this the same item?" and Yes / No. Yes shows the result marked "You confirmed this match". No shows "We couldn't find this exact item".
   - Price-only results use a neutral destination card with "Tax and refunds not checked yet" in place of the verdict.
   - Looks right at 375px wide.
   - Each result has its own page link that reopens the same result, with the date it was checked, without a new paid search. The connector (13) and landing feed (22) link to it.
12. **Info button** – opens the breakdown: exchange rate, card fee, tax-free refund, import allowance, estimated true cost, source shops and dates, and "online price, in store may vary".
    - Closed by default. Works by tap and keyboard.
13. **LOWKEY connector (MCP)** – an `/mcp` route on the same Vercel app (Vercel's `mcp-handler` package) with two tools: `compare_price` (calls the compare engine) and `list_supported_countries` (includes each country's level). Answers always include currency, tax, card fee, the check date, and the match level. On an unclear match it returns both items' details and asks the assistant to check with the person, with no verdict.
   - Can be added as a custom connector in Claude and in ChatGPT (developer mode) and answers "Should I buy Levi's 501s in Tokyo?" correctly.
   - Any saving it states is after card fees, and the card fee used is shown. If the person doesn't give their card fee, the connector assumes 2.75% and says so.
   - Each answer includes a link back to the full LOWKEY result page.
   - For price-only countries the answer says tax and refunds haven't been checked, so the assistant doesn't present it as a full verdict.
14. **Usage limits** – a daily free limit per website visitor, counted with a random ID saved in their browser, plus two overall daily caps: one for the whole website and one shared by everyone using the connector. Usage is logged in `api_usage` with the destination country, so the paid search allowance can't be drained. Cached results don't count.
   - No IP addresses, names or emails are stored. Clearing the browser resets a visitor's own limit, but not the website's overall cap.
   - Over the limit returns a friendly "come back tomorrow" (site) or a clear message (connector).
15. **AI accuracy test** – ask Claude and ChatGPT the same 20 buying questions (full-verdict countries only) with and without the LOWKEY connector, and score each answer (right item? right price? fees included?). Save the results in `eval_runs` and show a simple results page on the site ("With LOWKEY, assistants got X of 20 right vs Y without").
   - Repeatable with one script, so it can be re-run after changes.
   - The results page is what the marketing uses.
16. **Connector page** – an "Use LOWKEY in your AI" page with step-by-step setup for Claude and ChatGPT, an example chat, and the AI accuracy test results.
   - Linked from the header and footer.

### Milestone C. The full LOWKEY identity
17. **Category warnings** – warranty, language and voltage notes for electronics and cameras; import allowance notes for anything over €430.
    - Shows only for the right categories.
18. **Store list** – "Available in <city> at …" from the shopping results, each store opening a Google Maps search link.
    - No embedded map.
19. **Undercard: verdict-based buy button** – show a CTA that depends on the verdict:
    - LOWKEY + online: "Can't wait? Buy it from the <country> store now"
    - LOWKEY + trip: "Want it waiting when you arrive? Order to your hotel"
    - HIGHKEY: "Cheaper at home. Buy it here"
    - MIDKEY: "Same price either way. Buy it here"
    - Price-only: "See it in the shop"
    - Links that earn commission are labelled "affiliate link" and clicks are logged in `affiliate_clicks`. Japanese shop links are plain links in v1.
20. **Undercard: rating and "This is not the same item"** – thumbs up/down saved to `ratings`. The "not the same item" button opens a one-tap reason picker saved to `match_reports`.
    - One vote per visitor per comparison (local storage).
21. **Card fee tip** – when the card fee costs ≥ €3 on this item, show "Your card fee eats €X. A no-fee card would save it" with a Wise/Revolut referral link.
22. **Landing feed (rotating LOWKEY finds)** – detect the visitor's country from Vercel's `x-vercel-ip-country` header, then auto-rotate (Coolors-style) through cached, well-rated LOWKEY comparisons with an exact match from `featured` for that home country. Seed ~30 comparisons by hand before launch.
    - Rotates every few seconds, with a pause button. Tapping opens the full result.
    - Makes no paid searches: cached results only.
23. **Share card** – a shareable image of the two cards + verdict (made with `next/og`, which is built into Next.js), with copy-link and native share.
24. **SEO landing pages** – static pages for popular comparisons ("Levi's 501: Japan vs Ireland"), built from cached results with an exact match.
    - Each has its own title, description and share image.
25. **Polish** – loading states ("Checking Tokyo prices…"), error states, empty states, basic analytics (privacy-friendly, e.g. Vercel Analytics), favicon and app name.
