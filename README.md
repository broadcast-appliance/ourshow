**English** · [Español](README.es.md)

<h1 align="center">OurShow</h1>

<p align="center">
  <strong>Choose, test and go live.</strong><br>
  Your game, your camera, your guests and your chat in one window, for streams and podcasts.
</p>

<p align="center">
  <img alt="Status: beta" src="https://img.shields.io/badge/status-beta-orange">
  <img alt="Windows and macOS" src="https://img.shields.io/badge/Windows%20%C2%B7%20macOS-1d56c9">
  <a href="LICENSE"><img alt="License: GPL-3.0" src="https://img.shields.io/badge/license-GPL--3.0-2ea44f"></a>
</p>

<p align="center">
  <img alt="The start screen: templates, saved work and the assistant" src="docs/screenshots/en/start.jpg" width="860">
</p>

A good stream should not start with an hour of setup. In OurShow you pick the kind of show, connect your camera
and your channel, and the scenes are already there.

## What you can do

- **Switch scenes with one click.** The game, the chat, a break, the closing. Each one is a thumbnail, so you
  know what is about to go out.
- **Replay the last play.** One button brings the moment back and then returns to the scene by itself.
- **Cover everything with one tap.** "Privacy" cuts picture and sound at once. "Break" puts the break scene on and
  closes the microphone.
- **Run everything without letting go of the game.** Mark, close the microphone, take a break, replay, cover up and
  change scene each have a key, and it works with the game in front. Or use your phone as a control surface.
- **Go out with a delay.** 5, 15 or 30 seconds: nobody uses the stream to beat you, and if you cover up in time,
  whatever has not gone out yet is erased.
- **Let the chat decide.** Votes and raffles adding up YouTube and Twitch. The result shows in the scene and on your
  page, and you read the winning name before anyone else.
- **Read the chats together.** YouTube and Twitch messages in a single list, next to the picture. Answer both at once
  and feature one on screen.
- **Bring in guests with a link.** They join from their browser with camera and microphone. They install nothing.
- **Go out on YouTube and Twitch at once.** With a single title. If one platform drops, it tells you which and the other
  carries on. The recording stays on your computer.
- **Finish with the clips made.** Mark the good parts as they happen and at the end you have a vertical video of each
  moment, with the camera on top and the game below.
- **Have the chapters written.** They come from the topics you went through.
- **Give your channel a page.** The countdown, the live show, the best of the night and when the next one is.
- **Ask for what you need in plain words.** "Set up the next episode just like the last one", "Write the title".
  The built-in assistant does it.

<p align="center">
  <img alt="At work: what the audience sees, the scenes below and the tools for the job on the sides" src="docs/screenshots/en/work.jpg" width="860">
</p>

<p align="center">
  <img alt="The page the audience opens on their phone or computer" src="docs/screenshots/en/page.jpg" width="600">
</p>

## Start from a show, not from a blank screen

| Template | When to use it |
|---|---|
| **Game** | Gameplay, camera and chat |
| **Podcast with a guest** | A conversation with good audio, and video for social media |
| **Chatting with viewers** | You and the messages |

Your shows appear on the start screen, ready for the next episode. Five steps take you from the camera to the
recording: prepare, channel, guests, live, finish.

Four themes change the whole look with one click: Studio, Arcade, Light and Lava.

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
git clone https://github.com/broadcast-appliance/ourshow.git
git clone https://github.com/blairq/broadcast-appliance.git
cd broadcast-appliance
git checkout "$(cat ../ourshow/BASE)"
make deps
make app VERSION_ARCHIVO=../ourshow/version.json BUILD_DIR=build/ourshow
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

OurShow is an edition of [Broadcast Appliance](https://github.com/blairq/broadcast-appliance), a free live
production studio. It runs on the same engine and shows only what this job needs. This repository holds the
settings of the edition; the program's code, and the place to report problems or contribute, is the main
repository. The files here are generated from it, so changes belong there.

## License

Free software under the [GPL-3.0](LICENSE).
