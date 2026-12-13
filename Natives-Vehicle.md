# VEHICLE natives

[All natives](Natives)

## SET_HEADLIGHTS

```c
void VEHICLE::SET_HEADLIGHTS(ForzaCar* car, bool on)
```

Headlights on or off. Only shows while the driver owns the lights (SET_HEADLIGHTS_BY_DRIVER); the game sets them from its own choice now and then, so write it before each of the car's updates to keep it.

| | |
|---|---|
| Hash | `0xDDE73BF3` (`Natives.Vehicle.SetHeadlights`) |
| Address | `game+0xF74EF0` |
| In the PDB | no name yet |
| Thread | the game's (`Game.Tick`, `Game.Run`): checked |
| Used by | Vehicle.HeadlightsOn |
| Tested in the game | yes |

## SET_HEADLIGHTS_BY_DRIVER

```c
void VEHICLE::SET_HEADLIGHTS_BY_DRIVER(ForzaCar* car, bool byDriver)
```

True: the headlights follow SET_HEADLIGHTS. False: the game picks them (dusk, tunnels).

| | |
|---|---|
| Hash | `0xF6CCBAB3` (`Natives.Vehicle.SetHeadlightsByDriver`) |
| Address | `game+0xF74EE0` |
| In the PDB | no name yet |
| Thread | the game's (`Game.Tick`, `Game.Run`): checked |
| Used by | Vehicle.HeadlightsOn, Vehicle.HeadlightsAutomatic |
| Tested in the game | yes |

## SET_HAZARDS

```c
void VEHICLE::SET_HAZARDS(ForzaCar* car, bool on)
```

The hazard lights (car+0x51BB). The game resets the indicators now and then: write them before each of the car's updates to hold them.

| | |
|---|---|
| Hash | `0xF7B4DEB8` (`Natives.Vehicle.SetHazards`) |
| Address | `game+0xF755C0` |
| In the PDB | no name yet |
| Thread | the game's (`Game.Tick`, `Game.Run`): checked |
| Used by | Vehicle.Indicators |
| Tested in the game | yes |

## SET_LEFT_INDICATOR

```c
void VEHICLE::SET_LEFT_INDICATOR(ForzaCar* car, bool on)
```

The left indicator (car+0x51BC).

| | |
|---|---|
| Hash | `0xF233AFBF` (`Natives.Vehicle.SetLeftIndicator`) |
| Address | `game+0xF76F10` |
| In the PDB | no name yet |
| Thread | the game's (`Game.Tick`, `Game.Run`): checked |
| Used by | Vehicle.Indicators |
| Tested in the game | yes |

## SET_RIGHT_INDICATOR

```c
void VEHICLE::SET_RIGHT_INDICATOR(ForzaCar* car, bool on)
```

The right indicator (car+0x51BD).

| | |
|---|---|
| Hash | `0x0B34DC4B` (`Natives.Vehicle.SetRightIndicator`) |
| Address | `game+0xF774E0` |
| In the PDB | no name yet |
| Thread | the game's (`Game.Tick`, `Game.Run`): checked |
| Used by | Vehicle.Indicators |
| Tested in the game | yes |

## SET_AI_DRIVER

```c
void VEHICLE::SET_AI_DRIVER(ForzaCar* car, bool ai)
```

Hands the car to the game's AI driver (true) or back to the player (false). Does nothing unless the car's driver mode (car+0x4D30: 1 the player's, 0 the AI's) is the other way. The AI drives the route the game is following.

| | |
|---|---|
| Hash | `0xBC201380` (`Natives.Vehicle.SetAiDriver`) |
| Address | `game+0xF79F10` |
| In the PDB | no name yet |
| Thread | the game's (`Game.Tick`, `Game.Run`): checked |
| Used by | Vehicle.AiDriving |
| Tested in the game | yes |

## SEND_ANIMATION_EVENT

```c
void VEHICLE::SEND_ANIMATION_EVENT(ForzaCar* car, char* name)
```

Plays one of the car's animation events, "roof:open", "doorLF:toggle", as ForzaVista does. Call ANIMATION_GRAPH_SET_DETAIL(graph, 0) first so a part far from the camera moves too. An event the car hasn't got does nothing.

| | |
|---|---|
| Hash | `0x79241F13` (`Natives.Vehicle.SendAnimationEvent`) |
| Address | `game+0xF5D300` |
| In the PDB | no name yet |
| Thread | the game's (`Game.Tick`, `Game.Run`): checked |
| Used by | Vehicle.PlayAnimation |
| Tested in the game | yes |

## ANIMATION_GRAPH_SET_DETAIL

```c
void VEHICLE::ANIMATION_GRAPH_SET_DETAIL(AnimGraph* graph, int level)
```

The animation graph's level of detail; 0 is full. The car's graph is car+0x4D40 -> +0x1C8.

| | |
|---|---|
| Hash | `0x3EE80BF7` (`Natives.Vehicle.AnimationGraphSetDetail`) |
| Address | `game+0x16FBE90` |
| In the PDB | no name yet |
| Thread | the game's (`Game.Tick`, `Game.Run`): checked |
| Used by | Vehicle.PlayAnimation |
| Tested in the game | yes |

## CLEAR_DAMAGE_TOTALS

```c
void VEHICLE::CLEAR_DAMAGE_TOTALS(ForzaCar* car)
```

Clears the car's damage totals, after the vtable's reset-damage call, as the garage's repair does.

| | |
|---|---|
| Hash | `0xB0031C17` (`Natives.Vehicle.ClearDamageTotals`) |
| Address | `game+0x29D480` |
| In the PDB | no name yet |
| Thread | the game's (`Game.Tick`, `Game.Run`): checked |
| Used by | Vehicle.Repair |
| Tested in the game | yes |

## PRESENTATION_APPLY_DAMAGE

```c
void VEHICLE::PRESENTATION_APPLY_DAMAGE(CarPresentation* presentation, ulong key, float* where, float a, float strength, float c, int flags)
```

Visible damage at `where` (a 16-byte aligned float4 in the car's own space). presentation = car+0x4D38, key = the 8 bytes at car+0x344; a 0, strength about 14.4 for a real crash, c = strength / 2, flags 8.

| | |
|---|---|
| Hash | `0xB212E651` (`Natives.Vehicle.PresentationApplyDamage`) |
| Address | `game+0x132AF50` |
| In the PDB | `CCarPresentationDeferred::ApplyDamage_x2` |
| Thread | the game's (`Game.Tick`, `Game.Run`): checked |
| Used by | Vehicle.ApplyDamage |
| Tested in the game | not yet |

## BODY_WORLD_MATRIX

```c
ptr VEHICLE::BODY_WORLD_MATRIX(CarBody* body, double* out4)
```

The car body's world position into out4 (4 doubles: x, y up, z, then 0; 32 bytes, 16-byte aligned). body = car+0x4C08. Returns out4. Despite the name (kept from 0.13.0), not a matrix: it's the body's vtable slot 0x278.

| | |
|---|---|
| Hash | `0x2FCD7554` (`Natives.Vehicle.BodyWorldMatrix`) |
| Address | `game+0x12CD160` |
| In the PDB | no name yet |
| Thread | the game's (`Game.Tick`, `Game.Run`): checked |
| Used by | - |
| Tested in the game | not yet |

