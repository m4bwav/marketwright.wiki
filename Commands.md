`mkw.py` lives in `skills/marketwright/scripts/`. It does the checkable parts: sizes, dates, arithmetic, lint rules and word scans. The skill does the judgement. Output below is from 0.1.1 on Windows, Python 3.14, on 2026-11-03. Every command prints its sources.

## timeline

Milestones counted back from a release date, with Next Fest deadlines when you give its start date.

```sh
mkw.py timeline --release 2027-09-14 --nextfest 2027-06-14
```

```text
2027-04-29  submit the store page for review (7 business days ahead, Valve)
2027-05-10  Next Fest: demo submitted for review, to be in the press preview (5 weeks)
2027-05-10  latest day the Coming Soon page can go live: Next Fest needs a public page, set here with the demo review
2027-05-24  Next Fest: last day to submit the demo for review (3 weeks)
2027-06-03  Next Fest press preview starts (11 days before)
2027-06-14  Next Fest starts (one per game, ever; the game must still be unreleased when it ends)
2027-06-21  Next Fest ends
2027-09-07  set the launch discount now if you want one (10 to 40 percent, 7 to 14 days)
2027-09-14  RELEASE (press Release App yourself; wishlisters get an email)
sources: partner.steamgames.com/doc/store/coming_soon, /store/releasing, /marketing/upcoming_events/nextfest, /marketing/discounts (checked 2026-11-02)
```

## wishlists

What other games sold for a given wishlist count, from published medians. It is not a forecast for your game.

```sh
mkw.py wishlists --count 7000
```

```text
launch wishlists: 7000
  first week, median, Aug-Oct 2024 releases with 5k+ wishlists   ~735 sales  (x0.105; GameDiscoverCo via Game World Observer, 2024-12-06)
  first week, median, 2024-25 releases with 25k+ wishlists       ~1050 sales  (x0.15; GameDiscoverCo as cited by Inven Global, 2026-10-15)
  first month, average per wishlist, 2023-25 cohort (126 games)  ~1540 sales  (x0.22; Chris Zukowski's data via Inven Global, 2026-10-15 (was 0.45 for 2020-22))
  Next Fest median gain for a game at this size: 1006 wishlists (n=60; Zukowski survey of Feb 2026 fest)
these are medians of other games, not a forecast; quote a range and the source, never one number
```

## assets

Matches the PNG and JPEG files in a folder to Steam's asset sizes. An empty folder lists everything:

```sh
mkw.py assets art/
```

```text
MISS header capsule     920x430  
MISS small capsule      462x174  
MISS main capsule      1232x706  
MISS vertical capsule   748x896  
opt  page background   1438x810  
MISS library capsule    600x900  
MISS library hero      3840x1240 
opt  event cover        800x450  
opt  event header      1920x622  
MISS screenshots       0 at 1920x1080 or larger, 16:9 (need 5)
library logo is checked by eye: 1280 wide and/or 720 tall .png on transparency, no other words
source: partner.steamgames.com/doc/store/assets (checked 2026-11-02)
```

## lint

Checks a store page saved as JSON against Valve's written rules. Fields it reads: `short_description`, `capsule_text`, `tags`, `screenshots`, `trailers`, `first_trailer_gameplay`, `uses_ai`, `ai_disclosure`. It exits 1 when there is an error.

```sh
mkw.py lint page.json
```

with `page.json` holding `{"short_description":"Wishlist now! Visit www.saltlight.com","tags":["Indie"]}`:

```text
WARN  short description has a time-bound phrase (Wishlist now); Valve asks to avoid them
ERROR short_description links or names a website (www.); Valve bans links in the description
ERROR 1 tags; at least 5 are required before launch
ERROR 0 screenshots; at least 5 are required
WARN  no trailer; the first trailer autoplays muted and becomes the micro trailer
3 errors, 2 warnings. sources: partner.steamgames.com/doc/store/page/description, /store/tags, /store/assets/rules, /store/trailer, /gettingstarted/contentsurvey (checked 2026-11-02)
```

## ethics

Scans a plan for tactics a community would call slimy and prints the honest version of each. It exits 1 when anything is flagged. See [The ethics line](The-Ethics-Line).

```sh
mkw.py ethics plan.md
```

with `plan.md` holding "Week 1: post a devlog." and "Ask friends to leave a review in exchange for a free key." on two lines:

```text
line 2: reward for a review ('review in exchange for a free key')
  honest version: No reward of any kind for a review (Steam rule). Ask once, in a news post or newsletter, never in the game.
1 flagged. The scan finds words, not intent: still ask of every step, would this embarrass you if the community saw how it was done?
```

## communities

Communities for a genre from `kb/communities.json` (36 entries), each with its self-promotion rule and the date that rule was checked. `--general` adds the general indie spaces.

```sh
mkw.py communities --genre roguelike
```

```text
r/roguelikes             reddit    self-promo unknown    Named as a genre target by marketing guides. Traditional roguelikes focus. Rule not seen. | alive: 2026-11-03 RSS probe ok | rule checked 2026-11-02 (search)
r/roguelites             reddit    self-promo unknown    Rule not seen. | alive: 2026-11-03 RSS probe ok | rule checked 2026-11-02 (search)
r/roguelikedev           reddit    self-promo restricted Dev sub with weekly Sharing Saturday thread. Not verified. | alive: 2026-11-03 RSS probe ok | rule checked 2026-11-02 (search)
read each community's rules page yourself before posting; rules change and these were not all read live
```

"unknown" means the rule was not read on the community's own page yet. Read it yourself before posting.
