# WallJump Unbound

A Forge mod for Minecraft 1.20.1 that adds wall jumps, wall clings and ledge grabs. They also work on moving Valkyrien Skies ships and Create contraptions.

It is a fork of [Wall-Jump TXF](https://github.com/jahirxtrap/walljump) by jahirxtrap, which continues Wall-Jump! by genandnic.

## Features

- Jump at a wall and hold Left Shift to cling to it. After a moment you slide down.
- While clinging, hold W and let go of Left Shift to jump off the wall.
- Grab the top of a wall within reach and hang there. You don't slide, but it costs hunger.
- You can't catch the same wall again until you are a block lower. The Re-cling enchantment for boots gives you up to three more tries.
- Catching a wall after a long fall hurts, but less than landing.
- You can step onto a ledge in mid-air and hop over fences.
- Servers can turn on a double jump and a speed boost, for everyone or as enchantments.
- The moves follow the gravity of Gravity Unbound, VS Genesis and Ad Astra.

The key is called "Wall Jump / Wall Cling" in the controls menu.

## Installation

WallJump Unbound needs Forge 47.4 or later and [Camafy](https://github.com/CamaCraft/Camafy) 0.1.95 or later. Put both jars in the `mods` folder of the server and of every client. Ships need Valkyrien Skies 2.4.11 or later, contraptions Create 6.0 or later.

## Configuration

All settings are in `config/walljumpunbound.toml`. Every option is explained in the file. A server's `[server]` options apply to everyone who joins.

- `doubleJumpEnabled` gives everyone a double jump.
- `allowReClinging` lets everyone climb a single wall with repeated jumps.
- `enableEnchantments` adds the Wall Jump, Double Jump and Speed Boost enchantments.
- `blockList` holds the blocks players can't cling to.

## For developers

Minigames can control the moves through Camafy's match policies. `walljumpunbound:wall_jump` covers all moves and `walljumpunbound:double_jump` only the double jump. `walljumpunbound:double_jumps` gives a player jumps in mid-air.

You need Java 17 to build. Run `./gradlew publishToMavenLocal` in Camafy first, then `./gradlew :forge:build` here. The jar is in `forge/build/libs`. The `fabric` folder is no longer maintained.

## License

GPL-3.0, see [LICENSE](LICENSE). Wall-Jump TXF's own README is [UPSTREAM_README.md](UPSTREAM_README.md).
