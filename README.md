<div align="center">

<img src=".github/readme/hero.png" alt="A pixel-art ant farm cross-section in golden light, fading into a reef and a leaf" width="100%">

# 🐜 Ant Vivarium

**A living pixel-art tank for your Android TV.**<br>
An ant colony, a reef and an anole terrarium that live on the real clock,<br>
feel your town's weather and keep going while the TV sleeps.

<br>

[![Download APK](https://img.shields.io/badge/⬇_Download-vivarium.apk-2ea043?style=for-the-badge)](https://github.com/alpine-vortex/ant-vivarium/releases/latest/download/vivarium.apk)

![Version 1.3.0](https://img.shields.io/badge/version-1.3.0-d4a373?style=flat-square)
![Android TV and Google TV](https://img.shields.io/badge/Android_TV_·_Google_TV-3ddc84?style=flat-square&logo=android&logoColor=white)
![Size 319 KB](https://img.shields.io/badge/size-319_KB-8d6e63?style=flat-square)
![No ads, no account](https://img.shields.io/badge/no_ads_·_no_account-5b8def?style=flat-square)

[Three tanks](#-three-tanks) · [Install](#-install-in-5-minutes) · [Remote](#-using-the-remote) · [Screensaver](#-as-your-screensaver) · [Updates](#-updates)

</div>

<br>

> [!TIP]
> Leave it on like a window into the soil. Every behaviour comes from
> published research or keepers' accounts and runs on the real clock, so
> what you see is what the animals would be doing right now.

<br>

## 🌿 Three tanks

Press **OK** and change the **Tank** line to switch. Each tank keeps its own
time and catches up on what happened while you were away.

<table>
<tr>
<td width="50%"><img src=".github/readme/ants.png" alt="Pixel-art ant nest with tunnels, brood and workers hauling a beetle"></td>
<td>

### 🐜 The ant colony

- 👑 A lone queen founds the nest; her first workers hatch weeks later
- ⛏️ Workers dig tunnels and chambers and forage along scent trails
- 🍯 They tend aphids for honeydew and drive off ladybird larvae
- 🪲 A team hauls a dead beetle home
- ❄️ The brood moves to the warmest chambers; in winter the colony rests
- 🪽 Winged queens and males leave on a mating flight
- 🌧️ Your town's rain, cold and wind reach the tank

</td>
</tr>
<tr>
<td>

### 🐠 The reef

- 💞 A clownfish pair lives in a bubble-tip anemone
- 🥚 They clean a patch, spawn, and the male fans the eggs
- 🌙 A week later the eggs hatch after dark and the larvae drift away
- 🌊 The anemone sways, draws in and changes its tentacles
- 🦐 The cleaner shrimp moults at night and leaves its old shell behind
- 🐌 A snail crawls the glass on most evenings
- 💡 Lights up at noon, out at 9 pm

</td>
<td width="50%"><img src=".github/readme/reef.png" alt="Pixel-art reef with a clownfish pair in an anemone and a cleaner shrimp"></td>
</tr>
<tr>
<td width="50%"><img src=".github/readme/anole.png" alt="Pixel-art green anole basking on a branch under a lamp"></td>
<td>

### 🦎 The anole terrarium

- ☀️ A male green anole basks under the lamp and cools off in the shade
- 🦗 He hunts crickets on feeding days, from cover
- 💧 He licks mist drops off the leaves
- 🩷 Now and then he bobs his head and flashes his pink dewlap
- 😴 At dusk he picks a leaf or thin perch and sleeps there
- ✨ Every few weeks he sheds to a fresh coat
- 🍂 Woodlice and springtails work the leaf litter

</td>
</tr>
</table>

<br>

## 📺 Install in 5 minutes

You only do this once. After that the app [updates itself](#-updates).

| | Step | Where |
|:-:|---|---|
| **1** | **Turn on developer mode** | Settings → System → About → select *Android TV OS build* **seven times** |
| **2** | **Get the Downloader app** | Free in the Play Store (by AFTVnews) |
| **3** | **Let Downloader install apps** | Settings → Apps → Security & restrictions → Unknown sources → *Downloader* on |
| **4** | **Download the vivarium** | Open Downloader, type the address below, choose *Install* |
| **5** | **Open Ant Vivarium** | From the apps row. It asks *"Weather for your town?"*: **OK** keeps it |

```
https://github.com/alpine-vortex/ant-vivarium/releases/latest/download/vivarium.apk
```

You can delete the downloaded file afterwards.

<br>

## 🎮 Using the remote

| Button | What it does |
|:-:|---|
| **OK** | Opens the menu: tank, sound, seasons, info, captions, speed, place, new colony |
| **▲ ▼** | Pick a line |
| **OK** | Switch it |
| **Back** | Closes the menu (with the menu shut, leaves the app) |

> [!NOTE]
> **New colony** asks you to press OK a second time, so a stray click never
> wipes your ants.

<br>

## 🌙 As your screensaver

<details>
<summary><b>Make the tank your TV's screensaver</b>: your colony, quiet, with no menu or captions</summary>

<br>

Any key brings the TV back to where it was.

**Some Android TVs** list it under Settings → System → Screen saver: pick
*Ant Vivarium* there.

**Google TV** lists only its own screensavers, so it takes one command from a
computer, once:

1. On the TV: Settings → System → Developer options → turn on *USB debugging*
   and *Wireless debugging*. Note the address under Wireless debugging (for
   example `192.168.1.40:5555`); pair first if it asks.
2. On the computer, install Android's
   [platform tools](https://developer.android.com/tools/releases/platform-tools)
   and run:

   ```sh
   adb connect 192.168.1.40:5555
   adb shell settings put secure screensaver_components xyz.hummingbee.vivarium/.TankDream
   ```

   Allow the computer when the TV asks.

To go back to Google's own screensaver:

```sh
adb shell settings put secure screensaver_components com.google.android.apps.tv.dreamx/.service.Backdrop
```

</details>

<br>

## 🔄 Updates

The app checks for a new version once or twice a day. When there is one, the
menu shows **Update to …**: press OK and confirm. The first time, Android asks
you to allow installs from Ant Vivarium; allow it, come back and press OK
again.

**Your colony always stays.**

<br>

<div align="center">

<sub>🐜 🐠 🦎<br>Pixel art in the README made with Sol. The tank itself is drawn pixel by pixel in code.</sub>

</div>
