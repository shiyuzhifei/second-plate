# Second Plate

Cook what you already have. Tap the kitchen, mark what needs using, get recipes ranked by how much of it they use.

**Live:** https://shiyuzhifei.github.io/second-plate/

## How it ranks

A recipe scores the share of its ingredients you already have, plus a lift for every "needs using" item it saves. Missing items stay visible so a 67% match is still a decision you can make.

## Files

```
index.html      the whole app, no dependencies
STORY.md        the Devpost story, including the Theme Track paragraph
DEMO_SCRIPT.md  the two-minute demo script
```

## State

The kitchen lives in `localStorage` and in a share link. "I cooked this" increments a meals counter. Nothing is uploaded.

## Limits

- 24 recipes, no quantities, no nutrition.
- "Meals rescued" counts presses, not grams. The real measure is the kitchen scale.

## Disclosure

Built 18 December 2026 for Arbiter Hacks V1, Theme Track, with an AI coding agent as pair programmer. No template, no starter repository.
