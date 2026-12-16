---
name: improve-shoptet-feed-landing-pages
description: Diagnose traffic from shopping feeds or ads that lands on a mismatched Shoptet product, variant, locale or price.
---

# Shopping feeds and landing pages

## Workflow

1. Start with an approved campaign/feed excerpt and its actual landing URL, not a guessed feed URL. Use one representative product and one problematic variant.
2. Compare the listing promise against the live landing page: offer, selected variant, stock, displayed currency and gross price, shipping and destination locale. If the feed exports product-level rather than variant-level detail, verify the downstream mapping before recommending changes.
3. Separate storefront errors from export, approval or refresh delays. Pinpoint the first mismatch and its controlling surface. Preserve canonical URLs unless a broader SEO fix was requested.
4. Recommend one mapping or landing-page fix, with a check after the next feed refresh. Use qualified landing visits, orders and price-related rejects, not impression growth alone.

## Return

Feed-to-page comparison, one narrow fix, and a matching-variant verification check.

## References

[Shoptet Google Shopping setup](https://podpora.shoptet.cz/google-nakupy/) • [Shoptet variant templates](https://podpora.shoptet.cz/sablony-variant/) • [Shoptet currencies](https://podpora.shoptet.cz/meny/). For shared scope and QA boundaries, see [platform and safety](../../references/platform-and-safety.md).
