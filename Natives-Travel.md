# TRAVEL natives

[All natives](Natives)

## GET_FAST_TRAVEL_MODULE

```c
ptr TRAVEL::GET_FAST_TRAVEL_MODULE(EventBus* bus, SharedPtr* out)
```

The FastTravelModule, a shared reference into out.

| | |
|---|---|
| Hash | `0x6A5DE53E` (`Natives.Travel.GetFastTravelModule`) |
| Address | `game+0x8CA820` |
| In the PDB | no name yet |
| Thread | the game's (`Game.Tick`, `Game.Run`): checked |
| Used by | Player.TeleportTo |
| Tested in the game | yes |

## DEBUG_FAST_TRAVEL

```c
void TRAVEL::DEBUG_FAST_TRAVEL(FastTravelModule* module, float* position)
```

Puts the player's car on the road nearest position (x, y, z, w), without the loading screen. ModPlatform.FastTravel (the platform's) does it with the loading screen.

| | |
|---|---|
| Hash | `0xB9929385` (`Natives.Travel.DebugFastTravel`) |
| Address | `game+0x54EE40` |
| In the PDB | no name yet |
| Thread | the game's (`Game.Tick`, `Game.Run`): checked |
| Used by | Player.TeleportTo |
| Tested in the game | yes |

## SET_STREAMING_FOCUS

```c
void TRAVEL::SET_STREAMING_FOCUS(Player* player, float* position)
```

Where the world streams in around, for the player: set it before moving the car somewhere new.

| | |
|---|---|
| Hash | `0xEC846502` (`Natives.Travel.SetStreamingFocus`) |
| Address | `game+0xF92360` |
| In the PDB | no name yet |
| Thread | the game's (`Game.Tick`, `Game.Run`): checked |
| Used by | Player.TeleportTo |
| Tested in the game | yes |

