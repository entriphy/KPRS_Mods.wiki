# AssetLoader [WIP]

This plugin logs additional info to the console that may be helpful for modding. This can be viewed by:
* Reading `BepInEx/LogOutput.log`
* Setting `Logging.Console.Enabled` to `true` in `BepInEx/config/BepInEx.cfg`, which opens a console log window when launching the game.

The following file formats are supported:
* Sound: `wav`
  * If your `wav` file does not work in-game, try re-encoding the file.
* Models: `gltf` *(not implemented)*

# Door to Phantomile
Upon launching the game with AssetLoader installed, AssetLoader will create the following directories in `BepInEx/plugins/AssetLoader/dtp`:
* `sound` (Sound files)
* `sound/bgm` (Background music)
* `sound/se` (Sound effects)
* `sound/voice` (Voice clips)

## Sound
When a sound clip starts playing in-game, AssetLoader will log the type and ID of the sound clip like so:
```
[Info   :   Console] se s_p00080
[Info   :   Console] bgm bgm052
[Info   :   Console] se s_s00020
[Info   :   Console] voice s_v00502
[Info   :   Console] se s_s00030
[Info   :   Console] se s_p00080
[Info   :   Console] se s_p00080
[Info   :   Console] bgm bgm051
[Info   :   Console] se s_p00080
```
To replace an audio clip, place a wav file in the following directories: (**The name of the file must be all lowercase.**)
* `bgm`: `AssetLoader/dtp/sound/bgm/<id>.wav`
* `se`: `AssetLoader/dtp/sound/se/<id>.wav`
* `voice`: `AssetLoader/dtp/sound/voice/<id>.wav`

ex. To replace `s_v00502` (wahoo voice clip), place the file in `AssetLoader/dtp/sound/voice` as `s_v00502.wav`.

# Lunatea's Veil
Upon launching the game with AssetLoader installed, AssetLoader will create the following directories in `BepInEx/plugins/AssetLoader/lv`:
* `chr_infos` (Models, *not implemented yet*)
* `sound` (Sound files)
* `sound/bgm` (Background music)
* `sound/ppt` (Cutscene voice clips)
* `sound/se` (Sound effects)

## Sound
When a sound clip starts playing in-game, AssetLoader will log the type and ID of the sound clip like so:
```
[Info   :   Console] BGM BGM002
[Info   :   Console] BGM BGM086
[Info   :   Console] BGM BGM086
[Info   :   Console] BGM BGM065
[Info   :   Console] BGM BGM070
[Info   :   Console] BGM BGM009_1
[Info   :   Console] BGM BGM079
[Info   :   Console] VOICE PPT_S19_000
[Info   :   Console] VOICE PPT_S19_001
[Info   :   Console] VOICE PPT_S19_002
[Info   :   Console] VOICE PPT_S19_003
[Info   :   Console] VOICE PPT_S19_004
[Info   :   Console] VOICE PPT_S19_005
[Info   :   Console] VOICE PPT_S19_006
```
To replace an audio clip, place a wav file in the following directories: (**The name of the file must be all lowercase.**)
* `BGM`: `AssetLoader/lv/sound/bgm/<id>.wav`
* `SE`: `AssetLoader/lv/sound/se/<id>.wav`
* `VOICE`: `AssetLoader/lv/sound/ppt/<id>.wav`

ex. To replace `PPT_S19_004`, place the file in `AssetLoader/lv/sound/ppt` as `ppt_s19_004.wav`.

#### Sample files
* Replace Popka's "Yo!" with "amogus" ([tweet](https://twitter.com/t4ils__/status/1546975436856446976)): [Download](https://github.com/entriphy/KPRS_Mods/raw/main/.github/example_files/ppt_s01_008.wav) (rename to `ppt_s01_008.wav`)
* Replace Klonoa's "Huh?" in the Tat chase cuscene with whatever the "huh" sound is from idk ([tweet](https://twitter.com/t4ils__/status/1575601650227507201)): [Download](https://github.com/entriphy/KPRS_Mods/raw/main/.github/example_files/ppt_s19_004.wav) (rename to `ppt_s19_004.wav`)
