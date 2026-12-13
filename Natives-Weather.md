# WEATHER natives

[All natives](Natives)

## MANAGER_OF

```c
ptr WEATHER::MANAGER_OF(Player* player)
```

The weather manager of a player: pass GAME::LOCAL_PLAYER(manager, 1). GameObjects.WeatherManager gives it.

| | |
|---|---|
| Hash | `0x78E862D8` (`Natives.Weather.ManagerOf`) |
| Address | `game+0x2E2E90` |
| In the PDB | no name yet |
| Thread | the game's (`Game.Tick`, `Game.Run`): checked |
| Used by | World.Weather |
| Tested in the game | not yet |

## FIND_PRESET

```c
int WEATHER::FIND_PRESET(WeatherManager* manager, std::string* name)
```

A preset's index in media\weather\Presets.xml ("Clear", "StormBCloudyA"). 0 for a name it hasn't got, the same as the first preset's: check the name first (World.WeatherPresets).

| | |
|---|---|
| Hash | `0x28ED68F7` (`Natives.Weather.FindPreset`) |
| Address | `game+0x1981E00` |
| In the PDB | no name yet |
| Thread | the game's (`Game.Tick`, `Game.Run`): checked |
| Used by | World.SetWeather |
| Tested in the game | not yet |

## SET_CONTROL

```c
void WEATHER::SET_CONTROL(WeatherManager* manager, WeatherControl* control)
```

Forces a preset. Control, 0x40 bytes zeroed: +0 1 (has a preset), +4 the preset index, +0x32 1, +0x34 1.0f, +0x38 1.

| | |
|---|---|
| Hash | `0xA179EC99` (`Natives.Weather.SetControl`) |
| Address | `game+0x1981860` |
| In the PDB | `Weather::SetControl` |
| Thread | the game's (`Game.Tick`, `Game.Run`): checked |
| Used by | World.SetWeather |
| Tested in the game | not yet |

## RELEASE

```c
void WEATHER::RELEASE(WeatherManager* manager)
```

Lets the weather go its own way again.

| | |
|---|---|
| Hash | `0x9D80738A` (`Natives.Weather.Release`) |
| Address | `game+0x1981C80` |
| In the PDB | `Weather::ReleaseControl` |
| Thread | the game's (`Game.Tick`, `Game.Run`): checked |
| Used by | World.ReleaseWeather |
| Tested in the game | not yet |

