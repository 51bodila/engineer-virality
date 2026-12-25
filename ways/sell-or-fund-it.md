# Sell it or get it funded

Fees and rules were collected on December 25, 2026. They change, so open the linked page before you decide.

## Sell the whole project

Hand over the code, domain and users for one payment.

- **Good for:** a working product with real users or sales that you no longer want to run.
- **Not for:** a project with no users, or code you can't prove you own.
- **What it costs:**
  - [Acquire.com](https://help.acquire.com/how-much-does-it-cost-to-sell) charges by [asking price](https://help.acquire.com/subscription-terms): $25 a month plus 8% at closing (up to $250,000), $50 a month plus 7% ($250,000 to $1M), $100 a month plus 6% (above $1M). You pay the closing fee only if you sell.
  - [Microns](https://www.microns.io/pricing) has no listing fee. It lists asking prices from $1K to $1M. The success fee is 10% from $1K, 8% from $10K and 6% from $100K.
  - [Flippa](https://flippa.com/sell) takes 10% of the final price on self-service sales. [Self-service packages](https://flippa.com/free-valuation) start at $29 for 60 days, for asking prices up to $100K. Broker plans cost extra, so read the [pricing page](https://flippa.com/pricing) first.
  - [Escrow.com](https://www.escrow.com/domains) holds the buyer's money until the handover is done. The standard domain fee is 2.6% up to $5,000, with a $50 minimum, and the rate drops for bigger deals.
- **Real example:** Maor Shlomo sold Base44, an AI app builder, to Wix in June 2025. [Calcalist](https://www.calcalistech.com/ctechnews/article/s1iflnlelx) called Shlomo a solo entrepreneur and reported a price of $80 million. This is a very rare result, not a normal one.
- **First step today:** read how [GitHub repository transfer](https://docs.github.com/en/repositories/creating-and-managing-repositories/transferring-a-repository) works, then list everything else a buyer must receive: domain, database, store accounts, email list.
- **What goes wrong:** the seller hands over the code or domain before the money is safe in escrow.
- **Who you need:** a lawyer for the sale contract and for moving user data. An accountant for tax, because in the US the [IRS treats a business sale as a sale of each asset](https://www.irs.gov/businesses/small-businesses-self-employed/sale-of-a-business).

**Prompt**

```text
Prepare my product for sale. First read the whole project: code, dependencies, licenses, hosting, payments and any analytics I share. Then write three files: a listing (what it does, who uses it, costs, honest weak points), a handover checklist for every account and asset, and a list of risks a buyer will find, such as secrets in git history or code I may not own. Use only my real numbers and mark gaps as MISSING. Check your work by tracing each claim to a file or export. Compare current fees on the Acquire.com, Flippa and Microns pages. Don't publish, contact or pay anyone without asking me. End with what only I, my lawyer and my accountant can do.
```

## Sell the code as a starter kit

Let other builders start from your finished base.

- **Good for:** a clean, working base that saves other developers days of setup: login, payments, email, admin.
- **Not for:** messy code, code owned by a client or employer, or a kit you don't plan to update.
- **What it costs:**
  - [Polar](https://polar.sh/docs/merchant-of-record/fees) takes 5% + 50¢ per sale on the free plan, plus 1.5% for cards issued outside the US. It can [invite buyers to a private GitHub repo](https://polar.sh/docs/features/benefits/github-access) after payment. The repo must belong to a GitHub organization, not a personal account.
  - [Gumroad](https://gumroad.com/pricing) takes 10% + 50¢ on direct sales and 30% on sales from its Discover marketplace. On direct sales, [card processing is extra](https://gumroad.com/help/article/66-gumroads-fees).
  - [Stripe Managed Payments](https://stripe.com/managed-payments/pricing) costs 3.5% on top of normal Stripe processing fees. Stripe becomes the legal seller and handles sales tax in supported countries.
  - Don't start on Lemon Squeezy now. It is [closing down](https://docs.lemonsqueezy.com/migration/faq), and stores must move by March 31, 2027.
- **Real example:** Marc Lou sells [ShipFast](https://shipfa.st/), a Next.js starter kit. Its [license](https://shipfa.st/license) lets a buyer build unlimited projects but forbids reselling the kit itself.
- **First step today:** set up the [GitHub access benefit in Polar](https://polar.sh/docs/features/benefits/github-access) with an empty test repo.
- **What goes wrong:** the kit contains secret keys, private customer data, or paid fonts and templates that you have no right to resell.
- **Who you need:** a lawyer to check your license text if the kit becomes a real part of your income.

**Prompt**

```text
Turn this project into a starter kit I can sell. First read the code and tell me which parts builders would pay for. Work in a copy, never my original. Remove secrets, customer data, my branding and anything I can't legally resell, and list what you removed. Add an example env file, a setup guide, sample data and a draft license: unlimited projects for the buyer, no resale of the kit. Write the sales page and a price table. Build checkout in test mode. Check your work: install the kit in an empty folder using only the guide, run the tests and scan for secrets. Ask me before you publish or spend. End with what only I can do.
```

## Crowdfunding and preorders

Get paid before it is finished.

- **Good for:** a game, cartoon, gadget or app with something real to show and people already waiting for it.
- **Not for:** a bare idea, or a date you can't keep.
- **What it costs:**
  - [Kickstarter in the US](https://www.kickstarter.com/help/fees) takes 5% of funds raised plus 3% + $0.30 per pledge. Pledges under $10 cost 5% + $0.08. If the project isn't funded, there are no fees. On one $50 pledge that is $2.50 + $1.80 = $4.30.
  - A Kickstarter campaign can run [1 to 60 days](https://www.kickstarter.com/help/handbook/funding). Kickstarter says campaigns of 30 days or less succeed most often.
  - [Kickstarter rules](https://www.kickstarter.com/rules) ask you to show the product as it is now, with no faked demos. If you use AI, you must [say how on the project page](https://help.kickstarter.com/hc/en-us/articles/16848396410267-Can-I-use-AI-generated-content-or-create-AI-technology-in-my-project).
  - You must be based in a [supported country](https://landing.kickstarter.com/culture-fund) to launch on Kickstarter, so check yours first.
  - [Indiegogo](https://help.indiegogo.com/article/596-fees) takes a 5% platform fee plus payment processing.
  - For your own preorder page, Stripe can [save a card now and charge it later](https://docs.stripe.com/payments/cards/save-and-reuse).
- **Real example:** Critical Role asked for $750,000 to make an animated special. The [Kickstarter page](https://www.kickstarter.com/projects/criticalrole/critical-role-the-legend-of-vox-machina-animated-s) shows 88,887 backers and $11,385,449. They already had a large audience before the campaign.
- **First step today:** read the [Kickstarter rules](https://www.kickstarter.com/rules) and write down what you can honestly show on video this week.
- **What goes wrong:** the creator promises a date without a plan. For goods sold to US buyers, the [FTC rule](https://www.ftc.gov/business-guidance/resources/business-guide-ftcs-mail-internet-or-telephone-order-merchandise-rule) says you need a good reason for your shipping date. If you are late, you must ask for consent to the delay or give the money back.
- **Who you need:** an accountant, because [crowdfunding money can be taxable income](https://www.irs.gov/newsroom/irs-reminds-taxpayers-of-important-tax-guidelines-involving-contributions-and-distributions-from-online-crowdfunding). A lawyer if you offer shares or a part of the profit, because that is an investment and has its own laws.

**Prompt**

```text
Prepare a crowdfunding or preorder launch for my product. First look at the project and tell me what works today, what is missing, and which option fits better: Kickstarter or my own preorder page. Then produce the page text, a video script that shows only real features, three to five rewards, a budget table with platform and payment fees, a delivery plan with spare time, and a refund policy. If you choose my own page, build it with Stripe in test mode. Check fees and rules on official pages. Recalculate the budget twice, once with half the backers. Disclose any AI use. Ask me before you publish, charge or message anyone. End with what only I can do.
```

## Startup programs and accelerators

Money and help for a small part of the company.

- **Good for:** a product that could become a large company, and a founder who can work on it full time.
- **Not for:** a small, calm business that you want to own fully.
- **What it costs:** you pay with shares, not with a fee.
  - [Y Combinator](https://www.ycombinator.com/deal) invests $500,000: $125,000 for 7% of the company, and $375,000 on an uncapped SAFE that takes the best terms you give later investors. A SAFE is a contract that becomes shares later, so the total share YC gets will be more than 7%. The program is in person in San Francisco. The Spring 2027 deadline is [February 22, 2027, 8pm PT](https://www.ycombinator.com/apply).
  - [a16z speedrun](https://speedrun.a16z.com/faq) invests up to $1M: $500K for 10% at the start, and up to $500K more in your next round if that round is $2M or larger and happens within 18 months. The program is in person and lasts twelve weeks. Applying is free.
  - Both accept solo founders. [YC](https://www.ycombinator.com/faq) says a company with one founder is harder, and speedrun says it generally prefers teams.
- **Real example:** Dropbox went through YC in [Summer 2007](https://www.ycombinator.com/companies/dropbox). YC keeps the [original application](https://www.ycombinator.com/apply/dropbox) online, so you can see how a clear answer looks.
- **First step today:** read [How to Apply to Y Combinator](https://www.ycombinator.com/howtoapply) and answer one question in two sentences: what does your product do?
- **What goes wrong:** founders write big words instead of plain facts, or sign without understanding how much of the company they give away.
- **Who you need:** a startup lawyer before you sign a SAFE or open a company in another country. An accountant for tax in your own country.

**Prompt**

```text
Help me apply to a startup program. First read my project and any user or sales data I give you. Tell me honestly if it fits Y Combinator, a16z speedrun or neither. Open their official pages and list the current terms, deadline and location with links. Then draft every application answer in short plain sentences, a one-minute founder video script, and a table showing what part of the company I would own after each deal, with the math written out. Mark every fact you can't prove as MISSING and never invent traction. Check each answer against my files. Don't submit or email anything without asking me. End with what only I can do and questions for a startup lawyer.
```

## Revenue-based financing

Cash now, paid back from future sales.

- **Good for:** a product with steady sales and a clear use for the money, such as stock or ads that already pay back.
- **Not for:** a product without sales, or money to cover losses.
- **What it costs:**
  - [Stripe Capital](https://stripe.com/capital) charges one flat fee, and you repay with a fixed share of your daily sales. Stripe's page shows an example of a $15,000 loan with a $1,500 fee, repaid with 9% of sales.
  - For US businesses, [Stripe asks for](https://docs.stripe.com/capital/how-stripe-capital-works) at least 3 months of payments on Stripe, $5,000 of volume a year, and an average of $1,000 over the last 3 months. A loan also has a minimum payment each period. If your sales don't cover it, Stripe takes the rest from your bank account. Other countries have their own terms.
  - [Pipe](https://pipe.com/help) also charges one flat fee and takes a percentage of revenue. Its help page gives an example: a 10% fee on a $50,000 advance is $5,000. Your own fee depends on your business.
- **Real example:** Xirsys, which runs servers for video calls, used Stripe Capital to expand its server network. The story is told by its CEO in [Stripe's announcement](https://stripe.com/newsroom/news/stripe-capital), so remember that it is also Stripe's marketing.
- **First step today:** if you use Stripe, read [How Stripe Capital works](https://docs.stripe.com/capital/how-stripe-capital-works) and look for an offer in your Dashboard.
- **What goes wrong:** a flat fee looks small, but if you repay in a few months the yearly cost is much higher than the percentage you see.
- **Who you need:** an accountant to check the real cost and your cash flow. A lawyer to read the contract, above all any personal guarantee.

**Prompt**

```text
Help me decide if I should take revenue-based financing. First read the sales export and cost data I give you, and ask for what is missing. Build a spreadsheet with monthly sales, profit, the offer amount, flat fee, share of sales taken and any minimum payment. Show three cases: sales stay the same, fall by 40 percent, grow by 20 percent. For each case show the payoff date, the lowest cash balance and the real yearly cost, with formulas visible. Check that total repaid equals the advance plus the fee in every case. Tell me plainly if the answer is no. Don't apply, accept or share my data without asking me. End with questions for my accountant and lawyer.
```

## Hackathons and contests

Prizes for something you can build in days.

- **Good for:** fast builders who want a deadline, feedback and a chance at a prize.
- **Not for:** anyone who needs money they can count on. Most teams win nothing.
- **What it costs:** many online events are free to enter, but each one has its own rules.
  - On [Devpost](https://devpost.com/hackathons) every event has a Rules page. Read who can enter, which countries are excluded, and whether old code is allowed.
  - Devpost's [terms](https://info.devpost.com/terms) say organizers must award the prizes they advertise.
  - Many rules let you keep your work but give the sponsor a license to use it. This is different for every event, so find that part of the rules before you start.
  - In the US, [prizes are taxable income](https://www.irs.gov/publications/p525), and so are prizes in goods or services.
- **Real example:** SalesShortcut won the Grand Prize at the Agent Development Kit Hackathon with Google Cloud, and the team then turned it into a company. [Devpost tells the story](https://info.devpost.com/blog/hackathon-winning-project-salesshortcut).
- **First step today:** open the [Devpost list](https://devpost.com/hackathons), pick one online event that fits what you already know, and read its Rules page to the end.
- **What goes wrong:** people submit an old project where only new work is allowed, or finish the code and leave no time for the demo video.
- **Who you need:** an accountant if you win, mainly when the prize comes from another country. A lawyer if the rules ask you to give away ownership of your work.

**Prompt**

```text
Help me enter a hackathon. First look at my project and skills. Then find five open contests on Devpost or official sponsor pages and make a table: deadline, prizes, who can enter, whether existing code is allowed, who owns the work, judging criteria and a link to the rules. Recommend one and explain why. After I choose, plan the smallest demo that meets the judging criteria, build it, and write the project page and a video script with the length the rules ask for. State which parts existed before the event. Check your work against every rule and run the demo from a clean install. Don't register or submit without asking me. End with what only I can do.
```

## Rent or license the technology

Keep it, and let another company use it for a fee.

- **Good for:** an engine, model, library, character or tool that another company wants inside its own product.
- **Not for:** code that depends on parts you can't license to others, or work owned by an employer or client.
- **What it costs:** there is no platform fee. The price is what you agree, plus legal help.
  - WIPO describes two main ways to be paid: a [lump sum or royalties](https://www.wipo.int/edocs/pubdocs/en/licensing/903/wipo_pub_903.pdf), which are regular payments linked to use. Many deals mix both.
  - The same WIPO guide explains three types. Exclusive means only the buyer can use it, and not even you. Sole means you and one buyer. Non-exclusive means you and many buyers.
  - In the US, an exclusive license is a [transfer of copyright ownership](https://www.copyright.gov/comp3/chap2300/ch2300-recordation.pdf), and it must be [in writing and signed](https://www.copyright.gov/title17/92chap2.html).
  - For patents, a license [does not move ownership](https://www.uspto.gov/web/offices/pac/mpep/s301.html). It gives limited rights, for example for one time period, place or field.
- **Real example:** Qt offers the same framework under [open source licenses or a paid commercial license](https://doc.qt.io/qt-6/licensing.html). Companies that can't follow the open source terms buy the commercial one.
- **First step today:** read WIPO's [IP Licensing Basics for SMEs](https://www.wipo.int/en/web/podcasts/ip-matters/transcripts/ip-matters-10) and write one sentence that says exactly what you would license and what you would keep.
- **What goes wrong:** the owner gives an exclusive license with no minimum payment and no end date. The buyer does nothing with it, and the owner can't sell it to anyone else.
- **Who you need:** an intellectual property lawyer for every license contract. An accountant if the buyer is in another country, because tax may be taken from royalties.

**Prompt**

```text
Prepare my technology for licensing. First read the project and find the part another company could use inside its own product. List every dependency with its license, every contributor, and anything that blocks licensing. Then write a one-page offer, a price table with three options (yearly fee, per use, lump sum) and your reasons, a term sheet draft (what is included, exclusive or not, territory, length, minimum payment, support, ending), and a small demo or API with test keys. Suggest ten kinds of companies that fit and draft one honest email. Check the dependency list against the lock files. Mark the term sheet as a draft. Don't contact anyone without asking me. End with what only I can do.
```

---

None of this works until people see the product. Do it yourself with [Get the first buyers](first-buyers.md), or let [Moat Media](https://moat-media.com), the agency behind this repo, run the launch.

[All 85 ways](../README.md) | Next guide: [Get the first buyers](first-buyers.md)
