# INPUT natives

[All natives](Natives)

## IS_CONTEXT_ACTIVE

```c
bool INPUT::IS_CONTEXT_ACTIVE(Input* input, int context)
```

True if an input context (driving, menus...) is active.

| | |
|---|---|
| Hash | `0x0CEA485B` (`Natives.Input.IsContextActive`) |
| Address | `game+0x1072890` |
| In the PDB | no name yet |
| Thread | the game's (`Game.Tick`, `Game.Run`): checked |
| Used by | GameInput |
| Tested in the game | yes |

