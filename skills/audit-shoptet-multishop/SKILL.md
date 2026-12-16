---
name: audit-shoptet-multishop
description: Compare Shoptet storefronts and localizations for cross-store routing, content, pricing, consent and analytics errors.
---

# Multishop, language and currency

## Workflow

1. Distinguish a translated shop from separate Multishop storefronts. Ask for the exact URLs, intended domain/language/currency pairs, and add-ons in scope. Public pages establish what is visible, not API permissions or channel routing.
2. Build a matrix for two stores: domain and redirects, language, currency at product/cart, stock, delivery, promo, form consent and event destination. Check a real handoff, not just the homepages. Keep data segregated.
3. For an add-on verified in staging, propose explicit add/update/remove of a second storefront without reinstalling. Check store identity, re-discovery, targeted scripts and consent capture; look for duplicate script loads or stale routing. Treat readiness as unverified without the vendor's confirmation or merchant evidence.
4. Preserve existing storefronts and integrations. Never infer supported country, domain, consent, event sync or a Multishop badge from an add-on listing.

## Return

Store-by-store visibility and routing table, two negative tests and evidence gaps by add-on.

## References

[Shoptet Multishop developer guide](https://developers.shoptet.com/news/api/multishop-and-the-shoptet-api-a-guide-for-add-on-developers/) • [Shoptet storefront languages](https://podpora.shoptet.cz/cizi-jazyky/) • [Shoptet currencies](https://podpora.shoptet.cz/meny/) • [Poptin in Shoptet Add-ons](https://doplnky.shoptet.cz/poptin). For shared scope and QA boundaries, see [platform and safety](../../references/platform-and-safety.md).
