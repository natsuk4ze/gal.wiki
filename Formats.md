# Overview

Basically, `gal` automatically identifies formats and saves media. Therefore, users of this package do not need to do their own filtering for formats.
If an attempt is made to save media that is not supported by the OS, this package will `throw` a `GalException.notSupportedFormat`. So, it is important to properly handle the error by `try-catch`.

> **⚠️**
**File names must include the extension**. Saving files without file extensions is currently not supported as it may cause unexpected behavior or make them unrecognizable to the gallery app.



If you encounter a `GalException` with a major file type such as mp4, please check and see if the format (video codec) is supported by the OS.
Both the file type and format (video codec) must be supported.

> If you want to save a video with an unsupported video codec, you may need to re-encode the video using [ffmpeg_kit_flutter](https://pub.dev/packages/ffmpeg_kit_flutter).

## Docs
- [iOS Supported Formats](https://support.apple.com/en-in/guide/motion/motn1252ada3/mac)
- [Android Supported Formats](https://developer.android.com/guide/topics/media/media-formats)