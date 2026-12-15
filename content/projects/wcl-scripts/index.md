+++
title = "wcl scripts"
description = "a python script that checks warcraft logs reports to see whether spiritfont really removes buffs, or only seems to."
weight = 12
date = 2026-08-05

[taxonomies]
tags = ["python", "wow", "theorycrafting"]

[extra]
blurb = "warcraft logs analysis scripts"
read_time = true
# drop a screenshot in this folder and uncomment (path is section-relative):
# local_image = "wcl-scripts/screenshot.png"
tags = ["python", "wow", "theorycrafting"]
github = "https://github.com/lolswirl/wcl-scripts"
+++

## intro

some questions about wow can't be answered by reading tooltips, and the combat log is where the answer is. warcraft logs has an api for reading it, so when i want to check a theory against real raid data, i write a script.

the repo holds those scripts, so far one: `spiritfont_removal.py`.

## what it does

the question is whether spiritfont really removes buffs from players, or whether the buffs were ending at the same moment for some other reason. the script looks for the evidence: removals of spiritfont's buff that land on the exact same timestamp as a different buff's removal on the same target.

give it a report code, and optionally a fight id. for one fight it lists each simultaneous removal with a timestamp from the start of the pull, the target, the abilities involved and a link to that moment in the report. without a fight id it runs every fight in the report and adds a count of which abilities collided most often. the output is also written to an `out` folder.

## how it works

the script gets an oauth token from warcraft logs with your own client id and secret, read from environment variables, and then queries the v2 graphql api: the report's fights, its actor and ability names, and every buff event in each fight, following `nextPageTimestamp` until it has them all. in an aggregate run, the fights are fetched on a thread pool of eight.

the matching happens in `find_hits`. it groups every `removebuff` event by target and timestamp, then keeps the groups where spiritfont is one of several abilities. a few filters keep out noise: groups of four or more removals, a short list of excluded ability ids, and removals that look global, meaning the other ability also fell off a different target within 500 ms:

```python
if SPIRITFONT_ID not in ability_ids or len(ability_ids) <= 1:
    continue
if len(group) >= MASS_REMOVAL_THRESHOLD:
    continue
if ability_ids & EXCLUDED_ABILITY_IDS:
    continue
```

## stack

**built with:** python, requests, warcraft logs graphql api  
**license:** mit
