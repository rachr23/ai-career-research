# Still Coffee — Coffee Shop Case Study

**Rachell Rivera | IS117 | Team project with Derline Cosmeus**

## Problem and audience
Still Coffee is a fictional minimalist café designed for college students who want an affordable drink between classes. Our customer, Alex, is a hypothetical student whose goal is to find a drink costing $6 or less and complete a simulated pickup order.

## Working solution
We built a storefront using HTML, CSS and JavaScript, with a warm espresso-brown and cream visual identity, category filters, visible prices and shopping bag controls. Version A introduces the brand before the menu; Version B prioritizes the menu and ordering experience. A emphasizes brand identity while B may reduce scrolling. The documented team launch decision is still pending.

## My contribution
I developed the original brand-first concept and prototype with AI assistance, established the visual direction, set up the repository and contributed research documentation, including competitor comparisons, personas and brand direction. I also directed improvements to the original checkout, including order review, confirmation and browser-local order history. Derline directed the menu-first Version B and its accessibility and persistence refinements. Her contributions are documented in [pull request #2](https://github.com/rachr23/still-coffee/pull/2).

## Demo task
Open Version A, select Coffee, add a $5 vanilla latte, review the bag, select Review order and Place demo order. The implemented flow displays a confirmation, clears the bag and adds the order to history. Refresh to check whether the order remains available in the same browser. No real payments or personal information are collected.

## Feedback, changes and checks
[Research peer review issue #1](https://github.com/rachr23/still-coffee/issues/1) asks a reviewer to question our assumption that category filters help students find drinks quickly. No response is recorded there yet.

The original Version A checkout was expanded to include quantity controls, an order review dialog, a demo confirmation and persistent order history. Source inspection confirms these features are implemented; this does not establish successful browser testing.

Derline reported that Version B initially had keyboard navigation and bag persistence difficulties. She directed refinements and reported successful local retests, as documented in the [team checks record](https://rachr23.github.io/still-coffee/checks.html). These are teammate checks, not an outside reviewer's results. My independent review of her changes and the outside-classmate A/B test and retry are not yet documented as completed.

## AI assistance and next steps
AI assisted with implementation, research organization and drafting this article. My role included directing the original design and checkout improvements. The next steps are to verify the live checkout and persistence, document the outside reviewer's feedback and retry, confirm the team launch choice and record each member's review results. Browser-local storage is not a server database and may be cleared.

## Try the project and see the code
- [Version A — Brand-first](https://rachr23.github.io/still-coffee/shop/index.html)
- [Version B — Menu-first](https://rachr23.github.io/still-coffee/shop/version-b.html)
- [Shared repository](https://github.com/rachr23/still-coffee)
- [Group plan](https://rachr23.github.io/still-coffee/plan.html)
- [Build and checks](https://rachr23.github.io/still-coffee/checks.html)
