# Skyfall Isles — Make Minecraft (with a twist!)

[![Rank](https://make.fun/Freshaaaa/make-minecraft-01/rank.svg)](https://make.fun/bounty/make-minecraft-01)

A voxel sandbox game that plays in a desktop browser: a world of blocks the
player can mine, build in and explore — with gravity that flips every 45
seconds, so you fall UP onto a mirrored upside-down island above, then flip
back. Its own name, blocks, world, art and sounds. Nothing taken from
Minecraft.

Entry for [make.fun — Make Minecraft (with a twist!)](https://make.fun/bounty/make-minecraft-01)
($1,000, top 50). Built only with Freebuff, in sessions recorded live with
`makefun record`.

## Play

Serve it locally and open http://localhost:8080:

```
node serve.ts
```

Or open `game/index.html` directly in desktop Chrome.

Controls: WASD + mouse look, Space to jump, left click to mine, right click
to place, 1–9 to pick a block in the hotbar.

## The twist

Every 45 seconds gravity flips. The world inverts and you fall up onto the
upside-down island above. Falling off an island costs a heart; lose all 3
and it's game over — then restart.

## Deliverables

- `main.ts` — Node 22 entrypoint: copies `game/` and `screenshots/` to the
  output and writes `dossier.json` with the vendored kit library.
- `vendor/makefun-game.ts` — copied from the kit, unchanged.
- `game/` — the playable game as static files.
- `screenshots/` — 3 or 4 real renders of the game's own code.

## License

MIT. See [LICENSE](LICENSE).
