# AI natives

[All natives](Natives)

## SET_DRIVER_MODE

```c
void AI::SET_DRIVER_MODE(AiDriver* driver, int mode)
```

An AI driver's (Festival::Behavior) driving mode (+0x280); 2 to 5 follow a list of road nodes (3: targeted free roam, as road trips drive).

| | |
|---|---|
| Hash | `0xCD5EDAC4` (`Natives.Ai.SetDriverMode`) |
| Address | `game+0x18E8320` |
| In the PDB | no name yet |
| Thread | the game's (`Game.Tick`, `Game.Run`): checked |
| Used by | FH2 EventLab (not the SDK) |
| Tested in the game | yes |

## SET_DRIVER_PROFILE

```c
void AI::SET_DRIVER_PROFILE(AiProfile* profile, int index)
```

Picks driving profile 0..7: pass driver+0x28.

| | |
|---|---|
| Hash | `0x02BD8A23` (`Natives.Ai.SetDriverProfile`) |
| Address | `game+0x18E8710` |
| In the PDB | no name yet |
| Thread | the game's (`Game.Tick`, `Game.Run`): checked |
| Used by | FH2 EventLab (not the SDK) |
| Tested in the game | yes |

