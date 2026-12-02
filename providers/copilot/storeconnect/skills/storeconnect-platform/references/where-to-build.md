# Where to build: common requests

Look up the outcome the user asked for, not the tool you have. Each row names the mechanism StoreConnect already ships. "Ask" means two mechanisms fit: describe both in plain words, recommend one, and wait.

Object and field names below are for orientation. Load `storeconnect-salesforce-data` for exact API names, required fields, and store scoping before writing any record.

Every record in the first two tables is a direct, live write with no draft or preview. Follow the write rules in `storeconnect-salesforce-data`: confirm the org and environment, show the record and field diff, get approval, record the previous values, and verify.

## Prices and offers (Salesforce records)

| The user wants | Build it as | Watch for |
|---|---|---|
| A sale price shown on product pages, for set dates | Discount records (`s_c__Discount__c`) with a percent or amount and start and end dates. No theme change, automation, or store variable. Never imitate a sale by changing the price book entry's price. | Required fields, scope, traps, and the write steps are in `storeconnect-salesforce-data/references/commerce-objects.md`, Discounts. |
| Some products never discounted, such as gift cards | `s_c__Exclude_From_Price_Reductions__c` on the product includes `discounts` | A price book entry can override the product's value. |
| Members or one account see a lower price | One discount scoped to the membership or account; a membership price book is the alternative | The customer must be signed in on the web, or added to the cart at the POS. A membership price book has no fallback to the store's book, so members see no price for any product missing from it. |
| An automatic discount when the cart meets a condition, such as spend over an amount | A Promotions v2 promotion with no coupon code, a condition, and a reward | Check which engine the store runs first; see `storeconnect-salesforce-data/references/commerce-objects.md`, Promotions. |
| A promo code | A promotion in the engine the store runs (check `promotions.version`) | Never create records in both engines. |
| Free shipping over an amount | **Ask.** A shipping rate with a price range starting at the amount and a cost of zero, or a Promotions v2 shipping reward | The shipping rate is simpler and works on any engine. The free rate must share the paid rate's zone and shipping method. |

## Catalog and access (Salesforce records)

| The user wants | Build it as | Watch for |
|---|---|---|
| A label such as "New" on product cards | A tag (`s_c__Tag__c`) linked to the products (`s_c__Product_Tag__c`). The base product card already prints tags. | No custom field or template change is needed. |
| A product sold only in the shop, or only online | `s_c__Excluded_Channels__c` on the product (`web` or `pos`) | Set it on every variant, not only the master. Do not hide it with CSS or remove it from categories. |
| A page only some customers may see | A membership on the page (`s_c__Membership_Page__c`); **Require Login** for any signed-in customer | No controller or Liquid gate. The restriction protects the page's own address only: keep restricted content out of the title, and never render another page's body from a shared template. |
| Send an old URL to a new one | A route mapping (`s_c__Route_Mapping__c`) | It fires only once the old URL no longer resolves. No JavaScript redirect or controller. |

## Data on the storefront

| The user wants | Build it as | Watch for |
|---|---|---|
| Show a custom Salesforce field on a page | One Custom Data Mapping for that field, then a template that reads it | A mapping re-syncs the object; see `storeconnect-salesforce-data/references/custom-data-mappings.md`. |
| Show records from a custom object | Custom Data Mappings for its fields, two record-triggered Flows calling **StoreConnect: Sync Record Changes** (one for creates and updates, one for deletes), a one-time backfill of existing records, then a page that queries them | Custom objects do not sync without the Flows, and records that existed before them do not arrive until backfilled. See [sync custom objects using flows](https://support.storeconnect.com/article/sync-custom-objects-using-flows). |
| A note or gift message at checkout | **Ask.** The base checkout already has an order notes field; relabel it with a translation. A new custom field is the alternative. | A custom field needs mappings; see `storeconnect-salesforce-data/references/custom-data-mappings.md`. |
| A cached list that updates when its records change | **Ask** how fresh it must be. A shorter cache expiry, or a store variable in the cache name that changes when the records change | Never re-query the records on every page load to build the cache key. See `storeconnect-debug-performance`. |
| A change made in Salesforce is not showing yet | Not a build. Synchronization is asynchronous; wait, then follow [changes not showing on the website](https://support.storeconnect.com/article/changes-not-showing-on-website). | Never edit the storefront copy, re-save, or recreate the record to force it. |

## Look and content (the website)

These stay in the website. Do not ask layer questions for them.

| The user wants | Build it as | Watch for |
|---|---|---|
| Brand colors for one store | The store's custom styles | Not template overrides. |
| CSS that moves with the theme to every store using it | The `theme-supplement.css` theme asset | Store custom styles stay with one store. |
| Restyle or hide an element (sizes, weights, a header item) | A theme variable if the base template reads one, otherwise CSS. A template override only if neither does it. | Never invent a store variable. CSS hides visually only and is never access control. |
| A banner or promotional message on a page | A content block on that page | Not hardcoded template text, and not the raw HTML block for layout or styling. |
