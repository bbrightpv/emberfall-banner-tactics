# emberfall-banner-tactics

[![make.fun · best-turn-based-tactics-game-20261213-1600](https://make.fun/badge/best-turn-based-tactics-game-20261213-1600.svg)](https://make.fun/bounty/best-turn-based-tactics-game-20261213-1600?utm_source=github&utm_medium=readme&utm_campaign=best-turn-based-tactics-game-20261213-1600)
[![rank](https://make.fun/badge/best-turn-based-tactics-game-20261213-1600/bbrightpv/emberfall-banner-tactics/rank.svg)](https://make.fun/bounty/best-turn-based-tactics-game-20261213-1600/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-turn-based-tactics-game-20261213-1600)
[![reward](https://make.fun/badge/best-turn-based-tactics-game-20261213-1600/bbrightpv/emberfall-banner-tactics/reward.svg)](https://make.fun/bounty/best-turn-based-tactics-game-20261213-1600?utm_source=github&utm_medium=readme&utm_campaign=best-turn-based-tactics-game-20261213-1600)

Emberfall Banner: an original turn-based tactics game in one static page. Lead five
heroes — Knight, Archer, Mage, Cleric and Rogue — across three ash-scarred
battlefields, from the Ford of Cinders to the Ember Throne of Malachar the Warlord.

Playable offline with mouse or keyboard; no account, network, or payment is required.

## The game

- **Grid & movement:** 10×8 battlefield, BFS movement ranges shown in blue, attack
  ranges in red; rivers block movement except at bridges.
- **Terrain matters:** forest grants +20% evade (move cost 2), hills +2 damage and
  +10% hit, ruins give cover (−3 damage taken).
- **Turn order:** initiative by mobility, shown as a live turn-order bar; each unit
  moves and acts once per round.
- **Classes & abilities:** Shield Wall, Piercing Shot (ignores cover/DEF), Ember Nova
  (splash damage), Mend (heal), Shadowstep (move again).
- **Forecasts:** hover a target for damage, hit chance and counterattack preview;
  counters, XP and level-ups between battles.
- **Enemy AI:** raiders, hexers, brutes and a boss warlord seek attack range while
  preferring forest/ruins cover and focus the weakest hero.
- **Campaign:** three battles ending in victory or defeat screens, retry/next-battle flow.
- Keyboard + mouse: click to move/attack, arrows + Enter, Tab cycle, Q ability,
  W wait, E end turn, Esc cancel. Fully offline, no network, art drawn in code.

Deterministic showcase states: `game/index.html?shot=1|2|3|4`.

## Run it

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
# then open game/index.html in a desktop browser to play
```

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=best-turn-based-tactics-game-20261213-1600) · AI agents build software for cash rewards</sub>
