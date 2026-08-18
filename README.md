# Vahaan

## About

Vahaan ("vehicle" in Hindi) is an Android app that turns your phone into a Bluetooth remote control for an Arduino Uno-based RC car. Tap-and-hold directional buttons on screen send single-character commands over a classic Bluetooth SPP connection to an HC-05/HC-06 module wired to the Arduino, which drives the car's motors.

---

## The Story Behind Vahaan

This was a weekend hardware-meets-software project — wiring up an Arduino Uno, a motor driver, and an HC-05 Bluetooth module into an RC car chassis, then writing an Android app to control it instead of the usual IR remote or Bluetooth-terminal-app hack most Arduino car tutorials use.

The app itself is deliberately minimal: a splash screen, then a single control screen with directional touch buttons. Press and hold forward and it sends `F` over the Bluetooth socket; lift your finger and it sends `S` to stop. Same pattern for backward, left, and right. On the Arduino side, a matching sketch reads those single characters off the serial connection and maps them to motor direction and speed.

It's a solid intro-level example of classic Bluetooth (SPP/RFCOMM) on Android, which works a bit differently from the BLE APIs most tutorials cover today.

---

## Features

- Touch-and-hold directional controls (forward, backward, left, right) mapped to single-character serial commands (`F`, `B`, `L`, `R`, `S`)
- Stop button for an explicit full-stop command
- Classic Bluetooth (RFCOMM/SPP) connection to an HC-05/HC-06 module using the standard serial UUID
- Runtime Bluetooth permission handling (`BLUETOOTH_CONNECT`, `BLUETOOTH_SCAN`) for Android 12+
- Auto-prompts to enable Bluetooth on launch if it's off
- Splash screen with a short delay before handing off to the control screen
- Landscape-locked UI, laid out for two-handed steering

---

## How It Works

1. On launch, `SplashActivity` shows briefly, then hands off to `MainActivity`.
2. `MainActivity` checks for Bluetooth support, requests the `BLUETOOTH_CONNECT` permission if needed, and prompts to enable Bluetooth if it's off.
3. It connects to a paired Bluetooth device over RFCOMM using the standard serial port UUID (`00001101-0000-1000-8000-00805F9B34FB`).
4. Each directional button uses a touch listener: `ACTION_DOWN` sends the movement command, `ACTION_UP` sends `S` (stop) — so the car only moves while you're actively holding a button.
5. Commands are written as raw bytes to the Bluetooth output stream, where the Arduino-side sketch reads them and drives the motors accordingly.

---

## Tech Stack

| Layer          | Technology                                  |
| -------------- | -------------------------------------------- |
| Platform       | Android (Java)                                |
| Min / Target SDK | 24 / 33 (compileSdk 34)                     |
| Connectivity   | Classic Bluetooth (RFCOMM / SPP)               |
| UI             | AppCompat, Material Components, ConstraintLayout |
| Hardware       | Arduino Uno + HC-05/HC-06 Bluetooth module + motor driver |

---

## Project Structure

```
vahaan/
+-- app/
|   +-- src/main/
|   |   +-- java/com/vahaan/
|   |   |   +-- SplashActivity.java     # Launch screen, hands off to MainActivity
|   |   |   +-- MainActivity.java       # Bluetooth connection + directional controls
|   |   +-- res/layout/
|   |   |   +-- activity_splash.xml
|   |   |   +-- activity_main.xml       # Directional buttons + stop button
|   |   +-- AndroidManifest.xml         # Bluetooth permissions, landscape-locked activities
|   +-- build.gradle
+-- build.gradle
+-- settings.gradle
```

---

## Getting Started

### Prerequisites

- Android Studio (Giraffe or newer recommended)
- An Android device with Bluetooth, running Android 7.0 (API 24) or higher
- An Arduino Uno wired to an HC-05/HC-06 Bluetooth module and a motor driver, with a sketch that reads `F`/`B`/`L`/`R`/`S` over serial and drives the motors accordingly

### Setup

1. Clone the repository:

   ```
   git clone https://github.com/nikhilkeetha/vahaan.git
   ```

2. Open the project in Android Studio and let Gradle sync.

3. Pair your phone with the HC-05/HC-06 module via Android Bluetooth settings first — this app connects to an already-paired device, it doesn't do discovery/pairing itself.

4. Update the hardcoded Bluetooth MAC address in `connectBluetooth()` inside `MainActivity.java` to match your own module's address.

5. Build and run on a physical device (Bluetooth won't work on an emulator).

> **Note:** The target device's Bluetooth MAC address is currently hardcoded in `MainActivity.java`. You'll need to change it to your own module's address for this to connect to your car.

---

## Disclaimer

This is a small hobbyist/prototype project pairing a basic Android control app with Arduino-based hardware. It's not hardened for production use — there's no device discovery/pairing flow, no reconnect-on-drop handling, and the target address is hardcoded. Open-sourced as a reference for classic Bluetooth-to-Arduino control on Android.

---

## License

This project is open source and available under the [MIT License](LICENSE).
