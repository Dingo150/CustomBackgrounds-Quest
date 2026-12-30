# CustomBackgrounds for Beat Saber Quest

Use your own images as custom backgrounds in Beat Saber on Meta Quest.

This project is a Quest adaptation of the CustomBackgrounds mod, maintained for **Beat Saber 1.40.8**.

![CustomBackgrounds settings](vlcsnap-2026-11-19-20h54m21s736.png)

## Features

- Use your own **360° panoramic images** as an in-game background.
- Supports **PNG, JPG and JPEG** image files.
- Choose an image from the in-game settings.
- Refresh the image list after adding or changing files.
- Adjust the background rotation.
- Set the target image resolution.
- Optionally hide the Beat Saber environment, rings and lights.
- Enable or disable the custom background.

## Adding your own backgrounds

Place your image files in the mod's CustomBackgrounds folder:

`ModData/com.beatgames.beatsaber/Mods/CustomBackgrounds`

Add PNG, JPG or JPEG files, then use the **Refresh** button in the mod settings so they appear in the image selector.

For the intended wraparound effect, use an equirectangular 360° panorama. Higher-resolution images generally give better results; 4K or 8K panoramas are recommended where practical.

## Compatibility

- **Platform:** Meta Quest (standalone)
- **Beat Saber:** 1.40.8

## Source and development

The source code and build files are in the `CustomBackgrounds-1.40.8-bsml-ui-pass` directory.

## Credits

This Quest adaptation builds on the original [Beat Saber CustomBackgrounds PC mod by Raemien](https://github.com/Raemien/BeatSaberCustomBackgrounds).

Thanks to:
- [BSMG Wiki](https://bsmg.wiki/modding/intro.html) for Beat Saber modding resources.
- [Lauriethefish](https://github.com/Lauriethefish) for QuestPatcher and the Quest mod template.
- [beatsaber-hook contributors](https://github.com/sc2ad/beatsaber-hook) for beatsaber-hook.

---

If you try the mod, feedback and suggestions are welcome.
