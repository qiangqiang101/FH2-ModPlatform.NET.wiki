# CAMERA natives

[All natives](Natives)

## MOUNTED_GET_FOV

```c
float CAMERA::MOUNTED_GET_FOV(Camera* camera)
```

The driver, hood and bumper cameras' field of view, an angle in radians (vtable slot +0x70).

| | |
|---|---|
| Hash | `0xC8C72646` (`Natives.Camera.MountedGetFov`) |
| Address | `game+0x10340F0` |
| In the PDB | no name yet |
| Thread | the one the game draws from: not checked |
| Used by | Camera.FovScale |
| Tested in the game | yes |

## CHASE_GET_FOV

```c
float CAMERA::CHASE_GET_FOV(Camera* camera)
```

The chase cameras' field of view, an angle in radians (vtable slot +0x70).

| | |
|---|---|
| Hash | `0x35AF4DBF` (`Natives.Camera.ChaseGetFov`) |
| Address | `game+0x1034120` |
| In the PDB | no name yet |
| Thread | the one the game draws from: not checked |
| Used by | Camera.FovScale |
| Tested in the game | yes |

## MOUNTED_GET_VIEW_MATRIX

```c
ptr CAMERA::MOUNTED_GET_VIEW_MATRIX(Camera* camera, float* out12)
```

The mounted cameras' view matrix into out12 (3 rows: right, up, forward, the translation in each row's 4th float). Vtable slot +0x50.

| | |
|---|---|
| Hash | `0x21BDF188` (`Natives.Camera.MountedGetViewMatrix`) |
| Address | `game+0x1034360` |
| In the PDB | `CameraFollow::ViewMatrix` |
| Thread | the one the game draws from: not checked |
| Used by | Camera.Shake, Camera.ViewUpdated |
| Tested in the game | yes |

## CHASE_GET_VIEW_MATRIX

```c
ptr CAMERA::CHASE_GET_VIEW_MATRIX(Camera* camera, float* out12)
```

The chase cameras' view matrix into out12.

| | |
|---|---|
| Hash | `0x19AF6141` (`Natives.Camera.ChaseGetViewMatrix`) |
| Address | `game+0x1034430` |
| In the PDB | `Camera::CCamFollow::GetViewTransform_x3` |
| Thread | the one the game draws from: not checked |
| Used by | Camera.Shake, Camera.ViewUpdated |
| Tested in the game | yes |

## DIRECTOR_CURRENT_GROUP

```c
int* CAMERA::DIRECTOR_CURRENT_GROUP(CameraGroups* groups)
```

The camera director's current group (camera mode). Pass director+0x1B0.

| | |
|---|---|
| Hash | `0xCC575BF0` (`Natives.Camera.DirectorCurrentGroup`) |
| Address | `game+0x399FF0` |
| In the PDB | no name yet |
| Thread | the game's (`Game.Tick`, `Game.Run`): checked |
| Used by | Camera.Group |
| Tested in the game | yes |

## DIRECTOR_SET_GROUP

```c
void CAMERA::DIRECTOR_SET_GROUP(CameraDirector* director, int group)
```

Switches the director to camera group `group` (13: the replay's cameras), as the camera button does.

| | |
|---|---|
| Hash | `0x29CFB1D0` (`Natives.Camera.DirectorSetGroup`) |
| Address | `game+0xFE5780` |
| In the PDB | `CMultiCam::SetActiveCamera` |
| Thread | the game's (`Game.Tick`, `Game.Run`): checked |
| Used by | Camera.Group |
| Tested in the game | yes |

## DIRECTOR_REPLAY_SHOT

```c
void CAMERA::DIRECTOR_REPLAY_SHOT(CameraDirector* director, uint8 label)
```

Picks the replay shot with this label and switches to group 13: 17 and 19 are slow orbits.

| | |
|---|---|
| Hash | `0x6B04C2A8` (`Natives.Camera.DirectorReplayShot`) |
| Address | `game+0xFE5E30` |
| In the PDB | no name yet |
| Thread | the game's (`Game.Tick`, `Game.Run`): checked |
| Used by | Camera.ShowReplayShot |
| Tested in the game | yes |

## FLASH

```c
void CAMERA::FLASH(View* view, int kind, float seconds)
```

The game's white flash between cameras: kind 3, 0.6 s. Not while the view's +0xB1 is set (one is already on).

| | |
|---|---|
| Hash | `0x5AAAC33A` (`Natives.Camera.Flash`) |
| Address | `game+0xFDDAE0` |
| In the PDB | no name yet |
| Thread | the game's (`Game.Tick`, `Game.Run`): checked |
| Used by | Camera.Flash |
| Tested in the game | yes |

