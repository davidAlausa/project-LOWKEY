# Build Plan

List the features that make up your project, high level and in rough build order.
Keep each item to one line; the details come later in `/feature`.

Plain bullets are fine. When both planning docs are ready, run `/overview`.
It adds tracking numbers and checkboxes to your feature list before generating
the project overview.

Run `/feature` to spec the next unchecked item, or `/feature 2` to pick one.
Keep completed items checked and append new features as the project grows.
Do not renumber completed features; their archived specs refer to those IDs.

Scaffolding the app and prototyping its look are pre-build steps, not features.
Start with your first real slice of functionality.

## Your features

Full detail for each number is in `blueprint/requirements.md`.

### Milestone A - The engine

- [ ] 1. **App shell** - home page layout with a header and a footer holding the disclaimer and affiliate notice
- [ ] 2. **Appwrite setup** - database connection, checked tax rules and the country config

> Run `/tests` before feature 3, so the money and matching logic is covered by tests.

- [ ] 3. **Exchange rates** - daily rates from Frankfurter, cached, with a euro conversion helper
- [ ] 4. **Item understanding** - turn a pasted link or typed text into an exact brand, model and variant
- [ ] 5. **Price search** - shop prices for Ireland and the destination through SerpAPI, cached for 7 days
- [ ] 6. **Like-for-like matching** - mark each match as exact, unclear or none, and pick the price to use
- [ ] 7. **True cost and verdict** - card fee, tax refund and import allowance, then LOWKEY, MIDKEY or HIGHKEY
- [ ] 8. **Compare API** - one shared compare function and JSON route for the website and the AI connector
- [ ] 9. **Match test** - check 20 real items for Japan and 10 each for the UK, USA and South Korea before building the UI

### Milestone B - The website and the AI connector

- [ ] 10. **Search form** - link or text input, destination, optional city and a remembered card type
- [ ] 11. **Result cards** - two Would You Rather cards with the verdict between them, unclear and price-only states, and a link to each result
- [ ] 12. **Info button** - the full cost breakdown, with source shops and dates checked
- [ ] 13. **LOWKEY connector (MCP)** - lets Claude and ChatGPT use the same compare engine
- [ ] 14. **Usage limits** - a daily free limit per website visitor, plus overall daily caps for the website and the connector
- [ ] 15. **AI accuracy test** - score assistants with and without LOWKEY on 20 questions and publish the results
- [ ] 16. **Connector page** - setup steps for Claude and ChatGPT, an example chat and the accuracy results

### Milestone C - The full LOWKEY identity

- [ ] 17. **Category warnings** - warranty, language, voltage and import allowance notes where they apply
- [ ] 18. **Store list** - shops in the destination city, each opening a Google Maps search
- [ ] 19. **Buy button** - a call to action that changes with the verdict, with affiliate links labelled
- [ ] 20. **Ratings and wrong-item reports** - thumbs up or down, and "This is not the same item"
- [ ] 21. **Card fee tip** - suggest a no-fee card when the fee costs €3 or more
- [ ] 22. **Landing feed** - rotating cached LOWKEY finds on the home page, with a pause button
- [ ] 23. **Share card** - a shareable image of the result, with copy-link and native share
- [ ] 24. **SEO landing pages** - static pages for popular comparisons, built from cached results
- [ ] 25. **Polish** - loading, error and empty states, privacy-friendly analytics, favicon and app name
