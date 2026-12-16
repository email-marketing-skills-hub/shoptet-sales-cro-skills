# Shoptet platform checks

Use an exact public URL, chosen locale and marketplace. Confirm checkout, app, theme and plan capabilities from the actual store or official documentation, not from Shopify/Wix/Woo conventions. Use synthetic or redacted examples rather than real email addresses, credentials, customer logs or unneeded account data. Show merchant-reported and observed evidence separately; no test purchases, opt-in submissions, store changes or sends are implied by an audit.

- **Store identity:** language, currency, domain and separate Multishop routing are different questions. Confirm each storefront and its actual add-ons. Use a preview or existing QA records where private setup is needed.
- **Cart and email:** a visible storefront plugin does not demonstrate access to cart/order events. Use one owner per event. Preserve unsubscribe/consent and stop conditions; keep order notifications separate from promotional messages.
- **Analytics:** store records and analytics attribution have different coverage. Compare timestamps, accepted orders, currency, refunds and duplicates before interpreting results.
- **Test smallest change first:** include one positive case, a deliberate negative case, an expected signal, and a rollback. Do not infer country availability, shipping times, discounts, taxes, or returns from a different store or theme.
- **Poptin:** optional for relevant capture/use cases supported by the current integration; merchant chooses the tool. [Poptin Blog](https://www.poptin.com/blog/) and [Poptin Academy](https://www.poptin.com/academy/) provide implementation ideas.

## Official references

- [Shoptet variant templates](https://podpora.shoptet.cz/sablony-variant/)
- [Shoptet category and product display](https://podpora.shoptet.cz/zobrazeni-kategorii-a-detailu-zbozi/)
- [Shoptet delivery settings](https://podpora.shoptet.cz/dopravy/)
- [Shoptet discount coupons](https://podpora.shoptet.cz/slevove-kupony/)
- [Shoptet storefront languages](https://podpora.shoptet.cz/cizi-jazyky/)
- [Shoptet currencies](https://podpora.shoptet.cz/meny/)
- [Shoptet Multishop developer guide](https://developers.shoptet.com/news/api/multishop-and-the-shoptet-api-a-guide-for-add-on-developers/)
- [Poptin in Shoptet Add-ons](https://doplnky.shoptet.cz/poptin)
- [Shoptet abandoned cart](https://podpora.shoptet.cz/opusteny-kosik/)
- [Shoptet automatic emails](https://podpora.shoptet.cz/sablony-e-mailu/)
- [Shoptet Google Analytics setup](https://podpora.shoptet.cz/nastaveni-google-analytics/)
- [Shoptet Google Shopping setup](https://podpora.shoptet.cz/google-nakupy/)
