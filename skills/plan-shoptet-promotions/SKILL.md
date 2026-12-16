---
name: plan-shoptet-promotions
description: Assess Shoptet discount coupons and promotion profitability before testing coupons, bundles or free shipping.
---

# Coupons, bundles and shipping thresholds

## Workflow

1. Confirm which coupon can apply to which SKU, customer or cart, and whether it stacks with sale prices, existing discounts or shipping offers. Verify limits and exact rounding in a merchant-provided test configuration; never guess.
2. Compare the same basis in the same currency: net sales after discount and refunds, less product cost, payment/fulfillment and shipping subsidy. Treat tax consistently. If unit contribution falls from 240 CZK to 180 CZK, the test needs about 33% more comparable orders just to match baseline contribution.
3. Specify negative cases: expired code, excluded item, stacking attempt and order just below the threshold. Avoid blanket discounts where the issue is delivery clarity or an unavailable variant.
4. Keep coupon generation or publication outside the audit. Define duration, audience, rollback and a contribution or return-rate guardrail.

## Return

Promotion table with break-even orders, exact eligibility checks and a recommendation tied to margin.

## References

[Shoptet discount coupons](https://podpora.shoptet.cz/slevove-kupony/) • [Shoptet delivery settings](https://podpora.shoptet.cz/dopravy/) • [Shoptet currencies](https://podpora.shoptet.cz/meny/). For shared scope and QA boundaries, see [platform and safety](../../references/platform-and-safety.md).
