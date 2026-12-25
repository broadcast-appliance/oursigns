**English** · [Español](README.es.md)

<h1 align="center">OurSigns</h1>

<p align="center">
  <strong>Change a price on every TV at once.</strong><br>
  Prices, notices, numbers and QR codes on the screens of your shop or clinic, from the computer or the phone.
</p>

<p align="center">
  <img alt="Status: beta" src="https://img.shields.io/badge/status-beta-orange">
  <img alt="Windows and macOS" src="https://img.shields.io/badge/Windows%20%C2%B7%20macOS-1d56c9">
  <a href="LICENSE"><img alt="License: GPL-3.0" src="https://img.shields.io/badge/license-GPL--3.0-2ea44f"></a>
</p>

<p align="center">
  <img alt="The start screen: templates, saved work and the assistant" src="docs/screenshots/en/start.jpg" width="860">
</p>

The price went up and the sign still shows yesterday's. With OurSigns you change it once, even from your phone while
you serve, and the screens follow within seconds.

## What you can do

- **Load your prices only once.** Paste the list however you have it. Then change one, or raise them all by a
  percentage and see the result before you confirm.
- **Change prices in all your places at once.** Keep them in a shared sheet and each place picks them up by itself.
- **Let the schedule run itself.** Breakfast leaves at 12 and lunch comes in. A new price can start tomorrow at 8.
- **Mark what sold out.** It shows as sold out today and comes back by itself tomorrow.
- **Put a notice on every screen.** "We close at 2 today". It comes down by itself when you say so.
- **Call numbers with a sound.** A number and where to go, nice and big, and out loud too. Never a name.
- **Show something different on each screen.** The lists and your photos at the counter, the numbers in the waiting area, a YouTube
  video or live in the dining room.
- **Find out if a TV is not answering.** It shows in red on the computer and on the phone, and you can get
  a message too. With several places, you see them all from one.
- **Use the TVs you already have.** With their browser, with a Chromecast or plugged into the computer.
- **Ask for what you need in plain words.** "Raise all prices by 5 percent", "Announce that we close at 2 pm". The
  built-in assistant does it.

<p align="center">
  <img alt="At work: what the audience sees, the scenes below and the tools for the job on the sides" src="docs/screenshots/en/work.jpg" width="860">
</p>

<p align="center">
  <img alt="The page the audience opens on their phone or computer" src="docs/screenshots/en/page.jpg" width="600">
</p>

## Start from a sign, not from a blank screen

| Template | When to use it |
|---|---|
| **Screens around the place** | Signs, notices and QR codes on the TVs |
| **Menu and prices** | Change a price and you are done |
| **Waiting room** | Turns, notices and videos |

Five steps take you from the prices to the screens: prepare, screens, QR codes, signs, running.

Four themes change the whole look with one click: Airport, Clinic, Café and Screen.

<p align="center">
  <img alt="The same start screen in another theme" src="docs/screenshots/en/themes.jpg" width="860">
</p>

If the computer turns off, each screen that is on keeps the last thing it received and follows its schedule. To change
something, or for a TV to come back after being turned off, the computer has to be on and on the same network.
YouTube videos and Chromecast need internet.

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
