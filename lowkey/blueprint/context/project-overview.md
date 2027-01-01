# LOWKEY - Project Overview

<!-- blueprint:source-hash 787ff57febbeb3a68895b13480736059f82b398527b37fbe155be4999ad73cdd -->

> Is it actually cheaper abroad? LOWKEY compares the price of the same item at home (Ireland) and in another country, and gives one verdict on the true cost.

**Requirements source:** blueprint/requirements.md

## Problem

Travellers can't easily tell whether something is really cheaper abroad. Foreign prices look small until card fees and tax are added, and finding the exact same item means digging through foreign shop sites. Existing apps and AI assistants convert currency, match the wrong item or skip the hidden costs. LOWKEY gives a simple, shareable verdict, on a website and inside AI assistants.

## Users

All users are anonymous. There are no accounts or access tiers in v1.

- **Trip planner (main user)** - is it worth waiting to buy this on my trip?
- **Traveller in the shop** - is this a real saving compared with home?
- **Hobby buyer** - is it worth it after import tax and warranty limits (cameras, fishing gear, figures)?
- **AI assistant user** - asks Claude or ChatGPT, which uses the LOWKEY connector for a checked answer.

## Usage model

- **Public on the internet**, with anonymous visitors. No logins and no payments.
- **Privacy:** no names, emails or IP addresses stored. The visitor's country is read from a Vercel header and not stored. A cookie/analytics notice is needed if analytics are used.
- **Cost constraint:** paid price searches are the scarce resource. Free SerpAPI use is 250 searches a month, at about 2 per comparison, so caching and daily limits are essential.
- **Home country:** Ireland and euro only in v1.
- **Not in v1:** accounts, photo input, phone app, food comparisons, second-hand prices, price alerts, saved trips, a paid tier, more home countries, commission from Japanese shops, connector directory listings, community price reports.

## Core rules

- **Two destination levels.** `full` (Japan, UK, USA, South Korea) shows a verdict and true cost. `price_only` (other supported countries) shows prices and card fee, with no verdict or tax figures. A country needs checked tax rules to be `full`.
- **Only answer when sure.** A verdict needs an `exact` match, or the person's own confirmation of an `unclear` one. With no match, say so and never guess.
- **One price rule.** Use the lowest price for a new, in-stock item, leaving out used items and resellers where they can be spotted.
- **One engine.** The website and the AI connector use the same compare function, so they always agree.

## Features

Headline feature: the like-for-like verdict (6, 7 and 11).

**Milestone A - The engine**

1. **App shell** - layout, header and footer notices.
2. **Appwrite setup** - database connection, checked tax rules and country config.
3. **Exchange rates** - cached daily rates and euro conversion. Run `/tests` before this one.
4. **Item understanding** - exact item from a pasted link or typed text.
5. **Price search** - cached shop prices for both countries.
6. **Like-for-like matching** - exact, unclear or none, and which price to use.
7. **True cost and verdict** - fees, refunds and allowance, then the verdict.
8. **Compare API** - the shared engine behind both front doors.
9. **Match test** - real items checked by hand. This is a gate: the UI waits until matching passes.

**Milestone B - The website and the AI connector**

10. **Search form** - item, destination, optional city and card type.
11. **Result cards** - the two-card result with the verdict, and a link to each result.
12. **Info button** - the full cost breakdown with sources and dates.
13. **LOWKEY connector (MCP)** - the same engine inside Claude and ChatGPT.
14. **Usage limits** - per-visitor limit plus overall website and connector caps.
15. **AI accuracy test** - assistants scored with and without LOWKEY, results published.
16. **Connector page** - setup steps, example chat and accuracy results.

**Milestone C - The full LOWKEY identity**

17. **Category warnings** - warranty, language, voltage and import notes.
18. **Store list** - destination shops, opening in Google Maps.
19. **Buy button** - call to action based on the verdict, with affiliate links labelled.
20. **Ratings and wrong-item reports** - feedback on each comparison.
21. **Card fee tip** - suggests a no-fee card when the fee is high.
22. **Landing feed** - rotating cached finds on the home page.
23. **Share card** - shareable result image.
24. **SEO landing pages** - static pages for popular comparisons.
25. **Polish** - loading, error and empty states, analytics, favicon.

## Data model

Appwrite Cloud, one collection per model. Each collection is created by the feature shown, not up front. Appwrite adds its own document ID. Field names marked * come straight from the plans; the others are proposed names for data the plans require, to confirm in that feature's spec.

### `tax_rules` (feature 2)

- `country` * (string) - country code, one record per country
- `tax_free_percent` (number)
- `minimum_spend` (number) - in local currency
- `refund_method` (string)
- `import_allowance_eur` (number, optional) - set on the home country, Ireland
- `source_link` (url) - official source
- `date_checked` (date)

### `fx_rates` (feature 3)

- `currency` (string)
- `rate` (number) - against the euro
- `date` (date) - one record per currency per day

### `comparisons` (feature 5, extended by 6 and 7)

- `query` (string) - the item searched for
- `brand`, `model`, `variant`, `category` * (string) - the understood item
- `home_country`, `destination_country` (string), `city` (string, optional)
- For each side: `product_name` (string), `product_url` (url), `photo_url` (url), `price` (number), `currency` (string), `shop` (string)
- `match_level` (`exact` | `unclear` | `none`)
- `verdict` (`LOWKEY` | `MIDKEY` | `HIGHKEY`, empty when not allowed)
- `created_at` * (datetime) - when prices were checked; drives cache expiry

> Lock this shape before feature 8. Result links, ratings, reports, clicks, the feed, share images and SEO pages all depend on it. One person's confirmation never changes the saved `match_level`.

### `api_usage` (feature 14)

- `source` (`website` | `connector`)
- `visitor_id` (string, website only) - random browser ID
- `date` * (date)
- `destination_country` * (string)
- `count` * (integer)

### `eval_runs` (feature 15)

- `question` * (string)
- `assistant` * (`claude` | `chatgpt`)
- `with_lowkey` (boolean)
- `right_item`, `right_price`, `fees_included` (boolean) - the parts of the score
- `date` * (date)

### `affiliate_clicks` (feature 19)

- `comparison_id` * - belongs to `comparisons`
- `partner` * (string)
- `timestamp` * (datetime)

### `ratings` and `match_reports` (feature 20)

- `comparison_id` * - belongs to `comparisons`
- `ratings`: `thumbs_up` (boolean)
- `match_reports`: `reason` * (string)

### `featured` (feature 22)

- `comparison_id` - belongs to `comparisons`, exact matches only
- `home_country` (string)

### Not in the database

- **Code config:** countries (code, currency, cities, level), card fee presets, category warning rules, affiliate partners.
- **Browser local storage:** home country, card type, recent searches, random usage ID.

## Tech stack

- **Next.js (App Router) + TypeScript** - website, API and connector in one app
- **Tailwind CSS** - styling
- **Appwrite Cloud + `node-appwrite`** - database, server-side only
- **SerpAPI (Google Shopping)** - shop prices by country and city
- **Frankfurter** - daily exchange rates, no key
- **Gemini Flash** - reads product pages and helps compare items
- **`mcp-handler`** - serves the AI connector
- **`next/og`** - share images, built into Next.js
- **Google Maps** - plain search links only
- **Vercel** - hosting

## Monetization

Kept private in `blueprint/project-plan.md`, which is not in Git.

## UI/UX

- **Feel:** clean and trustworthy, with fun from the verdict emojis. Rounded cards, generous spacing, one main action per screen.
- **Result:** Would You Rather cards, stacked on mobile and side by side on desktop, showing only photo, name and price. Everything else sits behind the info button.
- **Colour roles:** neutral home card, and a destination card with one colour per verdict (neutral when there is no verdict). The palette is chosen in `/prototype`.
- **Accessibility:** 4.5:1 text contrast, verdict word and emoji always shown, large tap targets, pausable feed.
- **References:** would-you-rather sites, Coolors.co, Wise price breakdowns.

Screens:

- `/` - search bar with the landing feed below
- Result page - one link per comparison
- Connector setup page
- AI accuracy results page
- SEO comparison pages
- `/mcp` - connector address, not a page

> TODO: the plans don't set web addresses for the result, connector, accuracy and SEO pages. Decide each in its feature spec.

## Deployment

- **Host:** Vercel, with previews on every branch and production from `main`. The app sits in the repository's `lowkey/` folder.
- **App type:** Next.js server app. Build and start commands are in `AGENTS.md`.
- **Database:** Appwrite Cloud free plan, one development and one production project. Free projects pause after a week without activity.
- **Env vars:** `SERPAPI_KEY`, `GEMINI_API_KEY`, `APPWRITE_ENDPOINT`, `APPWRITE_PROJECT_ID`, `APPWRITE_API_KEY`, `AFFILIATE_*`.
- **CI:** Vercel builds on push; GitHub Actions for lint and type check are planned.
- **Domain:** not bought yet.

## Open questions

- **Card fee and saved verdict (before 7):** the verdict depends on each person's card fee, but one verdict is saved per comparison. Is it saved for a standard fee or worked out on each view?
- **Result links and the 7-day cache (before 11):** links must keep working after the cached price expires, so old comparisons can't simply be deleted. How long are they kept?
- **Confirmed matches (before 11):** if someone confirms an unclear match and shares the link, what does the next person see?
- **Landing feed (before 22):** the feed follows the visitor's country, but Ireland is the only home country. What do visitors elsewhere see?
- **Name and domain:** availability not checked yet.
- **Match quality in Japan:** how often Google Shopping returns the exact item. Feature 9 answers this.
