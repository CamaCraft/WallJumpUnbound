# WallJump Unbound

Wall jump, wall cling, ledge grab, double jump, fence jump and more, on the ground, on moving **Valkyrien Skies** ships and on **Create** contraptions. A fork of [Wall-Jump TXF](https://github.com/jahirxtrap/walljump) (by jahirxtrap, originally genandnic's Wall-Jump!), formerly WallJumpVS: cling to a ship's hull and the game follows the ship as it moves and turns; cling too long and you slide down, as on any wall. Forge 1.20.1, both sides. GPL-3.0.

## Install

The jar into `mods` on the server and every client, with [Camafy](https://github.com/Camawama/Camafy) 0.1.95 or later (below 0.2), mandatory. Optional: Valkyrien Skies 2.4.11 or later (ship walls), Create 6.0 or later (contraption walls). Config: `config/walljumpunbound.toml`; options marked `[server]` in the file are sent from the server to its players.

## Features

### The moves
- **Wall cling**: jump towards a wall and hold the wall jump key (left shift by default; `key.walljumpunbound.*` in the controls). The grip holds still for a moment, then slides (`wallSlideDelay`, `stopWallSlideDelay`); sliding scrapes the block (`playSlideSound`), and catching a wall after a long fall costs a share of the fall damage (`clingFallDamage`, `clingFallDamageFraction`, `clingFallDamageMinDistance`).
- **Wall jump**: while clinging, keep holding W and let go of the key (`wallJumpEnabled`, `wallJumpHeight`, `maxWallJumps`, `exhaustionWallJump`). The wall just jumped from can't be caught again until you have fallen a block below the jump (`allowReClinging`, off), unless the boots carry **Re-cling**.
- **Ledge grab**: grab the top of a wall within arm's reach and hang there; a ledge hold never slides, and turning more than 90 degrees away lets go (`ledgeGrab`, `exhaustionLedgeGrab`).
- **Double jump**: an optional mid-air jump (`doubleJumpEnabled`, off; or the Double Jump enchantment).
- **Speed boost** while sprinting or flying with elytra (`sprintSpeedBoost`, `elytraSpeedBoost`, `speedBoostMultiplier`); **step assist** walks up steps even while airborne and jumps over fences (`stepAssist`; never while gliding).

### Enchantments
Wall Jump, Double Jump (one extra mid-air jump per level, up to II) and Speed Boost, each with its own switch (`wallJumpEnchantment`, `doubleJumpEnchantment`, `speedBoostEnchantment`) and gated together by `enableEnchantments` (off by default: they stand in for moves a server can give everyone); **Re-cling** I to III for boots, on by its own switch (`reClingEnchantment`, `maxReClingLevel`): each level allows one more cling on the wall just jumped from before you touch the ground.

### Ships and contraptions
Every move works on Valkyrien Skies hulls, moving and turning, found by the face touched (`valkyrienSkies`: `enableVSCompat`, `stickToMovingShips`, `shipWallDetectionRange`, `debugShipCling`). With Create you cling to and wall jump off a moving contraption (a bearing's arm, a gantry, a train), which carries you and turns your view with it (`create`: `enableCreateCompat`, `contraptionWallDetectionRange`, `stickToMovingContraptions`).

### Any gravity
Under Gravity Unbound's fields, in VS Genesis' space and on Ad Astra's planets, through Camafy's gravity: in zero gravity a cling never slides and a wall jump pushes off along the wall's normal; on the Moon you slide a sixth as fast; ledge grabs and the crouch pose follow the body's frame.

### Block list
Blacklist or whitelist blocks by id, `#tag`, `*wildcard` or `/regex/` (`blockList`, `blockListMode`).

### Servers and minigames
A host can switch the moves off for a player, or only the double jump, or grant double jumps to a player without the enchantment, through Camafy's match policies (`walljumpunbound:wall_jump`, `walljumpunbound:double_jump`, `walljumpunbound:double_jumps`; Game Start's `wall_jump` and `double_jump` rules). The client makes the moves from the rules the server sends it, and the server checks the moves' messages: a refused player's wall jump resets no fall, a re-cling past the boots' count is not honoured.

## Configuration

`config/walljumpunbound.toml`: `wallJump`, `movement`, `enchantments`, `blockList`, `valkyrienSkies`, `create`, `meta` (`configVersion`: a file still holding an old default is moved to the new one; a value you changed is kept). Also: `onFallWallCling` and `onFallDoubleJump` (server: whether a wall is caught, or a mid-air jump allowed, while falling faster than 0.8 blocks a tick), `minFallDistance` (server: falls up to this many blocks do no damage), and the client's `wallClingPose` (the climbing pose on clinging players and the first-person hands), `autoRotation` (snap the view to face away from the wall), `playFallingSound`. Every option is explained beside its value.

## Building

Java 17, Forge 1.20.1, Gradle 8.9: `./gradlew build` from this folder after Camafy's `./gradlew publishToMavenLocal` (the project is `forge/`; the `common` and `fabric` folders are the abandoned multi-loader layout); the jar lands in `forge/build/libs`. `CHANGELOG.md` is the history, `AUDIT.md` the code audit the 1.1.0 fixes answered, `UPSTREAM_README.md` the original mod's.

## Credits and licence

genandnic (Wall-Jump!), jahirxtrap (Wall-Jump TXF); the fork, the ship and contraption support by Cama. GPL-3.0 (`LICENSE`).
