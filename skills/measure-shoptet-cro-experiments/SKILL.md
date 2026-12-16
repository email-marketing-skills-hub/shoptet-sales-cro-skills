---
name: measure-shoptet-cro-experiments
description: Design Shoptet conversion measurement or reconcile store orders, GA4 purchase events, consent and campaign attribution.
---

# Conversion measurement and experiments

## Workflow

1. Define the decision first. Use equivalent date ranges, currencies, storefronts, devices and order states. Separate actual Shoptet order counts from analytics attribution and consent-driven coverage.
2. Reconcile aggregate orders and metrics using redacted data; verify transaction IDs on synthetic or already approved evidence. Check missing and duplicate purchase events, refunds, and currency. Do not treat add-to-cart, a coupon redemption or popup submissions as completed orders.
3. Pick a denominator and one primary metric before the change: for example valid orders per eligible sessions or contribution per 1,000 visits. Add a guardrail for average margin, cancellation, or a worse localized experience.
4. For low-volume shops, prefer a matched time window with a small, reversible change and disclose seasonality and marketing confounds; don't claim lift without adequate evidence.

## Return

Metric dictionary, reconciliation table, stop rule and a concrete criterion for ship, revert or inconclusive.

## References

[Shoptet Google Analytics setup](https://podpora.shoptet.cz/nastaveni-google-analytics/) • [Shoptet currencies](https://podpora.shoptet.cz/meny/). For shared scope and QA boundaries, see [platform and safety](../../references/platform-and-safety.md).
