# GameObjects

The game's own objects that [natives](Natives) take: `GameCode.Call(Natives.Garage.IsFull, GameObjects.Garage)`. Each is 0 when the game hasn't got it now (the title screen, loading, no race).

*New in 0.13.0.* **Thread:** the game's.

| Member | For |
|---|---|
| `Garage` | GARAGE natives: the profile's garage. |
| `PlayerManager` | GAME::LOCAL_PLAYER's first argument. |
| `WeatherManager` | WEATHER natives. |
| `CameraDirector` | CAMERA::DIRECTOR_* natives. |
| `RadioSystem` | RADIO::SET_STATION. |
| `CareerNavigation` | NAVIGATION natives; 0 unless a mod called `World.PrepareRoutes` in `OnInit`. |
| `RaceParticipants` | RACE::SORT_STANDINGS; 0 outside a race, or before a mod used `Race`. |
| `RaceOptions` | RACE::ROUTE_ID and the counts. |
| `CarSpawner` | TRAFFIC natives; 0 until a mod first set `World.TrafficEnabled` or `FreeRoamDrivatarsEnabled`. |

An object can go whenever the game moves on (an event ends, you go to the garage): get it again each frame rather than keeping it.
