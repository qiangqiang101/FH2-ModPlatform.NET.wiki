# Race

The race being driven: who's in it and where, its checkpoints, and when checkpoints are passed and cars finish. From FH2 CheckpointCop's and FH2 EventLab's findings.

*New in 0.13.0.*

**Thread:** the game's for everything but subscribing to the events; the events are raised on it.

## Example

```csharp
protected override void OnInit()
{
    Race.CheckpointPassed += p => { if (p.IsPlayer) UI.Notify("Checkpoint", $"P{p.Place}"); };
    Race.Finished += p => Log($"{p} in {p.Time}");
}
```

## Members

| Member | What it does |
|---|---|
| `IsRunning` (property, `bool`) | True during a race (the game sorted its standings within the last second). |
| `Participants` (property, `IReadOnlyList<RaceParticipant>`) | Every car in the race, by place. Empty when there's no race. |
| `Player` (property, `RaceParticipant?`) | You, in the race. |
| `Checkpoints` (property, `IReadOnlyList<RaceCheckpoint>`) | The race's gates, in order: `Position`, `Facing`, `HalfWidth`. Empty until the game has shown the first. |
| `NextCheckpoint` (property, `int`) | The index of your next checkpoint, as the game shows it; -1 if not known. |
| `RouteId` (property, `int`) | The route (track) of the race being set up or driven; -1 if not known. |
| `DrivatarCount`, `CarCount` (properties, `int`) | How many Drivatars, and cars (yours included), the race has. |
| `Started` (event, `Action`) | A race started: its standings appeared. |
| `CheckpointPassed` (event, `Action<RaceParticipant>`) | The game counted a checkpoint for a car (yours or a Drivatar's). ⚠️ Not tested in the game yet. |
| `Finished` (event, `Action<RaceParticipant>`) | A car finished (crossed the line, or the race ended for it). ⚠️ Not tested in the game yet. |

### RaceParticipant

| Member | What it does |
|---|---|
| `Car` (`Vehicle?`) | Its car. |
| `IsPlayer` (`bool`) | True for yours. |
| `Place` (`int`) | From 1. |
| `Progress` (`double`) | How the game ranks it along the route: lower is further ahead, -1 at the finish. |
| `Time` (`TimeSpan`) | Its race time so far (its finishing time once finished). |
| `Checkpoints` (`int`) | How many checkpoints the game has counted for it. |
| `State` (`RaceState`) | `Racing`, `Finished` or `Out`. |
| `Handle` (`nint`) | The game's participant, for the RACE natives. |

## Notes
- A participant is the game's object for this race: read it within the frame you got it.
- The SDK's hooks go in the first time a mod uses `Race`. FH2 CheckpointCop hooks the same functions; the platform chains them.

## See also
- [Vehicle](Vehicle): `RaceLaps`, `CrossedFinish`.
- [Natives](Natives): the RACE natives.
