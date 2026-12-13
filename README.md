# Emberfall Tactics

![make.fun bounty](https://make.fun/badge/best-turn-based-tactics-game-20261213-1600.svg)
![rank](https://make.fun/badge/best-turn-based-tactics-game-20261213-1600/azmulta0129/emberfall-tactics/rank.svg)
![reward](https://make.fun/badge/best-turn-based-tactics-game-20261213-1600/azmulta0129/emberfall-tactics/reward.svg)

An original turn-based tactics game entered in make.fun's
["Make the best turn-based tactics game"](https://make.fun/bounty/best-turn-based-tactics-game-20261213-1600)
bounty on [make.fun](https://make.fun).

Five heroes — Knight, Archer, Mage, Cleric, and Scout — hold the Ember Ford
against six raiders on a 10×8 grid. Forest, hills, water, and ruins shape
every move: terrain costs movement, grants defence, extends ranged attacks,
blocks paths, and heals. Each class fights differently (the Archer cannot
shoot adjacent, the Mage splashes, the Cleric heals, the Scout crits and
ignores forest cost), defenders counterattack at half strength, and the enemy
AI weighs kills, wounded targets, cover, and counterattack risk before it
moves. Win by wiping out the raiders; lose if your heroes fall. Three
difficulties, a battle log, turn-order chips, and synthesized sound.

## Controls

- Mouse: click a hero, click a teal tile to move, then click a red-outlined
  enemy to attack (green-outlined ally for the Cleric to heal). Undo-move,
  Wait, and End Turn are supported.
- Keyboard: arrows move the cursor, `Enter`/`Space` select, `Tab` cycles
  heroes, `E` ends the turn, `Esc` deselects, `R` restarts.

## Play / build

The game is a single self-contained file at `game/index.html` (inline CSS/JS,
no external assets, no network requests). Open it in a desktop browser, or
serve it locally:

```sh
node serve.ts        # http://localhost:8080
```

To build the entry dossier the way the grader does:

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

`main.ts` (Node 22, standard library only) copies `game/` and `screenshots/`
to the output directory and writes `dossier.json` using the vendored
`vendor/makefun-game.ts` library, copied unchanged from the competition kit.

## License

MIT — see [LICENSE](LICENSE).
