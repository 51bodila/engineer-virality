# Sell where buyers already are

Fees and rules were collected on December 25, 2026. They change, so open the linked page before you decide.

## Apple App Store

Paid apps, subscriptions and in-app purchases on iPhone, iPad and Mac.

- **Good for:** apps people open often on their phone, tablet or Mac, and that feel native on the device.
- **Not for:** a website inside an app shell. Apple's [review guideline 4.2](https://developer.apple.com/app-store/review/guidelines/) asks for more than a repackaged website.
- **What it costs:** the developer program is [99 USD a year](https://developer.apple.com/programs/whats-included/). Apple's standard commission on digital sales is 30%, and 15% for qualifying subscriptions. The [Small Business Program](https://developer.apple.com/app-store/small-business-program/) lowers it to 15% if you earned up to 1 million USD in proceeds last year, or if you are new. You must enroll. Digital features need in-app purchase, but apps on the United States storefront [may also link to other ways to pay](https://developer.apple.com/app-store/review/guidelines/). Some regions have different fees.
- **Real example:** David Smith, an independent developer, made Widgetsmith after years of smaller apps. Smith [told Inc.](https://www.macstories.net/linked/inc-interviews-david-smith-about-widgetsmiths-astonishing-success/) that the app got more downloads in one day than the earlier Pedometer++ had in its whole life.
- **First step today:** read the [enrollment page](https://developer.apple.com/support/enrollment/) and start your developer account.
- **What goes wrong:** the app is sent to review with placeholder text, a broken purchase or no demo login. Guideline 2.1 tells you to fix all three before you submit.

**Prompt**

```text
Look at this project and prepare it for the Apple App Store. First tell me if it can pass review guideline 4.2 or if it is only a website in a shell. Choose subscription, one-time purchase or paid app, and explain why. Build the purchase screen with StoreKit in sandbox mode, including restore purchases. Write the app name, subtitle, description, keywords, privacy answers and review notes. Check your work: build the app, buy and restore in sandbox, and compare it with the current App Review Guidelines line by line. Ask me before you spend money, submit or publish. Finish with a list of what only I can do: enrollment, agreements, tax forms and the Small Business Program.
```

## Google Play

Paid apps, subscriptions and in-app purchases on Android.

- **Good for:** Android apps with a clear daily use, and apps for countries where most people use Android.
- **Not for:** someone who needs to be live this week with a new personal account. Testing takes at least two weeks.
- **What it costs:** registration is [25 USD, one time](https://support.google.com/googleplay/android-developer/answer/6112435?hl=en). New rules started on June 30, 2026 in the US, UK and European Economic Area. The [service fee is 10%](https://android-developers.googleblog.com/2026/06/play-expanded-billing.html) on your first 1 million USD a year and on auto-renewing subscriptions. Google's own billing adds 5% there. Other countries [move to the new fees later](https://support.google.com/googleplay/android-developer/answer/16954621?hl=en), and the last date is September 30, 2027. Check the table for your buyers' countries.
- **First step today:** open the [testing rule for new personal accounts](https://support.google.com/googleplay/android-developer/answer/14151465?hl=en). You need at least 12 testers who stay opted in for 14 days in a row. Write down 15 real people you can ask.
- **What goes wrong:** a tester leaves early and the count falls below 12. Invite a few extra people, and never use fake accounts.

**Prompt**

```text
Look at this project and prepare it for Google Play. Decide what stays free and what is paid, and explain the choice in three sentences. Add Google Play Billing with test products only, and handle cancelled, expired and restored purchases. Write the store title, short description, full description, data safety answers and a release note. Then write a short invitation for real testers and a 14-day test plan. Check your work: make a release build, run the tests, make a test purchase, and compare the listing with current Play policies. Open the official fee page and tell me which rate applies to my countries. Ask me before you pay, invite, submit or publish. Finish with what only I can do.
```

## Browser extensions

The listing is in the store, and the payment happens on your side.

- **Good for:** a small tool that saves time on a website people already use for work.
- **Not for:** products that need to read every page a person visits without a clear reason.
- **What it costs:** Chrome asks for a [one-time registration fee](https://developer.chrome.com/docs/webstore/register), which Chrome's own page gives as [5 USD](https://developer.chrome.com/docs/extensions/whats-new). The store [stopped processing payments](https://groups.google.com/a/chromium.org/g/chromium-extensions/c/XLeZ6iKiuVI) in 2021, so you use your own payment provider and pay its fee. If basic features need payment, [your description must say so](https://developer.chrome.com/docs/webstore/program-policies/accepting-payment/), and you, not Google, are the seller.
- **Real example:** Ajay Goel built GMass, an email tool that lives inside Gmail as a Chrome extension. In 2018 [Built In Chicago reported](https://www.builtinchicago.org/articles/gmass-gmail-marketing-tool) that it was free up to a number of emails, with a monthly plan for people who send more.
- **First step today:** [register your developer account](https://developer.chrome.com/docs/webstore/register) and write one sentence that says what the extension does.
- **What goes wrong:** the paid check runs only inside the extension, where anyone can edit it. Check the licence on your server.

**Prompt**

```text
Look at this project and turn its most useful action into a Chrome extension, or improve the extension if one exists. Ask for the fewest permissions possible and explain each one in plain words. Choose a free limit and one paid plan. Build checkout with my payment provider in test mode, and check the licence on the server, not only in the browser. Write the store title, description, privacy text and a list of five screenshots. The description must say what is paid. Check your work: load it unpacked, test free, paid, expired and offline states, and compare it with current Chrome Web Store policies. Ask me before paying, submitting or publishing. Finish with what only I can do.
```

## Shopify App Store

Apps for shops that already pay for software.

- **Good for:** a tool that solves one shop problem: returns, stock, reviews, bundles, reports or shipping.
- **Not for:** general tools with no real link to a shop's orders, products or customers.
- **What it costs:** [19 USD, one time](https://shopify.dev/docs/apps/launch/distribution/revenue-share), for each Partner account. Shopify takes 0% of your first 1,000,000 USD in lifetime app revenue and 15% after that. Very large companies pay 15% from the start. A 2.9% processing fee and tax apply to all billing. You [must charge through Shopify's billing](https://shopify.dev/docs/apps/launch/shopify-app-store/app-store-requirements), not your own checkout.
- **Real example:** Shopify's blog tells how [one developer, Gil Greenberg](https://www.shopify.com/partners/blog/checkoutblocks), ran Checkout Blocks alone and reached hundreds of merchants in 46 countries.
- **First step today:** read the [App Store requirements](https://shopify.dev/docs/apps/launch/shopify-app-store/app-store-requirements) and mark each line that your product fails today.
- **What goes wrong:** the app uses an outside payment page, or the shop can't change its plan without writing to support. Both fail review.

**Prompt**

```text
Look at this project and decide which single problem it can solve for a Shopify shop. If there is no honest fit, say so and stop. If there is, build the smallest embedded app for it in a development store. Request only needed data access. Add one free plan and one paid plan through Shopify's own billing in test mode, with upgrade, downgrade and reinstall working. Write the listing: name, short pitch, benefits, pricing text and screenshot list. Check your work: run the install, billing and uninstall flows, then go through the current App Store requirements one by one and show pass or fail. Ask me before paying, submitting or contacting anyone. Finish with what only I can do.
```

## WordPress plugins and themes

A free version in the directory, a paid one on your site.

- **Good for:** features that site owners need for years, such as forms, search, backups, booking or shop tools.
- **Not for:** people who want to lock the free code behind a key. The directory does not allow it.
- **What it costs:** WordPress.org gives [free hosting](https://developer.wordpress.org/plugins/wordpress-org/) for plugins in its directory. The [plugin guidelines](https://developer.wordpress.org/plugins/wordpress-org/detailed-plugin-guidelines/) do not allow trial plugins. All code in the free plugin must work fully. Paid code belongs in a separate add-on on your site, or in a real online service. Themes must be [fully GPL-compatible](https://make.wordpress.org/themes/handbook/review/required/). To sell the paid part you need a checkout. For example, Freemius [charges 3.8% + 0.50 USD](https://freemius.com/help/faq/pricing/) for each sale plus gateway fees, and more for WordPress products.
- **Real example:** Yoast gave its SEO plugin away for free for years. Its [own history](https://yoast.com/looking-back-at-almost-a-decade-of-yoast/) says it earned nothing from plugins until 2012, when it sold a first paid add-on. The premium version came in 2014.
- **First step today:** check your plugin against the guidelines, then open the [plugin upload page](https://wordpress.org/plugins/developers/add/).
- **What goes wrong:** the free plugin fills the dashboard with upgrade banners. Keep the offer on your own settings page.

**Prompt**

```text
Look at this project and plan a free WordPress plugin with a separate paid add-on. Decide which features are useful enough alone to be free, and which ones a business would pay for. The free plugin must work fully, with no trial limits and no locked code. Put all paid code in the add-on. Build both, with licence checks and checkout in test mode for the add-on only. Write the readme.txt, the sales page text and a price table. Check your work: run the official Plugin Check tool, test on a clean WordPress install, and compare it with the current directory guidelines. Ask me before you submit, publish or pay. Finish with what only I can do.
```

## Apps inside ChatGPT, Claude, Slack and other platforms

Be the tool people find inside the app they use all day.

- **Good for:** a product that already has accounts and an API, so people can use it by asking for a result.
- **Not for:** selling a new digital subscription inside ChatGPT. The rules do not allow that today.
- **What it costs:** the rules matter more than the fees here.
  - **ChatGPT:** OpenAI's [plugin guidelines](https://developers.openai.com/plugins/plugin-guidelines) allow sales of physical goods only. People can sign in to a paid account they already have, but you can't show plans or link to an upgrade.
  - **Claude:** you need a [paid Claude plan to submit](https://claude.com/docs/connectors/building/submission). The [directory policy](https://support.claude.com/en/articles/13145358-anthropic-software-directory-policy) does not allow ads or sponsored content.
  - **Slack:** you [may charge for your app](https://docs.slack.dev/slack-marketplace/slack-marketplace-app-guidelines-and-requirements/) if payments are secure and the billing terms are clear. You need [10 installs on active workspaces](https://docs.slack.dev/changelog/2026/09/01/slack-marketplace-install-requirement/) before and during the review. Slack has changed this number before, so check it again.
- **Real example:** Donut built its business [first inside Slack](https://slack.com/blog/developers/donut-built-slack-first-business). It introduces teammates to each other through direct messages.
- **First step today:** write the three requests a user would type, then read the [ChatGPT submission steps](https://developers.openai.com/plugins/deploy/submission) or the [Claude ones](https://claude.com/docs/connectors/building/submission).
- **What goes wrong:** the reviewer can't log in. Give a test account that works without a code from email or SMS.

**Prompt**

```text
Look at this project and choose the one platform that fits it best: ChatGPT, Claude or Slack. Open that platform's current submission rules and quote the rule about payments. Then build the smallest useful integration with three to five actions. Use OAuth for user accounts, and mark which actions only read and which ones change data. Keep payment on my own site where the rules require it, and do not advertise plans inside the chat if that is not allowed. Write the listing, privacy text, test account notes and test cases. Check your work: run every test case twice, including wrong input and an expired login. Ask me before submitting, publishing or paying. Finish with what only I can do.
```

## Templates

Sell Notion, Figma, Framer, Webflow and spreadsheet templates.

- **Good for:** people who already built a system, page or sheet for themselves that others ask to copy.
- **Not for:** one more general planner that looks like hundreds of free ones.
- **What it costs:** every store is different.
  - **Notion:** [8% + 0.40 USD](https://www.notion.com/help/selling-on-marketplace) for each sale, and Notion must approve you first.
  - **Framer:** you [keep 100%](https://www.framer.com/help/articles/how-the-creator-program-works/), but you [bring your own checkout page](https://www.framer.com/help/articles/accept-payments-in-the-community/).
  - **Webflow:** creators [receive 95%](https://webflow.com/updates/template-creator-enhancements) of each sale.
  - **Figma:** a 15% fee, but Figma is [not approving new sellers of paid files](https://help.figma.com/hc/en-us/articles/12067637274519-About-selling-Community-resources) at this time.
  - **Spreadsheets:** sell them through a digital goods store. See the next section.
- **Real example:** Thomas Frank sells Notion templates for creators and for personal planning. Frank [wrote that the team sold 1 million USD](https://typefully.com/TomFrankly/dollar1-million-in-notion-template-sales-kuFT0iD) of templates in 2022. This is Frank's own number, and it is not typical.
- **First step today:** remove your private data from one system you use every week, then read [Notion's selling page](https://www.notion.com/help/selling-on-marketplace) or [Framer's publishing guide](https://www.framer.com/help/articles/how-to-publish-a-template/).
- **What goes wrong:** the buyer opens the template and doesn't know where to start. Add a short start page and sample data.

**Prompt**

```text
Look at this project and find the part another person would copy: a workflow, page, sheet or design. Pick one template idea for one type of buyer. Choose the best store and open its current fees and seller rules before you decide. Build the template with a start page, sample data and a three-step guide. Remove all my private data and anything I don't have the right to resell. Write the title, description, price options, refund text and a list of six preview images. Check your work: copy it into an empty account or file, follow only the guide, and note every place where you get stuck. Ask me before publishing or paying. Finish with what only I can do.
```

## Digital goods stores

Gumroad, Etsy and others handle checkout and files.

- **Good for:** files with a clear use: guides, icon sets, sound packs, code kits, printables and sheets.
- **Not for:** products that need user accounts, regular updates and support like a SaaS.
- **What it costs:** Gumroad takes [10% + 0.50 USD](https://gumroad.com/help/article/66-gumroads-fees) for direct sales, plus card processing, or a flat 30% when its Discover page brings the buyer. Etsy takes [0.20 USD for each listing and 6.5% of each sale](https://www.etsy.com/legal/fees/), plus payment processing. Some new shops also pay a set-up fee, and Etsy ads can add another fee. On Etsy you [must say when AI helped make the item](https://help.etsy.com/hc/en-us/articles/360024112614-What-Can-I-Sell-on-Etsy), and [AI prompt bundles do not qualify](https://www.etsy.com/legal/creativity/). Since October 2026, [guides, patterns and recipes written by AI are not allowed](https://www.etsy.com/seller-handbook/article/1522733284810) on Etsy.
- **Real example:** Philip Kiely sold the book "Writing for Software Developers" on Gumroad. The [Indie Bites podcast](https://indiebites.transistor.fm/episodes/making-20k-in-24-hours-selling-a-book-on-gumroad-philip-kiely-gumroad) reported 20,000 USD of sales in the first week. Kiely worked at Gumroad then, and this is not a typical result.
- **First step today:** choose one file you already have, and read the [Gumroad fee page](https://gumroad.com/help/article/66-gumroads-fees) or [Etsy's guide to digital downloads](https://www.etsy.com/seller-handbook/article/47330319230).
- **What goes wrong:** the price is so low that the fixed fee takes a large part of it. Calculate what you keep before you set the price.

**Prompt**

```text
Look at this project and list the files or knowledge in it that could be sold as one digital product. Pick the best one and explain who buys it and why. Open the current fee and AI rules of Gumroad and Etsy and choose one. If the store bans AI-written guides, use only text I wrote. Make the file set with a readme and a licence. Show what I keep at three prices, step by step. Write the product page, refund text and an honest note about AI use. Check your work: open every file from a fresh folder, and recalculate the table once. Ask me before publishing, paying or emailing anyone. Finish with what only I can do.
```

## Deal sites

Many first customers at once, for a deep discount.

- **Good for:** a finished SaaS with low cost per user and a team ready to answer many support questions.
- **Not for:** AI products where every user costs you money each month and there is no usage limit.
- **What it costs:** AppSumo has [no upfront fee](https://sell.appsumo.com/). On its open program, Radar, [you keep 90%](https://sell.appsumo.com/p/promotion) when a new AppSumo buyer comes from your own link. For all other sales you keep 25% to 50%, and the share grows with your revenue. Your first tier must cost [49 USD or less](https://sell.appsumo.com/p/faq), and it must be the lowest price anywhere. January sales are paid in early April. Refundable products follow a [60-day refund window](https://appsumo.com/partner-terms/listing-policy/).
- **Real example:** Pretty Prompt calculated its worst-case API costs before its deal. AppSumo's [case study](https://appsumo.com/blog/prettyprompt) reports more than 5,200 purchases. AppSumo sells these deals, so read it as its own marketing.
- **First step today:** calculate what one heavy user costs you in a year, then read the [partner questions page](https://sell.appsumo.com/p/faq).
- **What goes wrong:** you sell unlimited use for life. You must [keep serving those buyers](https://help.appsumo.com/article/684-understanding-your-commitment-to-sumo-lings) as long as the product can pay its bills. A future owner must do the same or refund them.

**Prompt**

```text
Look at this project and tell me honestly if a lifetime deal is safe for it. Find every cost that grows with users: AI calls, storage, email and support. Calculate the yearly cost of a light, normal and heavy user, step by step. If the deal could lose money, say so and suggest a yearly deal instead. If it is safe, design three tiers with hard usage limits, build code redemption in test mode, and write the deal page and ten support replies. Open AppSumo's current terms and list each rule we must follow. Check your work: redeem, upgrade, refund and reuse a code in tests. Ask me before applying, sending or publishing. Finish with what only I can do.
```

## AI model and agent marketplaces

List models, agents, prompts and skills where builders shop.

- **Good for:** a tool that does one job from start to finish and can be billed for each run or result.
- **Not for:** a thin wrapper around another model with no data, testing or workflow of its own.
- **What it costs:** each place pays in a different way.
  - **Apify Store:** you [receive 80% of revenue](https://docs.apify.com/platform/actors/publishing/monetize/pay-per-event) from pay-per-event tools, and platform costs are taken from your part.
  - **PromptBase:** it takes [20% of marketplace sales](https://promptbase.com/help/fees). Sales from your own link can have a lower fee, so read the conditions.
  - **Hugging Face:** we found no built-in checkout for model authors. You can [ask people to request access](https://huggingface.co/docs/hub/models-gated) to a model, and sell a commercial licence or hosting on your own site.
- **Real example:** Olivier Reynaud published 98 tools on Apify. In [a post on Apify's blog](https://blog.apify.com/building-98-actors-on-apify-store/) Reynaud reported 2,500 total users and 855 monthly users after six months.
- **First step today:** search [Apify Store](https://docs.apify.com/actors/store) for the job your agent does, and read the reviews of the tools that already do it.
- **What goes wrong:** the tool works on your computer but fails on the platform. One of Reynaud's tools failed this way without an error message and got a one-star review.

**Prompt**

```text
Look at this project and find one job it does that another builder would pay for on each run. Compare Apify Store, PromptBase and Hugging Face using their current official pages, and pick one. Package the job with clear inputs, clear outputs, a cost limit and useful errors. Use only data we have the right to use, and never collect personal data. Propose a price per result, and show the cost of one run step by step. Write the listing, three examples and a licence. Check your work: run it on the platform with normal, empty and wrong input, then compare the output with the listing. Ask me before publishing or paying. Finish with what only I can do.
```

---

None of this works until people see the product. Do it yourself with [Get the first buyers](first-buyers.md), or let [Moat Media](https://moat-media.com), the agency behind this repo, run the launch.

[All 85 ways](../README.md) | Next guide: [Earn from a game](games.md)
