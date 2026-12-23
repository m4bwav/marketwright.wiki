<!-- wikiwright commands: written from the tool's own help. Run the command again instead of editing. -->

Every command of `mkw.py` 0.4.10, printed from the tool's own help.

| command | what it does |
|---|---|
| [`assets`](#assets) | match images to Steam's asset sizes and list what is missing |
| [`timeline`](#timeline) | milestones back from a release date: Next Fest, reviews, sales to avoid |
| [`wishlists`](#wishlists) | first-week and first-month sales ranges from published ratios |
| [`lint`](#lint) | check a Steam page against Valve's written rules |
| [`ethics`](#ethics) | flag tactics in a plan that a community would call slimy, with the honest version |
| [`communities`](#communities) | communities for a genre, with their self-promotion rule and its check date |

## assets

Match images to Steam's asset sizes and list what is missing

<details><summary>Usage and options</summary>

```text
usage: mkw.py assets [-h] folder

positional arguments:
  folder

options:
  -h, --help  show this help message and exit
```

</details>

## timeline

Milestones back from a release date: Next Fest, reviews, sales to avoid

<details><summary>Usage and options</summary>

```text
usage: mkw.py timeline [-h] --release RELEASE [--nextfest NEXTFEST]

options:
  -h, --help           show this help message and exit
  --release RELEASE
  --nextfest NEXTFEST
```

</details>

## wishlists

First-week and first-month sales ranges from published ratios

<details><summary>Usage and options</summary>

```text
usage: mkw.py wishlists [-h] --count COUNT

options:
  -h, --help     show this help message and exit
  --count COUNT
```

</details>

## lint

Check a Steam page against Valve's written rules

<details><summary>Usage and options</summary>

```text
usage: mkw.py lint [-h] page

positional arguments:
  page

options:
  -h, --help  show this help message and exit
```

</details>

## ethics

Flag tactics in a plan that a community would call slimy, with the honest version

<details><summary>Usage and options</summary>

```text
usage: mkw.py ethics [-h] plan

positional arguments:
  plan

options:
  -h, --help  show this help message and exit
```

</details>

## communities

Communities for a genre, with their self-promotion rule and its check date

<details><summary>Usage and options</summary>

```text
usage: mkw.py communities [-h] --genre GENRE [--general]

options:
  -h, --help     show this help message and exit
  --genre GENRE
  --general      also list the general indie spaces
```

</details>
