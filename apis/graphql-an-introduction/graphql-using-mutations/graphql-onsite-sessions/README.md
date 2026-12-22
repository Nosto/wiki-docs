# GraphQL: Onsite Sessions

{% hint style="success" %}
[Nosto MCP Server Beta](nosto-mcp-server-beta.md) is now available to help out with documentation and implementation of GraphQL onsite sessions
{% endhint %}

## Creating a session

When a new user comes to the app, you can use this method to get a new session. It will return you a customer-id that can save on the device and use for future requests. This would be ideal.

```graphql
mutation {
  newSession(referer: "https://google.com?q=shoes")
}
```

## Updating a session

During a user session two things will happen that are likely not tied to viewing a page. Use the following mutations to keep the user session up to date.

* If you use `by: BY_CID`, pass a Nosto session ID (see above). 
* If you use `by: BY_REF`, pass an external [customer-reference](./../../../../implementing-nosto/implement-on-your-website/manual-implementation/adding-the-customer-information.md)

Every `updateSession` request requires `params.event` with a `type` and `target` for the current page, even when `skipEvents` is `true`.

Set `skipEvents: true` when updating the cart or customer on a page you have already tracked. Nosto applies the session update and records any items added to the cart without counting another page view. If the request selects `placements`, the event still supplies the page context.

Send the shopper's full current cart in `params.cart` whenever it contains items, even with `skipEvents: true`. Each `updateSession` call replaces the cart in the Nosto session. Omitting `cart` sets it to empty.

Use `params.customer` to update customer information. You can explore the full mutation in the [GraphQL playground](./../../graphql-the-playground.md).

```graphql
mutation {
  updateSession(
    by: ...,
    id: "...",
    params: {
      cart: { ... },
      customer: { ... },
      event: { ... },
      skipEvents: ...
    }
  ) {
    id
    cart: { ... }
    customer: { ... }
    events: { ... }
    pages: { ... }
    segments: { ... }
  }
}
```

To fetch campaigns as part of this mutation, see [Requesting campaigns by placement](#requesting-campaigns-by-placement).

### Set the cart

The cart content *must* be updated whenever the cart contents change. The cart contents are the 1:1 representation of the user's cart.

```graphql
mutation {
  updateSession(by: BY_CID, id: "5b1a481060b221115c4a251e",
    params: {
      cart: {
        items: [
          {
            productId: "100",
            skuId: "100-1",
            name: "#100",
            unitPrice: 199,
            priceCurrencyCode: "EUR",
            quantity: 1
          },
          {
            productId: "200",
            skuId: "200-1",
            name: "#200",
            unitPrice: 299,
            priceCurrencyCode: "EUR",
            quantity: 2
          }
        ]
      },
      skipEvents: true,
      event: {
        type: VIEWED_PRODUCT
        target: "11923861519"
      }
    }
  ) {
    id
  }
}
```

### Set the customer

When a customer logs in, you can update the existing customer with the their data and potentially an external [customer-reference](./../../../../implementing-nosto/implement-on-your-website/manual-implementation/adding-the-customer-information.md). This would merge the online and mobile sessions. If not needed, you can omit this.

This example assumes the cart is empty. If it contains items, send the full cart alongside `customer`.

```graphql
mutation {
  updateSession(by: BY_CID, id: "5b1a481060b221115c4a251e",
    params: {
      customer: {
        firstName: "Mridang"
        lastName: "Agarwalla"
        email: "mridang@nosto.com"
        customerReference: "b369f1235cf4f08153c560.82515936"
        marketingPermission: false
        doNotTrack: false
      }
      skipEvents: true,
      event: {
        type: VIEWED_PAGE
        target: "https://example.com/account"
      }
    }
  ) {
    id
  }
}
```


## Requesting campaigns by placement

A [placement](../../../../implementing-nosto/implement-on-your-website/manual-implementation/defining-nosto-placements.md) is a location on a page where Nosto can show a campaign. Use `updateSession.placements` to request Product Recommendations, Onsite Content Personalization, and Visual UGC for the current page. Nosto selects the campaigns using the segment rules, schedules, and A/B tests configured in the Nosto admin.

### Requesting placements

Select `placements(ids, params)` under the `updateSession` mutation. Please note that `placements` should not be selected together with `pages` or `recos` fields.

Pass the div IDs of the placements on the current page in `ids`. The optional `params` argument controls rendering options such as `imageVersion` for recommendation images or `variantId` for [customer group pricing and multi currency](#customer-group-pricing-and-multi-currency).

The event in `updateSession.params.event` supplies the page context.

| Page | Event | Event target |
| --- | --- | --- |
| Product page | `VIEWED_PRODUCT` | Product ID |
| Category page | `VIEWED_CATEGORY` | Fully qualified category path, such as `/Women/Dresses` |
| Search page | `SEARCHED_FOR` | Search term |
| Order confirmation page | `PLACED_ORDER` | Order number |
| Front page, cart page, or other page | `VIEWED_PAGE` | Fully qualified page URL |

When refreshing placements on the same page, send the same page event with `skipEvents: true` in `updateSession.params`. In this case Nosto uses the event for page context without recording it again.

When fetching `placements`, keep the customer ID stable, either by reusing the Nosto session ID with `BY_CID`, or by using your own customer reference with `BY_REF`. Don't cache placement responses across customers.

The placement and click attribution examples below assume the shopper's cart is empty. If it contains items, send the [full current cart](#set-the-cart) in `updateSession.params.cart`.

#### On the product page

This example requests Recommendations and Visual UGC widget for two placements on a product page. Replace the session ID, product ID, and div IDs with your own values.

```graphql
mutation {
  updateSession(
    by: BY_CID
    id: "5b1a481060b221115c4a251e"
    params: {
      event: {
        type: VIEWED_PRODUCT
        target: "11923861519"
      }
    }
  ) {
    placements(ids: ["pdp-top", "pdp-mid"]) {
      divId
      ... on RecommendationPlacementResult {
        resultId
        primary {
          productId
          name
          url
        }
      }
      ... on UgcPlacementResult {
        html
      }
    }
  }
}
```

#### On the front page

Use `VIEWED_PAGE` with your front page URL. This example requests Recommendations and Onsite Content HTML.

```graphql
mutation {
  updateSession(
    by: BY_CID
    id: "5b1a481060b221115c4a251e"
    params: {
      event: {
        type: VIEWED_PAGE
        target: "https://example.com/"
      }
    }
  ) {
    placements(ids: ["home-1", "home-2"]) {
      divId
      ... on RecommendationPlacementResult {
        resultId
        primary {
          productId
          name
          url
        }
      }
      ... on ContentPlacementResult {
        resultId
        html
      }
    }
  }
}
```

### Handling placement results

Match each result to the requested placement by `divId`. Results follow the order of the requested IDs. Nosto omits unknown placements, placements excluded by product filtering, and placements with no campaign to serve.

The same placement can return different result types depending on the customer's segment, the active schedule, or the campaign test variation. Types are distinguished by `__typename` field: include it in your selection and use it to decide how to render the result. It would be a good practice to handle every known type and ignore the unexpected ones.

| Result type (`__typename`) | What to render |
| --- | --- |
| `RecommendationPlacementResult` | Render product cards from the `primary` list. |
| `ContentPlacementResult` | Render the campaign's `html`, or parse `props` for native rendering. |
| `UgcPlacementResult` | Render the Visual UGC widget's `html`. |
| `HiddenPlacementResult` | Render nothing. The placement is intentionally hidden for this customer. |

This example selects campaign fields with inline fragments and requests `__typename` and `divId` for every result.

```graphql
mutation {
  updateSession(
    by: BY_CID
    id: "5b1a481060b221115c4a251e"
    params: {
      event: {
        type: VIEWED_PAGE
        target: "https://example.com/"
      }
    }
  ) {
    placements(
      ids: ["home-1", "home-2", "home-3", "home-4"]
      params: { imageVersion: VERSION_8_400_400 }
    ) {
      __typename
      divId
      ... on RecommendationPlacementResult {
        resultId
        primary {
          productId
          name
          url
        }
      }
      ... on ContentPlacementResult {
        resultId
        html
        props
      }
      ... on UgcPlacementResult {
        widgetId: resultId
        html
      }
    }
  }
}
```

If Nosto hides a placement, the query returns type  `HiddenPlacementResult` and the shared `divId` field. For example, the `placements` array could include this entry for a hidden `home-4` placement.

```json
{
  "__typename": "HiddenPlacementResult",
  "divId": "home-4"
}
```

#### Rendering HTML results

Use an inline fragment on `HtmlPlacement` when you want to render HTML from both Onsite Content and Visual UGC with the same code. Render each result that includes `html` in the element identified by its `divId`.

```graphql
mutation {
  updateSession(
    by: BY_CID
    id: "5b1a481060b221115c4a251e"
    params: {
      event: {
        type: VIEWED_PAGE
        target: "https://example.com/"
      }
    }
  ) {
    placements(ids: ["home-1", "home-2"]) {
      divId
      ... on HtmlPlacement {
        html
      }
    }
  }
}
```

When you insert the returned HTML with `innerHTML`, re-create its `<script>` elements to run them. Ensure that Nosto is loaded if a content template calls Nosto JS API.

Render Visual UGC inside an element whose `id` is the returned `divId`. Visual UGC always requires JavaScript. In a native app, use a web view with JavaScript enabled.

For native rendering of onsite content personalization, `props` contains the campaign template's raw form field values as a JSON string when present. Parse the string and use those values in your own component.

#### Reusing fragments

Define named **fragments** for each result type to reuse field selections across placement requests:

```graphql
mutation FrontPagePlacements {
  updateSession(
    by: BY_CID
    id: "5b1a481060b221115c4a251e"
    params: {
      event: {
        type: VIEWED_PAGE
        target: "https://example.com/"
      }
    }
  ) {
    placements(ids: ["home-1", "home-2", "home-3"]) {
      __typename
      divId
      ...RecommendationFields
      ...ContentFields
      ...UgcFields
    }
  }
}

fragment RecommendationFields on RecommendationPlacementResult {
  resultId
  primary {
    productId
    name
    url
  }
}

fragment ContentFields on ContentPlacementResult {
  resultId
  html
}

fragment UgcFields on UgcPlacementResult {
  html
}
```

All four result types implement `PlacementResult`. `ContentPlacementResult` and `UgcPlacementResult` also implement `HtmlPlacement`. If you use Apollo Client, map each interface to its concrete result types in your cache's `possibleTypes` so Apollo can match those fragments when reading and writing the cache. [Apollo Client fragment documentation](https://www.apollographql.com/docs/react/data/fragments#using-fragments-with-unions-and-interfaces)


### Click attribution

When a customer clicks a product in a campaign, send a `VIEWED_PRODUCT` event for the clicked product in the next `updateSession` mutation. Profide the following campaign reference in `ref` and `refType` arguments:

| Campaign | Event `ref` | Event `refType` |
| --- | --- | --- |
| Product recommendations | The returned `resultId` | `ONSITE_RECOMMENDATIONS` |
| Onsite content personalization | The returned `resultId` | `ONSITE_CAMPAIGNS` |
| Visual UGC | The value of the `<nostoRefParam>` query parameter in the widget's product link | Omit |

For example, to attribute a product view to a recommendation with `resultId` equal to `"pdp-recommendations-variant-b"`:

```graphql
mutation {
  updateSession(
    by: BY_CID
    id: "5b1a481060b221115c4a251e"
    params: {
      event: {
        type: VIEWED_PRODUCT
        target: "9497180547"
        ref: "pdp-recommendations-variant-b"
        refType: ONSITE_RECOMMENDATIONS
      }
    }
  ) {
    id
  }
}
```

## Requesting recommendations by page type

### On the Product Page

In order to use the GraphQL session mutation to fetch recommendations for your product page, the event, in this case, must be `VIEWED_PRODUCT` and you should specify the product-identifier of the current product being viewed.

```graphql
mutation {
  updateSession(by: BY_CID, id: "5b1a481060b221115c4a251e",
    params: {
      event: {
        type: VIEWED_PRODUCT
        target: "11923861519"
        ref: "front-page-slot-1"
      }
    }
  ) {
    pages {
      forProductPage(params: {
        isPreview: false, imageVersion:  VERSION_8_400_400
      }, product: "11923861519") {
        divId
        resultId
        primary {
          productId
        }
      }
    }
  }
}
```

### Tracking Product Variant Views

This optional event that can be sent to signal that a specific product variant (SKU in Nosto terms) is being viewed.

* Typical use case for sending this event would be from product detail page when the user selects a product variant, such as some specific color and/or size.
* The recommendations can then be configured in the Nosto admin UI to update and give preference for products that have similar variants available. For example "Other products also available in the same size", [read more about variant affinities here](https://help.nosto.com/en/articles/6863800-variant-settings-for-recommendations#h_c08c4a5d0f).
  
Product variant views are added with `targetFragment=skuId` in the `event` the `updateSession.params`.

Example for a product page after the SKU ID "589053" was selected by a user:

```graphql
mutation {
  updateSession(by: BY_CID, id: "5b1a481060b221115c4a251e",
    params: {
      event: {
        type: VIEWED_PRODUCT
        target: "11923861519",
        targetFragment: "589053",
        ref: "front-page-slot-1"
      }
    }
  ) {
    pages {
      forProductPage(params: {
        isPreview: false, imageVersion:  VERSION_8_400_400
      }, product: "11923861519") {
        divId
        resultId
        primary {
          productId
        }
      }
    }
  }
}
```

### On the Category Page

In order to use the GraphQL session mutation to fetch recommendations for your category page, the event, in this case, must be `VIEWED_CATEGORY` and you should specify a fully qualified category path of the current category. For example, if you have a category called "Dresses" under the category "Women", the FQCN would be "/Women/Dresses".

```graphql
mutation {
  updateSession(by: BY_CID, id: "5b1a481060b221115c4a251e",
    params: {
      event: {
        type: VIEWED_CATEGORY
        target: "/Shorts"
      }
    }
  ) {
    pages {
      forCategoryPage(params: {
        isPreview: false, imageVersion:  VERSION_8_400_400
      }, category: "Shorts") {
        divId
        resultId
        primary {
          productId
        }
      }
    }
  }
}
```

### On the Search Page

In order to use the GraphQL session mutation to fetch recommendations for your search page, the event, in this case, must be `SEARCHED_FOR` and you should specify the search term of the query.

```graphql
mutation {
  updateSession(by: BY_CID, id: "5b1a481060b221115c4a251e",
    params: {
      event: {
        type: SEARCHED_FOR
        target: "black shoes"
      }
    }
  ) {
    pages {
      forSearchPage(params: {
        isPreview: false, imageVersion:  VERSION_8_400_400
      }, term: "black shoes") {
        divId
        resultId
        primary {
          productId
        }
      }
    }
  }
}
```

### On the Cart Page

In order to use the GraphQL session mutation to fetch recommendations for your cart or checkout page, the event, in this case, must be `VIEWED_PAGE` and you should specify a fully qualified URL of the page as the target.

```graphql
mutation {
  updateSession(by: BY_CID, id: "5b1a481060b221115c4a251e",
    params: {
      event: {
        type: VIEWED_PAGE
        target: "https://example.com/cart"
      }
    }
  ) {
    pages {
      forCartPage(params: {
        isPreview: false, imageVersion:  VERSION_8_400_400
      }, value: 100) {
        divId
        resultId
        primary {
          productId
        }
      }
    }
  }
}
```

### On the Front Page

In order to use the GraphQL session mutation to fetch recommendations for your home or front page, the event, in this case, must be `VIEWED_PAGE` and you should specify a fully qualified URL of the page as the target

```graphql
mutation {
  updateSession(by: BY_CID, id: "5b1a481060b221115c4a251e",
    params: {
      event: {
        type: VIEWED_PAGE
        target: "https://example.com"
      }
    }
  ) {
    pages {
      forFrontPage(params: {
        isPreview: false, imageVersion:  VERSION_8_400_400
      }) {
        divId
        resultId
        primary {
          productId
        }
      }
    }
  }
}
```

### On additional page types

Please review the `PageRequestEntity` in the [GraphQL Playground](../../graphql-the-playground.md) to ensure all page types are tracking the user behavior.

You can apply the same concept as in the examples above with e.g. `forNotFoundPage()` and `forOtherPage()`.


### Attribution of Recommendation Results

Recommendation results can be attributed to events by setting a session event's `ref` to the recommendation result's `resultId`.

Here is an example of some recommendations for a front page. You can see recommendation result's `resultId` is `"frontpage-nosto-1"`.

```graphql
{
  "data": {
    "updateSession": {
      "pages": {
        "forFrontPage": [
          {
            "resultId": "frontpage-nosto-1",
            "primary": [
              {
                "productId": "9497180547",
                "name": "Cool Kicks",
                "url": "https://example.com/products/cool-kicks"
              },
              {
                "productId": "9497180163",
                "name": "Awesome Sneakers",
                "url": "https://example.com/products/awesome-sneakers"
              },
              {
                "productId": "4676165861430",
                "name": "Free gift",
                "url": "https://example.com/products/free-gift"
              },
              {
                "productId": "2188051218486",
                "name": "Furry Dice",
                "url": "https://example.com/products/furry-dice"
              },
              {
                "productId": "9497180611",
                "name": "Gnarly Shoes",
                "url": "https://example.com/products/gnarly-shoes-1"
              }
            ]
          }
        ]
      }
    }
  }
}
```

If a customer selects to view the Cool Kicks product, you can generate the following request. Note that the event's `ref` is set to `"frontpage-nosto-1"`.

```graphql
mutation {
  updateSession(by: BY_CID, id: "5b1a481060b221115c4a251e",
    params: {
      event: {
        type: VIEWED_PRODUCT
        target: "9497180547"
        ref: "frontpage-nosto-1"
      }
    }
  ) {
    pages {
      forProductPage(params: {
        isPreview: false, imageVersion:  VERSION_8_400_400
      }, product: "9497180547") {
        divId
        resultId
        primary {
          productId
        }
      }
    }
  }
}
```

## Customer Group Pricing and Multi Currency

If your site uses Nosto variants for [customer group pricing](../../../../implementing-nosto/implement-on-your-website/advanced-implementation/adding-support-for-customer-group-pricing.md) or [multi currency](../../../../implementing-nosto/implement-on-your-website/advanced-implementation/adding-support-for-multi-currency.md), pass the storefront's `variantId` (e.g. `USD`, `EUR` or `GENERAL`, `GUEST`, `WHOLESALE`) to retrieve the corresponding product prices, currency, and availability.

### Using placements

Set `variantId` in `placements.params` and pass your placement div ID in `ids`.

```graphql
mutation {
  updateSession(by: BY_CID, id: "5b1a481060b221115c4a251e",
    params: {
      event: {
        type: VIEWED_PRODUCT
        target: "11923861519"
      }
    }
  ) {
    placements(ids: ["pdp-top"], params: { variantId: "WHOLESALE" }) {
      divId
      ... on RecommendationPlacementResult {
        resultId
        primary {
          productId
          price
          currencyCode
          availability
        }
      }
    }
  }
}
```

### Using pages

Set `variantId` in `params` on the page-specific field, such as `pages.forProductPage`. Pass your recommendation slot ID in `slotIds`.

```graphql
mutation {
  updateSession(by: BY_CID, id: "5b1a481060b221115c4a251e",
    params: {
      event: {
        type: VIEWED_PRODUCT
        target: "11923861519"
        ref: "front-page-slot-1"
      }
    }
  ) {
    pages {
      forProductPage(params: {
        isPreview: false,
        imageVersion:  VERSION_8_400_400,
        variantId: "WHOLESALE"
      }, product: "11923861519") {
        divId
        resultId
        primary {
          productId
        }
      }
    }
  }
}
```

## GraphQL from mobile applications

When making GraphQL queries from mobile applications, it's essential to define the user agent string in your HTTP headers. Ideally, the user agent should represent the mobile environment, including details such as the platform, device type, and application version. Avoid using terms like "bot" in the user agent string, as this might lead to unintended behavior or rejection of the query/session. Sending an empty user agent will also lead to be catch by the bot detection mechanism.
