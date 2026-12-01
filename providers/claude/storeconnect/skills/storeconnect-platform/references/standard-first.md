# Find the standard feature before you build

Most requests a store owner makes are already a StoreConnect feature, configured with records. You cannot read the platform's source code, so a feature you have not looked up is easy to rebuild by accident in Liquid, JavaScript, or Apex. A rebuilt feature works on the day, then drifts from the product on every release and leaves the store with code its staff cannot change.

Do the research before you design anything, and before you read the store's templates for ideas.

## Finding it: details

The steps are in "Find the standard feature first" in [../SKILL.md](../SKILL.md). Beyond them:

- **Restate the need as an outcome** before searching. "Show shoppers a reduced price", not "add a snippet that compares prices". Vendors name features unexpectedly, so search for more than one word.
- **Read the closest article that seems not to fit.** "I think StoreConnect cannot do that" is not a finding.
- **The public mirror** at `github.com/GetStoreConnect/base-theme` can be older than the store; prefer the store's own template read.
- **Replacing a family of base templates** (for example the search filters, which already include a price range) is a decision to put to the operator, with its cost: everything the base provided must be rebuilt and maintained.
- **Before assuming a Salesforce field is missing,** describe the object through a connected Salesforce data tool, or read its object reference on the support site.
- **Still unclear?** Ask the operator or StoreConnect support. Do not fill the gap with a guess written as code.

## What counts as custom

Every custom piece is maintenance the store takes on. The test: **could a non-developer understand it and change it?**

| Class | What it looks like |
|---|---|
| Standard | A feature configured with records (products, variants, bundles, traits, categories, content blocks, menus, discounts, promotions, forms, translations, route mappings, store variables). CSS and light Liquid for layout and wording. JavaScript that only turns a click into the same standard choice. |
| Custom storefront | Liquid or JavaScript that re-derives a price, availability, or eligibility, or builds a filtered or counted list, instead of reading what records and Drops already give. Reshaping what a standard feature returned. A patch on a standard control (a dropdown reset, hidden, or rewritten). Ordinary `{% if %}` for layout and wording is standard. |
| Salesforce | The business process after the order, lead, or case lands: Flows, standard objects, reports. Declarative before Apex. Apex for a real integration is legitimate; Apex that exists only to correct what the storefront shows is a sign a standard feature or a different data shape was missed. |

## Weigh the options

Start from the standard route. Choose custom only where standard fails the customer, and build it only after the operator agrees to the reason. Compare the options on:

- **Customer outcome.** The customer can find and decide without noise. An option that leads to no results is noise. A slow page is a bad outcome; for any Liquid change, ask the operator to compare page timing in the store's Console before and after.
- **Maintenance.** Zero-touch (reads live data, survives new products unchanged), record-touch (staff do a step each time), or developer-touch (a code release to change it). Only a large benefit justifies developer-touch; among custom options, pick the lowest.
- **Generic.** Key the logic off records, fields, and traits, never product names, record IDs, or fixed lists. If a new brand or product line would need an update, say so.

## Tripwires: stop and tell the operator

If you notice yourself doing one of these, stop and say: "This is turning into a custom version of <feature>. The standard route is <X> (article <name>). I should check that before building."

- Writing Liquid, JavaScript, a Flow, or Apex to calculate, filter, hide, count, sort, or choose something that traits, variants, categories, tags, discounts, or a built-in filter might already do.
- Writing a price, discount, wording, brand, color, record ID, or business rule into a template or script that staff will want to change.
- A new custom field, object, or Flow for something the platform already tracks (stock, price, visibility, redirect, voucher, quote, booking).
- A query or a loop over records to produce what a drop, a search option, or a base template already gives.
- Overriding a base template to change one thing a record, content block, translation, or CSS could change.
- Re-implementing forms, redirects, stock display, offers, bundles, menus, SEO tags, the sitemap, cookie consent, or Search Keywords.
- Matching products by name or code pattern, such as `{% if product.name contains ... %}`.
- Typing the same text onto a second product or variant.
- You have read several templates and no support articles.
- The solution only performs because a cache hides its cost.

## Write content once

- **Shared product text lives on the master.** A variant shows the master's Features, Specifications, Warranty, Support, Downloads, or Summary only when its own section renders empty. Never copy the master's text onto variants; a variant carries only what differs (color, size, price).
- **Text shared across a range is a content block** attached to each master product (`s_c__Content_Blocks_Products__c`), edited once. Set `s_c__Usage_Type__c` explicitly (`features`, `specifications`, `downloads`, `support`, or `warranty`): it defaults to `featured`, store tools may leave it blank, and either way the block never shows in that section. New products carry Liquid in those fields (`render_*_content_blocks`, and `show_traits` in Specifications) that renders the attached blocks and traits; keep it. Prose for that section goes in the same field, beside the Liquid.
- **Do not attach the block to a variant whose section should fall back to the master.** Anything attached to the variant makes its section render, so it stops showing the master's text. Attach to a variant only when that variant needs its own section, and then give it everything the section needs. Check a variant page in preview.
- **A fact shoppers filter or compare on is a trait value**, not a sentence. The trait type's settings control whether it shows on the product page and as a filter.
- **Reuse a block template before creating one.** Create a new block record on an existing template. A new template is justified only when no existing one gives the layout; keep every word, image, and link in the block's fields.
- **Style the pattern, not the page.** Reuse existing classes and theme tokens; put shared CSS in the shared channel, not in one block.

## Shared files reach every page

A template, snippet, CSS file, theme variable, or trait type setting serves every page that uses it. A change built correctly for one product range still lands on all of them. Before changing one:

1. List every template, block, page, and product range that renders it.
2. Check at least one unrelated page before and after at desktop and mobile widths.
3. If another range changes, stop and warn the operator, with alternatives:
   - Scope it with a record: a category, trait, field, or store variable that turns the new behavior on, so staff control the scope.
   - Add a new block template or modifier class, and leave the shared one alone.
   - Make it the new standard for the whole store, with each range checked.
   - Defer it.

Gate new behavior so the default output stays exactly what it was before.

## Before you build, state

- **Need:** the outcome in business terms.
- **Read:** the articles and base templates checked, and why each fits or does not.
- **Recommendation:** the standard route and the records to create or change.
- **Gap:** what standard cannot do, quoted from an article or shown on a test store.
- **Fork:** if two standard routes fit, each one with what it costs to maintain, your recommendation, and a question to the operator.
- **Shared impact:** files or settings touched and who else sees a change.
- **Maintenance and class:** zero-touch, record-touch, or developer-touch; standard or custom.

Then wait. Plain standard configuration skips the design discussion, not the write approval.
