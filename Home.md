**FH2 Mod Platform for .NET** lets you write [FH2 Mod Platform](https://github.com/Trinculo54/fh2-mod-platform) mods for Forza Horizon 2 in **C#** or **VB.NET**. You don't need addresses, hooks or memory reads: the `FH2` classes give you the game itself.

```vb
ANNA.Items("Car").Add("Repair", Sub() Player.Car?.Repair())
AddHandler Game.Tick, Sub() If Player.Car?.SpeedKmh > 300 Then UI.Notify("Slow down", "")
If World.Waypoint IsNot Nothing Then Player.TeleportTo(World.Waypoint.Value)
```

> **0.14.0 is a preview.** The API can still change before 1.0, and some classes haven't been tested much in the game yet. See [Known issues](Known-issues).

## Where to start

| I want to… | Read |
|---|---|
| **Play** with .NET mods | [Installing](Installing), then [Troubleshooting](Troubleshooting) if something's wrong |
| **Try it out** with one file and no project | [Scripts](Scripts) |
| **Write a mod** | [Your first mod in C#](Your-first-mod-in-CSharp) or [Your first mod in VB](Your-first-mod-in-VB) |
| **Look something up** | The class pages in the sidebar, starting with [Game](Game) and [Player](Player) |
| **Work on the SDK itself** | [Building this repo](https://github.com/qiangqiang101/FH2-ModPlatform.NET#building-this-repo) in the README |

## What's in the box

- **The platform API in .NET:** game text, title-screen entries, files, the game database, settings, pages, hotkeys, commands, hooks and patches.
- **The `FH2` classes:** your car and every other car, the world, the HUD, sounds, the controller, menus, the mouse and keyboard, and FH2 ANNA's menu.
- **Forza Horizon 2 Presents Fast & Furious too:** the same mods run in the standalone, from its own folders. See [Fast & Furious](Fast-and-Furious).
- **Two ways to ship:** *hosted* (rebuild and reload while the game runs) or *NativeAOT* (one DLL, like any C++ mod). See [Hosted or NativeAOT?](Hosted-or-NativeAOT).
- **Scripts:** drop a `.cs` or `.vb` file in a folder and it runs. See [Scripts](Scripts).
- **A console** (`~` in game): the log as it's written, and a prompt for every mod's commands.

## Credits

- **[FH2 Mod Platform](https://github.com/Trinculo54/fh2-mod-platform)** by Trinculo54: what this SDK is built on.
- **[FH2 Modding Guide](https://github.com/Trinculo54/FH2-Modding-Guide)** by Trinculo54: its symbols (a PDB with names for the game's functions and classes) help find and check the game code the `FH2` classes use.
- **The FH2 mods whose findings the `FH2` classes build on:** FH2 ANNA, ANNA-DroneMode, FnFNitro, FH2 Underglow, FH2 NoPause, FH2 Livery Layer Patch, XboxMusicRadio and Garage Size; [FH2-CameraMods](https://github.com/Deuquan/FH2-CameraMods) by Deuquan, [Forza Horizon 2 Extra Options](https://github.com/RokkuDayo/ForzaHorizon2_ExtraOptions) by RokkuDayo, [FH2 Virtual Dashboard](https://github.com/suderek22/FH2_VirtualDashboard) by suderek22 and [WreckingBall](https://github.com/Trinculo54/WreckingBall) by Trinculo54. From the last four, only facts about the game (addresses, offsets, what a function does) are used, with code of our own.
