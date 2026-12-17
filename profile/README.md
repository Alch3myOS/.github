<div align="center">

<img src="../assets/hero.svg" alt="Alch3myOS" width="100%"/>

<br/>

<p>
  <a href="https://alch3myos.github.io"><img src="https://img.shields.io/badge/Website-alch3myos.github.io-8B5CF6?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Website"/></a>
  <a href="https://t.me/Alch3myOS"><img src="https://img.shields.io/badge/Updates-Telegram-26A5E4?style=for-the-badge&logo=telegram&logoColor=white" alt="Telegram channel"/></a>
  <a href="https://t.me/Alch3myDiscussion"><img src="https://img.shields.io/badge/Chat-Telegram-26A5E4?style=for-the-badge&logo=telegram&logoColor=white" alt="Telegram group"/></a>
  <a href="https://sourceforge.net/projects/alch3myos/files/"><img src="https://img.shields.io/badge/Mirror-SourceForge-FF6600?style=for-the-badge&logo=sourceforge&logoColor=white" alt="SourceForge"/></a>
  <img src="https://img.shields.io/badge/Android-17-3DDC84?style=for-the-badge&logo=android&logoColor=white" alt="Android 17"/>
</p>

**A clean, fast Android 17 for Google Pixel phones, with ArcaniumUI: one place to make the whole phone yours.**

</div>

<img src="../assets/divider.svg" width="100%"/>

## ✨ Highlights

- **ArcaniumUI**: every customization in one hub, with search, instead of spread across Settings.
- **Settings styles**: Stock, Minimal, Aurora and Alch3mist, with icons that match on every page and sub-menu.
- **Quick Settings your way**: Alch3mist tiles, tile shapes, a QS wallpaper and a header image.
- **Notifications and sliders**: pick a style for the shade, notifications and volume/brightness sliders.
- **Presets**: apply a complete look in one tap, or save your own and export or import it.
- **Built-in OTA updates**: the Updater checks for official builds and installs them for you.
- **Pixel-first**: built and tested on the phones below, by people who use them every day.

<img src="../assets/divider.svg" width="100%"/>

## 📱 Supported Devices

Official builds for Google Pixel 8 through Pixel 11. Each link opens that phone's page on the website.

| Phone | Codename | Maintainer | Links |
|---|---|---|---|
| Pixel 8 | `shiba` | Libra420T | [Download](https://alch3myos.github.io/downloads.html#shiba) · [Install](https://alch3myos.github.io/install.html?device=shiba) · [Changelog](https://alch3myos.github.io/changelog.html?device=shiba) |
| Pixel 8 Pro | `husky` | Libra420T | [Download](https://alch3myos.github.io/downloads.html#husky) · [Install](https://alch3myos.github.io/install.html?device=husky) · [Changelog](https://alch3myos.github.io/changelog.html?device=husky) |
| Pixel 8a | `akita` | Libra420T | [Download](https://alch3myos.github.io/downloads.html#akita) · [Install](https://alch3myos.github.io/install.html?device=akita) · [Changelog](https://alch3myos.github.io/changelog.html?device=akita) |
| Pixel 9 | `tokay` | Pyrtle93 | Coming soon |
| Pixel 9 Pro | `caiman` | Pyrtle93 | Coming soon |
| Pixel 9 Pro XL | `komodo` | Pyrtle93 | Coming soon |
| Pixel 9a | `tegu` | Pyrtle93 | Coming soon |
| Pixel 10 | `frankel` | Libra420T | [Download](https://alch3myos.github.io/downloads.html#frankel) · [Install](https://alch3myos.github.io/install.html?device=frankel) · [Changelog](https://alch3myos.github.io/changelog.html?device=frankel) |
| Pixel 10 Pro | `blazer` | Libra420T | [Download](https://alch3myos.github.io/downloads.html#blazer) · [Install](https://alch3myos.github.io/install.html?device=blazer) · [Changelog](https://alch3myos.github.io/changelog.html?device=blazer) |
| Pixel 10 Pro XL | `mustang` | Libra420T | [Download](https://alch3myos.github.io/downloads.html#mustang) · [Install](https://alch3myos.github.io/install.html?device=mustang) · [Changelog](https://alch3myos.github.io/changelog.html?device=mustang) |
| Pixel 10a | `stallion` | — | Coming soon |
| Pixel 11 | `cubs` | Pyrtle93 | Coming soon |
| Pixel 11 Pro | `grizzly` | Pyrtle93 | Coming soon |
| Pixel 11 Pro XL | `kodiak` | Pyrtle93 | Coming soon |

<img src="../assets/divider.svg" width="100%"/>

## 📥 Install and Update

1. Open your phone's **Install** page from the table above and follow it step by step: it lists the
   exact files and commands for that phone.
2. Back up first: a first install wipes your data.
3. After that, updates come over the air: **Settings → System → System update** downloads and installs the
   next official build, and your data stays.

Every release also posts in the [Telegram channel](https://t.me/Alch3myOS), with its changelog.

<img src="../assets/divider.svg" width="100%"/>

## 🛠️ Build From Source

```sh
repo init -u https://github.com/Alch3myOS/android -b 17 --git-lfs
repo sync -c --force-sync -j$(nproc --all)
. build/envsetup.sh
lunch alch3my_<codename>-<buildtype>     # e.g. alch3my_grizzly-userdebug
m bacon
```

Short on disk or bandwidth? Add `--depth=1` to `repo init`. The full guide is in the
[manifest](https://github.com/Alch3myOS/android).

<img src="../assets/divider.svg" width="100%"/>

## 💬 Community and Support

- **Updates:** [t.me/Alch3myOS](https://t.me/Alch3myOS): new builds and changelogs.
- **Chat and help:** [t.me/Alch3myDiscussion](https://t.me/Alch3myDiscussion): ask questions, share setups.
- **Bugs:** open an issue on the repo it belongs to with the bug report form, and attach a log
  (see [SUPPORT.md](https://github.com/Alch3myOS/.github/blob/17/SUPPORT.md)).
- **Security:** please report privately, see [SECURITY.md](https://github.com/Alch3myOS/.github/blob/17/SECURITY.md).

<img src="../assets/divider.svg" width="100%"/>

## 📂 Where the Source Lives

| Where | What |
|---|---|
| [github.com/Alch3myOS](https://github.com/Alch3myOS) | The manifest, OTA feed and most of the platform |
| [github.com/Alch3myOS-Devices](https://github.com/orgs/Alch3myOS-Devices/repositories) | Device, kernel and vendor trees |
| [gitea.com/Alch3myOS](https://gitea.com/Alch3myOS) | frameworks_base, ArcaniumUI, Settings and other large repos |
| [gitlab.com/Alch3myOS](https://gitlab.com/Alch3myOS) | vendor_extras |

Every repo uses the `17` branch.

<img src="../assets/divider.svg" width="100%"/>

## 🙏 Credits

Alch3myOS stands on the work of the Android Open Source Project and the many developers
whose open source changes we build on. Their authorship is kept in every commit
we bring in. Thank you also to our testers and everyone in the community.

<div align="center">

<sub>Made with care for Pixel phones · Alch3myOS</sub>

</div>
