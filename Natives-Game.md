# GAME natives

[All natives](Natives)

## FEATURE_UNLOCKS

```c
ptr GAME::FEATURE_UNLOCKS()
```

The campaign's table of feature unlocks, for IS_FEATURE_UNLOCKED.

| | |
|---|---|
| Hash | `0x14A47E6D` (`Natives.Game.FeatureUnlocks`) |
| Address | `game+0xA65CA0` |
| In the PDB | `CAREER_PROLOGUE` |
| Thread | the game's (`Game.Tick`, `Game.Run`): checked |
| Used by | Game.IsFeatureUnlocked |
| Tested in the game | yes |

## IS_FEATURE_UNLOCKED

```c
bool GAME::IS_FEATURE_UNLOCKED(FeatureUnlocks* unlocks, std::string* name)
```

True if the campaign has unlocked `name` ("xbox_music", "multiplayer", "festival", "map"...). The name is a std::string: GameCode.NewStdString.

| | |
|---|---|
| Hash | `0x049B0F2A` (`Natives.Game.IsFeatureUnlocked`) |
| Address | `game+0xA67500` |
| In the PDB | no name yet |
| Thread | the game's (`Game.Tick`, `Game.Run`): checked |
| Used by | Game.IsFeatureUnlocked |
| Tested in the game | yes |

## LOCAL_PLAYER

```c
ptr GAME::LOCAL_PLAYER(PlayerManager* manager, int index)
```

The local player (index 0), from the player manager [game+0x34ABA60].

| | |
|---|---|
| Hash | `0xBFE54A63` (`Natives.Game.LocalPlayer`) |
| Address | `game+0x21E0C0` |
| In the PDB | no name yet |
| Thread | the game's (`Game.Tick`, `Game.Run`): checked |
| Used by | Player.TeleportTo |
| Tested in the game | yes |

