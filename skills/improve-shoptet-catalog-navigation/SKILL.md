---
name: improve-shoptet-catalog-navigation
description: Diagnose Shoptet category, filter, search and mobile navigation friction on shops with a growing catalog.
---

# Categories, search and filters

## Workflow

1. Compare a category linked from the homepage with one search query a shopper actually uses. Evaluate a broad query and a model, size or localized synonym supplied by the merchant.
2. On mobile, test filter discovery, zero-result recovery, reset, sorting, and the path back from product detail. Verify whether URL state restores the chosen filters; don't assert the theme supports this if not observed.
3. Identify catalog-data problems separately from theme layout. For example, duplicate size values may need normalized product parameters, while hidden applied filters may only need clearer UI.
4. Preserve useful deep links and localized labels. Recommend one filter or naming change at a time and use matched entry traffic to assess success.

## Return

One annotated route, two concrete taxonomy or UI fixes, and a zero-result fallback message.

## References

[Shoptet category and product display](https://podpora.shoptet.cz/zobrazeni-kategorii-a-detailu-zbozi/) • [Shoptet variant templates](https://podpora.shoptet.cz/sablony-variant/) • [Shoptet storefront languages](https://podpora.shoptet.cz/cizi-jazyky/). For shared scope and QA boundaries, see [platform and safety](../../references/platform-and-safety.md).
