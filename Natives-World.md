# WORLD natives

[All natives](Natives)

## CLEAR_REWIND

```c
void WORLD::CLEAR_REWIND(Rewind* rewind, int a, int b)
```

Forgets the rewind buffer: pass [game+0x34D5710], 1, 1, and only while the recorder [game+0x34D5700] is there.

| | |
|---|---|
| Hash | `0xF1E7F35F` (`Natives.World.ClearRewind`) |
| Address | `game+0x99C4C0` |
| In the PDB | no name yet |
| Thread | the game's (`Game.Tick`, `Game.Run`): checked |
| Used by | Game.ClearRewind |
| Tested in the game | yes |

## LOCK_WEAK_WORLD

```c
ptr WORLD::LOCK_WEAK_WORLD(WeakWorld* weak, SharedPtr* out)
```

A shared reference to the world from a weak one (out: {object, control block}), or {0, 0}. The reference is yours to let go of.

| | |
|---|---|
| Hash | `0x2B5F2B02` (`Natives.World.LockWeakWorld`) |
| Address | `game+0x1908670` |
| In the PDB | no name yet |
| Thread | the game's (`Game.Tick`, `Game.Run`): checked |
| Used by | World.RouteToNearest |
| Tested in the game | yes |

