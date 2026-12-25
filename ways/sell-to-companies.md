# Sell to companies

Fees and rules were collected on December 25, 2026. They change, so open the linked page before you decide.

## Done-for-you setup

You install it, connect it and hand it over working.

- **Good for:** tools that need accounts, keys, data import or a server before they become useful.
- **Not for:** apps that a new user can start alone in five minutes.
- **What it costs:** Stripe Invoicing takes [0.4% per paid invoice on Starter or 0.5% on Plus](https://support.stripe.com/questions/stripe-invoicing-pricing), and [payment fees](https://stripe.com/pricing) come on top. If you find the client on Upwork, the freelancer fee is [0% to 15% per contract](https://www.upwork.com/resources/is-upwork-free), and you see it before you send the proposal.
- **Real example:** Literate Computing installs Discourse, a free open source forum, for other people. Its page lists [Lite at $150, Standard at $250 and Pro at $300](https://www.literatecomputing.com/services/discourse-installation-services).
- **First step today:** write down every step of one real installation, then make a draft invoice in a [Stripe sandbox](https://docs.stripe.com/invoicing/integration/testing).
- **What goes wrong:** the price does not say where the setup ends, so you give free support for months. Write the finish line into the offer.

**Prompt**

```text
Look at this project first: the README, the config files and every step a new customer must do before it works. Design a done-for-you setup offer for it. Create setup/OFFER.md with what is included, what is not, a fixed price with your reasoning, the delivery time and a clear finish line. Create setup/CHECKLIST.md with the exact steps, and a script for each step you can safely automate. Run the scripts in a clean test folder and show me the output. Never ask customers to send passwords in chat. Ask me before you spend money, publish or send anything. Finish with the steps only I can do.
```

## Productized service

One fixed service, one fixed price, one clear result.

- **Good for:** work you have already done several times in almost the same way, with your product doing part of it.
- **Not for:** projects where every client needs a different plan.
- **What it costs:** you can sell it from one page with [Stripe Payment Links](https://docs.stripe.com/payment-links), which need no code. You pay the normal [Stripe payment fees](https://stripe.com/pricing). If you sell it as a subscription, Stripe Billing adds [0.7% of billing volume](https://stripe.com/billing/pricing) on the pay-as-you-go plan.
- **Real example:** [Designjoy](https://www.designjoy.co/) sells design as a flat monthly subscription. The page states the limits clearly: one request at a time, and the client can pause or cancel.
- **First step today:** write one sentence, "You send me X, you get Y in Z days for this price", and put it on a page with a [test payment link](https://docs.stripe.com/payment-links).
- **What goes wrong:** you say yes to small extras until it is custom work at a fixed price. List what is not included next to the price.

**Prompt**

```text
Study this project and find one result it helps to deliver again and again. Turn that into a productized service with one input, one output, one price and one deadline. Build the sales page in this project's own style: the problem, what the client gets, what is not included, the steps, the price and an order form. Add a Stripe payment link in a sandbox, not live. Write the delivery checklist I will follow for each order. Then check your work: open the page at phone width, complete one test order, and confirm that every promise appears in the checklist. Do not invent clients or reviews. Ask me before publishing, spending or sending. End with my own tasks.
```

## Monthly retainer

You keep it running, the company pays every month.

- **Good for:** products that need updates, monitoring, backups, new content or regular changes.
- **Not for:** a tool that works for years without anybody touching it.
- **What it costs:** Stripe Billing takes [0.7% of billing volume](https://stripe.com/billing/pricing) on the pay-as-you-go plan, plus [payment fees](https://stripe.com/pricing). Your real cost is time, so set a monthly limit of hours or requests.
- **Real example:** WP Buffs looks after WordPress sites for a monthly fee. Its page lists [care plans from $89 to $359 a month](https://wpbuffs.com/plans/).
- **First step today:** list what breaks or gets old in your product each month, then create a [test subscription in Stripe](https://docs.stripe.com/no-code/subscriptions).
- **What goes wrong:** the client sees nothing happen and cancels. Send a short report every month with what you checked, fixed and changed.

**Prompt**

```text
Read this project and list what needs care every month: updates, backups, monitoring, costs, content and security fixes. Use the list to write a retainer offer with two or three plans. Each plan needs a price, a limit of hours or requests, a reply time and a cancellation rule. Then build the tools I need to deliver it: a health check script, a monthly report template filled with real data from this project, and a subscription in a Stripe sandbox. Run the health check, and compare each plan with the task list so that no promise is left without an owner. Ask me before spending, publishing or sending. Finish with what only I can do.
```

## White label

Another company sells your product under its own name.

- **Good for:** products that agencies or software companies want to offer but do not want to build, such as reports, bookings, chat or analytics.
- **Not for:** products whose value is your own name, or code that depends on licences you can't resell.
- **What it costs:** if you use Stripe Connect to split payments with partners and you set the prices, it costs [$2 per monthly active account plus 0.25% + 25¢ per payout](https://support.stripe.com/questions/monetizing-payments-with-stripe-connect). If you invoice the partner yourself, you pay only [invoice](https://support.stripe.com/questions/stripe-invoicing-pricing) and payment fees.
- **Real example:** Plausible Analytics lets other software companies [embed its dashboard without Plausible branding](https://plausible.io/white-label-web-analytics). HighLevel sells agencies a [$497 a month plan](https://www.gohighlevel.com/pricing) that lets them resell its software.
- **First step today:** search your project for your own name, logo, domain and email address. Each place must become a setting. The [Plausible white label guide](https://plausible.io/docs/white-label) shows what a finished version offers.
- **What goes wrong:** your name stays in an email, an invoice or an error page. The other common mistake is having no written rule about who answers the end customer.

**Prompt**

```text
Find every place in this project where our brand appears: pages, emails, PDF files, error messages, domains, page titles and legal text. Move them into one settings file per partner. Create a demo partner with a different name, logo and colors, and make the product run fully under that brand. Keep each partner's customer data separate, and write a test that proves it. Search the finished pages and emails for our old name and show me the result. Check that our dependencies' licences allow resale. Also draft a one-page partner offer with price, support duties and exit rules. Ask me before publishing, spending or sending. End with what only I can do, including the legal review.
```

## Enterprise licence

A yearly contract with security, support and invoices.

- **Good for:** products that larger companies already use, or that handle work they can't afford to stop.
- **Not for:** a product with no users yet. Security questions and contracts take a lot of time.
- **What it costs:**
  - If you process personal data for a customer covered by the GDPR, you need a [written contract under Article 28](https://eur-lex.europa.eu/eli/reg/2016/679/art_28/oj/eng). The European Commission publishes [ready clauses](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:32021D0915) you can use.
  - Some buyers ask for a [SOC 2 report](https://www.aicpa-cima.com/resources/landing/system-and-organization-controls-soc-suite-of-services). It is an examination of your controls by an outside auditor, not a form you fill in yourself. Ask auditors for a quote before you promise one.
  - AWS Marketplace takes [3% for public SaaS offers](https://docs.aws.amazon.com/marketplace/latest/userguide/listing-fees.html). Private offers cost 3% under $1M, 2% from $1M to under $10M, and 1.5% from $10M. Renewals cost 1.5%. Some countries add an extra fee. Check the [seller country list](https://docs.aws.amazon.com/marketplace/latest/userguide/seller-eligibility.html) first.
- **Real example:** Sidekiq is an open source tool with paid versions. Its FAQ lists an [unlimited Enterprise licence at $79,500 a year](https://github.com/sidekiq/sidekiq/wiki/Commercial-FAQ). It also says it gives no SOC 2 report, because the software runs on the customer's own servers.
- **First step today:** write one honest security page: what data you store, where, who can see it and how you delete it. Use the [Article 28 list](https://eur-lex.europa.eu/eli/reg/2016/679/art_28/oj/eng) as your guide.
- **What goes wrong:** you promise single sign-on, a certificate or 24-hour support to win the deal, and then you can't deliver it.

**Prompt**

```text
Inspect this project as a careful enterprise buyer would. Check login, roles, audit logs, backups, data deletion, secrets, dependencies and hosting. Write docs/security.md using only facts you can prove from the code, with the file for each fact. Mark every gap as missing. Never claim SOC 2, GDPR compliance or an uptime number we do not have. Then draft an enterprise offer with a yearly price, what is included, support hours, invoice terms and a data processing agreement checklist. Fix the one gap that is smallest and most important, and run the tests. Ask me before spending, publishing or sending. Finish with what only I can do, such as legal review and signing.
```

## Paid API

Other products build on yours and pay per call.

- **Good for:** products that do one hard job well: convert, check, search, generate or measure something.
- **Not for:** a thin copy of another company's API, or data you have no right to resell.
- **What it costs:** Rapid, formerly RapidAPI, takes a [flat 25% marketplace fee, and PayPal payout fees come on top](https://docs.rapidapi.com/docs/payouts-and-finance). If you sell from your own site, Stripe recommends Metronome for usage-based billing, at [0.8% of billing volume plus $0.04 per 1,000 events](https://stripe.com/pricing), and payment fees still apply. A simple monthly plan with a call limit can use [Stripe Billing at 0.7%](https://stripe.com/billing/pricing).
- **Real example:** ScreenshotOne sells an API that takes screenshots of web pages. Its [pricing page](https://screenshotone.com/pricing/) lists 100 free screenshots a month and a first paid plan at $17 a month for 2,000.
- **First step today:** choose one function of your product and write its request and response on one page. To test demand on a marketplace, read how [plans and limits work on Rapid](https://docs.rapidapi.com/docs/hub-listing-monetize-tab).
- **What goes wrong:** there is no hard limit, so one customer or one bug creates a large bill for you. Set limits before you give out the first key.

**Prompt**

```text
Read this project and choose the one function other developers would pay to call. Build a small paid API around it: one versioned endpoint, API keys stored as hashes, a rate limit, a hard monthly limit, usage counting and clear errors. Work out what one call costs us, show the calculation, and propose a free plan and two paid plans. Connect billing in a Stripe sandbox only. Write a docs page with an example that runs. Test a valid key, a wrong key, a used-up limit and a failed call, which must not be charged. Show the results. Ask me before spending, publishing or sending. End with what only I can do.
```

## Custom version

A paid version built for one customer's workflow.

- **Good for:** a customer who already likes the product and misses one important thing.
- **Not for:** a request that would turn your product into a different product.
- **What it costs:** the main rule is about who owns the code. In the United States, work by an independent contractor is "made for hire" only if it [meets every condition in the law, including a signed written agreement](https://www.copyright.gov/circs/circ30.pdf). Other countries have other rules, so write ownership into the contract. For payment in parts, Stripe Invoicing takes [0.4% or 0.5% per paid invoice](https://support.stripe.com/questions/stripe-invoicing-pricing) plus payment fees.
- **Real example:** curl is free, and companies pay for changes to it. The curl site says [wolfSSL sells commercial support](https://curl.se/support.html), including customization and feature development.
- **First step today:** ask one active customer which step they still do by hand after using your product. Then write a one-page scope and a [test quote in Stripe](https://docs.stripe.com/quotes/create).
- **What goes wrong:** you make a separate copy of the code for each customer, and every update has to be done many times. Keep one codebase and use settings.

**Prompt**

```text
I want to sell a custom version of this project to one customer. First read the code. Then ask me for the customer's request, or use the notes in this folder. Write a scope of one page: the problem, what I will build, what I will not build, how we both know it is finished, a price in two or three payments, and who owns the code. Build a small working demo behind a setting, so the normal product does not change. Run all tests with the setting on and off, and show both results. Draft the message to the customer, but do not send it. Ask me before spending, publishing or sending. End with what only I can do.
```

## Reports and data

Sell clean, legal data or a regular report that saves research time.

- **Good for:** products that already create useful facts, such as prices, trends, benchmarks or usage totals, that you have the right to share.
- **Not for:** personal data, copied databases or anything collected against a site's terms.
- **What it costs:**
  - Gumroad takes [10% + 50¢ per direct sale and 30% through its Discover marketplace](https://gumroad.com/pricing). For direct sales, [card processing is extra](https://gumroad.com/help/article/66-gumroads-fees).
  - An address like name.surname@company.com is [personal data in the EU](https://commission.europa.eu/law/law-topic/data-protection/data-protection-explained_en), even though it is a work email.
  - EU law can also [protect a database for 15 years](https://europa.eu/youreurope/business/running-business/intellectual-property/database-protection/index_en.htm) if its maker made a substantial investment in it.
  - Do not start on AWS Data Exchange. AWS is closing it: [no new providers from January 15, 2027, and the end on February 28, 2028](https://docs.aws.amazon.com/data-exchange/latest/userguide/what-is.html).
- **Real example:** BuiltWith tracks which technologies websites use. [Looking up one site is free](https://builtwith.com/faq), and [paid plans with lists and reports start at $295 a month](https://builtwith.com/plans).
- **First step today:** make one sample page with ten rows and a note on where each number comes from. Read [Gumroad's fees](https://gumroad.com/help/article/66-gumroads-fees) before you set the price.
- **What goes wrong:** you sell a big file nobody asked for. Buyers pay for an answer to a question, so begin with the question.

**Prompt**

```text
Look at the data this project creates or stores. List each source, who owns it, and whether we may sell it. Remove personal data, and stop if our terms or a source's terms do not allow this use. Choose one question a company would pay to have answered. Produce a sample report of two pages with a table, a chart, the method, the dates and the limits. Combine small groups so nobody can be identified. Recalculate every number from the raw data with a second script and show me any difference. Then write the sales page and suggest a price. Ask me before spending, publishing or sending. End with what only I can do, including the legal check.
```

## Training and workshops

Teach a team to do the work with your product.

- **Good for:** products that change how a team works, or that have many features people never find.
- **Not for:** a simple tool. If people need a course to use it, improve the product first.
- **What it costs:** if you sell directly to a company, you pay only [invoice fees](https://support.stripe.com/questions/stripe-invoicing-pricing) and payment fees. If you sell seats on Maven, it keeps a [10% platform fee](https://help.maven.com/en/articles/12240853-maven-instructor-policy-guidebook), and Stripe fees are extra.
- **Real example:** SQLBI teaches DAX, the formula language in Microsoft Power BI. It lists a [three-day course at the customer's office for €48,000, travel in the continental EU included, for up to 30 people](https://www.sqlbi.com/op/mastering-dax-on-site/).
- **First step today:** write one sentence: "After this workshop your team can do X without help." Then offer a 90-minute version to one team that already uses your product. Maven also has a guide to [selling to companies](https://help.maven.com/en/articles/6573877-how-to-facilitate-b2b-sales-on-maven).
- **What goes wrong:** you show features for two hours. People remember what they did with their own work, so plan exercises, not slides.

**Prompt**

```text
Study this project and decide which real job a team could learn to do with it in 90 minutes. Create a workshop folder with the goal in one sentence, a plan by the minute, three exercises with sample files, the correct answers, a one-page handout and a short test for the end. At least half of the time must be practice. Do every exercise yourself in the product, note how long each takes, and fix any step that fails. Then write a one-page offer for companies with group size, price, what they must prepare and a cancellation rule. Ask me before spending, publishing or sending. End with what only I can do, such as a practice run with a friend.
```

## Resellers and partners

Agencies sell your product to clients they already have.

- **Good for:** products that agencies, consultants or freelancers can add to work they already do for clients.
- **Not for:** a product you can't yet sell yourself. Partners will not find the sales message for you.
- **What it costs:** you choose the partner's share. Two public programs show what others pay. HubSpot pays partners [20% of net revenue for up to three years](https://www.hubspot.com/partners/solutions-program-policies). Shopify gives a partner who builds and hands over a store [20% of the subscription fee for four years](https://help.shopify.com/en/partners/partner-program/how-to-earn), under [terms from August 10, 2026](https://www.shopify.com/partners/blog/a-new-partner-earning-model). Partners who recommend you for money must say so clearly. The US [FTC guide](https://www.ftc.gov/business-guidance/resources/ftcs-endorsement-guides-what-people-are-asking) says the words "affiliate link" alone may not be clear enough.
- **Real example:** WP Buffs lets agencies resell its website care. Partners with at least two websites [get 20% off, and their own clients pay them](https://wpbuffs.com/plans/white-label/).
- **First step today:** list five agencies whose clients need your product, and write each one a personal message. In the US, the [CAN-SPAM rules](https://www.ftc.gov/business-guidance/resources/can-spam-act-compliance-guide-business) also cover email between businesses, so include a way to opt out.
- **What goes wrong:** you sign partners and then wait. Most will do nothing until you help them close the first client.

**Prompt**

```text
Read this project and decide which type of agency already serves the people who need it. Design a simple partner program: who can join, the partner's share, how long it lasts, who gives support, when we pay, and how partners must disclose that they are paid. Show the calculation of what we keep from one sale after fees. Build the partner page, a one-page sales sheet and a referral code that is saved with each order. Test one order with a code, one without, and one refund. Draft five personal messages to agencies, using only public business information. Do not send them. Ask me before spending, publishing or sending. End with what only I can do.
```

---

None of this works until people see the product. Do it yourself with [Get the first buyers](first-buyers.md), or let [Moat Media](https://moat-media.com), the agency behind this repo, run the launch.

[All 85 ways](../README.md) | Next guide: [Earn from an audience](audience.md)
