# Earn from a game

Fees and rules were checked on December 25, 2026. Platforms change them, so open the link before you decide.

## Paid game

One price on Steam, itch.io, consoles or phones. The player pays once and owns the game.

- **Good for:** a finished game with a clear hook that people understand from a short video.
- **Not for:** games that need a big crowd online from the first day.
- **What it costs:** Steam charges [$100 for each product](https://partner.steamgames.com/doc/gettingstarted/appfee). You get it back after the game reaches $1,000 in adjusted gross revenue. Steam keeps [30% of sales under $10 million](https://www.windowscentral.com/new-steam-policies-allow-successful-developers-keep-more-money), and [less above that](https://steamcommunity.com/groups/steamworks/announcements/detail/1697191267930157838). On itch.io you choose the store's share. [The default is 10%](https://itch.io/docs/creators/payments), plus a payment fee of about 2.9% and 30 cents per sale. Apple charges [$99 a year](https://developer.apple.com/programs/enroll/) for a developer account.
- **Real example:** LocalThunk made Balatro alone and put an early version on Steam. [PC Gamer tells the full timeline](https://www.pcgamer.com/games/card-games/the-official-balatro-timeline-documents-the-history-of-2024s-biggest-game-as-its-developer-went-from-obsessed-with-making-it-to-shocked-at-the-reception).
- **First step today:** start [Steamworks onboarding](https://partner.steamgames.com/doc/gettingstarted/onboarding). There is a waiting period between paying the fee and releasing the game. The page now says 21 days, and older copies say 30.
- **What goes wrong:** the store page goes up too late. Steam needs a public ["coming soon" page for at least two weeks](https://partner.steamgames.com/doc/store/coming_soon), and many games need much longer to collect wishlists.

**Prompt**

```text
Look at my game project first: genre, length, art, current build and platforms. Decide which store fits best, Steam or itch.io, and tell me why. Then write the full store page: short description, long description, tags, five screenshot ideas taken from real scenes, and a 30-second trailer script. Suggest one price and one launch discount, and compare them with five similar games, with links. Create a release checklist with dates that respect the store's waiting periods. Check that every feature in the text really exists in the build. Ask me before you pay a fee, publish or send anything. Finish with a list of steps only I can do, such as tax forms and identity checks.
```

## In-app purchases

The game is free or cheap, and players buy skins, levels, boosts and starter packs inside it.

- **Good for:** games people play many times, where a new look or more content has real value.
- **Not for:** short story games that people finish once.
- **What it costs:** Apple takes [15% in its Small Business Program](https://developer.apple.com/app-store/small-business-program/) if you earned up to $1 million in the past year. Google Play now depends on the country. In the US, UK, European Economic Area, Australia and Japan it is [10% on the first $1 million a year](https://support.google.com/googleplay/android-developer/answer/112622?hl=en), plus a 5% billing fee if you use Google's billing. In countries where the [new fees have not started](https://support.google.com/googleplay/android-developer/answer/16954621?hl=en), it is 15% on the first $1 million if you join the 15% tier, and 30% above that. On Steam, purchases must go through [Steam Wallet](https://partner.steamgames.com/doc/features/microtransactions/implementation). If you sell random items, [Google Play](https://support.google.com/googleplay/android-developer/answer/9858738?hl=en) and [Apple](https://developer.apple.com/support/downloads/terms/app-review-guidelines/App-Review-Guidelines-English-UK.pdf) both make you show the odds before the purchase.
- **Real example:** Path of Exile is free. Its [official page](https://www.pathofexile.com/game) promises it will never be "pay to win", and its [Steam page](https://store.steampowered.com/app/238960/Path_of_Exile/) says purchases are cosmetic.
- **First step today:** write down three things a happy player would want to buy, then read [Apple's guide to business models](https://developer.apple.com/app-store/business-models/).
- **What goes wrong:** the game sells power. Paying players win, the others leave, and then nobody is left to play against.

**Prompt**

```text
Read my game code and find the main loop, the progression and any currency. Suggest five items to sell that do not give an unfair advantage, with a price table and one starter pack. Pick the right billing system for my platform and add it in sandbox mode: product list, shop screen, purchase, restore purchases, and server or receipt checks. Do not add random boxes unless I ask, and then show the odds before purchase. Test a successful purchase, a cancelled one, a refund and a lost connection, and show me the results. Ask me before you publish anything or turn on real payments. Finish with what only I can do in the store console.
```

## Rewarded video ads

Players choose to watch an ad and get something back, such as an extra life or coins.

- **Good for:** free phone games with short rounds and a clear moment where help is welcome.
- **Not for:** Steam. Valve does not allow [rewarding players for watching ads](https://partner.steamgames.com/doc/marketing/advertising).
- **What it costs:** there is no price list, because the ad network keeps a part of the ad money. Google AdMob pays after your balance reaches [$100](https://support.google.com/admob/answer/2772208?hl=en). The player must [agree to watch, know the reward before the ad, and be able to skip it](https://support.google.com/admob/answer/7313578?hl=en). You can't give money as a reward.
- **Real example:** the phone version of Vampire Survivors launched for free with [ads the player can ignore](https://www.pcgamer.com/vampire-survivors-studio-says-it-couldnt-find-a-non-predatory-mobile-developer-so-it-did-the-job-itself). They gave a revive or extra gold.
- **First step today:** add one rewarded ad with Google's test ad ID. Use the [Android guide](https://developers.google.com/admob/android/rewarded) or the [iOS guide](https://developers.google.com/admob/ios/rewarded).
- **What goes wrong:** the developer taps real ads while testing. Google warns that this can suspend the account. Always use test IDs.

**Prompt**

```text
Look at my game and find two or three moments where a player would be glad to watch an ad, such as after losing or before a big level. Choose the best one and explain why. Add a rewarded ad there with the ad network's official test IDs only. Show the exact reward before the ad, add a clear "No thanks" button, and give the reward only after the network confirms it. Set a daily limit. Handle no internet, no ad available and an ad closed early, then test each case and show me the log. Ask me before you use live ad IDs or publish. Finish with what only I can do: ad account, tax details and privacy text.
```

## Banner and full-screen ads

Ads between levels, in free games with many players.

- **Good for:** simple free games with many short sessions.
- **Not for:** small audiences, slow story games, or [games on Steam](https://partner.steamgames.com/doc/marketing/advertising).
- **What it costs:** AdMob pays after [$100](https://support.google.com/admob/answer/2772208?hl=en). Full-screen ads may not appear [when the app opens or closes](https://support.google.com/admob/answer/6201362?hl=en), and there can be no more than one after every two player actions. On Google Play the player must be able to close them [after 15 seconds](https://support.google.com/googleplay/android-developer/answer/9857753). Rewarded ads that the player chose to watch may run longer. In games for children the limit is [5 seconds](https://support.google.com/googleplay/android-developer/answer/9893335?hl=en), and personalized ads are not allowed.
- **Real example:** Flappy Bird was free and earned from ads inside the game. Its creator, Dong Nguyen, [told Rolling Stone](https://www.rollingstone.com/culture/rs-gaming/the-flight-of-the-birdman-flappy-bird-creator-dong-nguyen-speaks-out-112457/) he had expected only a small income from them. He later removed the game himself.
- **First step today:** read Google's [recommended places for full-screen ads](https://support.google.com/admob/answer/6201350?hl=en) and mark the natural breaks in your game.
- **What goes wrong:** a banner sits next to a game button. Players tap it by accident, and [Google may stop your ads](https://support.google.com/admob/answer/6293636?hl=en) for invalid clicks.

**Prompt**

```text
Study my game's screens and list the natural breaks: end of a level, results screen, main menu. Decide where a full-screen ad and a banner can go without causing accidental taps, and where ads must never appear. Add them with official test IDs. Load ads early, show the full-screen ad before the "Next level" button, and set a minimum time between ads. No ads on launch, on exit or during play. If children may play, turn off personalized ads and follow the store's family rules. Run ten rounds, log every ad and check the log against the ad network's policy page. Ask me before you use live IDs or publish. Finish with what only I can do.
```

## Battle pass and seasons

A track of rewards that resets every season. Usually one track is free and one is paid.

- **Good for:** games with regular players who come back every week.
- **Not for:** a new game with few players, or a solo builder who can't make new rewards every season.
- **What it costs:** the store takes the same fee as for other in-app purchases. On Roblox you keep [70% of the Robux](https://create.roblox.com/docs/monetize-experiences) spent on your own passes, and there is a [free season pass package](https://create.roblox.com/docs/resources/feature-packages/season-passes) to start from. The larger cost is your time for each new season.
- **Real example:** Deep Rock Galactic made its [season pass free](https://www.pcgamer.com/deep-rock-galactic-adds-robo-baddies-and-a-big-data-heist-as-it-launches-a-free-season-pass) and sold a [separate cosmetic pack](https://www.windowscentral.com/deep-rock-galactic-season-1-launches-today-free-battle-pass-style-system-new-weapons-and-more). Players can also [go back to old seasons](https://www.gamingonlinux.com/2024/06/deep-rock-galactic-has-a-huge-new-season-coming-and-you-can-replay-old-seasons).
- **First step today:** read Roblox's [season pass design guide](https://create.roblox.com/docs/production/game-design/season-pass-design). The advice is useful outside Roblox too.
- **What goes wrong:** the pass needs too many hours. Players who paid and could not finish feel cheated and do not buy the next one.

**Prompt**

```text
Look at my game's progression, rewards and any player data I have. First tell me honestly if the game is ready for seasons. If yes, design season one: length, number of levels, a free track, a paid track, daily and weekly missions, and a price. Reuse art I already have where you can. Build it with test purchases only, with season data in one config file. A player who upgrades late must get all earlier paid rewards. Simulate a casual, a regular and a heavy player, and show how many days each needs to finish. Fix the numbers if the regular player can't finish. Ask me before you publish or charge anyone. Finish with what only I can do.
```

## Paid expansions

New chapters, maps or characters for people who finished the game and want more.

- **Good for:** a game with happy players who ask for more.
- **Not for:** a game with bad reviews or serious bugs. Fix those first.
- **What it costs:** Steam takes its normal share, because [DLC counts as revenue of the game](https://steamcommunity.com/groups/steamworks/announcements/detail/1697191267930157838). Each DLC needs [its own store page and review](https://partner.steamgames.com/doc/store/application/dlc). If you sell a season pass, you must [list every DLC with its expected date](https://partner.steamgames.com/doc/store/seasonpass), and Valve may refund players if you are very late. Players can ask for a [refund within 14 days](https://store.steampowered.com/steam_refunds/) if they played less than two hours after buying the DLC.
- **Real example:** Vampire Survivors sold its [first paid DLC for $2](https://www.gamesradar.com/quiet-goty-contender-vampire-survivors-says-yes-you-can-sell-good-dlc-for-dollar2), with new characters, weapons and a map.
- **First step today:** read your last 50 reviews and count what people ask for. Then open the [Steam DLC guide](https://partner.steamgames.com/doc/store/application/dlc).
- **What goes wrong:** players think the DLC was cut from the main game. Sell something clearly new, and keep fixing the base game for free.

**Prompt**

```text
Look at my game's content, code structure and the player reviews I give you. Find the three most common requests and suggest one small expansion I can finish in four to eight weeks. Describe exactly what is inside, what stays free, and a fair price compared with the base game. Build the DLC structure in the project: ownership check, content loading, and a menu entry for people who don't own it. Write the store page text. Test the game with the DLC, without it, and after a refund, and check that old save files still work. Ask me before you publish or announce anything. Finish with what only I can do in the store account.
```

## Web game portals

Portals host your browser game and share the ad money with you.

- **Good for:** small, fast games that make sense in the first seconds and run in a browser.
- **Not for:** heavy games with long downloads or a long introduction.
- **What it costs:** uploading is free, but you share the income. Poki splits it [50/50 for players it brings](https://sdk.poki.com/), and you keep 100% for players who come to you directly. That deal asks for [web exclusivity for several years](https://sdk.poki.com/deals), while Steam, phones and consoles stay open. Poki says its developer platform is in closed beta. CrazyGames shares ad income only from [ads shown through its SDK](https://docs.crazygames.com/requirements/ads/). It pays out from [€100](https://docs.crazygames.com/payouts/). New games there start with a [test period of 7 to 21 days](https://docs.crazygames.com/resources/basic-launch-metrics/) without income.
- **Real example:** solo developer Loïc Roger of Blumgi [moved from phone games to web games](https://poki.com/blog/developer-spotlight-blumgi-games-part-1). He [wrote on Poki's blog](https://poki.com/blog/blumgi-my-journey-on-the-web-how-i-reached-100m-players-in-2-years-as-an-indie-game-developer) that his games passed 100 million plays.
- **First step today:** make a web build and measure the first download. Compare it with the [Poki requirements](https://developers.poki.com/guide/requirements-quality) and the [CrazyGames requirements](https://docs.crazygames.com/requirements/intro/).
- **What goes wrong:** the developer signs an exclusive deal without reading it, and then can't put the game on another portal for years.

**Prompt**

```text
Check my game project and tell me if it can run well in a browser. Make a web build and measure download size, loading time and frame rate on a slow phone. Reduce the size until it fits the current requirements of Poki and CrazyGames, which you must read on their official pages. Compare the two portals: income share, exclusivity, tests and payout rules, and recommend one. Add that portal's SDK in test mode, with ads only at natural breaks and the sound muted during ads. Run the portal's own checking tool and fix every error. Prepare the title, description and cover ideas. Ask me before you upload or accept terms. Finish with what only I can do.
```

## Roblox and Fortnite

Build inside a platform that already has the players, the servers and the payments.

- **Good for:** social games that friends play together, with updates every week.
- **Not for:** games that need their own engine, their own brand or full control.
- **What it costs:** on Roblox you keep [70% of the Robux](https://create.roblox.com/docs/monetize-experiences) from your own passes. To change Robux into money you need at least [30,000 earned Robux](https://create.roblox.com/docs/en-us/production/monetization/developer-exchange.md), and the standard rate is $0.0038 for each one. In Fortnite you normally earn [50% of the V-Bucks value](https://dev.epicgames.com/documentation/fortnite/in-island-transactions-overview-in-fortnite?lang=en-US) of items sold on your island. Until January 31, 2027 it is 100%. Epic also pays for player engagement. You must be [at least 18 and meet a purchase rule](https://dev.epicgames.com/documentation/fortnite/fortnite-developer-program?lang=en-US). Epic pays out once you reach [at least $100 within 12 months](https://dev.epicgames.com/documentation/fortnite/developer-wallet-in-fortnite).
- **Real example:** Grow a Garden on Roblox was [first made by a teenager](https://www.news4jax.com/business/2025/07/30/millions-are-flocking-to-grow-virtual-gardens-in-viral-roblox-game-created-by-teenager/). Janzen Madsen's studio joined later, and he [told GamesBeat](https://gamesbeat.com/janzen-madsen-interview/) that they added weekly updates.
- **First step today:** choose one platform. Open the [Roblox monetization docs](https://create.roblox.com/docs/production/monetization) or the [Fortnite Developer Program page](https://dev.epicgames.com/documentation/fortnite/fortnite-developer-program?lang=en-US).
- **What goes wrong:** paid random items without clear odds. [Roblox](https://create.roblox.com/docs/production/monetization/paid-random-items) and [Fortnite](https://dev.epicgames.com/documentation/en-us/fortnite/in-island-transactions-restrictions-in-fortnite) both require the odds before purchase, and some countries block these items.

**Prompt**

```text
Look at my game and find the one part that is most fun with friends. Decide if it fits Roblox or Fortnite better, and explain the choice in five lines. Plan a small version I can test in two weeks. Write the real scripts, in Luau for Roblox or Verse for Fortnite: main loop, saving, one pass and two small purchases, all in test mode. Many players are children, so use no pressure, no fake timers and no paid random items. Check your plan against the platform's current rules and link each rule. Give me a test list for two players and fix what fails. Ask me before you publish or spend anything. Finish with what only I can do.
```

## Platform and publisher deals

A publisher or a subscription service pays you up front, and takes a share or certain rights in return.

- **Good for:** a game with a strong playable demo that needs money, testing or marketing to finish.
- **Not for:** an idea without a build, or a game you can finish and sell alone.
- **What it costs:** you pay with a share of income and some control. Read a real contract first. Raw Fury [published its own agreement](https://rawfury.com/developer-resources/) with a pitch deck template. An [analysis by GameDiscoverCo](https://newsletter.gamediscover.co/p/what-makes-for-a-good-game-publishing) explains who gets paid first in that agreement. For Xbox Game Pass you use the [ID@Xbox pitch form](https://developer.microsoft.com/en-US/games/publish/pitch). You need a signed NDA before you can pitch, and the funds are limited.
- **Real example:** the publisher Playstack found Balatro because [a scout checked new Steam releases every day](https://pcgamer.com/games/card-games/balatro-publisher-playstack-only-discovered-it-because-they-had-a-guy-checking-all-the-new-releases-on-steam-every-day-i-saw-the-game-the-day-it-went-up-on-steam). A public page can work as your pitch.
- **First step today:** download the Raw Fury [pitch deck template](https://rawfury.com/developer-resources/) and fill in the first three slides.
- **What goes wrong:** the developer signs without a lawyer. Check four points: who owns the game, when you get your first money, which costs are taken out first, and how you can leave.

**Prompt**

```text
Play or read through my game project and write an honest pitch: the hook in one sentence, main loop, what is finished, what is missing, budget, schedule and team. Leave a clear blank where you need a fact from me, and never invent numbers. Build a ten-slide pitch deck and a one-page summary. Find ten publishers or platform programs that released similar games in the last three years, with links to their official submission pages. Draft a short, different message for each one. Make a list of contract questions for my lawyer. Check every link and every claim about the game. Do not send anything until I approve it. Finish with what only I can do.
```

## Sell assets and source code

Sell your art, tools or the whole template to other developers. You already made them for your own game.

- **Good for:** clean, reusable parts: characters, sounds, shaders, editor tools, a full starter project.
- **Not for:** code that only works in your game, or anything that uses other people's assets.
- **What it costs:** publishing on the Unity Asset Store is free and you keep [70%](https://assetstore.unity.com/publishing/publish-and-sell-assets). Fab, Epic's store, gives you [88%](https://dev.epicgames.com/documentation/fab/publisher-get-started-in-fab?lang=en-US) and pays when you reach $100. On itch.io the store's share is [10% by default](https://itch.io/docs/creators/payments), plus payment fees. If AI made part of the asset, you must say so on [Unity](https://assetstore.unity.com/publishing/submission-guidelines) and use the ["CreatedWithAI" tag](https://www.fab.com/eula?lang=en) on Fab.
- **Real example:** Kenney gives away [single asset packs for free](https://kenney.nl/assets/generic-items) and sells [all of them in one bundle](https://kenney.itch.io/kenney-game-assets).
- **First step today:** choose one part of your game that another developer could use tomorrow, and read the [Unity submission guidelines](https://assetstore.unity.com/publishing/submission-guidelines).
- **What goes wrong:** the package contains a font, sound or plugin you have no right to resell. The store can reject it, and the owner can make a claim.

**Prompt**

```text
Scan my game project and list the parts other developers could reuse: art, sounds, tools, systems or the whole template. For each one, check the licence of every file and library inside, and remove anything I can't resell. Pick the best candidate and turn it into a clean package: clear folders, a demo scene, setup guide, changelog and licence. Remove API keys, passwords and personal data. Compare Unity Asset Store, Fab and itch.io, then suggest a store and a price. Write the listing and mention any AI-made parts. Install the package in an empty project, follow your own guide and fix every error. Ask me before you upload or publish. Finish with what only I can do.
```

---

None of this works until people see the product. Do it yourself with [Get the first buyers](first-buyers.md), or let [Moat Media](https://moat-media.com), the agency behind this repo, run the launch.

[All 85 ways](../README.md) | Next guide: [Earn from videos and cartoons](video-and-cartoons.md)
