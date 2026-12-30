![Rewise Air and its iPhone app](images/hero.png)

# Rewise

**A small device that makes the air conditioner you already own smart.** Most ACs only have a remote. Rewise Air learns or recognises that remote and puts the AC on your phone, with no wiring and no electrician.

I took it from a first prototype to a product people can order: the circuit board, the case, the firmware, two apps, the server, the website and the box it comes in.

**[Website](https://rewisehome.com)** · **[iPhone app](https://apps.apple.com/mt/app/rewise-smart-ac-control/id6816710912)** · **[Home Assistant integration](https://github.com/lucaregianini/rewise-home-assistant)**

> [!NOTE]
> **This page tells the story, but the code is private.** Rewise is a real product, so its source code, design files and business details aren't here.

## At a glance

| | |
|---|---|
| **Hardware** | My own round circuit board and 3D-printed case, now on its third generation |
| **Works with** | 65 families of AC remotes, and it can learn others |
| **Apps** | iPhone (on the App Store) and Android, both fully native |
| **Also** | Siri, Alexa, Home Assistant and an Android widget |
| **Server** | Remote access, accounts, automations and orders |
| **Quality** | More than 250 automated tests, plus a factory test for every board |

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

The iPhone app is written in SwiftUI and the Android app in Kotlin and Jetpack Compose. They share most features and the same feel, but each is built for its own platform.

- **Setup in a few steps.** The app finds the device over Bluetooth, then works out your AC from its remote or brand.
- **Automations** by time, or when a room gets too hot, cold or humid.
- **Energy estimates** from a database I built of more than 14,000 AC models, using public ENERGY STAR data.
- **Missed-command check.** If the room isn't changing after a command, the app offers to send it again.
- **Families** can share a home, with passkeys and two-step sign-in.

## The circuit board

![The Rewise Air circuit board with its main parts labelled](images/board.png)

I designed the board in KiCad, partly by writing Python scripts that generate the schematic and layout. That makes each change repeatable and easy to check.

| Generation | What changed |
|---|---|
| **A1** | First working prototype |
| **A2** | My own round board, a better sensor, and its own connection to the server |
| **A3** | About 40% stronger infrared, a better-isolated sensor, and 1.9 mm thinner |

## The case

![Rewise Air A3 from three angles](images/details.png)

The case is 58 mm wide and 13.7 mm thin. It's designed in code with OpenSCAD and twists shut like a jar lid, so there are no screws. The logo and markings are printed into the plastic.

<table><tr>
<td width="38%"><img src="images/first-layer.png" alt="Printer path for the first layer of the base"></td>
<td><b>Getting small text to print cleanly</b><br><br>Early prints had blurry lettering. I traced it to the order the printer laid down its first layer: it filled the background first, then squeezed the letters in. Printing the white text first fixed it. This is the printer's actual path for that layer.</td>
</tr></table>

## The firmware

The firmware runs on an ESP32-C3 and is written in C++. It has to be dependable, because nobody wants to restart a gadget to turn on their AC.

- **Stays in sync.** It listens for the original remote and updates the app.
- **Safe by design.** Strict limits on every infrared signal protect the hardware, even if the software crashes.
- **Signed updates.** The device only installs updates signed by Rewise, and goes back to the old version if the new one can't connect.
- **Works at home without the internet** through a local connection, which also powers the [Home Assistant integration](https://github.com/lucaregianini/rewise-home-assistant).

## The server

```mermaid
flowchart LR
  P[iPhone and Android] --> S[Rewise server]
  A[Alexa] --> S
  W[Website orders] --> S
  S --> D[Rewise Air]
  H[Home Assistant] -- home network --> D
  D -- infrared --> AC[Air conditioner]
  R[Original remote] -- infrared --> D
```

The server is written in Python. It handles remote control, accounts, families, automations, Alexa, updates and orders. Each device opens its own secure connection to the server, so customers never need to change their router. Sensitive actions, such as a factory reset, can't be done over the internet at all.

## The website and box

![The rewisehome.com home page](images/website.jpg)

I built [rewisehome.com](https://rewisehome.com), including the compatibility checker, support pages and Stripe checkout. I also made the product pictures and videos, and designed the box.

![Black and grey Rewise Air A3 in their boxes](images/packaging.jpg)

<sub>The product and box pictures are 3D renders made from the real design files.</sub>

## Problems I'm proud of solving

**A crash that only happened sometimes.** If someone used the original remote at the exact moment the app sent a command, the device could restart. I made one device flood another with infrared until it failed: 2 crashes in 80 commands. The cause was a timer being released while it was still in use. After the fix, there were none in 207.

**A window infrared can pass through.** The first printed windows blocked between 30% and 90% of the signal. I tested alternatives and moved to a thin film, which got about 39 of 40 commands through.

**A sensor that measured itself.** The electronics made the bare board read about 6 °C too warm. I cut a slot around the sensor, moved the warm parts away from it, added vents to the case and calibrated the reading.

**Knowing what the AC is doing.** Infrared is one-way, so an AC never confirms anything. Listening to the original remote and watching the room temperature fill that gap.

## Testing

- **Every board** goes through a script that installs the firmware, then checks the sensor, the infrared and the setup mode.
- **Every AC family** is tested in software, comparing the signals sent with what they should be.
- **In real life**, I tested it next to microwaves, motors, phones and radios, and through power and Wi-Fi cuts.
- **For CE marking**, I did the self-assessment and technical documents. These were my own checks, not an outside lab's.

## Voice prototype

I also built a voice-controlled hub on an ESP32-S3, with a microphone and speaker. It understands about 170 phrases without the internet and asks the server about anything else. It's a prototype and isn't for sale.

## How I built this

I led the product from the first prototype to the App Store: what to build, how it should look and feel, the hardware choices, and the testing on real air conditioners. I used AI coding assistants for much of the code. The infrared support builds on the open-source [IRremoteESP8266](https://github.com/crankyoldgit/IRremoteESP8266) library.

---

<sub>© 2026 Rewise. All rights reserved. The images and text here aren't open source.</sub>
