# Sources for the tradie quote calculator

Checked Wed 2 Dec 2026.

- **GST rate, 10%.** Australian Taxation Office, "How GST works" (page last updated 14 September 2026): GST is a tax of 10% on most goods, services and other items sold or consumed in Australia. https://www.ato.gov.au/businesses-and-organisations/gst-excise-and-indirect-taxes/gst/how-gst-works
- **Rounding GST to the cent.** Australian Taxation Office, "Tax invoices", section "Rounding of GST" (page last updated 18 September 2026): round to the nearest cent, rounding 0.5 cents upwards; where every sale on the invoice includes GST of exactly 1/11 of the price, you can add up the GST-exclusive values, work out GST on that amount and round to the nearest cent. https://www.ato.gov.au/businesses-and-organisations/gst-excise-and-indirect-taxes/gst/tax-invoices
- **The law behind the rounding rule.** A New Tax System (Goods and Services Tax) Act 1999, section 9-90, Rounding of amounts of GST. https://www.legislation.gov.au/C2004A00446/latest/text

How the app uses them: every price is entered ex GST. Each labour and materials amount (with markup) is rounded to the nearest cent, half a cent up. The amounts are added to give the subtotal ex GST, and GST is 10% of that subtotal, rounded to the nearest cent, half a cent up. The total inc GST is the subtotal plus GST. All lines are treated as taxable sales at 10%; GST-free items and businesses that aren't registered for GST aren't handled.

General information only. Check GST with the ATO or your accountant. This app is not tax, accounting or legal advice, and it isn't an invoicing system. The quote it shows says it's a quote, not a tax invoice. The example job and any names in the app are made up.
