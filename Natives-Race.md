# RACE natives

[All natives](Natives)

## SORT_STANDINGS

```c
void RACE::SORT_STANDINGS(RaceParticipants* list)
```

Sorts the race's standings, setting each participant's place (+0x98). The game calls it each frame of a race. GameObjects.RaceParticipants gives the list.

| | |
|---|---|
| Hash | `0x3300993E` (`Natives.Race.SortStandings`) |
| Address | `game+0xFAEF20` |
| In the PDB | no name yet |
| Thread | the game's (`Game.Tick`, `Game.Run`): checked |
| Used by | Race |
| Tested in the game | not yet |

## COUNT_CHECKPOINT

```c
void RACE::COUNT_CHECKPOINT(RaceParticipant* participant, float time)
```

Counts a checkpoint for a participant (+0xC8) with its split time.

| | |
|---|---|
| Hash | `0x351AA640` (`Natives.Race.CountCheckpoint`) |
| Address | `game+0xFAD640` |
| In the PDB | no name yet |
| Thread | the game's (`Game.Tick`, `Game.Run`): checked |
| Used by | Race.CheckpointPassed |
| Tested in the game | not yet |

## SET_PARTICIPANT_STATE

```c
void RACE::SET_PARTICIPANT_STATE(RaceParticipant* participant, uint8 state)
```

A participant's state (+0xE0): 0 racing, 1 finished, 2 out of the race (DNF).

| | |
|---|---|
| Hash | `0x5406B9D8` (`Natives.Race.SetParticipantState`) |
| Address | `game+0xF99890` |
| In the PDB | no name yet |
| Thread | the game's (`Game.Tick`, `Game.Run`): checked |
| Used by | Race.Finished |
| Tested in the game | not yet |

## MOVE_GATE

```c
void RACE::MOVE_GATE(ARCheckpointComponent* component, int index)
```

Moves the visible checkpoint gate to the player's gate `index`. The component's +0xD8..+0xE0 is every gate (64 bytes: +0x10 facing, +0x20 position, +0x30 half-width).

| | |
|---|---|
| Hash | `0xC52AE668` (`Natives.Race.MoveGate`) |
| Address | `game+0x74E9F0` |
| In the PDB | no name yet |
| Thread | the game's (`Game.Tick`, `Game.Run`): checked |
| Used by | Race.NextCheckpoint |
| Tested in the game | not yet |

## ROUTE_ID

```c
int RACE::ROUTE_ID(GameOptions* options)
```

The race's route id (+0x148). GameObjects.RaceOptions gives the options.

| | |
|---|---|
| Hash | `0xEC7E2613` (`Natives.Race.RouteId`) |
| Address | `game+0x17D8B70` |
| In the PDB | no name yet |
| Thread | the game's (`Game.Tick`, `Game.Run`): checked |
| Used by | Race.RouteId |
| Tested in the game | not yet |

## DRIVATAR_COUNT

```c
uint8 RACE::DRIVATAR_COUNT(GameOptions* options)
```

How many Drivatars the race has (+0x248).

| | |
|---|---|
| Hash | `0xBA20A227` (`Natives.Race.DrivatarCount`) |
| Address | `game+0x17D8A50` |
| In the PDB | no name yet |
| Thread | the game's (`Game.Tick`, `Game.Run`): checked |
| Used by | Race.DrivatarCount |
| Tested in the game | not yet |

## CAR_COUNT

```c
uint8 RACE::CAR_COUNT(GameOptions* options)
```

How many cars the race has, the player's included (+0x228).

| | |
|---|---|
| Hash | `0x7F3EE1C6` (`Natives.Race.CarCount`) |
| Address | `game+0x17D8A70` |
| In the PDB | no name yet |
| Thread | the game's (`Game.Tick`, `Game.Run`): checked |
| Used by | Race.CarCount |
| Tested in the game | not yet |

