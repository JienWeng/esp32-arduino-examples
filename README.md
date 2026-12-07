<p align="center"><img src="docs/banner.svg" alt="esp32-arduino-examples: an LED fade with PWM and LED control from Telegram" width="100%"></p>

<p align="center">
  <img src="https://img.shields.io/badge/platform-ESP32-E7352C?style=flat-square&logo=espressif&logoColor=white" alt="Platform: ESP32">
  <img src="https://img.shields.io/badge/Arduino-sketches-00878F?style=flat-square&logo=arduino&logoColor=white" alt="Arduino sketches">
  <img src="https://img.shields.io/badge/Telegram-bot-26A5E4?style=flat-square&logo=telegram&logoColor=white" alt="Telegram bot">
  <img src="https://img.shields.io/badge/status-learning%20examples-lightgrey?style=flat-square" alt="Status: learning examples">
  <img src="https://img.shields.io/github/last-commit/JienWeng/esp32-arduino-examples?style=flat-square" alt="Last commit">
</p>

# ESP32 Arduino Examples

Small ESP32 examples from Random Nerd Tutorials.

## Overview

Two Arduino sketches for the ESP32. Each folder holds one `.ino` file that opens directly in the Arduino IDE. The code comes from Random Nerd Tutorials; links to the original write-ups are kept beside each example.

## Features

| Sketch | What it does | Pin |
| --- | --- | --- |
| [`pwm_signal_example`](pwm_signal_example) | Fades an LED up and down with the ESP32 LEDC PWM peripheral: 5000 Hz, 8-bit resolution, duty cycle stepped 0 to 255 and back, 15 ms per step. | GPIO16 |
| [`telegram_output_control`](telegram_output_control) | Joins Wi-Fi, polls a Telegram bot every second and switches an LED with `/led_on`, `/led_off` and `/state`. Messages from any chat other than the configured `CHAT_ID` get an "Unauthorized user" reply. Also builds for the ESP8266. | GPIO2 |

## Screenshots

<table>
  <tr>
    <td align="center" width="50%">
      <a href="https://youtu.be/e9bj6-HkCHM"><img src="https://img.youtube.com/vi/e9bj6-HkCHM/0.jpg" alt="Watch the PWM controller video" width="100%"></a><br>
      <sub>PWM signal: <a href="https://youtu.be/e9bj6-HkCHM">watch the video</a></sub>
    </td>
    <td align="center" width="50%">
      <a href="https://youtu.be/n4pskPU4SnE"><img src="https://img.youtube.com/vi/n4pskPU4SnE/0.jpg" alt="Watch the Telegram example" width="100%"></a><br>
      <sub>Telegram output control: <a href="https://youtu.be/n4pskPU4SnE">watch the video</a></sub>
    </td>
  </tr>
</table>

<!-- GitHub removes iframes from rendered README files.
<iframe width="560" height="315" src="https://www.youtube.com/embed/n4pskPU4SnE" title="Telegram ESP32/ESP8266 output control"></iframe>
-->

## PWM signal

Fades an LED with PWM.

Source: https://randomnerdtutorials.com/esp32-pwm-arduino-ide/#esp32-pwm-controller

Folder: [`pwm_signal_example`](pwm_signal_example)

## Telegram output control

Controls an ESP32/ESP8266 LED from Telegram.

Source: https://randomnerdtutorials.com/telegram-control-esp32-esp8266-nodemcu-outputs/

Folder: [`telegram_output_control`](telegram_output_control)

## How it works

PWM fade loop:

```mermaid
flowchart LR
    A["setup()<br/>ledcAttach(GPIO16, 5000 Hz, 8-bit)"] --> B["duty 0 to 255<br/>ledcWrite, 15 ms per step"]
    B --> C["duty 255 to 0<br/>ledcWrite, 15 ms per step"]
    C --> B
```

Telegram control loop:

```mermaid
sequenceDiagram
    participant U as Telegram user
    participant T as Telegram Bot API
    participant E as ESP32 (GPIO2 LED)
    E->>T: getUpdates every 1 s over HTTPS (Telegram root CA)
    U->>T: /led_on, /led_off, /state or /start
    T-->>E: new messages
    alt chat_id differs from CHAT_ID
        E->>T: "Unauthorized user"
    else authorised chat
        E->>E: digitalWrite or digitalRead GPIO2
        E->>T: reply with LED state
    end
    T-->>U: reply
```

Wiring for both sketches: LED anode through a current-limiting resistor to the GPIO pin, cathode to GND. GPIO2 drives the on-board LED on many ESP32 development boards.

## Tech stack

- ESP32 (and ESP8266 for the Telegram sketch), Arduino IDE
- Arduino-ESP32 core 3.x for `ledcAttach` in the PWM sketch
- [Universal Arduino Telegram Bot](https://github.com/witnessmenow/Universal-Arduino-Telegram-Bot) by Brian Lough
- [ArduinoJson](https://arduinojson.org/)

## Quick start

1. Install the Arduino IDE and add the ESP32 board package (Boards Manager, "esp32" by Espressif Systems).
2. For the Telegram sketch, install **UniversalTelegramBot** and **ArduinoJson** from the Library Manager.
3. Open the `.ino` file in its folder, choose your board and port, then upload.
4. For the Telegram sketch, first edit these placeholders locally and do not commit real values:

```cpp
const char* ssid = "INPUT";       // Wi-Fi name
const char* password = "INPUT";   // Wi-Fi password
#define BOTtoken "TOKEN"          // from @BotFather
#define CHAT_ID "ID"              // from @myidbot
```

Open the Serial Monitor at 115200 baud to see the Wi-Fi connection and the board's IP address, then send `/start` to your bot.

If you prefer the command line, `arduino-cli` works too:

```bash
arduino-cli core install esp32:esp32
arduino-cli lib install UniversalTelegramBot ArduinoJson
arduino-cli compile --fqbn esp32:esp32:esp32 pwm_signal_example
arduino-cli upload  --fqbn esp32:esp32:esp32 -p /dev/ttyUSB0 pwm_signal_example
```

## Project structure

```text
esp32-arduino-examples/
├── pwm_signal_example/
│   └── pwm_signal_example.ino
├── telegram_output_control/
│   └── telegram_output_control.ino
└── docs/
    └── banner.svg
```

## Licence

This repository has no LICENSE file. The sketches are by Rui Santos and Sara Santos of [Random Nerd Tutorials](https://randomnerdtutorials.com/); the PWM sketch carries their permission notice in its header comment. The Telegram sketch is based on Brian Lough's Universal Arduino Telegram Bot library example.
