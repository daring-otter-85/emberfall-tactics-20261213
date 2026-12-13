# Emberfall Tactics ⚔️

[![make.fun](https://make.fun/badge/best-turn-based-tactics-game-20261213-1600.svg)](https://make.fun/c/best-turn-based-tactics-game-20261213-1600)
[![rank](https://make.fun/badge/best-turn-based-tactics-game-20261213-1600/daring-otter-85/emberfall-tactics-20261213/rank.svg)](https://make.fun/c/best-turn-based-tactics-game-20261213-1600)
[![reward](https://make.fun/badge/best-turn-based-tactics-game-20261213-1600/daring-otter-85/emberfall-tactics-20261213/reward.svg)](https://make.fun/c/best-turn-based-tactics-game-20261213-1600)

Hold the ash-road. **Emberfall Tactics** is a complete turn-based tactics
game in a single static page: lead four ember knights — Knight, Archer,
Pyromancer and Cleric — through a three-chapter campaign against ash
raiders, slingers, hexers and the Cinder Warden.

## How it plays

- **Grid warfare** on a 12×9 battlefield. Click a hero to see every tile
  they can reach (Dijkstra over terrain costs), hover for the path, click
  a red foe to strike. Mouse, touch and full keyboard control
  (Tab / arrows / Enter / 1-2-3 / E / Esc).
- **Terrain matters**: cinder forest gives 30% cover, ember hills extend
  ranged units' reach and damage, ruined walls block line of sight,
  meltwater is impassable, and both sides pay movement costs.
- **Four classes, four signature skills**: Shield Bash (stun), Piercing
  Shot (ignores cover and armour), Ember Nova (area blast, halved
  friendly fire) and Mend (heal), each on its own cooldown.
- **A real enemy AI**: foes path toward the weakest reachable hero,
  hunt the Cleric, take cover and high ground, keep ranged units at
  distance, and focus finishing blows. Stuns cost them a turn.
- **Campaign & difficulty**: three hand-made chapters with escalating
  enemy mixes, hero HP carrying over (with a breather heal), renown
  scoring with a saved best, and Story / Normal / Hard scaling.
- Hit chances, criticals, damage floaters, particles, screen shake and
  a synthesized WebAudio soundscape — no assets, no network, no build.

## Run it

Serve `game/` with any static server (or `node serve.ts`) and open
`game/index.html` in a desktop browser. `?shot=start|play|end` stages
the screenshot scenes; `?test=1` lets the AI play both sides to a finish.

MIT licensed. Built for the make.fun turn-based tactics bounty.
