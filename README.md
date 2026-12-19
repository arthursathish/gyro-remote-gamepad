<div align="center">

<img src="assets/icon.png" width="112" alt="Gyro Remote Gamepad icon">

# Gyro Remote Gamepad

**Your phone is the steering wheel for PC games.**<br>
Tilt to steer. Slide to brake. Drive your PC games with the phone you already own.

[![Latest release](https://img.shields.io/github/v/release/arthursathish/gyro-remote-gamepad?style=flat-square&label=Windows%20app&color=FFB224)](https://github.com/arthursathish/gyro-remote-gamepad/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/arthursathish/gyro-remote-gamepad/total?style=flat-square&color=35D0BA)](https://github.com/arthursathish/gyro-remote-gamepad/releases)
![Windows 10 and 11](https://img.shields.io/badge/Windows-10%20%7C%2011-5AA9FF?style=flat-square)
![Android 8.0 or newer](https://img.shields.io/badge/Android-8.0%2B-62D84E?style=flat-square)

<a href="https://github.com/arthursathish/gyro-remote-gamepad/releases/latest"><img alt="Download for Windows" src="https://img.shields.io/badge/Download%20for-Windows-0078D6?style=for-the-badge&logo=windows&logoColor=white"></a>
&nbsp;
<a href="https://gyroremotegamepad.site/download"><img alt="Get the Android app" src="https://img.shields.io/badge/Get%20the-Android%20app-3DDC84?style=for-the-badge&logo=android&logoColor=white"></a>

<br><br>

<img src="screenshots/pc/forza-horizon.png" width="880" alt="The Windows app showing the phone's racing screen live: brake, gas, gears and buttons">

<sub>The Windows app shows your phone's screen live. Everything you touch lights up.</sub>

</div>

<br>

## How it works

| 📱 **Your phone** | ⟶ | 💻 **The Windows app** | ⟶ | 🎮 **Your game** |
|:---:|:---:|:---:|:---:|:---:|
| Tilt, pedals and buttons | Wi-Fi, USB or Bluetooth | Turns them into a steering wheel or an Xbox controller | | Sees a normal wheel or controller |

You need both apps: the phone is the wheel, the Windows app passes it to the game.

## Features

<table>
<tr>
<td width="50%" valign="top">

### 🛞 Tilt to steer
Turn the phone like a wheel. **RECENTER** makes any position straight ahead, and a live tilt meter
shows the angle. Set the wheel turn for each game, from a quick 20° for racing to 900° for trucks.

</td>
<td width="50%" valign="top">

### 🦶 Slide pedals
Brake on the left, gas on the right. The further you slide, the harder you press. Brake always
wins, and you feel full brake pulse like ABS.

</td>
</tr>
<tr>
<td valign="top">

### 🚚 A truck cab in your hands
For Euro Truck Simulator 2 and American Truck Simulator: live speed, gear, RPM and fuel, plus
gears, engine, indicators, lights and wipers. The Windows app sets up the game's controls by
itself and keeps a backup.

</td>
<td valign="top">

### 🏁 Racing screens
Every racing game gets only the buttons it has. The ones you need while driving hard (gears,
nitro, handbrake) sit at the edges, under your thumbs.

</td>
</tr>
<tr>
<td valign="top">

### 🎮 A full gamepad
Two sticks, pressure triggers and every button, for any game that takes an Xbox controller.
Tilt can move the left stick.

</td>
<td valign="top">

### 🔌 Wi-Fi, USB or Bluetooth
No account and no sign-in. The phone finds your PC by itself and shows the delay in milliseconds.

</td>
</tr>
</table>

## Walk, then drive. One tap.

In **GTA V** the phone is a gamepad while you walk. Get in a car and tap **CAR**: pedals and tilt
steering are there at once. Tap **EXIT CAR** to get out. No mods: the game just sees an Xbox controller.

<table>
<tr>
<td width="50%"><img src="screenshots/pc/gta5-on-foot.png" alt="GTA V on foot: the gamepad with the CAR button"></td>
<td width="50%"><img src="screenshots/pc/gta5-in-car.png" alt="GTA V in a car: brake, gas, handbrake and car buttons"></td>
</tr>
<tr>
<td align="center"><sub>On foot: the gamepad, with <b>CAR</b> at the bottom</sub></td>
<td align="center"><sub>In the car: pedals, tilt and the car's buttons</sub></td>
</tr>
</table>

## Games

| Game | On the phone | Status |
|---|---|:---:|
| 🟧 **Euro Truck Simulator 2** | Truck cab with live data | ✅ Tested |
| 🟧 American Truck Simulator | Truck cab with live data | Not tested yet |
| 🩷 Forza Horizon | Racing | Not tested yet |
| 🩷 Need for Speed | Racing | Not tested yet |
| 🟥 NFS Most Wanted (2012) | Racing, no gear buttons | Not tested yet |
| 🟦 Forza Motorsport (2023) | Racing | Not tested yet |
| 🟦 Forza Motorsport 7 | Racing | Not tested yet |
| 🟦 Assetto Corsa | Racing | Not tested yet |
| 🟦 F1 series | Racing | Not tested yet |
| 🟩 Grand Theft Auto V | Gamepad on foot, **CAR** for pedals | Not tested yet |
| 🟦 Any other game | Full gamepad (Xbox controller) | If the game takes an Xbox controller |

<sub>"Not tested yet": the buttons follow the game's own default controller layout, but nobody has
driven it with the real game yet. Each game has its own colour in both apps.</sub>

<table>
<tr>
<td width="50%"><img src="screenshots/pc/nfs-most-wanted-2012.png" alt="NFS Most Wanted 2012 racing screen in red"></td>
<td width="50%"><img src="screenshots/pc/buttons.png" alt="Settings: change what each gamepad button does, per game"></td>
</tr>
<tr>
<td align="center"><sub>NFS Most Wanted (2012): nitro, handbrake and the EasyDrive arrows</sub></td>
<td align="center"><sub>Your own buttons for each game, and add your own games</sub></td>
</tr>
</table>

## Get started

1. **Install on Windows.** Download `GyroRemoteGamepad-Setup-<version>.exe` from
   [Releases](https://github.com/arthursathish/gyro-remote-gamepad/releases/latest) and run it. It also installs
   the two drivers the app needs (a virtual wheel and a virtual Xbox controller) and the game-data
   plugin for ETS2 and ATS.
2. **Connect the phone.** Get the [Android app](https://gyroremotegamepad.site/download), pick your
   game and connect by Wi-Fi, USB or Bluetooth.
3. **Drive.** Start the game and tilt the phone.

> [!NOTE]
> **Windows may warn you about the setup**, because it is not code-signed yet. Choose
> **More info**, then **Run anyway**. Each release lists the setup's SHA-256, so you can check
> that your download is the real one.

| | Needs |
|---|---|
| 💻 PC | Windows 10 or 11, 64-bit |
| 📱 Phone | Android 8.0 or newer, held sideways |

## Questions

<details>
<summary><b>Does it work with my game?</b></summary><br>

If your game accepts an Xbox controller, the gamepad works. Euro Truck Simulator 2 is tested. The
other ready-made screens follow each game's default controller layout and are not tested yet.
</details>

<details>
<summary><b>Do I need a cable?</b></summary><br>

No. Wi-Fi and Bluetooth work without one. A USB cable (Android's USB tethering) is often steadier,
and needs no driver or developer mode.
</details>

<details>
<summary><b>Do I need to set up ETS2?</b></summary><br>

No. The Windows app sets the wheel, pedals and keys by itself and keeps a backup of your old
controls. Uninstalling puts them back.
</details>

<details>
<summary><b>Which wheel turn should I use?</b></summary><br>

Racing: 40° to 70°, so a small tilt steers fully. Trucks: 180° or more, like a real wheel. Each
game keeps its own.
</details>

<details>
<summary><b>Does it work on iPhone?</b></summary><br>

No, only on Android 8.0 or newer.
</details>

<details>
<summary><b>Does it collect my data?</b></summary><br>

No. There is no account, no ads and no analytics. Your controls go straight from your phone to
your own PC.
</details>

## Help

- 🌐 [gyroremotegamepad.site](https://gyroremotegamepad.site)
- ✉️ support@apktemplates.com
- 🐞 Found a problem? [Open an issue](https://github.com/arthursathish/gyro-remote-gamepad/issues). In the Windows
  app, **Settings › Copy report** puts the details we need on your clipboard.

## Licence

Gyro Remote Gamepad is closed-source software. This repository holds only its description,
pictures and release downloads. Copyright © 2026 Gyro Remote Gamepad. All rights reserved: see
[LICENSE.md](LICENSE.md). The setup includes third-party parts under their own licences (ViGEmBus,
vJoy, scs-sdk-plugin, the Geist and Chakra Petch fonts).

<sub>Game names belong to their owners. Gyro Remote Gamepad is not connected with or endorsed by them.</sub>
