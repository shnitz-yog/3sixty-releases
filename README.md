# 3SIXTY

The studio app for the 360° jewellery box: live view and camera controls, the turntable, recording, editing the spin and stills, and saving the spin, video and stills.

This repo holds only the finished app. The source is private.

## Download

**[3SIXTY.dmg](https://github.com/shnitz-yog/3sixty-releases/releases/latest/download/3SIXTY.dmg)**: always the newest version. Open it and drag 3SIXTY into Applications.

Needs macOS 14 (Sonoma) or later. Runs on Macs with Apple silicon and on Intel Macs.

## The first time

macOS says it can't check 3SIXTY, because it isn't from the App Store and isn't notarized by Apple. Allow it once:

- **macOS 15 and later:** click Done in the message, then open System Settings › Privacy & Security, scroll down to "3SIXTY was blocked…", click **Open Anyway** and enter the Mac's password.
- **macOS 14:** Control-click 3SIXTY › Open › Open.

After that it opens as usual. The DMG's "Read Me - Install" has the details.

## The camera

3SIXTY controls the Sony over USB with gphoto2, and writes spins as AVIF with libavif. Install both once with [Homebrew](https://brew.sh):

```
brew install gphoto2 libavif
```

On the camera: Menu › Setup › USB › USB Connection Mode › PC Remote.

## Updates

3SIXTY checks for a new version once a day, and from 3SIXTY › Check for Updates…. It downloads the update, checks it against the release here, and reopens by itself.
