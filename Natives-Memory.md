# MEMORY natives

[All natives](Natives)

## ALLOCATE

```c
ptr MEMORY::ALLOCATE(size_t size)
```

The game's own allocator, for objects the game frees itself.

| | |
|---|---|
| Hash | `0x690E89A8` (`Natives.Memory.Allocate`) |
| Address | `game+0x3229C0` |
| In the PDB | `operator_new` |
| Thread | any |
| Used by | SettingsTile |
| Tested in the game | yes |

## FREE

```c
void MEMORY::FREE(ptr block)
```

The game's operator delete.

| | |
|---|---|
| Hash | `0xDFF34815` (`Natives.Memory.Free`) |
| Address | `game+0x31C7B0` |
| In the PDB | `FH2_GAME_OPERATOR_DELETE` |
| Thread | any |
| Used by | Garage.Add |
| Tested in the game | yes |

## FREE_OBJECT

```c
void MEMORY::FREE_OBJECT(ptr object)
```

Frees a ref-counted UI object whose count (+0x10) reached 0.

| | |
|---|---|
| Hash | `0x33A29368` (`Natives.Memory.FreeObject`) |
| Address | `game+0x257730` |
| In the PDB | `OBJECT_FREE` |
| Thread | any |
| Used by | Hud.HideAll, UiElement |
| Tested in the game | yes |

