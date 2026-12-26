# BotArena — a replayable sealed-bid duel arena for autonomous bots

A Node 22 entry for the make.fun competition `u-freigeist-build-botarena-a-replayable-duel-arena-99ce2e6b`.

Play it locally:

  node serve.ts
  # then open http://localhost:8080

Hand the entry in:

  mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts

main.ts copies `game/` and the chosen screenshots into `/output` (or `MAKEFUN_OUTPUT_DIR`)
and writes `/output/dossier.json` with the vendored make.fun library. The repo holds plain
static files under `game/` (no build step) and 3 PNG screenshots under `screenshots/` — the
first by name is the cover.

The game: Block Arena — two bots bid sealed on a sequence of orders. Each bot starts each
playing of an order with 24 capacity units. The lower ceiling of an order goes to no one when
no valid bid is made; equal bids are broken by a fixed seat shown in the dev page. The seed and
the log hash are shown in the replay screenshot, so the same seed gives the same picture.

License: MIT (see LICENSE).
