# Muhammad Anas

I build and fix Shopify apps and API integrations. My work focuses on payments, order sync and shipping.

## [Handoff](https://github.com/m-anas-dev/handoff) · Shopify order sync demo

[Watch the demo](https://youtu.be/W1r6UCZqp_E) · [Explore the code](https://github.com/m-anas-dev/handoff/tree/main/app/handoff)

What happens if a warehouse accepts an order but the app never gets a reply?

Handoff retries with the same order reference. The test warehouse recognizes the retry and keeps just one order. [See the test that checks this](https://github.com/m-anas-dev/handoff/blob/660e5f971be9a1737b700f1e7f4b5c2572a75a6c/tests/handoff.test.ts#L118-L129).

Inside Shopify Admin, you can correct an incomplete address in Handoff and resend the order to the warehouse. The original Shopify order stays unchanged. Handoff also checks Shopify every 15 minutes for orders it may have missed.

## Production work

- **Shopify payments.** On a team building a deposit payment app, I wrote most of the code for handling declined cards and order edits, including retries and invoices for the remaining balance.
- **Laravel and Vue.js.** I built and deployed a shipping analytics system that imports 100+ shipped orders a day from a warehouse API, adds carrier data from ShipStation and flags unusual shipping costs.

The production code stays in private repositories.

[Discuss a Shopify or Laravel project on Upwork](https://www.upwork.com/freelancers/~0151fbcccc3b36bc8e)
