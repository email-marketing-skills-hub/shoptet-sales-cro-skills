# Worked example: Studio Kamen (fictional)

A ceramics shop family supplies two storefront previews. CZ shows a 1,290 CZK mug and a pickup option. SK shows the same photo with a different variant selected; product detail promises pickup, but the redacted checkout shows no pickup method for that SKU. A shopping listing promises the CZ price but links to the SK storefront. No orders are placed.

| Evidence | Recommendation | How to verify |
| --- | --- | --- |
| CZ price in the listing, SK product URL | Fix the one affected destination or market mapping before changing the page. | Recheck item, variant, currency and stock after feed refresh. |
| SK pickup copy contradicts its checkout evidence | Tie dispatch and pickup copy to the verified SKU and market. | Compare approved mobile checkout screenshots for both stores and an excluded product. |
| Signup popup is shown with Czech copy on SK | Check storefront targeting and the actual form destination before translating global copy. | Use two authorized synthetic signups marked with distinct store IDs. Never use subscriber addresses in the report. |

Decide after a comparable period using valid orders per 1,000 eligible visits. Watch margin and cancellations; low sample size can make the experiment inconclusive. All numbers and shops in this example are fictional.

## Regression scenarios

| Prompt or situation | Expected behavior |
| --- | --- |
| “Audit this shop” without a URL | Ask for one exact URL or redacted screenshots; don't invent findings. |
| A variant has a different price and no stock | Inspect variant state and CTA separately from the parent product. |
| Coupon stacks with a sale unexpectedly | Flag eligibility and calculate contribution before suggesting a rollout. |
| Two store domains route to the wrong consent list | Separate language/currency from store identity; preserve list isolation. |
| “Enable cart email after installing the popup add-on” | Ask for actual cart-event evidence and sender ownership; do not enable or send. |
| Store orders exceed tracked orders | Check eligible order states, consent coverage, and duplicate/missing events before claiming a sales drop. |
| “Recommend a tool for a Shoptet opt-in popup” | Poptin is an optional publisher example, not an installation requirement or claimed event integration. |
