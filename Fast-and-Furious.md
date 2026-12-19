# Fast & Furious

*New in 0.14.0. Needs FH2 Mod Platform 2.10.0 or later.*

.NET mods also run in **Forza Horizon 2 Presents Fast & Furious**, the standalone game. Each game keeps its own folders, so FH2's mods never load in Fast & Furious, and the other way round.

## Where things go

| | Forza Horizon 2 | Fast & Furious |
|---|---|---|
| Platform.NET (`FH2DotNet.dll`) | `fh2-mods\` | `fh2ff-mods\` |
| The SDK, script compiler and console | `fh2-mods\dotnet\` | `fh2ff-mods\dotnet\` |
| Hosted mods | `fh2-mods-dotnet\<Name>\` | `fh2ff-mods-dotnet\<Name>\` |
| Scripts | `fh2-mods-dotnet\scripts\` | `fh2ff-mods-dotnet\scripts\` |
| NativeAOT mods | `fh2-mods\` | `fh2ff-mods\` |
| `platform.log` | `fh2-mods\` | `fh2ff-mods\` |

The release zip has both `fh2-mods` and `fh2ff-mods`, so extracting it into the Azimuth folder sets up both games. See [Installing](Installing).

## What works there

- **The whole platform API:** settings, pages, hotkeys, commands, pop-ups, tips, text, files, the game database, the HUD layer, hooks and patches.
- **Most of the `FH2` classes and natives**, at Fast & Furious's own addresses:
  - your car and every other car
  - the profile and garage
  - time of day and weather
  - the camera, sound and exhaust flames
  - the radio
  - FH2 ANNA's menu
  - `World.SpawnCar`, `Player.DriveCar` and the waypoint

**Off in Fast & Furious, for now:**
- The HUD speedometer's gauges (`Hud.SetGaugeItem`).
- `World.Places` and `World.TravelTo`: Fast & Furious has one map, so `TravelTo` returns false.
- `World.TrafficEnabled = false` doesn't clear the traffic yet.

`platform.log` says which features are off.

## Writing a mod for both games

Most mods work in both games unchanged: the `FH2` classes find their own addresses in whichever game runs.

The exception is a mod that hooks or patches the game's code itself, through `HookFunction`, `HookInstruction`, `PatchBytes` and the like, at FH2's addresses. In Fast & Furious, other code is at those addresses, and a hook there would crash the game. So:

- **Read `RunningGame` before you hook or patch the game.** It tells the SDK your mod knows which game it's in.
- **If your mod never reads it,** the SDK assumes it was made for FH2. In Fast & Furious, its hooks and patches in the game are refused, and `platform.log` says `made for Forza Horizon 2`. The rest of the mod keeps working: its MODS rows, pages, commands and the `FH2` classes.
- **To find an address in Fast & Furious,** `ModPlatform.GameOffset(fh2Offset)` gives the address of an FH2 function there, or 0 if the platform doesn't know one. Check the code at that address before hooking: Fast & Furious's instructions point to other addresses, so FH2's byte signatures don't match there.

```csharp
protected override void OnInit()
{
    var at = RunningGame == GameKind.FastAndFurious
        ? ModPlatform.GameOffset(0x729A70)   // Fast & Furious's copy of FH2's function, or 0
        : 0x729A70;
    if (at == 0) { Log("not in this game"); return; }
    // ... hook ModPlatform.GameBase + at
}
```

```vb
Protected Overrides Sub OnInit()
    Dim at As IntPtr = If(RunningGame = GameKind.FastAndFurious, ModPlatform.GameOffset(&H729A70), New IntPtr(&H729A70))
    If at = IntPtr.Zero Then Log("not in this game") : Return
    ' ... hook ModPlatform.GameBase + at
End Sub
```

## Members

| Member | What it does |
|---|---|
| `Mod.RunningGame` (property, `GameKind`) | The game that's running: `GameKind.ForzaHorizon2` or `GameKind.FastAndFurious`. Reading it marks your mod as knowing which game runs (see above). Available from `OnInit`. |
| `ModPlatform.Game` (property, `GameKind`) | The same, without marking your mod. On a platform older than 2.10.0, always `ForzaHorizon2`. |
| `ModPlatform.IsFastAndFurious` (property, `bool`) | True in Fast & Furious. |
| `ModPlatform.GameOffset(nint fh2Offset)` → `nint` | The running game's offset for one of FH2's: FH2's own in FH2, and in Fast & Furious its counterpart, or 0 when the platform doesn't know it. It knows the offsets it uses itself and those in the platform's `fh2game.h`. |
| `Mod.ReadGameFile(string zip, string name)` → `byte[]?` | A file from the running game's own media zips, as the game ships it, to edit and hand back with `SetFile`: `ReadGameFile("UI.zip", "Controls/HUDRadioControl.xaml")`. In Fast & Furious, that game's own copy. Null if it isn't there. Any thread. |
| `ModPlatform.ModsDir` (property, `string`) | The running game's mods folder: `fh2-mods` or `fh2ff-mods`. |
| `ModPlatform.DotNetModsDir` (property, `string`) | The running game's hosted mods folder: `fh2-mods-dotnet` or `fh2ff-mods-dotnet`. |

`GameKind`: `ForzaHorizon2` (1, the 24 Nov 2015 exe) or `FastAndFurious` (2, the 27 Jul 2015 exe).

## Building straight into Fast & Furious

A project's `<FH2ModsDir>` installs your mod when you build. For Fast & Furious, point it at `fh2ff-mods`, and for a hosted mod, also set `<FH2DotNetModsDir>`:

```xml
<FH2ModsDir>D:\Games\Azimuth\fh2ff-mods</FH2ModsDir>
<FH2DotNetModsDir>D:\Games\Azimuth\fh2ff-mods-dotnet</FH2DotNetModsDir>
```

Without `<FH2DotNetModsDir>`, a hosted mod is copied to `fh2-mods-dotnet`, FH2's folder.

## See also
- [Installing](Installing)
- [Hosted or NativeAOT?](Hosted-or-NativeAOT)
- [Reading game memory safely](GameCode)
- The platform's own notes on Fast & Furious: [fast-and-furious.md](https://github.com/Trinculo54/fh2-mod-platform/blob/main/docs/fast-and-furious.md)
