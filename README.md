<h1 align="center">Fabfilter Pro Q 4 - Studio Parametric Equalizer for Windows 10/11</h1>

<p align="center"><i>Fabfilter Pro Q 4 is a parametric equalizer audio plugin used inside digital audio workstations. It is built for mixing and mastering engineers who need precise tone shaping, dynamic bands, and a spectrum display that responds to touch and drag. Hobbyist producers and professional studios alike use it to fix and polish recordings.</i></p>

<p align="center"><img src="https://img.shields.io/badge/Status-Stable-2ea44f?style=flat&labelColor=24292e" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-2563eb?style=flat&logo=windows&logoColor=white&labelColor=24292e" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-8957e5?style=flat&labelColor=24292e" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-4c9a2a?style=flat&labelColor=24292e" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-v1.0-4c9a2a?style=flat&labelColor=24292e" alt="Version v1.0"></p>

<p align="center"><img src="./assets/cover.png" alt="Fabfilter Pro Q 4 on Windows, reference page banner" width="100%"></p>

<p align="center">
  <a href="https://peng-avci-901.github.io/fabfilter-pro-q-4/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Fabfilter Pro Q 4

Fabfilter Pro Q 4 is a parametric equalizer plugin made by FabFilter, a Dutch audio software vendor known for clean interfaces and precise frequency control. Unlike the stock EQ that ships with most DAWs, it offers dynamic bands that react to level, a spectrum grab display you can drag directly, and per-band mid-side processing. It runs as a VST, VST3, AAX, or CLAP plugin inside a host application on Windows.

It was built for the kind of work that happens inside a mixing session: trimming resonances on a vocal, taming a boomy kick, brightening a bus without harshness, or matching the tone of two takes. On Windows it loads into DAWs such as Reaper, Cubase, Studio One, Ableton Live, and Pro Tools, and it sits alongside your other plugins in the same insert chain. Settings are saved with the project, so a mix reopens exactly as you left it.

## Requirements

| Spec | Minimum | Recommended |
|------|---------|-------------|
| OS | Windows 10 (64-bit) | Windows 11 (64-bit) |
| CPU | Intel or AMD dual-core, SSE2 | Quad-core or better |
| RAM | 4 GB | 8 GB or more |
| GPU | Any DirectX 9 capable display | Dedicated GPU for large sessions |
| Storage | 200 MB for plugin files | SSD with room for project audio |
| Host | Any VST3, VST2, AAX, or CLAP DAW | 64-bit DAW with plugin delay compensation |

## What It Does

* Shapes the frequency balance of a track with up to 24 parametric bands.
* Displays a live spectrum analyzer behind the EQ curve so you can see where energy sits.
* Lets you grab a point on the spectrum and drag it to create or move a band instantly.
* Applies dynamic processing per band so a cut or boost only engages above a threshold.
* Processes left, right, mid, and side channels independently per band.
* Switches to a zero-latency mode for tracking and live monitoring.
* Saves and recalls presets, and supports undo across EQ changes.

## Why It's Useful

Most DAWs include an EQ, and for simple high-pass or broad tone moves that is often enough. The problem shows up when a mix has a narrow resonance that rings on every snare hit, or a vocal that sounds dull in one syllable and harsh in the next. A stock EQ makes you hunt for that frequency by ear. The spectrum display here shows the spike, and you can drag it down in one gesture, which turns a fifteen-minute guess into a few seconds of work.

Dynamic bands solve a different problem: a fixed cut that tames a loud note also thins out the quiet ones. With a dynamic band, the cut only engages when the level crosses a threshold, so the tone stays intact on softer passages. That is useful on bass, on breathy vocals, and on any source that varies in intensity.

Mid-side per-band control matters when a mix needs width. You can cut a muddy low-mid only in the center channel and leave the sides alone, or brighten the sides of a guitar without making the center harsh. Doing that with separate plugins is clumsy; doing it per band in one window keeps the session readable.

## Getting Started

1. Download the Pro Q 4 installer for Windows from the FabFilter account page and run it.
2. Choose the plugin formats you use (VST3 is the safest default) and finish the installer.
3. Open your DAW and rescan plugins, then insert Pro Q 4 on a track or bus.
4. Click anywhere on the spectrum to place a band, then drag it up or down to boost or cut.
5. Raise the Q value on that band until the change is narrow enough to hear as a fix rather than a tone shift.
6. Bypass and re-enable the plugin with the power button to confirm the change is doing what you intended.

## Common Tasks

**Remove a ringing resonance from a drum bus.** Insert Pro Q 4 on the bus, play the loop, and watch the spectrum for a spike that moves with the hits. Place a narrow band on it, pull it down a few dB, and widen the Q until the ring disappears without dulling the kit.

**Tame a vocal that gets harsh on loud notes.** Add a band around the harsh region and enable its dynamic mode. Set the threshold so the cut only engages on the loudest phrases, then check the quiet verses to confirm the tone is unchanged.

**Widen a synth without muddying the center.** Switch a high band to mid-side mode and apply a gentle boost to the side channel only. Keep the mid channel flat so the center image stays solid.

**Track with no monitoring delay.** Open the plugin settings and enable zero-latency mode before recording. The spectrum and dynamic features still work, but the internal processing switches to a path that adds no delay to the input signal.

## FAQ

### Does Pro Q 4 work as a standalone application without a DAW?
No. It is a plugin and needs a host program such as a DAW or a plugin chainer to load it. There is no separate window you can run on its own.

### Can I use Pro Q 4 on more than one computer?
Yes, within the limits of your FabFilter license. You can authorize it on the machines you own and manage those activations from your FabFilter account.

### What is the difference between zero-latency mode and the normal mode?
Normal mode uses internal oversampling for cleaner high-frequency behavior, which adds a small amount of delay. Zero-latency mode removes that delay so you can monitor while recording, at a slight cost in extreme high-frequency accuracy.

### Does the plugin support mid-side processing on every band?
Yes. Each band has its own stereo placement control, so you can set any band to process left, right, mid, or side independently of the others.

## Notes

FabFilter and Pro Q are trademarks of FabFilter BV. This page describes the Windows plugin for reference and does not redistribute the software. Feature availability and licensing terms are set by the vendor.