+++
title = "chi harmony in cell"
description = "a code snippet and setup guide that shows mistweaver monk's chi harmony buff, with its real duration, in the cell raid frames."
weight = 12
date = 2025-02-28

[taxonomies]
tags = ["lua", "wow"]

[extra]
blurb = "chi harmony tracking for cell raid frames"
read_time = true
# drop a screenshot in this folder and uncomment (path is section-relative):
# local_image = "chi-harmony-in-cell/screenshot.png"
tags = ["lua", "wow"]
github = "https://github.com/lolswirl/chi-harmony-in-cell"
+++

## intro

in the war within, chi harmony stopped being its own buff and was folded into renewing mist as a baseline effect. that left nothing for a raid frame addon to track, so mistweavers lost an easy way to see when it was running out.

this is a snippet for [cell](https://www.curseforge.com/wow/addons/cell), a raid frames addon, that brings it back as an indicator with the duration that's actually left. there's also a weakaura for the same thing, but weakauras can't track the duration accurately.

## what it does

the repo is a guide plus one lua file. the guide walks through creating one or two custom indicators in cell (a text, color or icon one), pasting the snippet into cell's code snippets, and pointing it at those indicators. cell can't be told about chi harmony directly, because there's no aura to ask about, so the snippet fills it in.

## how it works

cell's code snippets can replace its internal functions. the snippet replaces `UpdateCustomIndicators`, which cell calls for every aura on every unit. it behaves like the original, except when it sees renewing mist (spell 119611) on the duration indicator. it also feeds that indicator a chi harmony entry, with the duration capped at 8 seconds and chi harmony's own icon:

```lua
if indicatorName == durationIndicatorIndex and auraInfo.spellId == 119611 then
    local chiHarmonyDuration = duration <= 8 and duration or 8
    Update(unitButton.indicators[indicatorName], indicatorTable, unit, chiHarmonyName, start, chiHarmonyDuration, debuffType, chiHarmonyIcon, count, auraInfo.refreshing)
end
```

the indicators are set up with "track by name" and both chi harmony and renewing mist in their buff list, so the snippet's fake entry is picked up like a real aura. the three settings at the top of the file are the only part a user edits: the index of the color indicator, the index of the duration indicator, and the localized name of chi harmony for non-english clients.

since it overrides cell's own code, it can break when cell changes. the readme says so, and the repo is kept up to date with cell's changes.

## stack

**built with:** lua, cell's code snippets  
**source:** [github](https://github.com/lolswirl/chi-harmony-in-cell)
