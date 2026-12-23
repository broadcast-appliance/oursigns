**English** · [Español](README.es.md)

<h1 align="center">OurSigns</h1>

<p align="center">
  <strong>Change a sign on every TV at once.</strong><br>
  Menus, notices and QR codes on the screens of your shop, clinic or cultural centre, from one computer.
</p>

<p align="center">
  <img alt="Status: beta" src="https://img.shields.io/badge/status-beta-orange">
  <img alt="Windows and macOS" src="https://img.shields.io/badge/Windows%20%C2%B7%20macOS-1d56c9">
  <a href="LICENSE"><img alt="License: GPL-3.0" src="https://img.shields.io/badge/license-GPL--3.0-2ea44f"></a>
</p>

<p align="center">
  <img alt="The start screen: templates, saved work and the assistant" src="docs/screenshots/en/start.jpg" width="860">
</p>

The price went up and the sign still shows yesterday's. With OurSigns you change it once, at your desk, and the
screens follow.

## What you can do

- **Send signs to the TVs you already have.** It finds the Chromecast devices on your network, and also uses the
  monitors plugged into the computer.
- **Show something different on each screen.** The menu at the counter, the agenda at the entrance, a notice in the
  hallway.
- **Change a price or a text in seconds.** You edit the text of the sign, not a design file.
- **Add QR codes.** For the menu, a form or your social media. Try them with a phone before you print them.
- **Play your videos and images.** In the order you choose.
- **Ask for what you need in plain words.** "Raise all prices by 5 percent", "Announce that we close at 2 pm". The
  built-in assistant does it.

<p align="center">
  <img alt="At work: what the audience sees, the scenes below and the tools for the job on the sides" src="docs/screenshots/en/work.jpg" width="860">
</p>

## Start from a sign, not from a blank screen

| Template | When to use it |
|---|---|
| **Screens around the place** | Signs, notices and QR codes on the TVs |
| **Menu and prices** | Change a price and you are done |
| **Waiting room** | Turns, notices and videos |

Five steps take you from the images to the screens: prepare, screens, QR codes, signs, running.

Four themes change the whole look with one click: Airport, Clinic, Café and Screen.

<p align="center">
  <img alt="The same start screen in another theme" src="docs/screenshots/en/themes.jpg" width="860">
</p>

The computer has to stay on, and on the same network as the TVs, for the signs to keep running.

## Try it

> [!NOTE]
> There is no installer to download yet. The first one will appear under **Releases** in this repository.
> Until then, you can build it from source.

You need Windows 10 (1809) or later, 64-bit, or a Mac with Apple Silicon and macOS 13.3 or later.
With both repositories side by side:

```bash
git clone https://github.com/broadcast-appliance/oursigns.git
git clone https://github.com/blairq/broadcast-appliance.git
cd broadcast-appliance
git checkout "$(cat ../oursigns/BASE)"
make deps
make app VERSION_ARCHIVO=../oursigns/version.json BUILD_DIR=build/oursigns
```

These commands are for a Mac. The
[build guide](https://github.com/blairq/broadcast-appliance/blob/master/docs/en/building.md) lists the tools you
need first and the steps for Windows.

## Good to know

- **The interface comes in English and Spanish.** You can write to the assistant in your own language.
- **The assistant uses an account of yours:** Claude or Google Antigravity, or, under "Advanced", OpenCode or
  an API key. Everything else works without it.
- **This is a beta.** Rehearse with your own equipment and connection before anything important.

## How it is made

OurSigns is an edition of [Broadcast Appliance](https://github.com/blairq/broadcast-appliance), a free live
production studio. It runs on the same engine and shows only what this job needs. This repository holds the
settings of the edition; the program's code, and the place to report problems or contribute, is the main
repository. The files here are generated from it, so changes belong there.

## License

Free software under the [GPL-3.0](LICENSE).
