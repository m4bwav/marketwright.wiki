The ethics line is the product. marketwright helps a game reach the people who would love it, using only methods you could explain in public.

## What it refuses

- fake, swapped or rewarded reviews, and review prompts inside the game
- sock puppets and posting as a "fan" of your own game
- bought wishlists, followers, upvotes or views, and wishlist-for-wishlist swaps
- vote rings and brigading
- posting the same thing to dozens of communities
- trailers built from footage that is not the game
- fake scarcity and urgency without a real end date
- dark patterns
- paid or gifted coverage without disclosure, and keys handed out only for positive coverage
- hiding AI use that Steam's content survey asks about
- grey-market key sites

Ask for one of these and you get a plain no and the honest route to the same goal: ask for reviews in a news post, post as the developer, send keys with no conditions and ask creators to disclose.

## How it is checked

Every plan the skill writes is run through `mkw.py ethics` (see [Commands](Commands#ethics)). Each rule matches in either word order, and the tests carry flagged and honest sentences for every rule. The scan still matches words, not intent, so it also asks one question of every step: would this embarrass you if the community saw how it was done?

The rules behind it are in `skills/marketwright/kb/ethics.md`: Steam's review and key rules, the FTC rule on fake and paid reviews (16 CFR 465) and its endorsement guides, and each community's own rules.

Not legal advice.
