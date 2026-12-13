# RADIO natives

[All natives](Natives)

## GET_RADIO_UI

```c
ptr RADIO::GET_RADIO_UI(RadioUis* uis, SharedPtr* out)
```

The radio UI, a shared reference into out ({ui, count}), from [game+0x34C0F40]. Let go of the count's reference after.

| | |
|---|---|
| Hash | `0x6E03F1EA` (`Natives.Radio.GetRadioUi`) |
| Address | `game+0x766C70` |
| In the PDB | no name yet |
| Thread | the game's (`Game.Tick`, `Game.Run`): checked |
| Used by | Radio.Next, Radio.Previous |
| Tested in the game | yes |

## CHANGE_STATION

```c
ulong RADIO::CHANGE_STATION(RadioUi* ui, int direction)
```

The next station (1) or the one before (0), as the game's D-pad does.

| | |
|---|---|
| Hash | `0x04A7894E` (`Natives.Radio.ChangeStation`) |
| Address | `game+0x660E50` |
| In the PDB | no name yet |
| Thread | the game's (`Game.Tick`, `Game.Run`): checked |
| Used by | Radio.Next, Radio.Previous |
| Tested in the game | yes |

## SET_STATION

```c
ulong RADIO::SET_STATION(RadioSystem* radio, std::string* station)
```

Tunes to a station by name ("Horizon Pulse"). GameObjects.RadioSystem gives the radio.

| | |
|---|---|
| Hash | `0x7EC8A212` (`Natives.Radio.SetStation`) |
| Address | `game+0x1021450` |
| In the PDB | no name yet |
| Thread | the game's (`Game.Tick`, `Game.Run`): checked |
| Used by | Radio.SetStation |
| Tested in the game | not yet |

