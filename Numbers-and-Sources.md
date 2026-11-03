Every number marketwright uses carries its source and the date it was checked. The sources:

- **Valve's Steamworks documentation** for rules and sizes: store page review times, Next Fest deadlines, capsule and screenshot sizes, tag minimums, discount rules, the content survey. These are rules, so the CLI states them flatly.
- **GameDiscoverCo** and **Chris Zukowski (How To Market A Game)** for wishlist and sales data. These are medians and averages of other games, so the CLI prints them as a range with the cohort and date, never as one number for your game.

The ratios move. Zukowski's first-month average per wishlist was 0.45 for 2020-22 releases and 0.22 for the 2023-25 cohort; `mkw.py wishlists` prints both so the drop is visible.

## Staying current

The skill is an evergreen unit: `skills/marketwright/evergreen.json` holds a check date and the claims that go stale (Next Fest dates, Valve rules, the ratios). When a claim is due, the skill says so and the research is redone from the primary source before the number is used again. `RESEARCH.md` in the skill folder lists the open questions.
