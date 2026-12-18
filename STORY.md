## Theme Track — Rethinking Waste

**The waste problem:** every week, households throw out food they bought with the intention of eating. Most of it did not spoil on the shelf; it sat in the fridge until the evening it became unusable. Second Plate targets that specific moment. It starts from what is already in the kitchen and puts recipes that use the items closest to spoiling at the top of the list, so "what's for dinner" becomes the moment the food gets used instead of the moment it gets binned.

**How we would measure whether it worked:** each "I cooked this" press is a meal that used at least one ingredient the household had on hand. Over a two-week pilot, we would compare (a) the number of meals cooked from on-hand ingredients, (b) the weight of food binned at the end of each week (kitchen scale, a cheap and honest measure), and (c) the share of "needs using" items actually used before their date. Success is a measurable drop in weekly bin weight against the household's own baseline, and an increase in the number of urgent items used. The counter in the app is the first of those; the scale is the one that decides.

## Inspiration

The crisper drawer is where good intentions go to die. A household buys a week of vegetables, eats about four dinners, and on Sunday finds a soft pepper and a sad half-cabbage. The information needed to prevent that was already there — the food was in the kitchen — but the question "what can I make right now" is asked too late.

Recipe apps start from a craving and send you shopping. Second Plate starts from the opposite end.

## What it does

Tap the ingredients in your kitchen. Tap one twice to mark it "needs using soon". Second Plate ranks 24 everyday recipes by the share of their ingredients you already have, lifting any recipe that uses something urgent. Each recipe shows what it uses, what it saves, and what is missing, plus how long it takes.

Every "I cooked this" press adds to a meals-rescued counter. The kitchen lives in a share link or in local storage, so it works offline and keeps its state between visits.

## How we built it

One HTML file, no dependencies. Ingredients are grouped and toggle through three states: none → have → urgent. Recipes are scored on coverage plus an urgency lift, and ties break toward the recipe that uses more urgent items.

Two decisions shaped the interface. First, the ingredient grid has to be visible while you cook — no search-only flow. Second, missing items are shown rather than hidden: telling someone "you need a pepper for this" is more useful than silently dropping the recipe.

## Challenges we ran into

**Urgency needs to be visible, not remembered.** The first version let you mark urgent items but they stayed buried in a list of seventy. The three-state chip (green have, orange soon) made the state part of the thing you were already looking at.

**A click that changes itself.** Tapping a chip re-rendered the whole grid, and on a phone the chip under your thumb moved. The fix was to keep the layout stable as states change and to update the summary counters in place rather than re-rendering the header.

**The ingredients you do not have.** Recipes built only from what you have are rare, so the ranking had to tolerate 50–70% matches without the screen feeling like a list of failures. Partial matches are shown in amber and the missing items in grey, so a 67% recipe still reads as a candidate.

## Accomplishments that we're proud of

A complete meal-rescue tool in one file, working offline, in fifteen minutes of use. It ranks by what you actually have, shows the gap honestly, and keeps a simple count of meals cooked. No account and no analytics.

## What we learned

The hard part of reducing food waste is not information — it is timing. The same recipe is helpful on Monday and useless on Sunday. Anything that makes the timing visible has a chance of changing behaviour; anything that asks the user to plan ahead does not.

## What's next for Second Plate

Quantity tracking so a half-onion and three onions are different. A weekly "what will spoil" view. Sharing a kitchen between flatmates. And a printed shopping list that is generated from the gaps in the week's meals rather than from a recipe you found online.

## Built with

`html` · `css` · `javascript` · `no dependencies` · `offline-first`

## Try it out

- Live: https://shiyuzhifei.github.io/second-plate/
- Code: https://github.com/shiyuzhifei/second-plate
- Demo video: _to be added_

## Disclosure

Built 18 December 2026 for Arbiter Hacks V1, Theme Track. An AI coding agent worked as pair programmer on the rules, the interface and the copy; every behaviour was tested in a real browser. No template, no starter repo, no code from another project.
