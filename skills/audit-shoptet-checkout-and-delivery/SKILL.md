---
name: audit-shoptet-checkout-and-delivery
description: Audit Shoptet cart, carrier, pickup-point and payment friction by market, device and order conditions.
---

# Cart, checkout and delivery

## Workflow

1. Capture the publicly visible cart and delivery promises with the actual currency. If testing beyond a public step needs personal information or order creation, use merchant-provided redacted screenshots or an explicitly authorized staging account instead.
2. Build a QA matrix for the real markets and SKUs. Include delivery versus pickup (when offered), accepted payment methods, currency, shipping thresholds and constraints such as bulky items. Use evidence for each combination; don't assume a provider or method is enabled.
3. Compare product promise, cart estimate, and shipping/payment totals. Record the first point where a fee, threshold or unavailable option surprises a shopper. Check mobile address, pickup selector and validation in approved test evidence.
4. Propose clearer cost and availability copy before changing any carrier configuration. Evaluate checkout completion, canceled orders and total delivery margin.

## Return

Market and basket QA matrix, first broken handoff, one localized copy fix and one negative-path test.

## References

[Shoptet delivery settings](https://podpora.shoptet.cz/dopravy/) • [Shoptet currencies](https://podpora.shoptet.cz/meny/). For shared scope and QA boundaries, see [platform and safety](../../references/platform-and-safety.md).
