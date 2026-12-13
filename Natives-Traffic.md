# TRAFFIC natives

[All natives](Natives)

## DESPAWN_TRAFFIC

```c
void TRAFFIC::DESPAWN_TRAFFIC(CarSpawnModule* spawner, bool leaveDriving)
```

Takes the traffic cars away: false at once, seen or not. GameObjects.CarSpawner gives the spawner. Clear spawn mode bit 0 (+0x1DC) first, or they come straight back.

| | |
|---|---|
| Hash | `0xD7749245` (`Natives.Traffic.DespawnTraffic`) |
| Address | `game+0x7257E0` |
| In the PDB | `CarSpawnModule::DespawnTraffic` |
| Thread | the game's (`Game.Tick`, `Game.Run`): checked |
| Used by | World.TrafficEnabled |
| Tested in the game | not yet |

## DESPAWN_FESTIVAL

```c
void TRAFFIC::DESPAWN_FESTIVAL(CarSpawnModule* spawner, bool leaveDriving)
```

Takes the free-roam Drivatars away (spawn mode bit 1 at +0x1DC).

| | |
|---|---|
| Hash | `0xCC69FA37` (`Natives.Traffic.DespawnFestival`) |
| Address | `game+0x7257A0` |
| In the PDB | `CarSpawnModule::DespawnFestival` |
| Thread | the game's (`Game.Tick`, `Game.Run`): checked |
| Used by | World.FreeRoamDrivatarsEnabled |
| Tested in the game | not yet |

## RESPAWN

```c
void TRAFFIC::RESPAWN(CarSpawnModule* spawner)
```

Brings traffic and the free-roam Drivatars back, as the game does after an event.

| | |
|---|---|
| Hash | `0xF968BE68` (`Natives.Traffic.Respawn`) |
| Address | `game+0x7258E0` |
| In the PDB | no name yet |
| Thread | the game's (`Game.Tick`, `Game.Run`): checked |
| Used by | World.TrafficEnabled |
| Tested in the game | not yet |

