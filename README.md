<h1 align="center">Parsec Cloud Gaming Pro - Low-Latency Remote Game Streaming for Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-166534?style=flat&labelColor=555" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-2563eb?style=flat&logo=windows&logoColor=white&labelColor=555" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-8957e5?style=flat&labelColor=555" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-0a65c2?style=flat&labelColor=555" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-2026-ea580c?style=flat&labelColor=555" alt="Release 2026"></p>

<p align="center"><i>Parsec Cloud Gaming Pro, remote desktop gaming, 4K 120fps streaming, controller passthrough, hardware encoding</i></p>

<p align="center"><img src="./assets/cover.png" alt="Parsec Cloud Gaming Pro on Windows, reference page banner" width="100%"></p>

<h2 align="center">📀 Setup Assistant</h2>

<p align="center">
  <a href="https://mustafa-morgan871.github.io/parsec-cloud-gaming-pro/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## The user

A freelance game tester who has used Parsec Cloud Gaming Pro for three years, streaming play sessions from a rented cloud rig to a laptop in a shared apartment, and filing latency and controller notes for indie studios.
​
## Opening question

> Q: What does a normal working day with Parsec Cloud Gaming Pro look like for you?

Most mornings I connect to a hosted Windows machine, set the stream to 1440p at 120fps, and drop straight into builds through the desktop shortcut. The hardware encoder on the host does the heavy lifting, so my laptop stays cool. I log feel and input drops in a notes file as I go.

## On the workflow

> Q: How do you start a session?

I open the Parsec client, hit the saved computer tile, and wait for the green connection indicator before touching anything. Then I check the host's resolution and refresh rate in the overlay. If the encoder is set to software instead of NVENC, I fix that first because it colours every impression I write down.
​
> Q: What matters in the middle of a long play session?

Stability, mostly. I keep the performance overlay pinned so frame time and bitrate stay visible while I play. If the bitrate graph dips, I drop the resolution one notch rather than let the stream stall. Controller passthrough stays checked, and I test vibration once per build to confirm it survived the session.

> Q: How do you wrap up and deliver your findings?

I pull the session logs from the Parsec app folder and note peak bitrate and average frame time. Auto session recording stays off. I clip the two or three worst moments with the host's capture tool, then email the studio a short timing table with the logs attached.

## Hot takes

| Topic | Hot take |
| --- | --- |
| 4K streaming | overrated for testing feel |
| Bitrate | set it manually, not automatic |
| Controller passthrough | worth learning early |
| Session recording | best kept off by default |
| Overlay | keep frame time pinned |

## Closing question
​
> Q: What would you tell someone starting with Parsec Cloud Gaming Pro today?

Set an explicit bitrate cap before your first session and leave it alone for a week. Automatic bitrate feels fine on video but makes gameplay impressions unreliable, because the picture shifts under you. A fixed cap gives you a steady reference point for every note you write.

## Notes

Parsec is a trademark of Parsec Cloud, Inc. Parsec Cloud Gaming Pro is an independent Windows client reference and is not affiliated with or endorsed by Parsec Cloud, Inc. Behaviour may differ between releases.

<!-- m:c69c4ac7eb -->
