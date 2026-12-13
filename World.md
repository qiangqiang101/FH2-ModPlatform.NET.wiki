# World

The world around you: every car on the road, the nearest ones, the time of day and how fast it passes, and the waypoint you've set on the map.

**Thread:** game thread only (`Game.Tick`, `Game.Run`, an ANNA entry). `Waypoint` can be read from any thread.

## Example

Two ANNA menu entries: one tells you how far the nearest Drivatar is, one sets the time to noon.

```csharp
protected override void OnInit()
{
    ANNA.Menu.Add("Nearest Drivatar", () =>
    {
        var mine = Player.Car;
        var other = World.GetNearestVehicle(kind: VehicleKind.Drivatar);
        if (mine is null || other is null) return;
        UI.Notify(other.Model?.ShortName ?? "A car", $"{mine.DistanceTo(other):F0} m away");
    });
    ANNA.Menu.Add("Noon", () => World.TimeOfDay = TimeSpan.FromHours(12));
}
```

```vb
Protected Overrides Sub OnInit()
    ANNA.Menu.Add("Nearest Drivatar",
        Sub()
            Dim mine = Player.Car
            Dim other = World.GetNearestVehicle(kind:=VehicleKind.Drivatar)
            If mine Is Nothing OrElse other Is Nothing Then Return
            UI.Notify(If(other.Model?.ShortName, "A car"), $"{mine.DistanceTo(other):F0} m away")
        End Sub)
    ANNA.Menu.Add("Noon", Sub() World.TimeOfDay = TimeSpan.FromHours(12))
End Sub
```

## Members

### Properties

| Member | What it does |
|---|---|
| `Vehicles` (property, get, `IReadOnlyList<Vehicle>`) | Every car the game updated last frame: yours, Drivatars, traffic. |
| `TimeOfDay` (property, get/set, `TimeSpan`) | The time of day, as the world's clock has it. Setting it moves the sun straight away. Values past 24 hours (or below 0) wrap round. |
| `TimeScale` (property, get/set, `float`) | How fast the clock runs: 1 is the game's own pace, 0 stops it. Values below 0 are set as 0. |
| `Waypoint` (property, get, `Vector3?`) | The waypoint you've set on the map, or null if there's none (or the HUD isn't up to say, in the garage for example). It's on the road where the sat-nav's route ends, with the ground's height; or the map's pin when there's no route. Any thread. |
| `LightLevel` (property, get, `float`) | How much light there is where you're driving, as the game's lighting has it. It drops to a fifth or less in a tunnel; compare it with a moment ago rather than with a fixed number. -1 if it can't be read. Any thread. *New in 0.12.0.* |
| `WeatherPresets` (property, get, `IReadOnlyList<WeatherPreset>`) | The game's weather presets (`Name`, `Severity`), from media\weather\Presets.xml: "Clear", "CloudyA", "ThreateningStormACloudyA", "StormBCloudyA"... Any thread. *New in 0.13.0.* |
| `Weather` (property, get, `string?`) | The preset in force now, or null if it isn't known (on Storm Island the game has presets of its own). Game thread only. *New in 0.13.0.* |
| `TrafficEnabled` (property, get/set, `bool`) | Road traffic. False: the traffic about goes at once and no more comes, as when the game clears the roads for an event; true brings it back. Any thread. *New in 0.13.0.* |
| `FreeRoamDrivatarsEnabled` (property, get/set, `bool`) | The free-roam Drivatars, off and back on the same way. Any thread. *New in 0.13.0.* |
| `SpawnedCars` (property, get, `IReadOnlyList<SpawnedCar>`) | The cars `SpawnCar` asked for that aren't gone yet. Any thread. *New in 0.13.0.* |

### Methods

| Member | What it does |
|---|---|
| `GetNearestVehicle(Vector3? from = null, VehicleKind? kind = null)` → `Vehicle?` | The car nearest `from` (your car's position if you leave it out), not counting yours. Only cars of `kind`, if you give one. Null if there's none. |
| `GetVehiclesInRange(float radius, Vector3? from = null)` → `IReadOnlyList<Vehicle>` | Cars within `radius` metres of `from` (your car if you leave it out), nearest first, not counting yours. |
| `PrepareRoutes()` | Call it from `OnInit` if you use `RouteToNearest`: it hooks the game's navigation module as the game starts. Only mods that call it get the hook, because FH2 ANNA turns its own routes off when another mod hooked that module first. *New in 0.12.0.* |
| `RouteToNearest(Destination destination)` → `bool` | Sets the GPS route to the nearest `Event`, `BucketList`, `RoadTrip` stop, `BonusBoard` (found, not smashed) or `BarnFind` rumour, as ANNA's voice commands did. Call `PrepareRoutes` from `OnInit` first. False if there's none. Game thread only. *New in 0.12.0.* |
| `Places(Destination kind)` → `IReadOnlyList<Place>` | Every event, bucket list, road trip stop, bonus board or barn find on the map you're on, each a `Place(Kind, Name, Position, Id, State)`: the entity's name ("barn_find_03"), where it is, an id (the event's, the bucket list challenge's, the road trip location's, the barn find car's model id; -1 for a bonus board) and `PlaceState` `Hidden` (not found or locked), `Available` or `Done` (smashed, collected). Pair it with `FastTravel` or `Player.TeleportTo`. Needs `PrepareRoutes()` from `OnInit`, as `RouteToNearest` does. Game thread only. *New in 0.13.0.* |
| `Map` (property, get, `GameMap`) | The map you're on: `Mainland` (track 542), `StormIsland` (549), or `Unknown` without a world. Any thread. *New in 0.13.0.* |
| `TravelTo(GameMap map)` → `bool` | The game's own trip to the other map: the car stops, the screen fades, the loading screen shows, and you drive on there. It starts at free roam's next update (dropped after 30 s if you're not driving in free roam). False if you're on that map already or the game's code isn't as expected. Any thread. Hosted mods and scripts are ready for it; a NativeAOT mod calls `PrepareMapTravel()` from `OnInit` first. *New in 0.13.0.* |
| `PrepareMapTravel()` → `bool` | Gives the game the two entity groups `TravelTo` starts its trips with (`EntityModel/entities_fh2dotnet_*.xml`). From `OnInit`, NativeAOT mods only. *New in 0.13.0.* |
| `SetWeather(string preset)` → `bool` | Forces the weather to a preset, as an event's weather does, until `ReleaseWeather`. False for a name the game hasn't got. Game thread only. *New in 0.13.0.* |
| `ReleaseWeather()` | Lets the weather go its own way again (it changes from what you forced as the game's does, which can take minutes). Game thread only. *New in 0.13.0.* |
| `SpawnCar(int carId, Vector3 position, Vector3 forward, SpawnStyle style = Parked)` → `SpawnedCar` | Puts a car (a Data_Car id, as `CarCatalog` has them) into the world at `position`, pointing along `forward`: the game loads its model and puts it down as it does its own traffic. `Parked` is the car on its own, with nobody driving; `Traffic` is driven by the game's traffic AI, which may take it away again. Any thread; it starts at the car spawner's next update (free roam) and takes a moment while the model loads: watch `SpawnedCar.State` (`Waiting`, `Loading`, `Placing`, `Spawned`, `Failed` with `Error`, `Removed`). `SpawnedCar.Vehicle` is the car once it's in; `SpawnedCar.Remove()` takes it out. *New in 0.13.0.* |
| `ReserveCarSlots(int count)` → `bool` | Keeps `count` of the game's car places free for `SpawnCar` by lowering how many traffic cars the game keeps loaded (18 as it ships): so many fewer traffic cars about, and spawned cars go straight in. From `OnInit` only, as the game reads the file (EntityModel/AI/CarLoadingSettings.xml) as it starts; with several mods the largest count wins. *New in 0.13.0.* |

## Notes
- Like every `Vehicle`, the cars you get here are only valid for this frame. Don't keep them between ticks.
- If you leave out `from` and you're not driving (no `Player.Car`), `GetNearestVehicle` returns null and `GetVehiclesInRange` returns an empty list.
- `TimeOfDay` and `TimeScale` throw an `InvalidOperationException` when the world isn't loaded.
- `Waypoint` throws an `InvalidOperationException` when the game isn't ready yet (still loading, or a game build the SDK doesn't know).
- On a game build where the sat-nav isn't as expected, `Waypoint` is always null and `platform.log` says so ("World.Waypoint off").
- `SpawnCar` shares the game's 32 places for loaded cars with your car, the Drivatars and the traffic, which stay loaded even when they're off the roads, so in free roam they're usually all taken. Then it has the game unload the traffic's loaded cars to make room (the traffic about may thin out for a moment), and fails ("no free car slot") if none comes free within 15 s. `ReserveCarSlots` in `OnInit` avoids that: 4 is plenty for a few cars at a time. The game removes spawned cars itself when it unloads the world (the garage, travelling to the other map).
- Distances and positions are in metres: X and Z across the map, Y up.
- Using the game-thread members from another thread throws an `InvalidOperationException` that says to use `Game.Tick` or `Game.Run`.

## See also
- [Vehicle](Vehicle)
- [Player](Player)
- [Game](Game)
- [MapView, PhotoCamera and GarageCamera](MapView-PhotoCamera-GarageCamera)
- [Threads](Threads)
