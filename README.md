![Rewise Air and its iPhone app](images/hero.png)

# Rewise

**A small device that makes the air conditioner you already own smart.** Most ACs only have a remote. Rewise Air learns or recognises that remote and puts the AC on your phone, with no wiring and no electrician.

**[Website](https://rewisehome.com)** · **[iPhone app](https://apps.apple.com/mt/app/rewise-smart-ac-control/id6816710912)** · **[Home Assistant integration](https://github.com/lucaregianini/rewise-home-assistant)**

> [!NOTE]
> **This page shows the product, not its code.** Rewise is a real product, so its code, hardware files and business details are private. The pictures are from [rewisehome.com](https://rewisehome.com).

## The app

<table>
<tr>
<td align="center"><img src="images/app-air.png" width="200" alt="AC control"><br><br><b>Control</b><br>From anywhere</td>
<td align="center"><img src="images/app-automations.png" width="200" alt="Automations"><br><br><b>Automations</b><br>Based on time or the room</td>
<td align="center"><img src="images/app-energy.png" width="200" alt="Energy"><br><br><b>Energy</b><br>Estimated running cost</td>
<td align="center"><img src="images/app-tv.png" width="200" alt="TV remote"><br><br><b>TV</b><br>Other remotes too</td>
</tr>
</table>

<p align="center"><img src="images/app.gif" width="280" alt="Short tour of the Rewise app"></p>

## The device

![Rewise Air A3 details](images/details.png)

- 58 mm wide and 13.7 mm thin
- Four infrared LEDs, about 40% stronger than the previous model
- Temperature and humidity sensor, kept away from the device's own heat
- Built-in support for 40+ AC brands, and it can learn others

## What I worked on

| Area | Work |
|---|---|
| Hardware | Circuit board in KiCad, 3D-printed enclosure, prototypes tested on real air conditioners |
| Firmware | ESP32 firmware for infrared sending and learning, sensing, setup and signed updates |
| iPhone | SwiftUI app, live on the App Store |
| Android | Kotlin and Jetpack Compose app |
| Server | Remote access, accounts and sharing, Alexa |
| Home Assistant | [Open-source local integration](https://github.com/lucaregianini/rewise-home-assistant) |
| Product | Website, packaging, setup guide and pre-orders |

```mermaid
flowchart LR
  P[iPhone and Android] --> S[Rewise server]
  A[Alexa] --> S
  S --> D[Rewise Air]
  H[Home Assistant] -- home network --> D
  D -- infrared --> AC[Air conditioner]
  R[Original remote] -- infrared --> D
```

## Hard parts

- **Infrared is one-way.** An AC never confirms a command, so Rewise also listens to the original remote to keep the app correct.
- **Every brand is different.** The device recognises many protocols and learns the rest from the remote.
- **Small and accurate.** Electronics warm up a small case, so the sensor's position matters as much as the sensor.

## How I built this

I led the product from the first prototype to the App Store. I used AI coding assistants for much of the code, and tested on real devices and air conditioners.

---

<sub>© 2026 Rewise. All rights reserved. The images and text here aren't open source.</sub>
