# domi_djbooth 1.0.0

DJ booths for a Qbox FiveM server. Each booth has independent playback, volume and recent tracks. Nearby players hear positional audio. Use ox_target to open the ox_lib menu.

## Install

1. Place `domi_djbooth` in your server resources.
2. Start the dependencies before the booth.

```cfg
ensure ox_lib
ensure qbx_core
ensure ox_target
ensure xsound
ensure domi_djbooth
```

If those dependencies already start in your server configuration, add only the last line after them.

## Configure a booth

Edit `config.lua` and restart the resource. The three sample locations come from the supplied config. The nightclub example is enabled and expects the active job `nightclub2`.

| Setting | Effect |
| --- | --- |
| `enabled` | Enables the target, sound and optional prop for this booth. |
| `coords` | Position of the ox_target interaction. |
| `interactDistance`, `targetRadius` | Controls the interaction distance and size of the target zone. |
| `soundCoords`, `soundRadius` | Optional speaker position and hearing radius in metres. The speaker defaults to `coords`. |
| `defaultVolume`, `maxVolume` | Initial volume and maximum selectable volume, from 0 to 100. |
| `job`, `minGrade`, `onDutyOnly` | Sets the active Qbox job, minimum grade and optional duty requirement. Use `job = false` for a public booth. |
| `bucket` | Routing bucket for the booth. Defaults to 0. |
| `prop.enabled` | Spawns the configured console when nearby. Use `false` when an MLO already has a console. |
| `prop.model`, `prop.coords` | GTA model and placement. The fourth value in a `vec4` is the heading. Set Z to the model's intended origin. |
| `prop.spawnDistance` | Distance in metres at which the local prop loads. |

YouTube links are enabled by `Config.AllowYouTube`. For direct HTTPS audio, add the host to `Config.AudioHosts` and use a URL ending in MP3, OGG, WAV, M4A or AAC. YouTube playback depends on the xSound build and whether the video permits embedded playback. The recent-track list and playback state reset on resource restart.

## In-game check

Use an allowed job to open the menu. Start a track and join the same location with a second player. Check the speaker range, pause/resume, volume and stop. Try the prop enabled and disabled, then disable the booth and check that its interaction and prop disappear after restarting the resource.
