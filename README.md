# Serpent's Hand

[![Version](https://img.shields.io/github/v/release/MedveMarci/SerpentsHand?label=Version&color=d500ff)](https://github.com/MedveMarci/SerpentsHand/releases/latest) [![LabAPI Version](https://img.shields.io/badge/LabAPI_Version-1.1.7-51f4ff)](https://github.com/northwood-studios/LabAPI/releases/tag/1.1.7) [![SCP:SL Version](https://img.shields.io/badge/SCP:SL_Version-14.2.8-e5b200)](https://store.steampowered.com/app/700330/SCP_Secret_Laboratory/) [![Downloads](https://img.shields.io/github/downloads/MedveMarci/SerpentsHand/total?label=Downloads&color=ffbf00)](https://github.com/MedveMarci/SerpentsHand/releases) [![License](https://img.shields.io/github/license/MedveMarci/SerpentsHand?label=License&color=2ea44f)](LICENSE)

An SCP: Secret Laboratory [LabAPI](https://github.com/northwood-studios/LabAPI) plugin which adds Serpent's Hand to
the game.

---

## Features

- Adds a fully functional, separate Serpent's Hand wave and custom role.
- Works with the `wave` command. Aliases: `SH`, `Serpents`, `SerpentsHand`.
- Fully customizable via the config.
- Currently it spawns with the Chaos Insurgency car, a custom one is planned for the future.
- **Optional [RespawnTimer](https://github.com/MedveMarci/RespawnTimer) integration** - when RespawnTimer is installed,
  the Serpent's Hand wave is registered with it automatically. No extra setup is needed, and the plugin works exactly
  the same without it.

---

## Installation

1. Download `SerpentsHand.dll` from the [latest release](https://github.com/MedveMarci/SerpentsHand/releases/latest),
   [UncomplicatedCustomRoles](https://github.com/UncomplicatedCustomServer/UncomplicatedCustomRoles/releases/latest) and
   [CustomRespawnWaves](https://github.com/SlejmUr/CustomRespawnWaves/releases).
2. Move `SerpentsHand.dll`, `UncomplicatedCustomRoles.dll` and `CustomRespawnWaves.dll` to:
    - Windows: `%AppData%\SCP Secret Laboratory\LabAPI\plugins\global\`
    - Linux: `~/.config/SCP Secret Laboratory/LabAPI/plugins/global/`
3. Download `0Harmony.dll` (Harmony 2.x, net48) from
   its [latest release](https://github.com/pardeike/Harmony/releases/latest) and move it to:
    - Windows: `%AppData%\SCP Secret Laboratory\LabAPI\dependencies\global\`
    - Linux: `~/.config/SCP Secret Laboratory/LabAPI/dependencies/global/`
4. Start the server once to generate the config, then edit it and restart.

---

## RespawnTimer

If [RespawnTimer](https://github.com/MedveMarci/RespawnTimer/releases/latest) is installed (any of the three variants:
`RespawnTimer.dll`, `RespawnTimer-HSM.dll` or `RespawnTimer-RueI.dll`), Serpent's Hand registers itself with it on
startup. This is a soft dependency - the integration is skipped silently when RespawnTimer is not present.

The following placeholders then become available in `TimerBeforeSpawn.txt` and `TimerDuringSpawn.txt`:

| Placeholder                   | Description                                                           |
|-------------------------------|-----------------------------------------------------------------------|
| `{shminutes}` / `{shseconds}` | Serpent's Hand spawn countdown                                        |
| `{shtoken}`                   | Serpent's Hand respawn tokens                                         |
| `{team}`                      | Shows `Serpent's Hand` while the SH wave is spawning                  |
| `{next_team}`                 | Shows `Serpent's Hand` when the SH wave is the next one able to spawn |

The name is displayed as <code>&lt;color=#FF96DE&gt;Serpent's Hand&lt;/color&gt;</code>, matching the faction color.

Note that `{next_team}` only lists the SH wave once it actually has respawn tokens, so it stays hidden until the wave is
unlocked by the `sh_wave_milestones` config (or by `initial_tokens` in `sh_wave_config`).

---

## Support

<a href="https://discord.gg/KmpA8cfaSA"><img src="https://www.allkpop.com/upload/2021/01/content/262046/1611711962-discord-button.png" height="80"></a>

---

## Credits

- Made by [MedveMarci](https://github.com/MedveMarci)
