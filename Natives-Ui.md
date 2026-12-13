# UI natives

[All natives](Natives)

## WINDOW_MANAGER

```c
ptr UI::WINDOW_MANAGER()
```

The UI's window manager.

| | |
|---|---|
| Hash | `0x74EEBE96` (`Natives.Ui.WindowManager`) |
| Address | `game+0x157D110` |
| In the PDB | no name yet |
| Thread | the UI's: not checked |
| Used by | Menus, UiElement |
| Tested in the game | yes |

## FOCUSED_ELEMENT

```c
ptr UI::FOCUSED_ELEMENT()
```

The UI element with the keyboard focus, or 0.

| | |
|---|---|
| Hash | `0x321DEB83` (`Natives.Ui.FocusedElement`) |
| Address | `game+0x1519FD0` |
| In the PDB | no name yet |
| Thread | the UI's: not checked |
| Used by | Menus.Focused |
| Tested in the game | yes |

## IS_TYPE_OF

```c
bool UI::IS_TYPE_OF(Type* type, Type* other)
```

True if `type` is `other` or derives from it (the UI framework's own types).

| | |
|---|---|
| Hash | `0x0E6AE9FF` (`Natives.Ui.IsTypeOf`) |
| Address | `game+0x154F960` |
| In the PDB | no name yet |
| Thread | any |
| Used by | UiElement |
| Tested in the game | yes |

## FIND_PROPERTY

```c
ptr UI::FIND_PROPERTY(Type* type, ptr name)
```

A type's dependency property by name (an AVUI String).

| | |
|---|---|
| Hash | `0x7B568AF0` (`Natives.Ui.FindProperty`) |
| Address | `game+0x157FF60` |
| In the PDB | no name yet |
| Thread | the UI's: not checked |
| Used by | SettingsTile |
| Tested in the game | yes |

## RAISE_PROPERTY_CHANGED

```c
void UI::RAISE_PROPERTY_CHANGED(ptr object, ptr property)
```

Tells bindings that a property of `object` changed.

| | |
|---|---|
| Hash | `0x16558486` (`Natives.Ui.RaisePropertyChanged`) |
| Address | `game+0xCF9C60` |
| In the PDB | `FH2_GAME_AVUI_PROPERTY_CHANGED` |
| Thread | the UI's: not checked |
| Used by | SettingsTile |
| Tested in the game | yes |

