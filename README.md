# Video Live Wallpaper

An Android app that lets you use a video or animated GIF stored on your device as a live wallpaper. This repository is an independent fork of [codeg0blin/video-live-wallpaper](https://github.com/codeg0blin/video-live-wallpaper).

<p align="center">
  <img src="fastlane/metadata/android/en-US/images/phoneScreenshots/1.jpg" width="260" alt="Main screen: choose media and playback options">
  <img src="fastlane/metadata/android/en-US/images/phoneScreenshots/2.jpg" width="260" alt="Android's live wallpaper preview screen">
</p>

## Features

- Pick a video or animated GIF with Android's system file picker
- Preview the selected media in the app before applying it
- Choose whether videos loop continuously or play once and hold the final frame
- Optional one-shot video animation when the phone is unlocked
- Fill scaling to cover the display edge to edge
- Correct orientation for portrait phone videos
- Apply wallpaper through Android's system confirmation screen
- No ads, analytics, or network access

## How this fork differs from the upstream project

The upstream project includes adjustable playback speed and both Fill and Fit scaling. This fork intentionally changes those behaviors and adds playback controls:

- **Original playback speed:** The playback-speed controls are removed. Videos play at their encoded speed, and GIFs use their frame timing without a speed multiplier.
- **Fill-only scaling:** The Fit option is removed. Wallpapers always fill the display edge to edge.
- **Loop or play once:** Video looping can be enabled or disabled. When disabled, the video plays once and holds its final frame.
- **Play on unlock:** An optional one-shot video animation can play after the phone is unlocked. It is enabled by default when no preference has been saved; an existing explicit user preference is preserved.
- **Selection is separate from applying:** Choosing a video or GIF only updates the in-app selection and preview. It does not change the active wallpaper. The selected media is activated only after tapping **Set as Live Wallpaper** and continuing through Android's system confirmation screen.

These are fork-specific changes relative to the [upstream repository](https://github.com/codeg0blin/video-live-wallpaper), not a version-to-version comparison.

## Download and install

Download the APK from this fork's [GitHub Releases](https://github.com/AnkitNayak-dev/video-live-wallpaper/releases/latest) page.

1. Open the latest release.
2. Download the `Video-Live-Wallpaper.apk` asset (not the source-code ZIP).
3. Open the APK on your Android device and approve installation if Android asks.

If Android reports that the app cannot be installed, an existing copy may have been signed with a different key. Android may require you to uninstall that copy before installing this APK; uninstalling removes its local app data.

Requires Android 8.0 (API 26) or newer.

## How it works

The app implements an Android `WallpaperService` that plays the active video using `MediaPlayer`. The in-app selection is stored separately from the active wallpaper source, so browsing for or previewing another file does not replace the current wallpaper. The active source is updated when the user taps the apply button.

Video frames are decoded to a `SurfaceTexture` and drawn by a small OpenGL ES 2.0 renderer (`VideoFrameRenderer.kt`). The renderer applies the video's rotation and fills the display. Video looping is optional; when disabled, playback stops at the end and the final frame remains visible.

GIFs use the app's pure-Kotlin GIF89a decoder (`GifDecoder.kt`) and `GifPlayer.kt`, rather than `MediaPlayer`. GIF frames use their own timing and the same Fill renderer. The app detects GIFs from their file header. Transparent GIF areas are drawn black, and GIF files over 50 MB are not supported.

Applying a wallpaper opens Android's system live-wallpaper picker, where the system preview and confirmation are shown. Android controls whether a live wallpaper appears on the home screen, lock screen, or both; behavior can vary by device.

## Privacy

The app has no internet permission and contains no analytics, tracking, or advertising code. Media files remain on the device. The app stores local URI references and playback preferences in `SharedPreferences`.

## Building

Open the project in Android Studio, or build from the command line:

```bash
./gradlew test lint assembleDebug
./gradlew assembleRelease
```

GitHub Actions runs tests and lint checks and builds the installable debug APK artifact.

Requires JDK 17 and Android SDK 34 (`compileSdk`/`targetSdk` 34, `minSdk` 26).

## Changelog

Release-specific notes are maintained in [fastlane/metadata/android/en-US/changelogs](fastlane/metadata/android/en-US/changelogs).

## Contributing

Bug reports and suggestions are welcome via [issues](https://github.com/AnkitNayak-dev/video-live-wallpaper/issues).

## License

Apache License 2.0. See [LICENSE](LICENSE) and [NOTICE](NOTICE).

See [ATTRIBUTION.md](ATTRIBUTION.md) for the open-source libraries used by this app and source-code attribution.
