# UNFORM — T-shirt Store Case Study

**Rachell Rivera | IS117 | Individual project**

## Problem and audience
UNFORM is a fictional streetwear brand selling one plain white oversized, boxy-fit T-shirt. Its intended customer is a young adult who appreciates experimental fashion and versatile basics. The goal is to help that shopper understand the product, select a size and quantity, and complete a simulated purchase.

## Research and design
I compared YoungLA, Jaded London and Uniqlo in my [competitive research](https://github.com/rachr23/is117-brand-studio/blob/main/RESEARCH.md). YoungLA inspired the oversized fit and strong brand identity, Jaded London inspired the experimental visual direction, and Uniqlo inspired the simplicity of the product presentation. I chose a postmodernist, Outlaw-inspired identity with dark backgrounds, bold typography and a minimal product offering: Different by Design.

## Working solution and version choice
Version A uses a bag-first checkout, while Version B takes the shopper directly to checkout. Both use the same product, sample $28 price, size and quantity controls, and order review. My Improve record favors Version B because a single-product store benefits from fewer checkout steps. This rationale is not a measured peer preference; the final choice still needs confirmation.

## Demo and checks
Select size M and quantity 2, verify the $56.00 total, enter fictional checkout details and place a demo order. Record the confirmation reference and total, reload in the same browser, and find the same order in history.

During the Build stage I reported successful browser checks for size selection, quantity validation, the $56 total, demo checkout and order history after reload in both versions. Automated GitHub checks passed before merge. Exact order references were not transcribed and invalid-email testing was not separately confirmed. See the [Build record](https://github.com/rachr23/is117-brand-studio/blob/main/BUILD.md).

## Peer feedback and improvements
[Peer feedback issue #5](https://github.com/rachr23/is117-brand-studio/issues/5) suggested showing how to style the shirt. I accepted this suggestion to help customers visualize the product; both versions include a wide-leg jeans styling suggestion. [Issue #4](https://github.com/rachr23/is117-brand-studio/issues/4) identifies a storefront link to verify.

[Peer testing issue #8](https://github.com/rachr23/is117-brand-studio/issues/8) requests an uncoached checkout and order-retrieval comparison. The Improve record does not yet contain a documented shopper hesitation, new checkout fix or same-reviewer retry. The styling change is earlier feedback, not evidence of a completed checkout retest.

## My contribution and AI assistance
I selected the product, audience, brand direction and checkout comparison, researched competitors and reported browser testing. AI assisted with implementing the checkout, reviewing feedback, organizing documentation and drafting this case study. The storefront is a classroom prototype; no real payment is processed. Order history uses browser localStorage, not the planned server-side SQLite database.

## Result and next steps
The project provides two working demo checkout approaches and a clear brand identity. I learned how product research and checkout design influence the shopping experience. Next, I would complete the outside shopper test and retry, record actual order references, and verify phone and keyboard navigation.

## Try the project and see the code
- [Version A — Bag-first](https://rachr23.github.io/is117-brand-studio/build-a.html)
- [Version B — Direct checkout](https://rachr23.github.io/is117-brand-studio/build-b.html)
- [Source code](https://github.com/rachr23/is117-brand-studio)
- [Improve record](https://github.com/rachr23/is117-brand-studio/blob/main/IMPROVE.md)
- [Implementation PR #9](https://github.com/rachr23/is117-brand-studio/pull/9)
