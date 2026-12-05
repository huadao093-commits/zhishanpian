# 知闪片 Zhishanpian — Photo Flash Cards

Turn your photos into holographic foil cards.

**Live demo:** https://huadao093-commits.github.io/zhishanpian/

## What it does

Zhishanpian （知闪片） is a single-file web app that turns a photo into a
collectible holographic foil card, with the full pack-opening ritual:

- **Tear open a pack** — a physical tear gesture with a rainbow burst reveal
- **Your photo becomes the card art** — upload a photo (or use a sample) and
  name your card; scenery photos and segmented subjects are both supported
- **4 rarities** — Common / Rare / Epic / Legendary at 55 / 30 / 11 / 4 odds
- **Daily draw system** — claim 3 draws a day, with a **10th-draw pity
  guarantee** (Epic or above)
- **Holo sheen that never overpowers the photo** — the rainbow foil is a
  tilt-gated sheen (pointer / gyroscope) floating over the photo, nearly
  invisible at rest; layered cards keep the subject clean while the prism
  rainbow lives on the background plate
- **Album / collection** — keep the cards you pull, inspect them up close,
  and **save any card as a PNG**

## How to run

No build step, no dependencies. Either:

- Visit the live demo: https://huadao093-commits.github.io/zhishanpian/
- Or download this repo and open `index.html` in a browser.

## Tech

- Single-file vanilla HTML / CSS / JS (`index.html`, ~10,900 lines), zero
  runtime dependencies — the few libraries used for effects (three.js /
  Vanta, canvas-confetti) are inlined in the file, so the page makes no
  remote requests.
- Mobile-first, portrait layout.

## 中文简介

知闪片：把你的照片装进全息闪卡。亲手撕开卡包，彩虹光流喷发，抽卡定级
（四档稀有度 55/30/11/4，每日可领 3 抽，第 10 抽保底史诗以上），翻牌揭晓
后把闪卡收进卡包慢慢把玩，还可以保存成 PNG。单文件零依赖，打开
`index.html` 即可运行。

## Acknowledgements

The holographic pack-opening engine (tear gesture, rainbow burst, holo
foil, flip reveal) is ported from
[prism-holo-pack](https://github.com/Lone3m-tech/prism-holo-pack)
(MIT License, © 2026 SimpleMkt), with the upstream project's brand assets
removed and not used. The product layer — photo cards, the 4-rarity system,
the daily draw + pity system, the album and PNG export — is original work
by huadao093-commits.

Additional inlined effect code: Vanta.js / three.js (MIT), canvas-confetti
(ISC), techniques adapted from Magic UI's AnimatedBeam / BorderBeam (MIT).

## License

MIT — see [LICENSE](LICENSE). The LICENSE file also retains the upstream
prism-holo-pack MIT copyright notice in a separate section.
