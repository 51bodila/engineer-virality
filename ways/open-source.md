# Earn from open source

Fees and rules were collected on December 25, 2026. They change, so open the linked page before you decide.

## GitHub Sponsors and donations

People and companies support the work every month, and you keep the code free.

- **Good for:** projects that other developers already use every week, and maintainers who post regular updates.
- **Not for:** a new repo with no users. A sponsor button does not bring visitors.
- **What it costs:** GitHub takes no fee from sponsorships by personal accounts. Sponsorships from organization accounts cost [up to 6%](https://docs.github.com/en/sponsors/sponsoring-open-source-contributors/about-sponsorships-fees-and-taxes): 3% for the card and 3% for GitHub. You can publish [up to 10 monthly and 10 one-time tiers](https://docs.github.com/en/sponsors/receiving-sponsorships-through-github-sponsors/managing-your-sponsorship-tiers). If your project needs a shared bank account, Open Source Collective takes a [10% host fee](https://docs.oscollective.org/how-it-works/fees) plus payment processor fees. You can also register your project on [thanks.dev](https://thanks.dev/), where companies fund the packages they depend on.
- **Real example:** Caleb Porzio, the author of Livewire, [wrote in 2020](https://calebporzio.com/i-just-hit-dollar-100000yr-on-github-sponsors-heres-how-i-did-it) that he passed $100,000 a year on GitHub Sponsors. This is his own number and it is not typical. [His sponsor page](https://github.com/sponsors/calebporzio) offers screencasts and releases that only sponsors get, not only a thank you.
- **First step today:** follow GitHub's guide to [set up Sponsors for your personal account](https://docs.github.com/en/sponsors/receiving-sponsorships-through-github-sponsors/setting-up-github-sponsors-for-your-personal-account).
- **What goes wrong:** the page says "support my work" and nothing else. People need to see what the money pays for and what they get.

**Prompt**

```text
Set up sponsorship for this project. First read the README, recent commits, issues and releases, and work out who uses it and why. Then write my GitHub Sponsors profile text, three monthly tiers and one one-time tier, a FUNDING.yml file, and a short README section that says what the money pays for. Only offer rewards I can deliver in under two hours a month. Check your work: every claim must match something in the repo, the YAML must be valid, and every link must open. Put the changes on a branch. Ask me before you publish, push or message anyone. End with a list of what only I can do, such as identity, bank and tax forms.
```

## Hosted version

The code is free. The version you run for people is paid, because they do not want to manage a server.

- **Good for:** tools that need a server, a database, backups and updates.
- **Not for:** small libraries, command line tools, or anything that runs well on the user's own computer.
- **What it costs:** your servers, your support time, and payment fees. In the US, Stripe lists [2.9% + 30¢ for domestic cards, and 0.7% of volume for subscriptions](https://stripe.com/pricing). Polar's free plan takes [5% + 50¢ per payment](https://polar.sh/resources/pricing), with an extra 1.5% for cards from outside the US. Polar is the [merchant of record](https://polar.sh/docs/merchant-of-record/fees), which means it is the legal seller to your customer.
- **Real example:** Coolify is free to host yourself with every feature. [Coolify Cloud](https://coolify.io/pricing) costs $5 a month for two servers, and [the team runs and updates the dashboard for you](https://coolify.io/docs/core/selfhosted-cloud-comparison). Plausible works in a similar way and says [subscriptions fund its development](https://plausible.io/docs/self-hosting).
- **First step today:** open [Stripe's pricing page](https://stripe.com/pricing) and compare its fees with your expected price and the server cost of one customer.
- **What goes wrong:** the price covers the server but not the support, the backups and the night when it breaks.

**Prompt**

```text
Prepare a paid hosted version of this open source project. First read the code and tell me what one customer needs: compute, storage, database, email. Then choose the simplest safe setup and build it: sign-up, separate data for each customer, subscription checkout in test mode, cancellation, daily backups and data export. Write a pricing page that compares self-hosting with hosting honestly. Show the cost per customer step by step, with a source for every price. Check your work: run the tests, prove that one customer cannot read another customer's data, restore one backup, and complete one test payment. Ask me before you spend money, deploy or publish. End with what only I can do.
```

## Open core

The base is open. Features that teams and companies need are paid.

- **Good for:** developer tools and business software where one person starts alone and a company joins later.
- **Not for:** projects where the paid part would have to be something every user needs.
- **What it costs:** there is no platform fee for the model itself. You pay normal payment fees, for example [5% + 50¢ on Polar's free plan](https://polar.sh/resources/pricing). You also need a clear line between free and paid. GitLab publishes [its rules for this](https://handbook.gitlab.com/handbook/product/product-processes/tiering-guidance-for-features/): the tier depends on who the likely buyer is, such as one developer, a manager or an executive.
- **Real example:** Sidekiq is a free background job tool for Ruby. Its author, Mike Perham, sells extra features and support as [Sidekiq Pro, listed at $995 a year](https://sidekiq.org/products/pro/), and a larger Enterprise version. He [says](https://www.indiehackers.com/interview/sidekiq-6e71309457) he first sold $50 commercial licences and that this brought in very little.
- **First step today:** read [Sidekiq's commercial FAQ](https://github.com/sidekiq/sidekiq/wiki/Commercial-FAQ) and note what is paid and what stays free.
- **What goes wrong:** moving a free feature behind a payment. Users feel cheated, and someone can copy the last free version and continue it. Charge for new things instead.

**Prompt**

```text
Plan and build an open core version of this project. First read the code, the licence, the issues and the feature requests. List every feature and mark who needs it: one person, a team or a company. Keep everything that is free today free. Choose one to three new paid features that a team would pay for, such as single sign-on, roles or audit logs. Build the first one in a separate private package with a licence key check, and write a price table. Check your work: the open version must install, run and pass all tests without the paid package. Ask me before you publish, push or change a licence. End with what only I can do.
```

## Two licences

The project is free under a strict open licence. Companies that want to keep their own code closed buy a commercial licence.

- **Good for:** libraries, SDKs and engines that companies build into their own products.
- **Not for:** projects with many outside contributors who never agreed to a second licence, or code that already uses a permissive licence such as MIT.
- **What it costs:** the open licence is free to use. Many projects choose [AGPL-3.0](https://choosealicense.com/licenses/agpl-3.0/). If someone changes the code and lets people use it over a network, they must offer those people the source code. You must hold the rights to all the code you sell. The GNU project explains that [you cannot give an exception for code written by other people](https://www.gnu.org/licenses/gpl-faq.en.html). Pay a lawyer to check the commercial licence text.
- **Real example:** iText, a PDF library, uses the AGPL. Customers who do not want to open their own application [can buy a commercial licence](https://kb.itextpdf.com/itext/if-itext-is-free-why-do-i-have-to-pay-for-it).
- **First step today:** list everyone who has written code in your repo, then read [The Legal Side of Open Source](https://opensource.guide/legal/).
- **What goes wrong:** you accept outside code without a contributor agreement. Later you cannot sell that code under the second licence.

**Prompt**

```text
Check if I can offer this project under two licences: AGPL-3.0 for open use and a paid commercial licence for closed products. First read the licence files, the git history and all dependencies. Make a table of every contributor and dependency, and say whether each one blocks the plan. If possible, draft the LICENSE change, a contributor agreement, a plain-English licensing page and a price table with reasons. Mark the commercial licence as a draft for a lawyer. Check your work: compare the contributor list with the full git log, and quote the exact licence line for each blocker. Do not change the licence, contact contributors or publish anything without my approval. End with what only I can do.
```

## Paid support

Companies pay for answers, fixes and guarantees. The code stays free for everyone.

- **Good for:** projects that companies run in production, where a bug costs them real money.
- **Not for:** hobby tools, or maintainers who cannot answer within a promised time.
- **What it costs:** mostly your time. If you bill through Stripe, one-time invoices cost [0.4% per paid invoice](https://stripe.com/pricing) on top of the payment fee. Companies can also pay through [GitHub Sponsors by invoice](https://docs.github.com/en/sponsors/sponsoring-open-source-contributors/paying-for-github-sponsors-by-invoice). The minimum there is $5,000 and GitHub keeps 3%.
- **Real example:** the curl project sends companies to wolfSSL for [commercial support](https://curl.se/support.html), and curl's founder Daniel Stenberg works on it. Filippo Valsorda started [Geomys](https://words.filippo.io/dispatches/geomys/), a small firm of Go maintainers that companies pay through retainers.
- **First step today:** add a short "Commercial support" page to your docs. Use [curl's support page](https://curl.se/support.html) as a model.
- **What goes wrong:** you promise a fast answer at any hour and you are one person. Promise working hours, one time zone and a first reply time you can keep.

**Prompt**

```text
Create a paid support offer for this project. First read the issues, discussions and releases from the last 12 months, and find what costs companies the most time: upgrades, bugs, security or setup. Then write a support page with two or three plans: price, first reply time, working hours, what is included and what is not. Draft a one-page agreement for a lawyer to check, an intake form, and a polite reply for companies that ask for free urgent help. Check your work: one person must be able to keep every promise, so show the hours per month step by step. Ask me before you publish or send anything. End with what only I can do.
```

## Bounties

Get paid for fixing listed issues in other people's projects.

- **Good for:** developers who read new code quickly and want paid work with a clear finish line.
- **Not for:** anyone who needs a stable income. Someone else may finish the same issue before you.
- **What it costs:** the platform may take a fee, and the rules differ. Algora's fee depends on the plan, so check [its pricing page](https://algora.io/pricing) first. On Opire the [minimum bounty is $20](https://docs.opire.dev/rewards/pricing). Opire tracks the reward, but the people involved arrange the payment, and [a claim is not paid automatically](https://docs.opire.dev/overview/getting-started).
- **Real example:** Golem Cloud keeps a [public bounty board on Algora](https://algora.io/golemcloud/home), where contributors earn when their pull requests are merged.
- **First step today:** open [Opire](https://app.opire.dev/home) or [Algora](https://algora.io/) and choose one issue in a language you know well.
- **What goes wrong:** sending quick AI-written pull requests that nobody tested. Maintainers close them and may block you. Read the project's rules on AI help, and say when you used it.

**Prompt**

```text
Help me earn one open source bounty honestly. First read my projects to learn which languages I know. Then find up to ten open bounties on Algora or Opire that match. For each one, show the reward, the date, who else is working on it, how payment works, and the project's rules on contributions and AI help. Skip projects that do not allow AI help. Recommend one. After I agree, reproduce the bug, write a failing test, fix it locally and draft the pull request text, including a note about AI help. Check your work: run the project's full test suite. Do not comment, claim or open a pull request without my approval. End with what only I can do.
```

## Grants and funds

Programs that pay for useful public software. You apply, agree on the work, and get paid for doing it.

- **Good for:** security, privacy, internet infrastructure, and libraries that many other projects depend on.
- **Not for:** closed products, or ideas with no public benefit.
- **What it costs:** applying takes time, and each program has its own rules.
  - **[GitHub Secure Open Source Fund](https://github.com/open-source/github-secure-open-source-fund):** $10,000 per project. You get $6,000 during the program, $2,000 after 6 months and $2,000 after 12 months. Applications are open on a rolling basis.
  - **[NLnet Restack](https://nlnet.nl/restack/guideforapplicants/):** first proposals from €5,000 to €50,000. The project needs a [strong European dimension](https://nlnet.nl/restack/eligibility/). The current call closes on [January 3, 2027 at 12:00 CET](https://nlnet.nl/restack/). NLnet [does not allow generative AI to write proposals](https://nlnet.nl/foundation/policies/generativeAI/2.0/), not even to translate or shorten them. It also limits AI in the funded work.
  - **[Sovereign Tech Fund](https://www.sovereign.tech/programs/fund):** for existing base technology with a history and a community. The proposed work must cost more than €50,000. New projects are not accepted.
- **Real example:** in October 2026 NLnet announced grants for [47 open source projects](https://nlnet.nl/news/2026/20261015-47-new-projects.html).
- **First step today:** read the requirements of the [GitHub Secure Open Source Fund](https://github.com/open-source/github-secure-open-source-fund) and check if your project fits.
- **What goes wrong:** sending the same general text to every fund, or using AI where the fund forbids it. Read the AI rules before you write one word.

**Prompt**

```text
Find grants that fit this open source project. First read the code, licence and README. Then open the official page of each fund and make a table: amount, deadline, who can apply, what they pay for, and their rules on AI help. Quote each rule with its link. Remove funds we do not qualify for. For funds that forbid AI writing, such as NLnet, give me only the official links and rules, and do not write, outline or edit any proposal text. For funds that allow it, draft the application with a work plan and budget. Check your work: open each link again and compare every number. Do not submit or send anything. End with what only I can do.
```

## Sponsors get it first

New features go to paying supporters first. Later, everyone gets them for free.

- **Good for:** active projects that ship new features often and already have some sponsors.
- **Not for:** security fixes, which everyone needs at the same time, or projects that release once a year.
- **What it costs:** GitHub Sponsors fees are the same as above: no fee for personal accounts and [up to 6% for organizations](https://docs.github.com/en/sponsors/sponsoring-open-source-contributors/about-sponsorships-fees-and-taxes). GitHub can [invite sponsors to a private repository and remove access when they stop](https://github.blog/changelog/2022-02-02-sponsors-only-repositories/). The repository must [belong to an organization](https://docs.github.com/en/sponsors/receiving-sponsorships-through-github-sponsors/managing-your-sponsorship-tiers), and only personal accounts can be invited.
- **Real example:** Material for MkDocs had a sponsors-only version called Insiders. Features became free for everyone when [monthly funding goals](https://github.com/squidfunk/mkdocs-material/blob/95ad78a4782ddb0125675e890e7c84f96b4c2df3/docs/insiders/index.md) were reached. In November 2025 the team [made every feature free and ended the model](https://squidfunk.github.io/mkdocs-material/blog/2025/11/11/insiders-now-free-for-everyone/) to work on a new product. The model can work for years, but it may not last forever.
- **First step today:** read GitHub's guide to [adding a private repository to a sponsor tier](https://docs.github.com/en/sponsors/receiving-sponsorships-through-github-sponsors/managing-your-sponsorship-tiers).
- **What goes wrong:** no clear date or goal for the public release. Then "early access" looks like a closed product. Write the rule in public and keep it.

**Prompt**

```text
Set up early access for sponsors of this project. First read the roadmap, open issues, release history and licence. Choose two or three planned features that are not urgent. Never hold back security fixes. For each feature, set a public rule for its free release: a date or a funding goal. Then write the sponsor tier text, a public page that explains the rule, and a release process that moves a feature from the private repository to the public one. Check your work: do a dry run on a test branch, and confirm that the public version builds without private code or secrets. Ask me before you create repositories, publish or invite anyone. End with what only I can do.
```

---

None of this works until people see the product. Do it yourself with [Get the first buyers](first-buyers.md), or let [Moat Media](https://moat-media.com), the agency behind this repo, run the launch.

[All 85 ways](../README.md) | Next guide: [Sell it or get it funded](sell-or-fund-it.md)
