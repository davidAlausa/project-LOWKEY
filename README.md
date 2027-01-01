# LOWKEY

**Is it actually cheaper abroad?** LOWKEY compares the price of the same item at home and in another country, then gives you a straight answer.

> **Status:** just getting started. The plan is done, and the build comes next, so there's nothing to try yet.

## Why I'm making this

Prices in another currency can feel cheap when they're not. ¥5,000 or £40 looks like a bargain until you add the card fee and tax. Checking for yourself means digging through foreign shop sites.

I want one quick check that stops you impulse buying on a trip, or tells you it's worth waiting until you get there.

## How it will work

1. Paste a product link or type the item, then pick where you're going.
2. LOWKEY looks for the exact same item in both countries.
3. You see the two prices side by side in euro, with one verdict:

| Verdict | Meaning |
| --- | --- |
| **LOWKEY** 👀 | Cheaper abroad |
| **MIDKEY** 🦦 | About the same |
| **HIGHKEY** 😒 | Dearer abroad |

The verdict counts card fees, tax refunds and import limits. If LOWKEY can't find the exact item, it says so instead of guessing.

You'll also be able to add LOWKEY to Claude or ChatGPT and ask there.

## First version

- Home country: Ireland
- Full verdicts for: Japan, the UK, the USA and South Korea
- Other countries: prices only, until I've checked their tax rules

## Built with

Next.js, TypeScript, Tailwind CSS and Appwrite, hosted on Vercel. Prices come from Google Shopping (through SerpAPI), exchange rates from Frankfurter, and Gemini helps match the items.

## Roadmap

- [ ] **The engine:** find the item, match it and work out the real cost
- [ ] **The website and AI connector:** two ways to ask the same question
- [ ] **The extras:** store lists, shareable result cards and a feed of good finds

---

Made by [David Alausa](https://github.com/davidAlausa)
