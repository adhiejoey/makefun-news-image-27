# Friday 27 November 2026 — One Image, 35 Stories

[![news-image-20261127](https://make.fun/badge/news-image-20261127.svg)](https://make.fun)
[![rank](https://make.fun/badge/news-image-20261127/adhiejoey/makefun-news-image-27/rank.svg)](https://make.fun)
[![reward](https://make.fun/badge/news-image-20261127/adhiejoey/makefun-news-image-27/reward.svg)](https://make.fun)

A newspaper front page that sums up **Friday 27 November 2026** in a single
1024×1024 image: **35 stories, 7 regions, all first reported on that Friday**.

## What is inside

- **3 leads** — EU summit deadlock (Brussels, no deal on the €1.582tn budget
  or the €45bn Ukraine loan), New Zealand's deadlocked 65–65 parliament
  (Opportunity Party kingmaker), and the FAO/WFP hunger-hotspots warning
  (16 hotspots, famine risk in parts of Sudan and South Sudan).
- **10 illustrated story cards** — Russia's 155-drone night, Poland's
  Palantir defence deal, the Bogor gold-mine toll, Sudan's RSF attacks,
  Russia's jet-fuel export ban, Finland's border law, Spain's campaign
  close, Black Friday, the Niger village attack, and China's stock surge.
- **22 more one-liners** in the ALSO list, a full-day **UTC timeline**, a
  **day-in-numbers** strip, a **dot world map** with numbered pins and a
  region legend, and a **DATE CHECK** box naming 12 big stories that were
  deliberately left out because they happened on Thu 26 Nov or earlier
  (Kuwait drone strike, ECB chief pick, UK migration figures, Jazan
  refinery strike, and more) plus items that have not happened yet.

## How it was made

`entry.png` is drawn from scratch with Python + Pillow (`draw.py`):
every scene is an original vector-style drawing, no photographs, no
network calls, fully deterministic. The masthead has a layered 3D
extruded edge, panels carry soft drop shadows and bevels, the DATE CHECK
box is raised, and the world map is drawn as raised isometric blocks
with pinned markers.

Labels: **CONFIRMED** = two or more outlets, **OFFICIAL** = on the
record, **REPORTED** = one outlet, **CLAIM** = one side's account, not
independently confirmed. Sources: AP, Reuters, AFP, BBC, FAO, WFP,
Finnish Government, CISA, UEFA. Every date was checked against sources
on 27 Nov 2026.

## Run it

```sh
node main.ts            # writes entry.png to $MAKEFUN_OUTPUT_DIR (default /output)
```

`main.ts` (Node 22, stdlib only) copies the pre-rendered `entry.png`
next to it into the output directory. Running it twice writes
byte-identical bytes.

## Licence

MIT — see [LICENSE](LICENSE).
