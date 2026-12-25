# NanoDuo 2.2

English | [简体中文](README.zh-CN.md)

<img src="icon.png" width="112" height="112" alt="NanoDuo 2.2 app icon">

NanoDuo turns an **iPod nano (7th generation)** into a Bluetooth mouse and short-video paging remote. Version 2.2 combines the previously separate NanoMouse and NanoFlip into one app.

## Download and installation

**First install [NanoApps](https://github.com/nfzerox/NanoApps#download-and-install-nanoapps) on your iPod nano (7th generation).** Make sure the NanoApps app opens normally from the home screen before installing NanoDuo. This ZIP contains only NanoDuo and the third-party notices; it does not include NanoApps or system firmware.

**[Download NanoDuo 2.2 package (ZIP, 177 KiB)](https://github.com/pro1433223-sketch/NanoDuo/releases/download/v2.2/NanoDuo-2.2-nano7.zip)** · [Installation steps](#installation-steps) · [Release notes](https://github.com/pro1433223-sketch/NanoDuo/releases/tag/v2.2)

![NanoDuo Bluetooth connection, pointer speed, and button settings animation](preview.gif)

**Want to try the interface first?** Open [preview.html](preview.html) in a desktop browser (also available in [简体中文](preview.zh-CN.html)). It is an interactive demo and will not connect to real Bluetooth devices.

## Using NanoDuo to browse Douyin on an iPad

<table>
  <tr><th>Remote main screen</th><th>Paging method</th></tr>
  <tr>
    <td><img src="douyin-remote.png" width="240" alt="The up arrow on the right goes to the previous video, and the down arrow goes to the next video"></td>
    <td><img src="douyin-settings.png" width="240" alt="Keyboard paging selected"></td>
  </tr>
</table>

Play videos on your iPad and control them with the nano. The screenshots above show the NanoDuo 2.2 interface.

1. After [installing and pairing](#installation-steps), open Douyin on your iPad and go to a short-video playback page.
2. Tap the up arrow on the right for the previous video and the down arrow for the next one. Swipe up or down along the slider to scroll through pages. The diamond button sends play/pause by default; long-press it to assign another action.
3. If the arrows don't change videos, first make sure Douyin is on a video playback page, then open the gear in the top-left corner of the nano and tap the up/down arrows and slider icon to confirm "Keyboard paging" is selected. You can also try "Slide to scroll".

Different versions of iPadOS and Douyin may respond differently to keyboard and media keys. In the interactive preview, choose "Mouse & Remote" or "Paging settings" to view the interfaces. The screenshots and GIF show the original Chinese interface; the interactive preview is available in [English](preview.html) and [简体中文](preview.zh-CN.html).

## Installation steps

For **iPod nano (7th generation)**. This version was developed for firmware 1.1.2 (39A10023); compatibility with other firmware has not been verified.

1. **Back up and prepare NanoApps.** Back up the data on your nano first. If it is still on the stock system, follow the [NanoApps installation guide](https://github.com/nfzerox/NanoApps#download-and-install-nanoapps) to choose your model and complete the installation. Users who can already open the NanoApps app can continue directly.
2. **Download and extract** [NanoDuo-2.2-nano7.zip](https://github.com/pro1433223-sketch/NanoDuo/releases/download/v2.2/NanoDuo-2.2-nano7.zip). Select this file under **Assets** on GitHub. The **Source code** archives that GitHub generates automatically contain only the repository files.
3. **Copy the app.** Connect the nano to your computer with a USB cable and copy the entire extracted `NanoDuo.nanoapp` folder into `Apps/` at the root of the nano's disk. Afterwards you should see `Apps/NanoDuo.nanoapp/manifest.napp`. Keep the existing `Library/` and `Data/` folders.
4. **Eject** the nano safely, then unplug it. Open NanoDuo on the home screen. If the icon does not appear, first check the folder hierarchy and whether NanoApps runs normally.
5. **Pair.** Turn off Bluetooth in the nano's original system and keep Bluetooth on for your Mac or iPad. Open NanoDuo and tap "Start Pairing", then choose "NanoDuo" on the Mac or iPad. Make sure the six-digit numbers match on both sides before accepting the pairing.

**Upgrading from an older version** — Back up the old app folder to your computer first. If NanoDuo is already installed, replace the folder with the same name. If you used the two-app version, after confirming the new version works you can move `NanoMouse.nanoapp` and `NanoFlip.nanoapp` out of `Apps/` and keep only one NanoDuo entry.

## Controls and exiting

- Swipe in the dot-grid area on the left to control the pointer; the buttons at the bottom are the left and right mouse buttons. Short-press the volume + or − button on the side to adjust pointer speed; long-press to scroll up or down respectively.
- The gear on the launch screen lets you save default button assignments. Changes made in "Gear → Button settings" after connecting apply only to the current session.
- Short-press the top power button to manually sleep or wake the screen. Side buttons still work while the screen is locked. To temporarily stop input and keep the current pairing, choose "Gear → Pause control", then tap "Resume control" to continue.
- The double-arrow icon in the upper-right corner switches between Mac and iPad. Up to two devices are remembered per session, and one is controlled at a time.
- **Returning to the original system restarts the nano and clears this pairing.** Tap "Gear → Exit → Restart" to return. If pairing fails again, ignore only this nano's old Bluetooth entry on the corresponding Mac or iPad, then pair again.

## Package verification

The SHA-256 checksum of `NanoDuo-2.2-nano7.zip` is

```text
f945b823a886f91aab5393078c23bfd6f9be79ba387e0c056126fa90d253a11c
```

## Dependencies and usage notes

NanoDuo depends on [NanoApps](https://github.com/nfzerox/NanoApps) for loading and uses components from [NanoOS](https://github.com/j-w-i/NanoOS), [NanoEmu](https://github.com/tenspav/NanoEmu), and [BTstack](https://github.com/bluekitchen/btstack). For personal, non-commercial use only. Please keep the third-party notices file (`第三方声明.txt`) in the archive. The redistribution license for NanoOS has not been confirmed. This project is not affiliated with Apple or Douyin.
