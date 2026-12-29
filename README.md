# GrowthWinger Profit-Based Conversion Value

A free, open-source **Google Tag Manager Web variable** for ecommerce teams. Estimate expected net revenue or contribution before ad spend, taking VAT, product costs, full and partial returns, recovered inventory and variable order costs into account.

[English documentation](https://growthwinger.com/en/tools/gtm-profit-based-conversion-value/) · [Instrukcja po polsku](https://growthwinger.com/narzedzia/gtm-profit-based-conversion-value/) · [GrowthWinger](https://growthwinger.com/)

## Import and test

1. Download [template.tpl](template.tpl).
2. In an isolated GTM Web container, open **Templates → Variable Templates → New → ⋮ → Import** and select the file.
3. Inspect the fields, code and permissions. Run **Tests → Run Tests**. This release candidate passed all 120 native GTM editor tests on 29 December 2026.
4. Save the variable template only in the test container. Create a user-defined variable and use the worked example in the documentation. Validate results and currency before wiring it to a downstream conversion tag.

The template does not send data to external services or change conversion actions, inventory, bids or campaigns. Its code executes locally in GTM's sandbox. There is no requested network or storage permission. Do not publish production tags until you have tested your configuration.

## What the value means

The calculation supports expected net revenue or contribution before advertising. Costs can be provided directly or estimated using a pre-return gross margin. Partial returns distinguish the share of orders affected, the share of revenue refunded and the share of product costs returned. For example, an order worth PLN 246 including 23% VAT, with the synthetic assumptions in the guide, yields expected net revenue of PLN 160 and contribution of PLN 40.

Zero is a valid result. Negative contribution remains negative subject to precision, and missing or invalid active inputs return undefined. Use **Validation status** and **Result sign** to distinguish invalid inputs, genuine break-even, and sub-cent results. Keep purchase revenue separate from the modelled conversion value. Browser-side GTM inputs can be inspected by site visitors; do not put personal information or confidential unit economics in them.

## Status and support

The official template export was submitted to the Google Tag Manager Community Template Gallery on 29 December 2026 after 120 native GTM tests passed. It is **awaiting Gallery review**; public listing is not yet confirmed. The repository contains the complete variable template, including sandboxed JavaScript and test scenarios.

Please open an issue for reproducible bugs or feature requests. Include the version and **synthetic** input values, expected and actual output, and where the issue occurred. Do not share production container exports, customer data or confidential financial figures.

GrowthWinger is a brand of Claim Winger sp. z o.o. This independent project is not endorsed by Google.

Licensed under the [Apache License 2.0](LICENSE).
