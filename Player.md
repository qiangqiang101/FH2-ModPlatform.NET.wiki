# Player

You: your credits, level, skill points, the car you're driving, and teleporting it somewhere new.

**Thread:** game thread only (`Game.Tick`, `Game.Run`, or an ANNA entry). `CanTeleport` can be read from any thread.

## Example

Two ANNA menu entries: one gives you 10,000 credits, one takes you to the waypoint you set on the map.

```csharp
protected override void OnInit()
{
    // ANNA entries run on the game's thread.
    ANNA.Menu.Add("Get 10,000 CR", () => Player.Credits += 10_000);
    ANNA.Menu.Add("Go to waypoint", () =>
    {
        var target = World.Waypoint;
        if (target is not null && Player.CanTeleport)
            Player.TeleportTo(target.Value);
    });
}
```

```vb
Protected Overrides Sub OnInit()
    ' ANNA entries run on the game's thread.
    ANNA.Menu.Add("Get 10,000 CR", Sub() Player.Credits += 10000)
    ANNA.Menu.Add("Go to waypoint",
        Sub()
            Dim target = World.Waypoint
            If target IsNot Nothing AndAlso Player.CanTeleport Then
                Player.TeleportTo(target.Value)
            End If
        End Sub)
End Sub
```

## Members

### Properties

| Member | What it does |
|---|---|
| `Car` (property, get, `Vehicle?`) | The car you're driving this frame, or null (in a menu, on the title screen). |
| `Credits` (property, get/set, `int`) | Your credits (CR), as the HUD shows them. Values below 0 are set as 0. |
| `Level` (property, get, `int`) | Your driver level. |
| `SkillPoints` (property, get/set, `int`) | Skill points to spend in the skill tree. Values below 0 are set as 0. |
| `CurrentGarageId` (property, get, `int`) | The garage id of your current car (Garage > Change car). Use it with [Garage](Garage-CarCatalog-Profile). |
| `CanTeleport` (property, get, `bool`) | True if `TeleportTo` can be used on this game build. |

### Methods

| Member | What it does |
|---|---|
| `TeleportTo(Vector3 position)` | Puts your car on the road nearest `position`, facing along it, as the game's fast travel does: on the ground, stopped. Only X and Z need to be right. |
| `DriveCar(int carId, int colour = 0)` → `bool` | Puts you in that car (a Data_Car id, as `CarCatalog` has them) where you are, as a bucket list challenge does: the screen fades, your car goes and that one comes. It isn't added to your garage and nothing is saved. The swap happens at free roam's next update; false for a car the game hasn't got. Go back to your own car before starting an event (events take the car you're in). Game thread only. *New in 0.13.0.* |
| `DriveOwnCar()` → `bool` | Back in your own car (the garage's current one), the same way. Game thread only. *New in 0.13.0.* |
| `ReloadCar()` → `bool` | Loads your car again where you are, with the game's car reload: after `Garage.SetCurrent` or `Garage.Give`, to drive the new current car straight away (they only change which car the game loads next). Any thread. *New in 0.13.0.* |

## Notes
- `Player.Car` is null when you're not driving. Check for null (`Is Nothing` in VB) before using it.
- `Player.Car` is only valid for the frame you got it in. Get it again each tick; don't keep it.
- `Credits`, `Level`, `SkillPoints` and `CurrentGarageId` read and write the current [profile](Garage-CarCatalog-Profile). They throw an `InvalidOperationException` when no profile is loaded yet (the title screen). Changes reach the save the next time the game saves.
- After `TeleportTo`, the world loads around the car for a moment. The car is held still for about 2.5 seconds, and placed again after about 1.5 seconds.
- `TeleportTo` throws an `InvalidOperationException` if `CanTeleport` is false, or if the game's fast travel isn't there (for example, when you're not in free roam).
- On a game build the SDK doesn't know, `CanTeleport` is false and `platform.log` says so ("Player.TeleportTo off"). If the whole `Game` class is off, nothing runs on the game thread at all; see [Game](Game).
- Using these members off the game thread throws an `InvalidOperationException` that says to use `Game.Tick` or `Game.Run`.

## See also
- [Vehicle](Vehicle)
- [World](World)
- [Game](Game)
- [Garage, CarCatalog and Profile](Garage-CarCatalog-Profile)
- [ANNA](ANNA)
- [Threads](Threads)
