# Natives

The game's own functions, callable from your mod the way ScriptHookVDotNet's `Function.Call` calls GTA V's natives. Each native here has its arguments known from code of the SDK's that uses it.

*New in 0.13.0.* This page and the namespace pages are made from the SDK's native table, `natives/natives.json`.

## Calling one

```csharp
// by its hash: a Natives constant, or GameCode.Hash("GARAGE::IS_FULL")
bool full = GameCode.Call<bool>(Natives.Garage.IsFull, garage);
float fov = GameCode.Call<float>(Natives.Camera.ChaseGetFov, camera);
```

```vb
Dim full = GameCode.Call(Of Boolean)(Natives.Garage.IsFull, garage)
```

Before a call, `GameCode.Call` checks what it can: the number and kinds of the arguments, the thread for natives of the game's thread, and that the function's code is this game build's. It can't check that the objects you pass are alive and of the right kind: a wrong one ends the game (.NET can't catch it). For the everyday things, the `FH2` classes (`Vehicle`, `Garage`, `Camera`...) do it safely.

| Argument | Goes as |
|---|---|
| `int`, `long`, `bool`, an enum, `nint` | an integer |
| `float`, `double` | a float |
| `string` | a `char*` (UTF-8) or `wchar_t*` (UTF-16), as the native takes, for the call |
| `Vector3` | a pointer to `x, y, z, 0` |
| `byte[]` | a pointer to it (the game can write into it) |
| `Vehicle` | its handle |
| `null` | a null pointer |

A `std::string*` argument: `GameCode.NewStdString("text")`.

`Call<T>` gives back the result as `T`: `bool`, an integer type, `nint`, `float`, `double`, or `string` (a `char*` read as UTF-8).

**By address:** `GameCode.CallAddress(ModPlatform.GameBase + 0x4825B0, nav)` calls any of the game's functions, with nothing checked but that the address is in its code. The [Game functions](Game-functions) pages list the game's named functions, from the FH2 Modding Guide's symbols, with their addresses.

## Namespaces (72 natives, 54 used by features tested in the game)

| Namespace | Natives |
|---|---|
| [AI](Natives-Ai) | SET_DRIVER_MODE, SET_DRIVER_PROFILE |
| [AUDIO](Natives-Audio) | FMOD_SYSTEM_PLAY_SOUND, FMOD_CHANNEL_SET_VOLUME, FMOD_CHANNEL_SET_PAUSED, FMOD_CHANNEL_STOP |
| [CAMERA](Natives-Camera) | MOUNTED_GET_FOV, CHASE_GET_FOV, MOUNTED_GET_VIEW_MATRIX, CHASE_GET_VIEW_MATRIX, DIRECTOR_CURRENT_GROUP, DIRECTOR_SET_GROUP, DIRECTOR_REPLAY_SHOT, FLASH |
| [GAME](Natives-Game) | FEATURE_UNLOCKS, IS_FEATURE_UNLOCKED, LOCAL_PLAYER |
| [GARAGE](Natives-Garage) | IS_FULL, SAVED_CAR_COUNT, CAR_LOAD_OPTIONS, SET_CURRENT_CAR |
| [INPUT](Natives-Input) | IS_CONTEXT_ACTIVE |
| [MEMORY](Natives-Memory) | ALLOCATE, FREE, FREE_OBJECT |
| [NAVIGATION](Natives-Navigation) | NEAREST_CAREER_EVENT, NEAREST_BUCKET_LIST, NEAREST_ROAD_TRIP, NEAREST_BONUS_BOARD, NEAREST_BARN_FIND, SNAP_TO_ROAD_NODE |
| [RACE](Natives-Race) | SORT_STANDINGS, COUNT_CHECKPOINT, SET_PARTICIPANT_STATE, MOVE_GATE, ROUTE_ID, DRIVATAR_COUNT, CAR_COUNT |
| [RADIO](Natives-Radio) | GET_RADIO_UI, CHANGE_STATION, SET_STATION |
| [STRINGS](Natives-Strings) | LOOKUP, MAKE_DISPLAY_STRING, SET_DISPLAY_STRING_WIDE |
| [TRAFFIC](Natives-Traffic) | DESPAWN_TRAFFIC, DESPAWN_FESTIVAL, RESPAWN |
| [TRAVEL](Natives-Travel) | GET_FAST_TRAVEL_MODULE, DEBUG_FAST_TRAVEL, SET_STREAMING_FOCUS |
| [UI](Natives-Ui) | WINDOW_MANAGER, FOCUSED_ELEMENT, IS_TYPE_OF, FIND_PROPERTY, RAISE_PROPERTY_CHANGED |
| [VEHICLE](Natives-Vehicle) | SET_HEADLIGHTS, SET_HEADLIGHTS_BY_DRIVER, SET_HAZARDS, SET_LEFT_INDICATOR, SET_RIGHT_INDICATOR, SET_AI_DRIVER, SEND_ANIMATION_EVENT, ANIMATION_GRAPH_SET_DETAIL, CLEAR_DAMAGE_TOTALS, PRESENTATION_APPLY_DAMAGE, BODY_WORLD_MATRIX |
| [WEATHER](Natives-Weather) | MANAGER_OF, FIND_PRESET, SET_CONTROL, RELEASE |
| [WORLD](Natives-World) | CLEAR_REWIND, LOCK_WEAK_WORLD |

## Hashes

A native's hash is the Jenkins one-at-a-time hash of its name in lower case, as GTA's: `GameCode.Hash("GARAGE::IS_FULL")`. Each is on its namespace's page.

## Adding one

Work out its arguments (the [Game functions](Game-functions) pages and the FH2 Modding Guide help), add it to `natives/natives.json` and run `python tools/natives/natives.py`: it makes `Natives`, the table and these pages.
