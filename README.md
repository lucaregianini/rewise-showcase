<div align="center">

# Rewise

**A small puck that makes the air conditioner you already own smart.**

[Website](https://rewisehome.com) · [iPhone app](https://apps.apple.com/mt/app/rewise-smart-ac-control/id6816710912) · [Home Assistant integration](https://github.com/lucaregianini/rewise-home-assistant)

![Rewise Air A3 in grey and black](images/hero.png)

</div>

> [!NOTE]
> **This is a showcase, not the source code.** Rewise is a real product, so its code, hardware files and business details are private. The pictures and product facts here are already public on [rewisehome.com](https://rewisehome.com).

Most air conditioners only have an infrared remote. Rewise Air sits in the room, learns or recognises that remote, and puts the AC on your phone. There's no new AC, no wiring and no electrician.

## The app

<p align="center"><img src="images/app.gif" width="300" alt="Short tour of the Rewise app"></p>

![AC control, automations, energy and TV remote](images/app.png)

- Control the AC from anywhere
- Schedules and automations based on real room temperature and humidity
- Energy and cost estimates
- Siri, Alexa and Home Assistant
- Press the original remote and the app still stays in sync

## The device

![Rewise Air A3 details](images/details.png)

- 58 mm wide and 13.7 mm thin
- Four infrared LEDs, about 40% stronger than the previous model
- Temperature and humidity sensor, kept away from the device's own heat
- Built-in support for 40+ AC brands, and it can learn others

## What I worked on

| Area | Work |
|---|---|
| Hardware | Circuit board in KiCad, 3D-printed enclosure, prototypes tested in real homes |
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
