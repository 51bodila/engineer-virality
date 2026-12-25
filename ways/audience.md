# Earn from an audience

Fees and rules were collected on December 25, 2026. They change, so open the linked page before you decide.

## Newsletter sponsorships

A brand pays for a place in your email.

- **Good for:** a product with a regular email that a clear group opens, for example indie game developers or bookkeepers.
- **Not for:** a list you bought, or a list that has not heard from you in months.
- **What it costs:** if you sell the place yourself, you pay only the card fee. Stripe lists [2.9% + 30¢ per US card payment](https://stripe.com/payments/pricing). beehiiv lists a [free plan for up to 2,500 subscribers](https://www.beehiiv.com/pricing?subscriberCount=2500), and its [Ad Network](https://www.beehiiv.com/support/article/17507491038231-ad-network-faq) needs a paid plan. US law on commercial email asks for a postal address and a working opt-out, and you must act on an opt-out [within 10 business days](https://www.ftc.gov/business-guidance/resources/can-spam-act-compliance-guide-business). Label every paid place as sponsored.
- **First step today:** read how [TLDR describes its ad places](https://tldr.tech/sponsor), then write the same kind of page for your email with one place and one price.
- **What goes wrong:** you sell on the number of subscribers. Sponsors care about who reads and who clicks, so show those numbers first.

**Prompt**

```text
Read this project and any newsletter files or stats I have. Work out who reads my emails and which companies want to reach them. Then produce: a one-page sponsor page in my site's style, one ad format with a word limit, a starting price with your reasoning, a "Sponsored" label for the email template, and five short pitch drafts to companies that fit. Use only numbers you find in my files. Mark missing ones as TODO and never invent them. Check that the page builds, every link works and the label shows in the email preview. Do not publish, send or buy anything without asking me. End with a list of what only I can do.
```

## Paid newsletter

Readers pay for the part they can't get elsewhere.

- **Good for:** a builder with data, tests or hard-won experience that helps readers earn or save money.
- **Not for:** general news that readers can find for free.
- **What it costs:** Substack takes [10% of each payment](https://support.substack.com/hc/en-us/articles/360037607131-How-much-does-Substack-cost). Stripe adds its card fee and a 0.7% billing fee on recurring payments. Ghost takes [0% of your subscriptions](https://ghost.org/help/are-there-really-no-transaction-fees/), but you pay for hosting and for Stripe. Check on the [Ghost pricing page](https://ghost.org/pricing/) that your plan includes paid subscriptions. beehiiv lists a [0% take rate](https://www.beehiiv.com/pricing?subscriberCount=2500) on its paid plans.
- **First step today:** compare [Substack's fees](https://substack.com/pricing) with [Ghost's plans](https://ghost.org/pricing/) and choose one.
- **What goes wrong:** you put everything behind the paywall. New readers then can't see why your work is worth paying for.

**Prompt**

```text
Read this project, its docs, changelog and any posts I wrote. Find what I know that readers can't easily get elsewhere. Then produce: a one-sentence promise, a clear split between free and paid issues, a monthly and yearly price with reasons, a table of fees on Substack, Ghost and beehiiv using their live pricing pages, the signup page text, a welcome email, and one full free issue plus one full paid issue. Recalculate each fee twice and link its source. Check that every claim in the issues comes from my files or a source you opened. Do not create accounts, publish or send anything without asking me. End with what only I can do.
```

## Affiliate links

A commission when people buy what you recommend.

- **Good for:** tutorials, comparisons and tool lists about products you really use.
- **Not for:** pages that copy a shop's own description. Google calls this [thin affiliation](https://developers.google.com/search/docs/essentials/spam-policies) and treats it as spam.
- **What it costs:** joining is usually free. Amazon pays a [different rate for each category](https://affiliate-program.amazon.com/help/node/topic/GRXPHT8U84RAYDXZ): the table lists 4% for "all other categories" and 0% for gift cards. New accounts need [three qualified sales in the first 180 days](https://affiliate-program.amazon.com/help/node/topic/G8TW5AE9XL2VX9VM). You must show the sentence ["As an Amazon Associate I earn from qualifying purchases"](https://affiliate-program.amazon.com/help/operating/agreement). The FTC says to put the disclosure [close to the recommendation](https://www.ftc.gov/business-guidance/resources/ftcs-endorsement-guides-what-people-are-asking). Google asks for [rel="sponsored"](https://developers.google.com/search/docs/crawling-indexing/qualify-outbound-links) on these links.
- **First step today:** list five tools you pay for and check if each one has a partner program. Read the [FTC questions and answers](https://www.ftc.gov/business-guidance/resources/ftcs-endorsement-guides-what-people-are-asking) before you add a link.
- **What goes wrong:** the disclosure is hidden in the footer or behind a "Legal" link. The FTC says that is not clear enough.

**Prompt**

```text
Read this project and list every outside tool, service or product it mentions or uses. For each one, look for an official affiliate program and note the commission, cookie time and rules, with a link to the official page. Choose the ones I can honestly recommend. Then add links from one config file, with rel="sponsored" and a plain disclosure beside each recommendation. Write one comparison page that includes real weak points. Use placeholder IDs until I give you mine. Test that every affiliate link has the attribute and a visible disclosure on mobile. Do not apply to programs or publish without asking me. End with the accounts only I can open.
```

## Display ads on a site

Ads on pages with steady visitors.

- **Good for:** free tools, documentation and guides that people find through search every day.
- **Not for:** a new site with few visitors, or a paid app where ads make the product feel worse.
- **What it costs:** AdSense gives publishers [80% after the advertiser's platform takes its fee](https://blog.google/products/adsense/evolving-how-publishers-monetize-with-adsense/), which Google says is about 68% overall when Google Ads buys the ad. It pays out from [$100 for US dollar accounts](https://support.google.com/adsense/answer/1709871?hl=en). You must be [at least 18 and have original content](https://support.google.com/adsense/answer/9724?hl=en). For personalized ads in the EEA, the UK and Switzerland you need a [certified consent tool](https://support.google.com/adsense/answer/13554116?hl=en). For developer sites, EthicalAds asks for [50,000 page views a month](https://www.ethicalads.io/publishers/faq/) and [pays 70%](https://www.ethicalads.io/publisher-policy/). Journey by Mediavine asks for [5,000 sessions a month from a list of countries](https://www.mediavine.com/blog/introducing-journey-new-ad-management/).
- **First step today:** check your monthly page views, then compare them with the [AdSense rules](https://support.google.com/adsense/answer/9724?hl=en) and the [EthicalAds rules](https://www.ethicalads.io/publishers/faq/).
- **What goes wrong:** you click your own ads or ask friends to click. This breaks the [AdSense rules](https://support.google.com/adsense/answer/48182?hl=en) and can close your account.

**Prompt**

```text
Read this project and find the public pages with useful content and any traffic data I have. Tell me honestly if display ads fit now, and which network accepts a site like mine, using its live official rules. If ads fit, build one reusable ad slot that reserves its space, loads late, carries an "Ad" label and stays off login, payment and error pages. Add ads.txt, the privacy text and a consent step for European visitors. Use test ads or placeholders only. Check that the page layout does not jump and compare load time before and after. Do not apply, deploy or go live without asking me. End with what only I can do.
```

## Paid listings and directories

Companies pay to be featured where buyers look.

- **Good for:** a niche where buyers compare many options, such as tools for dentists or plugins for one game engine.
- **Not for:** a copied list with no visitors and no opinion.
- **What it costs:** your main costs are hosting and the card fee, [2.9% + 30¢ on Stripe for US cards](https://stripe.com/payments/pricing). For a price reference, There's An AI For That lists a [$49 one-time review fee](https://theresanaiforthat.com/launch/) for a basic listing. Paid links need [rel="sponsored" or "nofollow"](https://developers.google.com/search/docs/essentials/spam-policies). An ad must not look like [an independent result](https://www.ftc.gov/business-guidance/resources/native-advertising-guide-businesses), so label paid places.
- **First step today:** collect 30 good entries by hand and write one honest sentence about each. Read [Google's spam rules](https://developers.google.com/search/docs/essentials/spam-policies) before you create many pages.
- **What goes wrong:** you charge before the directory has visitors. Fill it with useful free entries first.

**Prompt**

```text
Read this project and decide which narrow directory its users would really use. Explain the choice in three sentences. Then build it: a data file for entries, a list page with search and filters, one page per entry, a submission form, and a paid "Featured" option with Stripe in test mode. Add a visible "Sponsored" label and rel="sponsored" to paid links. Never let payment change a review or rating. Add ten starter entries from official product pages, with a source link for each. Test the full payment with a Stripe test card, and test a failed payment too. Do not go live or contact companies without asking me. End with what only I can do.
```

## Job board

Companies pay to reach the people who read you.

- **Good for:** an audience with one clear skill, such as Godot developers or medical writers.
- **Not for:** a wide audience with no shared job, because large job sites already cover it.
- **What it costs:** hosting and the card fee, [2.9% + 30¢ on Stripe for US cards](https://stripe.com/payments/pricing). For a price reference, Remote OK lists posts [from $299 for 30 days](https://remoteok.com/hire-remotely) and says its prices change with demand. To appear in Google's job results you need [JobPosting markup](https://developers.google.com/search/docs/appearance/structured-data/job-posting), and you must remove or expire old jobs. Google can act against sites that leave expired jobs up.
- **First step today:** ask three companies that already hire your readers if you can post one job for free. Prepare the page with [Google's job posting guide](https://developers.google.com/search/docs/appearance/structured-data/job-posting).
- **What goes wrong:** the board looks empty or old. Start with a few real jobs that you have permission to post, and remove each one on time.

**Prompt**

```text
Read this project and describe the people who use it: their skill, level and location if known. Decide if a job board fits them, and say no if it does not. If it fits, build it: a jobs page, a page per job with valid JobPosting markup, a form for employers with a required salary field, Stripe checkout in test mode, and automatic expiry after 30 days. Suggest a launch price with reasons. Write three message drafts to companies I could ask. Test payment, publishing and expiry with sample jobs, then delete the samples. Validate the markup. Do not post real jobs, send messages or go live without asking me. End with what only I can do.
```

## Paid community

Members pay for access to each other and to you.

- **Good for:** users who share one goal and already ask each other questions.
- **Not for:** a builder who can't be there every week.
- **What it costs:** Skool lists [Hobby at $9 a month and Pro at $99 a month](https://www.skool.com/pricing). Its [help page](https://help.skool.com/article/86-subscriptions-faq) lists fees of 10% + 30¢ per payment on Hobby and 2.9% + 30¢ on Pro, with 3.9% + 30¢ on Pro for payments above $900. By these numbers, Pro becomes cheaper at about $1,268 in monthly sales ($90 price difference ÷ 7.1% fee difference). Circle lists [Professional at $89 and Business at $199 a month on annual plans](https://circle.so/compare/vs-patreon). It takes [2% and 1% per payment](https://help.circle.so/p/payments/paywall-setup/paywall-transaction-fees), and Stripe's fee is added to that.
- **First step today:** invite ten active users to a free four-week group, then ask who would pay to stay. Compare [Skool](https://www.skool.com/pricing) and [Circle](https://help.circle.so/p/payments/paywall-setup/paywall-transaction-fees) only after that.
- **What goes wrong:** you open a big empty room with many channels. A small group with one weekly event is easier to keep alive.

**Prompt**

```text
Read this project, its support messages and its docs if I have them. Find the one goal my users share and say if a paid community fits it. Then produce: a one-sentence promise, a four-week plan with one event each week, simple rules, a welcome message, a sales page, and a table comparing Skool, Circle and a Discord server for 20, 100 and 500 members. Take each fee from the live official page and show the calculation. Recalculate the table a second time and fix any difference. Write a cancel and refund policy in plain words. Do not create accounts, invite people or charge anyone without asking me. End with what only I can do.
```

## Courses and ebooks

Sell what you learned while building.

- **Good for:** a builder who solved a hard problem and can show each step with real files.
- **Not for:** a topic you have only read about.
- **What it costs:** Gumroad lists [10% + 50¢ per direct sale and 30% for sales from its Discover marketplace](https://gumroad.com/pricing), with no monthly fee. It handles sales tax as [merchant of record](https://gumroad.com/blog/p/gumroad-is-becoming-a-merchant-of-record-more-updates). Read its [fee page](https://gumroad.com/help/article/66-gumroads-fees) to see if card processing is added to direct sales. On Udemy, instructors get [97% of net sales through their own coupon or link and 37% of other marketplace sales](https://support.udemy.com/hc/en-us/sections/206458448-Payments-General). Subscription income has a different share.
- **First step today:** write the table of contents and one full chapter, then show it to five people who have the problem. Check [Gumroad's fees](https://gumroad.com/pricing) before you set a price.
- **What goes wrong:** you spend months on the full course before anyone has paid. Sell a small first version, and say clearly what is ready and what is not.

**Prompt**

```text
Read this project, its commit history and its docs. List the hardest problems I solved and choose the one that would help other people most. Then produce: a title, a promise that the content can keep, a table of contents, one complete sample chapter with working code from this project, a sales page, and three price options with the exact Gumroad fee on each. Run every code example in a clean folder and fix what fails. Remove secrets, private names and customer data from all examples. Do not promise income or results. Do not upload, publish or price anything live without asking me. End with what only I can do, such as recording video and choosing the price.
```

## Paid calls and consulting

Sell an hour of your experience.

- **Good for:** a builder whose users already ask for help by email or chat.
- **Not for:** someone who has no free hours, or who gives legal, medical or tax advice without a license.
- **What it costs:** Cal.com can [take payment at booking through Stripe](https://cal.com/help/bookings/paid-bookings). Stripe lists [2.9% + 30¢ for US cards, plus 1.5% for international cards and 1% for currency conversion](https://stripe.com/payments/pricing). On a $150 call paid with a US card, that is $4.65. Clarity, a marketplace for expert calls, lists a [15% service fee](https://clarity.fm/terms). Its page is old, so check it before you join.
- **First step today:** create one paid 45-minute event with [Cal.com's guide](https://cal.com/help/bookings/paid-bookings) and test it with a Stripe test account.
- **What goes wrong:** the offer is "ask me anything". Name one problem, what the person sends before the call and what they get after it.

**Prompt**

```text
Read this project and list the problems I clearly know how to solve, with proof from the code or docs. Choose one narrow paid call. Then produce: the offer in two sentences, who should not book, a price with reasons, five questions for the booking form, a 45-minute agenda, a follow-up template, a refund and cancel policy, and a page in my site's style with a booking link placeholder. Add a fixed-price project offer for people who need more than a call. Check that every claim on the page is true in my files, and test the page on mobile. Do not connect payments, publish or message anyone without asking me. End with what only I can do.
```

## Sponsored integrations

A tool pays to be supported inside your product.

- **Good for:** open source projects, developer tools and apps where users already choose between outside services.
- **Not for:** a product with few active users, or an integration your users don't need.
- **What it costs:** there is usually no platform fee, because you agree on the price with the company. If they pay by card, Stripe lists [2.9% + 30¢ for US cards](https://stripe.com/payments/pricing). Your real cost is support: every integration needs fixes for as long as it exists. Tell users that the company pays you, [near the place where you recommend it](https://www.ftc.gov/business-guidance/resources/ftcs-endorsement-guides-what-people-are-asking). Paid links need [rel="sponsored"](https://developers.google.com/search/docs/crawling-indexing/qualify-outbound-links).
- **First step today:** read [how Astro announced Netlify as its deployment partner](https://astro.build/blog/netlify-official-deployment-partner/), then list three tools your users already connect to your product.
- **What goes wrong:** the sponsor becomes the hidden default. Keep other options easy to choose, and write in the contract that the sponsor does not control your roadmap.

**Prompt**

```text
Read this project and find where users already connect, or want to connect, an outside service. Rank three possible sponsors by how much the integration would help my users. For the best one, build a small working integration behind a feature flag, using its official docs and test keys. Add a visible "Sponsored" label and keep every other option equally easy to choose. Then write a one-page proposal with scope, support time, price options, an end date and a rule that I control the roadmap. Send no user data to the sponsor. Run the tests with the flag on and off. Do not contact anyone, merge or release without asking me. End with what only I can do.
```

---

None of this works until people see the product. Do it yourself with [Get the first buyers](first-buyers.md), or let [Moat Media](https://moat-media.com), the agency behind this repo, run the launch.

[All 85 ways](../README.md) | Next guide: [Earn from open source](open-source.md)
