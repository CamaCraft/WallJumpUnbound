# Changelog

## 1.20.1-1.1.4 (2026-12-27)

- The setting `stepAssist` says what it does: it lets you step onto a ledge in mid-air. It never changed walking.

## 1.20.1-1.1.3 (2026-11-22)

- You can't cling again to the wall you just jumped off until you drop a block below the jump. `allowReClinging` is now off by default.
- New Re-cling enchantment for boots. Each level gives one more cling on that wall before you land. New options: `reClingEnchantment`, `maxReClingLevel`.
- You start to slide sooner after you catch a wall. `wallSlideDelay` is now 4 ticks by default.
- Gloves from the Aether stay on your hand while you cling.

## 1.20.1-1.1.2 (2026-11-13)

- Minigames can refuse only the double jump with `walljumpunbound:double_jump`, or grant it with `walljumpunbound:double_jumps`.
- Needs Camafy 0.1.95 or later.

## 1.20.1-1.1.1 (2026-11-13)

- Minigames can switch the moves off for a player with Camafy's match policy `walljumpunbound:wall_jump`.

## 1.1.0, build of 2026-10-13

- Ledge grabs work on every side of a wall under sideways gravity.
- Clinging in a gravity field no longer makes you flicker between standing and crouching.

## 1.1.0, build of 2026-10-12

- Flying into a wall with elytra no longer ends the flight.

## 1.1.0, build of 2026-10-03

- You can cling to Create contraptions, jump off them and grab their ledges. They carry you as they move and turn.
- New options: `enableCreateCompat`, `contraptionWallDetectionRange`, `stickToMovingContraptions`.

## 1.1.0, build of 2026-09-29

- In zero gravity you don't slide down a wall, and a wall jump pushes you straight off it.
- In low gravity you slide more slowly.
- WallJump Unbound now needs Camafy on Forge.

## 1.1.0, build of 2026-09-10

- Clinging and wall jumping work on tilted and turning ships. New options are in the `valkyrienSkies` section.
- Catching a wall after a long fall hurts. New options: `clingFallDamage`, `clingFallDamageMinDistance`, `clingFallDamageFraction`.
- The config is now `config/walljumpunbound.toml` and some options have new names. The old `walljumpunbound.json` is ignored.
- The block list takes IDs, tags, wildcards and regular expressions. Enchantments are off by default.

## 1.20.1-1.1.0 (2026-07-18)

- Valkyrien Skies is optional. The game no longer crashes without it.
- A cling follows a moving ship. Slabs, fences and other partial blocks on ships count as walls.
- Turning an enchantment off in the config no longer removes it from items.
- Enchantments show their names.

## 1.20.1-1.0.x and earlier (upstream Wall-Jump TXF)

- onFallWallCling config option ([Issue #27](https://github.com/jahirxtrap/walljump/issues/27))
