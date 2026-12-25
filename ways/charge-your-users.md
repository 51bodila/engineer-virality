# Charge your users

Ten ways to take money directly from the people who use your product. Fees and rules were looked up in December 2026. Open the linked page before you decide, because platforms change their prices.

## Subscription

People pay every month or year to keep access.

- **Good for:** products people open every week, or that cost you money every month to run.
- **Not for:** a tool people need once, such as a single file conversion.
- **What it costs:**
  - Web, you are the seller: Stripe takes [2.9% + $0.30 per US card payment, plus 1.5% for international cards](https://stripe.com/payments/pricing), and [0.7% of subscription volume for Billing](https://stripe.com/billing/pricing). Sales tax and VAT stay your job.
  - Web, a merchant of record handles sales tax: Paddle takes [5% + $0.50 per transaction](https://www.paddle.com/pricing). Polar takes [5% + $0.50 on the free plan](https://polar.sh/resources/pricing), [plus 1.5% for cards from outside the US](https://polar.sh/docs/merchant-of-record/fees).
  - iPhone: Apple keeps [30% in a subscriber's first year and 15% after that](https://developer.apple.com/app-store/subscriptions/), or [15% from the start in the Small Business Program](https://developer.apple.com/app-store/small-business-program/), for developers with up to $1 million in yearly proceeds. You must apply for the program.
  - Android: in the US, UK and EEA, and since September 30, 2026 in Australia and Japan, Google takes [10% on subscriptions, plus a 5% billing fee if you use Google's billing](https://support.google.com/googleplay/android-developer/answer/16954621?hl=en). Other countries follow the timetable on that page.
- **Real example:** Pinboard, a bookmarking site, [moved new users from a one-time signup fee to a yearly price in 2015](https://blog.pinboard.in/2014/12/new_pricing_policy/). People who had already paid kept their old deal.
- **First step today:** choose one monthly and one yearly price, then follow [Stripe's guide to designing a subscription](https://docs.stripe.com/billing/subscriptions/design-an-integration) in test mode.
- **What goes wrong:** cancelling is hard to find. People then dispute the charge with their bank, and Stripe charges [$15 for each dispute](https://stripe.com/pricing). The US regulator also [tells businesses to keep cancellation easy to find and simple](https://www.ftc.gov/business-guidance/blog/2025/09/does-your-business-offer-subscription-services-learn-about-ftcs-settlement-chegg).

**Prompt**

```text
Add a subscription to my product. First read the project and tell me what people come back for every week. Choose one paid plan with a monthly and a yearly price, and explain the choice in three lines. Then build it in test mode: pricing page, checkout, webhook, access check on the server, and a cancel button in the account settings. Check the current fees on the official pages. Test these cases yourself and show the results: new payment, failed renewal, cancellation, and a user who never paid. Finish with a list of what only I can do, such as opening the payment account. Ask me before you spend money, publish, or send anything.
```

## One-time purchase

One price, yours forever. Works for tools, desktop apps and templates.

- **Good for:** things that work without your server: desktop apps, templates, plugins, code kits, files.
- **Not for:** products with a monthly cost per user, such as AI calls or storage.
- **What it costs:**
  - Gumroad takes [10% + $0.50 on direct sales, plus card processing, and 30% when its Discover marketplace brings the buyer](https://gumroad.com/help/article/66-gumroads-fees). It also handles sales tax.
  - Stripe takes [2.9% + $0.30 per US card payment](https://stripe.com/payments/pricing). Its Managed Payments option, which handles tax as merchant of record, [adds 3.5%](https://support.stripe.com/questions/stripe-managed-payments-pricing-and-payment-methods).
  - Do not start on Lemon Squeezy. It is closing, and [active stores must move by March 31, 2027](https://docs.lemonsqueezy.com/migration/faq).
  - iPhone: Apple keeps [30%, or 15% in the Small Business Program](https://developer.apple.com/programs/whats-included/).
- **Real example:** a personal Sublime Text license is [one payment with 3 years of updates](https://www.sublimehq.com/sales_faq). The license never expires, but versions released after those 3 years need a paid upgrade.
- **First step today:** write one sentence that says what the buyer gets and for how long they get updates. Then create a test [payment link in Stripe](https://docs.stripe.com/payments/managed-payments/use-payment-links).
- **What goes wrong:** the seller promises free updates forever. Every new version then costs work and earns nothing from old buyers. Say how long updates are included before the first sale.

**Prompt**

```text
Set up a one-time purchase for my product. Look at the project first and decide what exactly the buyer receives: a download, a license key, or an account with full access. Choose one price, the update period, and a refund rule, and give me one reason for each. Compare Stripe, Gumroad and Paddle using today's official fee pages, show the fee on one sale, and pick one. Build the sales page text, the checkout in test mode, and the delivery after payment. Test a purchase, a refund, and an attempt to download without paying, and show me the results. End with the steps only I can do. Ask me before spending, publishing, or emailing anyone.
```

## Usage-based pricing

The customer pays for what they use: credits, runs, minutes, API calls.

- **Good for:** APIs, AI tools, and anything where one heavy user costs you much more than a light user.
- **Not for:** products where people would use less because they fear the bill, such as notes or chat.
- **What it costs:**
  - Stripe's metered billing is part of Billing, at [0.7% of billing volume](https://stripe.com/billing/pricing) plus [card fees](https://stripe.com/payments/pricing). Stripe describes the setup in its [pay-as-you-go guide](https://docs.stripe.com/billing/subscriptions/usage-based/implementation-guide.md).
  - Polar supports [meters](https://polar.sh/docs/features/usage-based-billing/introduction) and [prepaid credits](https://polar.sh/docs/features/usage-based-billing/credits) under its [normal transaction fee](https://polar.sh/resources/pricing).
  - iPhone: credits bought through in-app purchase [may not expire](https://developer.apple.com/app-store/review/guidelines/).
- **Real example:** ScreenshotOne, a screenshot API, sells [monthly plans with a set number of screenshots](https://screenshotone.com/pricing/). [Failed requests do not use credits](https://screenshotone.com/docs/credits/), and extra usage is [off until the customer turns it on](https://screenshotone.com/docs/charging-extra/).
- **First step today:** calculate what one run costs you in API and server fees. Then create one meter in a test account with [Stripe's guide](https://docs.stripe.com/billing/subscriptions/usage-based/implementation-guide.md).
- **What goes wrong:** there is no spending limit. One bug or one stolen key creates a huge bill, and the customer refuses to pay. Prepaid credits or a hard cap prevent this.

**Prompt**

```text
Add usage-based pricing to my product. Read the code and find the action that costs me money each time. Calculate my cost for one unit from the provider's official price page and show every step. Choose the unit, the price, a free amount, and a hard spending cap. Build it in test mode: usage counter on the server, balance page, warning at 80%, and a stop at the limit. Failed runs must be free. Test double requests, failed runs, and a user who reaches the cap, then compare your counter with the payment provider's number. Finish with what only I can do. Ask me before you spend money or publish anything.
```

## Freemium

The core is free, the part people need most is paid.

- **Good for:** products that cost almost nothing per free user and spread when people share them.
- **Not for:** AI products where every free user costs you money, unless the free amount is small and fixed.
- **What it costs:**
  - There is no platform fee for free users, but you pay for their hosting, AI calls and support.
  - Paid users cost the normal payment fee, for example [Stripe](https://stripe.com/pricing) or [Paddle](https://www.paddle.com/pricing).
  - In mobile apps, RevenueCat manages paid access. It is [free up to $2,500 of tracked revenue a month, then 1%](https://www.revenuecat.com/pricing). The store fee is separate.
- **Real example:** Obsidian is [free for personal and work use](https://obsidian.md/blog/free-for-work/). The company charges for [Sync and Publish](https://obsidian.md/pricing), two services that need its servers.
- **First step today:** list your features in two columns, "needed to see the value" and "needed to use it seriously". The second column is your paid plan. Use [Obsidian's pricing page](https://obsidian.md/pricing) as a model.
- **What goes wrong:** the free plan solves the whole problem, so nobody has a reason to pay. The opposite mistake is a free plan so small that nobody sees the value.

**Prompt**

```text
Design a free plan and a paid plan for my product. Go through the project and list every feature, what it costs me per user, and how often people need it. Decide which features stay free, which are paid, and where the free limit is. Explain the line in plain words. Then build it: a plan check on the server, a clear message when someone reaches the limit, a comparison table, and checkout in test mode. Existing users must not lose their data. Test as a free user, a paid user, and a paid user who cancels, and try to pass the limit by calling the API directly. End with what only I can do. Ask before publishing or spending.
```

## Free trial and paid trial

Full access for a few days, then the plan starts. A paid trial asks for a small payment first.

- **Good for:** products that show their value within days and are hard to explain on a page.
- **Not for:** tools people can finish with during the trial, such as one export or one report.
- **What it costs:**
  - Stripe can start a trial [with or without a card](https://docs.stripe.com/payments/checkout/free-trials). For a paid trial, you can [charge a one-time fee when the trial begins](https://docs.stripe.com/billing/subscriptions/trials/free-trials).
  - Mastercard rules require a notice [3 to 7 days before the trial ends, for trials longer than 7 days](https://support.stripe.com/questions/guidance-for-mastercard-recurring-billing-compliance-updates). Stripe can [send trial reminders for you](https://docs.stripe.com/billing/subscriptions/trials/manage-trial-compliance).
  - Apple offers free trials [from 3 days to 1 year](https://developer.apple.com/help/app-store-connect/manage-subscriptions/set-up-introductory-offers-for-auto-renewable-subscriptions), and each person gets one introductory offer per subscription group.
  - Google Play requires you to explain [when the trial becomes paid, the price, and how to cancel](https://support.google.com/googleplay/android-developer/answer/9900533?hl=en).
- **Real example:** Plausible Analytics gives [30 days without a credit card](https://plausible.io/docs/subscription-plans). Nothing is charged automatically at the end. The dashboard locks until the person subscribes.
- **First step today:** write down the one action that proves your product works, and measure how many days a new user needs to reach it. Then set the trial length with [Stripe's trial guide](https://docs.stripe.com/payments/checkout/free-trials).
- **What goes wrong:** the first charge is a surprise. Show the price, the date and the cancel link before the trial starts, and again before it ends.

**Prompt**

```text
Add a trial to my product. Study the project and find the moment when a new user first gets real value. Choose the trial length, decide whether a card is needed, and say if a small paid trial fits better. Check the current trial rules of my payment provider and app store on their official pages. Build it in test mode: the trial start, a visible end date, a reminder email draft, and the change to paid or locked. The price and cancel link must be visible before signup. Use test dates to check day one, the reminder, the last day, and a cancellation. Finish with what only I can do. Ask me before sending emails or publishing.
```

## Lifetime deal

A higher price once, no monthly fee. Good for the first cash and the first serious users.

- **Good for:** new products with low running costs that need early users and feedback.
- **Not for:** products that pay for AI calls, storage or support for every active user.
- **What it costs:**
  - On your own site you pay only the normal payment fee, for example [Stripe](https://stripe.com/pricing) or [Paddle](https://www.paddle.com/pricing).
  - AppSumo has [no listing fee](https://sell.appsumo.com/p/promotion). On its Radar program you keep [90% when your own link brings a buyer who is new to AppSumo, and 25% to 50% on other sales](https://sell.appsumo.com/p/promotion).
  - AppSumo pays [about two months after the month of the sale](https://sell.appsumo.com/g/getting-paid), because most products have a 60-day refund window.
- **Real example:** Plex sells a lifetime pass next to its monthly and yearly plans. It raised the price [from $119.99 to $249.99 in 2025](https://www.plex.tv/blog/important-2025-plex-updates/) and [to $749.99 in July 2026](https://www.plex.tv/blog/new-lifetime-plex-pass-pricing/). Old buyers kept their pass.
- **First step today:** calculate what one active user costs you over five years. Your price must be higher than that number. Then read [AppSumo's partner questions](https://sell.appsumo.com/g/getting-paid) before you choose between AppSumo and your own site.
- **What goes wrong:** the deal has no limits. Buyers use the product for years, the money is already spent, and support never ends. Limit the number of deals and the usage, and write down what "lifetime" means.

**Prompt**

```text
Prepare a lifetime deal for my product. Look at the project and calculate, step by step, what one active user costs me per month and over five years. If the deal would lose money, say so and suggest a safer offer. Otherwise decide the price, the number of deals, the usage limits, and the refund rule. Write a clear definition of "lifetime". Compare selling on my own site with AppSumo, using their official terms. Produce the offer page, the questions and answers, and a checkout in test mode that closes when the deals are gone. Test the last sale and a refund. End with what only I can do. Ask me before publishing, applying, or spending.
```

## Team plan

One company pays for many people.

- **Good for:** products that colleagues already use together, or share files and results from.
- **Not for:** personal tools where a second user adds nothing.
- **What it costs:**
  - Stripe handles [seats as a quantity on the subscription](https://docs.stripe.com/billing/subscriptions/quantities) and [adjusts the bill when the number changes](https://docs.stripe.com/billing/subscriptions/prorations). The fee is [0.7% for Billing](https://stripe.com/billing/pricing) plus [card fees](https://stripe.com/payments/pricing).
  - Polar has [seat-based pricing](https://polar.sh/docs/features/seat-based-pricing), where one buyer pays and gives seats to teammates.
  - iPhone: apps sold directly to organizations [may let their users open access that was bought elsewhere](https://developer.apple.com/app-store/review/guidelines/). Sales to single users and families must use in-app purchase.
- **Real example:** Raycast has a [free team plan with up to 5 shared commands](https://manual.raycast.com/billing). The paid team plan is priced per member and removes that limit.
- **First step today:** look for email addresses with the same company domain in your own user list. Write to one of those users personally and ask how they share the work. Then read [Stripe's page on quantities](https://docs.stripe.com/billing/subscriptions/quantities).
- **What goes wrong:** the team plan is only the personal plan multiplied by the number of people. Companies pay for shared work, one invoice, roles, and removing a person who leaves.

**Prompt**

```text
Add a team plan to my product. Read the project and find what a group needs that one person does not: shared work, roles, one invoice, removing people. Choose the smallest set that is worth paying for, and choose between a price per seat and a flat price. Build it with test payments: create a team, invite by link, owner and member roles, seat count, and billing for the owner only. Data from one team must never appear in another. Test this with two teams, and test adding, removing, and an unpaid invoice. Write the pricing page text and one message draft for an existing user. Finish with what only I can do. Ask before sending or publishing.
```

## Add-ons and top-ups

Small extra purchases on top of the main plan.

- **Good for:** products with paying users who sometimes need more: more credits, more storage, one extra module.
- **Not for:** products without a main plan that already works. Fix that first.
- **What it costs:**
  - The fixed part of the fee hurts small purchases. Stripe's [2.9% + $0.30](https://stripe.com/payments/pricing) on a $5 top-up is $0.445, almost 9% of the price.
  - iPhone: credits bought in the app [may not expire](https://developer.apple.com/app-store/review/guidelines/).
  - Android: digital items sold in the app [normally go through Google Play's billing](https://support.google.com/googleplay/android-developer/answer/9858738?hl=en). A subscription [may not be used to sell a one-time pack of credits](https://support.google.com/googleplay/android-developer/answer/9900533?hl=en).
- **Real example:** Lovable, an AI app builder, sells [credit top-ups on top of its paid plans](https://docs.lovable.dev/introduction/credit-top-ups). Its help page says the credits last 12 months and shows the price for each plan.
- **First step today:** read your last 20 support messages and count what people ask to have more of. That is your first add-on. You can sell it with a [Stripe payment link](https://docs.stripe.com/payments/managed-payments/use-payment-links).
- **What goes wrong:** basic features become paid extras, and customers feel cheated. An add-on must be something extra, and the main plan must be complete without it.

**Prompt**

```text
Add one paid add-on or top-up to my product. Find the limits that paying users reach, and pick the extra that helps most. Do not move anything out of the current plan. Choose the size and price of the pack, and show step by step what remains after payment fees and my own costs. Build it in test mode: a buy button at the moment the limit appears, a one-time checkout, the new balance, and a purchase history. State clearly if and when credits expire, and check the app store rules on that. Test a repeated webhook, a refund, and a cancelled plan with credits left. Finish with what only I can do. Ask before publishing or spending.
```

## Pay per result

The customer pays only when the job is done.

- **Good for:** AI agents and services with a result both sides can check: a solved ticket, a booked meeting, a recovered payment.
- **Not for:** results that depend mostly on the customer, or that need months to measure.
- **What it costs:**
  - You carry the cost of every failed attempt, so the price must cover those too.
  - If you send invoices, Stripe Invoicing takes [0.4% per paid invoice on the Starter plan](https://support.stripe.com/questions/stripe-invoicing-pricing), plus card fees. Unpaid invoices have no Invoicing fee.
  - If you charge automatically, you can count results with [Stripe's usage meters](https://docs.stripe.com/billing/subscriptions/usage-based/implementation-guide.md).
- **Real example:** Fin, a customer support agent, charges [$0.99 per resolution in chat and email](https://www.intercom.com/help/en/articles/8205718-fin-ai-agent-outcomes). If the customer returns to the same conversation within 48 hours of the first answer, that charge is removed.
- **First step today:** write the definition of "done" in two sentences, with one example that counts and one that does not. Use [Fin's outcome rules](https://www.intercom.com/help/en/articles/8205718-fin-ai-agent-outcomes) as a model.
- **What goes wrong:** the result is not defined, so every invoice becomes an argument. Agree on the definition, the proof and the time limit for complaints before you start.

**Prompt**

```text
Create a pay-per-result offer for my product. Look at the project and find a result that the customer wants and that we can prove with data. Define what counts, what does not, how long the customer can object, and what happens when they do. Estimate my cost per attempt and the success rate from real logs. Without logs, tell me which test to run first. Calculate the lowest safe price step by step. Build the result log, a proof page for the customer, and test-mode billing for approved results only. Test a success, a failure, a duplicate, and a rejected result. Draft a one-page agreement. End with what only I can do. Ask before sending or charging anything.
```

## Pay what you want and tips

Free to use, people pay what it was worth to them.

- **Good for:** open tools, small games, fonts, guides, and creators with people who already like their work.
- **Not for:** products with high running costs, or a plan that needs predictable income.
- **What it costs:**
  - Ko-fi takes [0% on one-time tips in its Free mode and 5% on shop sales and memberships](https://help.ko-fi.com/hc/en-us/articles/360002506494). Payment processing is extra.
  - Buy Me a Coffee takes [5% of each transaction](https://help.buymeacoffee.com/en/articles/8105744-how-to-calculate-charges-on-your-payment), plus processing.
  - itch.io lets the seller [choose the platform's share, and the default is 10%](https://itch.io/updates/introducing-open-revenue-sharing).
  - Stripe Checkout can [let the buyer choose the amount](https://docs.stripe.com/payments/checkout/pay-what-you-want), but only for one-time payments.
  - iPhone: apps may [use in-app purchase for tips to the developer](https://developer.apple.com/app-store/review/guidelines/). Android: a tip can skip Google's billing only if [100% goes to the creator and the payer gets no digital content for it](https://support.google.com/googleplay/android-developer/answer/10281818?hl=en).
- **Real example:** the elementary OS app store lets people choose the price, [including $0](https://docs.elementary.io/develop/appcenter/monetizing-your-app). In an older post, the team said that [only about 1% of people who downloaded two of its apps paid](https://blog.elementary.io/about-appcenter-payments/). Plan for a small share of payers.
- **First step today:** open a [Ko-fi](https://help.ko-fi.com/hc/en-us/articles/360002506494) page and put one link in the place where people have just finished something useful.
- **What goes wrong:** the tip link is hidden in the footer, with no suggested amount and no reason. Ask once, at a good moment, say what the money pays for, and never block the product. Do not call it a donation to charity if it is not one.

**Prompt**

```text
Add an optional payment to my free product. Look at the project and find the moment right after a user gets something useful. That is where the request goes, once, with an easy way to close it. Compare Ko-fi, Buy Me a Coffee, itch.io and Stripe on their official fee pages, and pick one for my case. Choose three suggested amounts, and show what I receive from the smallest one after fees. Write honest text that says what the money pays for. Build the button, the thank-you page, and a test-mode checkout if the service has one. Check it on a phone screen, and check that closing it hides it. Finish with what only I can do. Ask before publishing.
```

---

None of this works until people see the product. Do it yourself with [Get the first buyers](first-buyers.md), or let [Moat Media](https://moat-media.com), the agency behind this repo, run the launch.

[All 85 ways](../README.md) | Next guide: [Sell where buyers already are](marketplaces.md)
