<img src="logo/aim-master-icon.png" width="96" alt="Aim Master">

# Aim Master

<a href="https://discord.gg/9y4JvAytqr"><img src="https://img.shields.io/badge/Join%20us-Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Join us on Discord" height="36"></a>

<img src="images/gameplay.webp" alt="Aim Master gameplay" width="100%">

Aim Master is a free, non-profit project made for the VALORANT community. Its only goal is to make VALORANT more fun for players who struggle with their aim, so they can improve at their own pace.

Have an idea for a better way to play, or a suggestion? [Get in touch with us on Discord](https://discord.gg/9y4JvAytqr).

## Download

Download [**Aim-Master-Setup.exe**](https://github.com/marcusqin111-boop/aim-master/releases/latest/download/Aim-Master-Setup.exe) (1.7 GB) and double-click it to install. Requires 64-bit Windows 10 or 11.

- The installer is not code-signed, so Windows may say the publisher can't be verified. You can check the file against [SHA256SUMS.txt](https://github.com/marcusqin111-boop/aim-master/releases/latest/download/SHA256SUMS.txt).
- In-app updates come from the original openVaim project. Installing one turns the app back into openVaim.
- Settings and training history are stored in `%APPDATA%\AimTrainer`, shared with openVaim.
- The interface is available in English, 한국어, 日本語 and 中文 under **Settings → Language**.

## What's in this repository

- `aim-master.patch`: every change made to openVaim
- `logo/`: logo and icons
- `.github/workflows/build.yml`: gets the openVaim source, applies the patch, builds and tests the installer, then publishes it to Releases

## Credits and license

Based on [openVaim](https://github.com/unkwsr/open-aim) 1.5.1. The openVaim code is MIT licensed, see `LICENSE`. Maps, models and art are not covered by the MIT license.

Aim Master is not affiliated with or endorsed by Riot Games. VALORANT and its maps and art belong to Riot Games.
