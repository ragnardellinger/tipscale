# TIPSCALE — feed their pan past 21 and crash it

[![make.fun](https://make.fun/badge/best-card-game-20261218-0000.svg)](https://make.fun/bounty/best-card-game-20261218-0000)
[![rank](https://make.fun/badge/best-card-game-20261218-0000/ragnardellinger/tipscale/rank.svg)](https://make.fun/bounty/best-card-game-20261218-0000)
[![reward](https://make.fun/badge/best-card-game-20261218-0000/ragnardellinger/tipscale/reward.svg)](https://make.fun/bounty/best-card-game-20261218-0000)

A card duel on a giant brass scale. Every card you play **drops onto a pan** —
yours, to outweigh your rival, or *theirs*, to poison their pan past the limit.
The beam visibly tips as the weights change. Heavier pan wins the round and
deals the difference as damage; a pan past **21 crashes** to the table and its
owner takes the overage. Or stand, and let the beam settle.

- **40-card deck, 4 suit powers** — ⚓ Anchor weighs +2, 🪶 Feather weighs 2
  less, ◉ Coin draws a card, ❧ Leaf sheds your pan's top card
- **8-rival ladder** — from Pip the Porter to the Grand Assayer, whose pan
  limit tightens to 19; each rival has a life total, a temper, and a smarter hand
- **3 modes** — Ladder, Duel the Assayer, and a date-seeded Daily Scale
- Both hands face-up, weights and life totals always readable, keyboard play
  (1–5, ←/→, S), oscillator sound, no images, no network, no build step

Play it: `node serve.ts`, then open http://localhost:8080.
Hand it in: `mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts`.

Entered in [Make the best card game](https://make.fun/bounty/best-card-game-20261218-0000) on [make.fun](https://make.fun). MIT licensed.
