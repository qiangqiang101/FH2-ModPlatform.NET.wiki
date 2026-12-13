# STRINGS natives

[All natives](Natives)

## LOOKUP

```c
wchar* STRINGS::LOOKUP(StringManager* manager, uint table, uint key)
```

A string table's text for `key` (UTF-16), "" for one no table has. Table numbers are given out while the game runs.

| | |
|---|---|
| Hash | `0x90E8D4AE` (`Natives.Strings.Lookup`) |
| Address | `game+0x123D780` |
| In the PDB | no name yet |
| Thread | any |
| Used by | GameDb.AddStringAnswer |
| Tested in the game | not yet |

## MAKE_DISPLAY_STRING

```c
ptr STRINGS::MAKE_DISPLAY_STRING(DisplayString** out, char* text, int length)
```

A new display string from ANSI text (length -1: to the end). Each call makes a new 0x18-byte object.

| | |
|---|---|
| Hash | `0x223BD270` (`Natives.Strings.MakeDisplayString`) |
| Address | `game+0x323310` |
| In the PDB | `MakeDisplayString` |
| Thread | the game's (`Game.Tick`, `Game.Run`): checked |
| Used by | UI.Notify (platforms before 2.9.0) |
| Tested in the game | yes |

## SET_DISPLAY_STRING_WIDE

```c
void STRINGS::SET_DISPLAY_STRING_WIDE(DisplayString* string, wchar* text, int length)
```

Sets a display string's text as UTF-16, so any language shows.

| | |
|---|---|
| Hash | `0xB712ED9D` (`Natives.Strings.SetDisplayStringWide`) |
| Address | `game+0x12467B0` |
| In the PDB | no name yet |
| Thread | the game's (`Game.Tick`, `Game.Run`): checked |
| Used by | UI.Notify (platforms before 2.9.0) |
| Tested in the game | yes |

