# Market Research

**Find out how people solve a problem today and where they get stuck before deciding what to offer and whom to help.**

Suppose Sunset Jazz takes place in an underground theater with poor reception at the door. The ticket app lets people save tickets in advance. Do people who already have a digital ticket need a guide to saving it before they arrive?

## Who had trouble at the door?

If you can’t access the venue’s help log, look for [Clues to User Needs](../../principles/need-signals/README.md) in guides to similar venues. Check those leads with people who have visited this theater.

If you have the log, review requests for help at the last show in the same theater. Separate “My barcode won’t load without a signal” from login problems and missing transfers. Count each person once, even if they asked for help several times.

What share of digital ticket holders at the door asked for help because of poor reception? Recruiting only from the help log introduces [sampling bias](../../principles/sampling-bias/README.md). Some people may have struggled without asking for help.

Invite people at different entrances. Use [Surveys](../../principles/surveys/README.md) to ask whether they opened the wallet before leaving home. Ask separately whether they saved a ticket in advance. Use [Audience Segmentation](../../principles/audience-segmentation/README.md) to recruit both people who saved tickets in advance and people who didn’t.

Ask attendees to walk you through what happened between arriving at the door and scanning their tickets. Look for [pain points](../../principles/pain-points/README.md) a help log might miss, like a trip upstairs for a signal. If someone waited for a friend, ask why they went in together. They may have [unmet needs](../../principles/unmet-needs/README.md) a saving guide can’t address, such as entering separately.

## What else could they do?

Give each [alternative](../../principles/alternatives/README.md) the same test. Start online at home, go offline at the door, then close and reopen the app. Can you bring up a barcode the scanner accepts? The two competitors below are fictional. In [Competitive Analysis](../../principles/competitive-analysis/README.md), use test tickets to check which steps each app requires in advance.

| Option | What the attendee needs to do in advance | What they might miss |
| --- | --- | --- |
| Current ticket wallet | Tap “Save to phone” and wait for “Saved.” | Seeing the ticket in the list can make it look ready. |
| App A saves on first open | Open the ticket once while online. | Someone who only checked their order may never have opened the ticket. |
| App B emails a ticket | Save the attached file and find it on the phone at the door. | The email may open even if the file is missing. |

If people take screenshots, investigate [User Motivation](../../principles/user-motivation/README.md). Did they need an offline backup or a way to send a ticket to a friend arriving later? Ask whether staff actually scanned one last time. Check the venue’s entry rules before recommending this option.

## What would rule out a guide?

Start each [behavioral interview](../../principles/behavioral-interviews/README.md) by asking “Think back to the last show you attended. What did you do to get ready between buying the ticket and going in?” If they mention opening the wallet, ask what they saw and what they did next.

Next, [observe the task](../../principles/task-observation/README.md). Hand the participant a test ticket and ask them to show how they would get ready. Let them decide when they’re done before mentioning offline access.

If they stop when the ticket appears, ask what they expect to see without a signal. Have them go offline and reopen the app to [compare their prediction with what actually appears](../../principles/cross-checking/README.md). Reconnect and give them a fresh test ticket and a one-line reminder to save it. Can they finish without further help?

- **Try a guide** · Several people assumed that an issued ticket was already saved. With the reminder, they saved the ticket and opened the barcode offline.
- **Fix the product first** · People knew to save and saw “Saved,” but the barcode still failed to load offline on that phone. This is a [counterexample](../../principles/counterexamples/README.md) to the promise that a saved ticket always works offline.
- **Change channels** · People first opened the wallet downstairs. A reminder there would arrive too late.

## What goes into the research summary?

Separate what you saw from what you recommend and what remains uncertain. If the first pattern holds, this is a useful starting point for [Content Planning](../planning/README.md).

> Some people put their phones away as soon as they saw their seat number. They expected to be able to show the barcode at the door. Try a short reminder beside the ticket. The interviews uncovered a misunderstanding. We still need to test whether the reminder helps more people save before they leave.

If the editor can make only one change, include the best alternative to the wallet reminder in the brief. Use [Opportunity Cost](../../principles/opportunity-cost/README.md) to check whether that alternative deserves priority.

To find out whether attendees save tickets on their own next time, first check for an [opportunity to use the feature again](../../principles/repeat-use/README.md). Have they bought another digital ticket they needed to show offline?

## Which theaters should you approach first?

Suppose guests can show their barcodes, but the theater’s scanners can’t verify them offline. Should you offer theaters a paid offline verification service?

In this simulated study, follow [Finding Users](../../principles/finding-users/README.md) to reach ushers through last month’s local show listings. Ask each theater’s front desk to forward the invitation to the ushers on duty. Ask ushers about internet access at the entrance and managers about who buys ticketing tools.

Use [Audience Segmentation](../../principles/audience-segmentation/README.md) to identify theaters that lack a fixed internet connection at the entrance and can buy their own tools. The [Market Size](../../principles/market-size/README.md) estimate gives you 16 theaters. A check of [Purchasing Power](../../principles/purchasing-power/README.md) confirms that ten can afford ¥300 a month.

Review shift logs with ushers at those ten theaters. Can they admit everyone on time using a printed list during an outage? Use [Essential Needs](../../principles/essential-needs/README.md) to assess the consequences of delays. Where the stakes are similar, compare [Need Frequency](../../principles/need-frequency/README.md) and check next month’s schedules.

> Theater A needed offline checks at six shows in the past 30 days. If the printed list delayed entry and A has several shows next month, invite A to try the service first. If the list always worked in time, investigate other venues first.

During the trial, compare staff time spent on manual checks and offline scans. Include the time ushers need to learn the tool when assessing [User Value](../../principles/user-value/README.md).

## Should you launch the paid service now?

Check three questions before approaching the theaters on your list.

| What to check | What could change the decision? |
| --- | --- |
| Estimate [Market Growth](../../principles/market-growth/README.md) using comparable sources. | If a new platform simply listed existing venues, you can’t count on finding more buyers next month. |
| Identify leading suppliers through [Market Concentration](../../principles/market-concentration/README.md) and check [Market Entry Timing](../../principles/market-entry-timing/README.md). | If a contract blocks other tools, record its renewal date and exclude the venue from next month’s orders. |
| Test [Differentiation](../../principles/differentiation/README.md) by showing managers how each tool handles a shift change. | If the current tool also syncs automatically, check what other difference might affect the purchase. |

Test [Willingness to Pay](../../principles/willingness-to-pay/README.md) at the ten theaters with enough budget. In the simulated responses, six signed orders, two requested only a free trial and two declined.

> **Honor signed orders and hold off on expansion.** In [Unit Economics](../../principles/unit-economics/README.md), monthly fixed costs are ¥1,600. Each theater pays ¥300 per month and adds ¥100 in variable costs. Breaking even requires 1,600 ÷ (300 − 100) = 8 theaters. Even if all six pay, the shortfall is ¥400 that month. Budget for the gap. Ask the two trial prospects what results would justify paying full price. Reconsider expansion when eight theaters pay full price in the same month and costs still match the estimate.

[Reading Guide · Market Research](../../resources/reading/research.md) Who else can you learn from beyond support requests?
