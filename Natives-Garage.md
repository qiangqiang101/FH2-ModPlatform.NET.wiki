# GARAGE natives

[All natives](Natives)

## IS_FULL

```c
bool GARAGE::IS_FULL(Garage* garage)
```

True when the game won't add another car: cars added this session + SAVED_CAR_COUNT >= 550 (or what Garage.SetCapacity made it).

| | |
|---|---|
| Hash | `0x08981E92` (`Natives.Garage.IsFull`) |
| Address | `game+0x2E77F0` |
| In the PDB | no name yet |
| Thread | the game's (`Game.Tick`, `Game.Run`): checked |
| Used by | Garage.IsFull |
| Tested in the game | yes |

## SAVED_CAR_COUNT

```c
uint GARAGE::SAVED_CAR_COUNT(Garage* garage)
```

SELECT COUNT() FROM the garage's table: the cars saved in the profile. Cars added this session are in the vector at garage+0x60..0x68 too.

| | |
|---|---|
| Hash | `0x023A56AA` (`Natives.Garage.SavedCarCount`) |
| Address | `game+0x2E0210` |
| In the PDB | no name yet |
| Thread | the game's (`Game.Tick`, `Game.Run`): checked |
| Used by | Garage.Count |
| Tested in the game | yes |

## CAR_LOAD_OPTIONS

```c
ptr GARAGE::CAR_LOAD_OPTIONS(CarLoadOptions* options)
```

Fills `options` (about 0x60 bytes, zeroed first) with the defaults, for SET_CURRENT_CAR. Returns it.

| | |
|---|---|
| Hash | `0x6DDB123E` (`Natives.Garage.CarLoadOptions`) |
| Address | `game+0x215EC0` |
| In the PDB | no name yet |
| Thread | the game's (`Game.Tick`, `Game.Run`): checked |
| Used by | Garage.SetCurrent |
| Tested in the game | yes |

## SET_CURRENT_CAR

```c
void GARAGE::SET_CURRENT_CAR(Garage* garage, int garageId, CarLoadOptions* options)
```

Makes the car with garageId your current car (Main/CareerCar), as Pause > My Cars does. It's driven from the next time the game loads your car.

| | |
|---|---|
| Hash | `0xE50653DF` (`Natives.Garage.SetCurrentCar`) |
| Address | `game+0x2DE4E0` |
| In the PDB | no name yet |
| Thread | the game's (`Game.Tick`, `Game.Run`): checked |
| Used by | Garage.SetCurrent |
| Tested in the game | yes |

