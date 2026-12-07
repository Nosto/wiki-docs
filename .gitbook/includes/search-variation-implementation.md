---
title: search-variation-implementation
---

The search/category merchandising (universal) API supports specifying the variation ID in requests using the `variationId` property (if using customer group pricing) _or_ `currency` property (if using multi currency/exchange rates) of the [products object](https://search.nosto.com/v1/graphql?ref=InputSearchProducts).

If specified, the selected variation's specific properties automatically replace the corresponding values in the top-level product. All features (e.g., merchandising rules, facets, filters, sorting) work with the selected variation's values automatically when the variation ID is provided.

For Nosto code editor integrations, please refer to a [simplified version of this process](../../implementing-nosto/implement-search/implement-search-using-code-editor/implementing-search-page.md#multi-currency).
