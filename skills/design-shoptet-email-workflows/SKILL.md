---
name: design-shoptet-email-workflows
description: Design Shoptet welcome, abandoned-cart, post-purchase or win-back email drafts with trigger and consent verification.
---

# Lifecycle email and cart recovery

## Workflow

1. Inventory native Shoptet automatic emails, the abandoned-cart flow where available, and any external sender. Pick a single owner per trigger before proposing a second system. Keep order notices separate from marketing.
2. Trace a hypothetical event from store/locale to recipient eligibility, delay, template, destination and stop condition. Suppress recovery after purchase; honor unsubscribes and avoid duplicates across systems. Never assume native cart or order events are available in an external app merely because it can capture signups.
3. Draft localized subject, preheader and body. Verify product links and prices in the matching currency and language. Keep missing variables explicit instead of inventing product data.
4. Define QA with eligible abandonment, purchase during delay, unsubscribed address and disabled event. Do not send live email; recommend a test plan for merchant approval.

## Return

One trigger-owner diagram, draft message and four qualification/stop tests.

## References

[Shoptet abandoned cart](https://podpora.shoptet.cz/opusteny-kosik/) • [Shoptet automatic emails](https://podpora.shoptet.cz/sablony-e-mailu/) • [Shoptet storefront languages](https://podpora.shoptet.cz/cizi-jazyky/) • [Poptin in Shoptet Add-ons](https://doplnky.shoptet.cz/poptin). For shared scope and QA boundaries, see [platform and safety](../../references/platform-and-safety.md).
