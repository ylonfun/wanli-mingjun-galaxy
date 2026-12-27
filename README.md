# Wanli Mingjun · Galaxy Atlas

### 万历明君 · 星系图谱

An unofficial, non-commercial interactive atlas for the Chinese historical novel ***Wanli Mingjun*** (《万历明君》) by **Hezhao (鹤招)**. It turns the novel's power structure into a navigable 3D galaxy and its plot into a scrollable chronicle, with a game-theoretic breakdown of the choices, interests and constraints behind each turning point.

> **Read the original novel officially:** [《万历明君》 on Qidian (起点中文网)](https://www.qidian.com/book/1039807042/) · Author: **鹤招**
>
> **Animated-series inspiration:** **@虾仁耶YE** on Douyin (《万历黑诏书》系列; same creator on [Bilibili, UID 21741349](https://space.bilibili.com/21741349))

> **This is a fan-made study companion, not the novel itself.** It contains original summaries and commentary, not chapters or official assets. Please support the author by reading on Qidian.

![Galaxy view](screenshots/galaxy.png)

## What this is

*Wanli Mingjun* follows Shi Yue, a modern man who wakes up as the ten-year-old crown prince Zhu Yijun in 1572, and spends nine years turning a figurehead emperor into a ruler with real control over money, armies, appointments and public opinion. The novel is dense with factions, institutions and layered bargains — much of the drama lies in *who wants what, what stops them, and how they move*.

This project visualises that structure in three layers:

| Layer | What it shows |
|---|---|
| **3D Galaxy** | Each major character can be put at the centre of their own "solar system". Planets are direct relationships, moons are secondary ties, and sub-moons show the people behind them. Orbits are inclined rather than flat, comets trace marginal or exiled actors, and "orbital capture" animations illustrate a seat being replaced. |
| **Chronicle Wheel** | A draggable timeline of **31 pivotal events** across five volumes (chapters 1–317), with a 3.6-second animated vignette for each major beat. |
| **Game Detail** | Every event node opens a full dossier: the stake, the blocs and each person's stance, then **interest / goal / constraint / move** for every player, a step-by-step game sequence, the outcome, and the unresolved threads. |

![Chronicle wheel](screenshots/chronology.png)

![Event game detail](screenshots/game-detail.png)

## Numbers at a glance

- **100** characters, **304** relationships
- **5** volumes, **31** key event nodes
- **23** hand-drawn canvas vignettes in the chronicle reel
- **171** player profiles and **91** stance blocs inside the event dossiers
- Coverage: chapters **1–317** (latest chapter: 《处困养静，动心忍性》, updated 2026-11-20)

## Run it

No build step, no server and no dependencies are required.

1. Download or clone this repository.
2. Open [`index.html`](index.html) in a modern browser (Chrome, Edge, Safari, Firefox).
3. Rotate the galaxy with drag, zoom with the scroll wheel, and click a body to recentre. Switch to **大事脉络** (*Chronicle*) to drag the timeline and click any node for its game dossier.

Three.js 0.167.1 and web fonts are loaded from public CDNs, so the 3D view needs an internet connection on first load. Everything else — data, styles, rendering logic and UI — is inlined into the single HTML file.

## Repository layout

```
index.html                  Standalone interactive app (open in a browser)
screenshots/                Preview images used in this README
README.md                   English documentation (this file)
README.zh-CN.md             Chinese documentation
NOTICE.md                   Attribution, third-party rights and takedown note
LICENSE                     MIT license for source code
LICENSE-CONTENT.md          CC BY-NC-SA 4.0 for original editorial content
```

## Credits & attribution

### Original novel

- **Title:** 《万历明君》 (*Wanli Mingjun*)
- **Author:** **鹤招** (Hezhao)
- **Official channel:** **起点中文网 (Qidian)** — [book page](https://www.qidian.com/book/1039807042/) · [catalogue](https://www.qidian.com/book/1039807042/catalog/)
- **Status at time of writing:** serialised, latest public chapter 317 《处困养静，动心忍性》 (2026-11-20)

All rights in the novel, its characters, plot, setting and terminology remain with the author and the publisher. This repository is **not affiliated with, sponsored by or endorsed by** Hezhao, Qidian or any related company.

### Animated series inspiration

- **Creator:** **@虾仁耶YE** on Douyin
- **Series:** 《万历黑诏书》 (*Wanli Black Edict*)
- **Also on:** [Bilibili, UID 21741349](https://space.bilibili.com/21741349)

The visual mood and public interest around this fan project were inspired by that animated series. **No animation frames, character art, audio, logos or other assets from the series are used here.** This project is not affiliated with or endorsed by the creator.

### Open-source software

- [Three.js](https://threejs.org/) 0.167.1 — MIT License (loaded via jsDelivr)
- Cormorant Garamond, Noto Serif SC and Noto Sans SC — SIL Open Font License (served via the font stylesheet)

## Legal, content policy & takedown

This is a **non-commercial fan study project**. To keep it on the right side of copyright and platform rules:

- **No verbatim novel text:** the app and docs contain paraphrased plot summaries, factual reference data (names, offices, factions, dates) and original commentary/game-theoretic analysis. They do not reproduce chapters, long passages or paid content.
- **No official or third-party media:** no novel cover, Qidian logo, animation frames, voice tracks, screenshots or scraped chapter files are included. The screenshots in this repo are renders of this project's own interface.
- **Attribution only:** the novel title, character names and the creator's handle are used to describe and discuss the source work; this is not a claim of ownership or endorsement.
- **No piracy support:** please read the novel through Qidian's official channels. Do not open pull requests containing pirated chapters, leaked paid content or official artwork.
- **Takedown:** if you are a rights holder and believe a specific item should be changed or removed, please open a GitHub Issue or contact the repository owner. We will respond promptly.

This project is provided for study, commentary and fan discussion; nothing here is legal advice. If you plan to reuse the project in a commercial context, don't — the editorial content is non-commercial and the underlying novel rights are not ours to grant.

## Licensing

This repository uses a split license:

- **Source code** (HTML/CSS/JS, build/rendering logic): **MIT** — see [`LICENSE`](LICENSE).
- **Original editorial content** (plot summaries, relationship dataset, faction/stance notes, game-theoretic analysis, screenshots): **CC BY-NC-SA 4.0** — see [`LICENSE-CONTENT.md`](LICENSE-CONTENT.md).
- **The novel, its characters and plot; the animated series and its characters**: excluded from both licenses; all rights remain with their respective rights holders.

In short: you may learn from, fork and share the code and the notes for non-commercial purposes with attribution and share-alike; you may not sell the project, and you may not relicense the original novel's IP.

## Contributing

Corrections, clearer analysis, mobile fixes, translations and new event nodes are welcome. Please:

1. Keep new prose paraphrased and analytical; do not paste novel chapters or paid content.
2. Respect the source works and other contributors.
3. Open an Issue or Pull Request with a short explanation and, for visual changes, a screenshot.

## Disclaimer

This is an independent fan work made for readers who want to understand and discuss the novel's political logic. It is not the official companion, wiki or adaptation of *Wanli Mingjun*. Views expressed in the analysis are the contributors' own. If you enjoy the story, please read and support the official edition on Qidian.

*Last content update: 2026-12-27*
