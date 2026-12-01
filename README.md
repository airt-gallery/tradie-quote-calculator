# Tradie quote calculator

A simple on-device quote calculator for Australian tradies: labour hours times your rate, materials lines with your markup, then the subtotal ex GST, GST at 10% and the total inc GST, every amount rounded to the cent.

Built by MSTR BLDR on **AiRT Official**. **General information only. Check GST with the ATO or your accountant.**

## What it does

- **Labour:** hours × hourly rate (up to 2 decimal places, for example 4.5 hours).
- **Materials:** as many lines as you need, each with an item, a quantity, a unit cost ex GST and a markup %. New lines copy the last markup. Removing a line needs two taps.
- **Totals that update as you type:** Subtotal (ex GST), GST (10%) and Total (inc GST), plus labour and materials split out.
- **Rounding to the cent:** each labour and materials amount is rounded to the nearest cent, then GST is 10% of the subtotal, rounded to the nearest cent, with half a cent rounding up (see [SOURCES.md](SOURCES.md)). All money maths runs in whole cents (JavaScript BigInt), so there are no floating-point slips.
- **Show quote:** a clean quote for the customer (items, quantities, amounts ex GST, subtotal, GST, total inc GST) to print or save as a PDF from your browser. Your markup % isn't shown. It says it's a quote, not a tax invoice.
- **Saved jobs:** save a quote on this phone and open it again later; saving again updates the same job. Deleting a saved job needs two taps.
- **New quote:** tap once, then tap again to clear the form. Saved jobs stay.
- Saved in this browser only (key `tradie-quote-calculator-data`). Works offline. One file, plain HTML, CSS and JavaScript. No libraries, web fonts, images, trackers or Ai features. The example job in the app is made up.

All prices are entered ex GST. Not every sale has GST: GST-free sales, and businesses that aren't registered for GST, don't charge it. This app isn't an invoicing or accounting system.

## Worked examples (done by hand, then checked against the app)

| # | Job | By hand | Subtotal ex GST | GST | Total inc GST |
|---|---|---|---|---|---|
| 1 | 3 h × $90; 10 × $12.50 + 20% | 270.00 + 150.00 | $420.00 | $42.00 | $462.00 |
| 2 | 1.5 h × $85.50; 3 × $4.99 + 15% | 128.25 + (14.97 × 1.15 = 17.2155 → 17.22) | $145.47 | $14.547 → $14.55 | $160.02 |
| 3 | 1 × $123.45, no markup | 123.45 | $123.45 | $12.345 → $12.35 (half a cent rounds up) | $135.80 |
| 4 | 2.5 h × $33.33; 7 × $2.15 + 12.5% | (83.325 → 83.33) + (16.93125 → 16.93) | $100.26 | $10.026 → $10.03 | $110.29 |
| 5 | 6 h × $95; 4 × $38.90 + 25%; 2 × $1.05 + 30%; 1 × $250 | 570.00 + 194.50 + 2.73 + 250.00 | $1,017.23 | $101.723 → $101.72 | $1,118.95 |
| 6 | 4.5 h × $95; 1 × $189 + 20%; 2 × $14.95 + 25%; 1 × $23.40 + 15% | 427.50 + 226.80 + (37.375 → 37.38) + 26.91 | $718.59 | $71.859 → $71.86 | $790.45 |
| 7 | 1 × $0.05 + 10% | 0.055 → 0.06 | $0.06 | $0.006 → $0.01 | $0.07 |
| 8 | 1 × $0.04 | 0.04 | $0.04 | $0.004 → $0.00 | $0.04 |
| 9 | 1 × $1,234.56 (typed with a comma and $) | 1,234.56 | $1,234.56 | $123.456 → $123.46 | $1,358.02 |

## How it was tested

Checked in headless Chrome with the internet switched off (53 automated checks, all pass). The nine worked examples above match the app to the cent, both through the app's maths and typed into the real form (examples 1–6) and read back off the screen, and they match Python's Decimal maths too. 400 random quotes also match Python's Decimal maths (round half up). Also checked: very large numbers stay exact, bad input (letters, three decimal places) is flagged in red and treated as zero, quote preview hides the markup and the print layout shows only the quote, save and update a job, jobs and the current quote kept after a reload, New quote needs two taps and keeps saved jobs, remove a line and delete a job need two taps, odd or corrupt saved data falls back safely and is shown as text, tap targets at least 44 px, no sideways scroll on a phone (320 and 390 px wide), works at desktop width (1280 px), no network requests and no console errors.

## How to run

**Use it free:** https://airt-gallery.github.io/tradie-quote-calculator/

Or run it locally:

1. Download `index.html`.
2. Open it in any modern browser, on your phone or computer.
3. On a phone, use the browser's "Add to Home Screen" so it opens like an app.

## The ASTARR prompt used

PROBLEM: When I quote a job on site, I add up labour and materials on my phone calculator, then work out my markup and the GST, and it's easy to make a mistake or forget a line.

ASTARR PROMPT

ACT AS: An experienced Australian tradie and bookkeeper who builds simple phone apps.

SPECIFIC TOPIC: A quick job quote calculator for Australian tradies. Labour is hours times an hourly rate. Each materials line has a quantity, a unit cost and a markup percentage. Show the subtotal ex GST, the GST at 10% and the total inc GST, clearly labelled, and round every amount to the cent the way the ATO says. Check the GST rate on ato.gov.au. Use made-up examples only, with no real business names.

ACTIONS: Let me type the job name, the labour and as many materials lines as I need, with the totals updating as I type. Add a button to show a simple quote I can print or save for the customer, a way to save jobs on this phone and open them later, and a new quote button that asks before it clears. Add a short note that this is general information only. Then test it with worked examples I can check by hand, including amounts that round.

RESULT&RULES: I want a mobile app with big buttons and a clean look, saved on this phone only. No connections to the internet or Ai tools. Australian English and Australian dollars, and no personal details sent anywhere.

ASTARR = Act As, Specific Topic, Actions, Result, Rules.

## Licence

Code: MIT. See [LICENSE](LICENSE). General information only. Check GST with the ATO or your accountant.

---
Sponsored by BizWithAi.ai, your Ai solutions partner.
