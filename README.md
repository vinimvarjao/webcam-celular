# Webcam do Celular

**English** · [Português (Brasil)](README.pt-BR.md)

A small GTK4 / libadwaita window for Linux that turns an Android phone into a USB webcam for OBS. It starts and stops the **IP Webcam** app over `adb`, with no Wi-Fi and no typing commands, and shows the phone, battery, tunnel, server and video status in one place.

![Python](https://img.shields.io/badge/Python-3-3776ab) ![GTK4](https://img.shields.io/badge/GTK4-libadwaita-4a86cf) ![Platform](https://img.shields.io/badge/platform-Linux-informational)

## What it does

- One button, **Ligar câmera** ("Turn camera on"): creates the USB tunnel, opens IP Webcam, taps "Start server", accepts the notice and dismisses the ad on its own (about 30 s).
- Switches between the rear and front camera, and sets zoom from 1x to 5x.
- Turns the phone screen off once streaming starts, keeping the camera running in the background to save battery (measured: from -233 mA to -25 mA net).
- Restores the phone's "stay awake while plugged in" setting when you turn the camera off.
- Never types your PIN: you unlock the phone, it carries on.
- Also works from the terminal: `status` (JSON), `ligar`, `desligar` and a `--teste` self-check.

The interface is in Brazilian Portuguese.

## Requirements

- Linux with Python 3, GTK4 and libadwaita (developed on Nobara Linux).
- `adb` and an Android phone with USB debugging enabled and authorized.
- The **IP Webcam** app on the phone, with camera permission and "Audio mode: Disabled".

## Install

From the project folder (the command writes the right path into the launcher):

```bash
sed "s|@DIR@|$PWD|" local.moralzin.WebcamCelular.desktop > ~/.local/share/applications/local.moralzin.WebcamCelular.desktop
```

Then open **Webcam do celular** from the application menu.

## Use it for a stream

1. Plug in the cable and unlock the phone.
2. Click **Ligar câmera**.
3. In OBS, add a Browser source with the URL `http://127.0.0.1:8080/video`.
4. When you finish, click **Desligar câmera**.

Troubleshooting, the exact behaviour on the phone and the known limits are in the [Portuguese guide](README.pt-BR.md).

## Known limits

- One phone connected at a time.
- The free IP Webcam shows an ad on every server start. The tool closes it through the "Close" button; if the app changes that text, the step fails and the tool warns after 90 s.
- The tool looks for English button labels ("Start server", "OK", "Close"), so the phone app must be in English.
- Without "Allow streaming in background" enabled in IP Webcam, the camera freezes when the screen is off.

## Related

Part of a small set of Linux tools by [Vinícius Varjão](https://vinimvarjao.forjacorp.com), alongside [Canivety](https://github.com/vinimvarjao/canivety), a modular toolbox for the Linux desktop.
