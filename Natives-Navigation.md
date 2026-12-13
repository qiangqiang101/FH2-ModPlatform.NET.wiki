# NAVIGATION natives

[All natives](Natives)

## NEAREST_CAREER_EVENT

```c
void NAVIGATION::NEAREST_CAREER_EVENT(CareerNavigationModule* nav)
```

GPS route to the nearest championship or race. The module is caught as it's made (its constructor, 0x462930): see World.PrepareRoutes.

| | |
|---|---|
| Hash | `0x96B7E812` (`Natives.Navigation.NearestCareerEvent`) |
| Address | `game+0x4825B0` |
| In the PDB | `EntityModel::CareerNavigationModule::SetDestinationToNearestCareerEvent` |
| Thread | the game's (`Game.Tick`, `Game.Run`): checked |
| Used by | World.RouteToNearest |
| Tested in the game | yes |

## NEAREST_BUCKET_LIST

```c
void NAVIGATION::NEAREST_BUCKET_LIST(CareerNavigationModule* nav)
```

GPS route to the nearest bucket list challenge.

| | |
|---|---|
| Hash | `0x75E14DC8` (`Natives.Navigation.NearestBucketList`) |
| Address | `game+0x4823E0` |
| In the PDB | `EntityModel::CareerNavigationModule::SetDestinationToNearestBucketList` |
| Thread | the game's (`Game.Tick`, `Game.Run`): checked |
| Used by | World.RouteToNearest |
| Tested in the game | yes |

## NEAREST_ROAD_TRIP

```c
void NAVIGATION::NEAREST_ROAD_TRIP(CareerNavigationModule* nav)
```

GPS route to the nearest road trip location.

| | |
|---|---|
| Hash | `0x6B8BB59E` (`Natives.Navigation.NearestRoadTrip`) |
| Address | `game+0x4829E0` |
| In the PDB | `EntityModel::CareerNavigationModule::SetDestinationToNearestRoadtripLocation` |
| Thread | the game's (`Game.Tick`, `Game.Run`): checked |
| Used by | World.RouteToNearest |
| Tested in the game | yes |

## NEAREST_BONUS_BOARD

```c
ptr NAVIGATION::NEAREST_BONUS_BOARD(CareerNavigationModule* nav, BoardResult* out)
```

GPS route to the nearest bonus board found and not smashed. out (0x18 bytes, zeroed): {entity, its shared count, bool found at +0x10}; let go of the count's reference.

| | |
|---|---|
| Hash | `0x3F3F8BBE` (`Natives.Navigation.NearestBonusBoard`) |
| Address | `game+0x482740` |
| In the PDB | `NEAREST_BOARD` |
| Thread | the game's (`Game.Tick`, `Game.Run`): checked |
| Used by | World.RouteToNearest |
| Tested in the game | yes |

## NEAREST_BARN_FIND

```c
void NAVIGATION::NEAREST_BARN_FIND(ptr unused, SharedPtr* world)
```

GPS route to the nearest barn find rumour's hint. `world` comes from LOCK_WEAK_WORLD(nav+8, ...); it's taken over.

| | |
|---|---|
| Hash | `0x51E84982` (`Natives.Navigation.NearestBarnFind`) |
| Address | `game+0x715A70` |
| In the PDB | `NEAREST_BARN` |
| Thread | the game's (`Game.Tick`, `Game.Run`): checked |
| Used by | World.RouteToNearest |
| Tested in the game | yes |

## SNAP_TO_ROAD_NODE

```c
ptr NAVIGATION::SNAP_TO_ROAD_NODE(NavWorld* navWorld, float* position)
```

The road network's node nearest a position (a 16-byte aligned float4); the node's position at +0x14.

| | |
|---|---|
| Hash | `0x41737DEB` (`Natives.Navigation.SnapToRoadNode`) |
| Address | `game+0x1917040` |
| In the PDB | no name yet |
| Thread | the game's (`Game.Tick`, `Game.Run`): checked |
| Used by | FH2 EventLab (not the SDK) |
| Tested in the game | yes |

