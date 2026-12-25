**English** · [Español](README.es.md)

<h1 align="center">OurSummit</h1>

<p align="center">
  <strong>Your speakers, their slides and the audience's questions, in order.</strong><br>
  Run a talk, a panel or a webinar from one window, with speakers on stage or anywhere else.
</p>

<p align="center">
  <img alt="Status: beta" src="https://img.shields.io/badge/status-beta-orange">
  <img alt="Windows and macOS" src="https://img.shields.io/badge/Windows%20%C2%B7%20macOS-1d56c9">
  <a href="LICENSE"><img alt="License: GPL-3.0" src="https://img.shields.io/badge/license-GPL--3.0-2ea44f"></a>
</p>

<p align="center">
  <img alt="The start screen: templates, saved work and the assistant" src="docs/screenshots/en/start.jpg" width="860">
</p>

When an event has remote speakers, slides and an audience that asks, someone ends up juggling five windows.
OurSummit puts them in one, and the rundown tells you what comes next.

## What you can do

- **Keep a delay from dragging the day down.** Paste the programme from your spreadsheet and start and end each talk with
  one button. If something runs late, what follows moves by itself, breaks absorb what they can and the page shows the
  real time.
- **Give the speaker a clock.** A page for the tablet or TV in front of the stage: how long is left, when questions
  start and whether they are over time.
- **Bring in speakers from anywhere.** They open a link in the browser and join with camera and microphone. You test each
  one beforehand, and the list tells you who is missing something.
- **Captions for viewers.** What is said goes out in writing with the stream, as spoken or translated on your computer. It
  switches language with each talk. It is automatic: it can get names wrong.
- **Use the Bosch microphones on the table.** If your room has them, opening one brings up the name and the camera of
  whoever is speaking, and you can always switch to manual. So far it is tested with simulated equipment.
- **Change slides and scenes with one click.** The speaker, the slides, the remote guest or the questions. Every scene
  is a thumbnail, so you know what you are about to show.
- **Give the event its own page.** The programme by room, what is on now, registration with a capacity, questions and,
  afterwards, the video and slides of each talk. Each person picks the ones they like.
- **Take questions from the audience.** People send them and vote for them. The moderator chooses which one is answered.
- **Record it and stream it live.** With a waiting card and breaks that do not cut the stream. When it ends, you separate
  the video of each talk from the recording of the day.
- **Report to your sponsors.** Mark when each logo goes on and off, and you get how many times and for how long it was
  shown, with pictures taken from the recording.
- **Ask for what you need in your own words.** "Load this programme", "Prepare a panel with three guests and 15 minutes
  of questions". The assistant that comes with it does it.

<p align="center">
  <img alt="At work: what the audience sees, the scenes below and the tools for the job on the sides" src="docs/screenshots/en/work.jpg" width="860">
</p>

<p align="center">
  <img alt="The page the audience opens on their phone or computer" src="docs/screenshots/en/page.jpg" width="600">
</p>

## Start from an event, not from a blank screen

| Template | When to use it |
|---|---|
| **Talk with an audience** | Speakers, slides and questions |
| **Panel** | A moderator, guests and turns to speak |
| **Webinar** | Online, with registration |
| **Launch** | Video, announcement and press |

Six steps take you from the presentations to the recording: prepare, promote, speakers, check-in, questions, finish.

- **Paste the spreadsheet and you have the programme.** By day and by room. If something runs late, the times correct
  themselves on the page, on the speaker clock and on screen.
- **The door, from a phone.** Find each person by name and see how many places are left.
- **Badges and certificates as PDF.** For the list, for the speakers and for those who watched remotely.
- **One video per talk.** Separated from the recording of the day, with the chapters ready for YouTube.

Four themes change the whole look with one click: Stage, Auditorium, Neon and Paper.

<p align="center">
  <img alt="The same start screen in another theme" src="docs/screenshots/en/themes.jpg" width="860">
</p>

## Try it

> [!NOTE]
> There is no installer to download yet. The first one will appear under **Releases** in this repository.
> Until then, you can build it from source.

You need Windows 10 (1809) or later, 64-bit, or a Mac with Apple Silicon and macOS 13.3 or later.
With both repositories side by side:

```bash
git clone https://github.com/broadcast-appliance/oursummit.git
git clone https://github.com/blairq/broadcast-appliance.git
cd broadcast-appliance
git checkout "$(cat ../oursummit/BASE)"
make deps
make app VERSION_ARCHIVO=../oursummit/version.json BUILD_DIR=build/oursummit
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

OurSummit is an edition of [Broadcast Appliance](https://github.com/blairq/broadcast-appliance), a free live
production studio. It runs on the same engine and shows only what this job needs. This repository holds the
settings of the edition; the program's code, and the place to report problems or contribute, is the main
repository. The files here are generated from it, so changes belong there.

## License

Free software under the [GPL-3.0](LICENSE).
