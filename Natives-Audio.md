# AUDIO natives

[All natives](Natives)

## FMOD_SYSTEM_PLAY_SOUND

```c
int AUDIO::FMOD_SYSTEM_PLAY_SOUND(FMOD::System* system, FMOD::Sound* sound, FMOD::ChannelGroup* group, bool paused, FMOD::Channel** channel)
```

FMOD's System::playSound, the game's own FMOD (low level). Returns FMOD_RESULT (0 is OK).

| | |
|---|---|
| Hash | `0x3A43E213` (`Natives.Audio.FmodSystemPlaySound`) |
| Address | `game+0x199B0F0` |
| In the PDB | `?playSound@System@FMOD@@QEAA?AW4FMOD_RESULT@@PEAVSound@2@PEAVChannelGroup@2@_NPEAPEAVChannel@2@@Z` |
| Thread | any |
| Used by | Audio |
| Tested in the game | yes |

## FMOD_CHANNEL_SET_VOLUME

```c
int AUDIO::FMOD_CHANNEL_SET_VOLUME(FMOD::ChannelControl* channel, float volume)
```

FMOD's ChannelControl::setVolume. Returns FMOD_RESULT.

| | |
|---|---|
| Hash | `0x9A873BA6` (`Natives.Audio.FmodChannelSetVolume`) |
| Address | `game+0x19A6470` |
| In the PDB | `?setVolume@ChannelControl@FMOD@@QEAA?AW4FMOD_RESULT@@M@Z` |
| Thread | any |
| Used by | Audio |
| Tested in the game | yes |

## FMOD_CHANNEL_SET_PAUSED

```c
int AUDIO::FMOD_CHANNEL_SET_PAUSED(FMOD::ChannelControl* channel, bool paused)
```

FMOD's ChannelControl::setPaused. Returns FMOD_RESULT.

| | |
|---|---|
| Hash | `0xDE432AA5` (`Natives.Audio.FmodChannelSetPaused`) |
| Address | `game+0x19A5E50` |
| In the PDB | `?setPaused@ChannelControl@FMOD@@QEAA?AW4FMOD_RESULT@@_N@Z` |
| Thread | any |
| Used by | Audio |
| Tested in the game | yes |

## FMOD_CHANNEL_STOP

```c
int AUDIO::FMOD_CHANNEL_STOP(FMOD::ChannelControl* channel)
```

FMOD's ChannelControl::stop. Returns FMOD_RESULT.

| | |
|---|---|
| Hash | `0x66CBBD50` (`Natives.Audio.FmodChannelStop`) |
| Address | `game+0x19A6730` |
| In the PDB | `?stop@ChannelControl@FMOD@@QEAA?AW4FMOD_RESULT@@XZ` |
| Thread | any |
| Used by | Audio |
| Tested in the game | yes |

