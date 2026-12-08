<p align="center">
  <img src="screenshots/app-icon.png" width="128" alt="Glass Stats for Mac app icon">
</p>

<h1 align="center">Glass Stats for Mac</h1>

<p align="center">
  Your Mac's vital signs on your Elgato Stream Deck — every number, ring and graph is a piece of Liquid Glass lying on your own desktop picture.<br>
  <b>macOS · Stream Deck, Stream Deck +, Stream Deck Neo</b>
</p>

<p align="center">
  <img src="screenshots/hero.png" alt="Glass Stats for Mac on a Stream Deck">
</p>

> **Coming soon to the [Elgato Marketplace](https://marketplace.elgato.com/stream-deck/plugins).** The Marketplace is the only official place to get the plugin. This repository is for news, screenshots, bug reports and ideas; the source code is not public.
>
> From the maker of [Glass for Apple Music](https://github.com/alexhensen/Glass).

## Features

- **CPU** — usage of all cores, with the live clock speed of the performance and efficiency cores (or the load average).
- **Memory** — memory pressure with macOS's own green, yellow and red, or memory used; with the amount used, used / total or swap.
- **GPU** — usage and GPU memory.
- **Network** — download and upload for all ports, or just Wi-Fi, Ethernet or your VPN, in MB/s or Mbps.
- **Ping** — live latency to the server you actually care about (ICMP or TCP), with jitter and packet loss.
- **Speed Test** — your real download and upload speed and latency, powered by Cloudflare. Press to test; the key shows an overview of the result for 30 seconds (press again to close it). Or let it repeat every 30 minutes to 3 hours.
- **Disk Activity** — read and write speed, or how busy your disks are.
- **Disk Space** — used space of your startup disk or any drive.
- **Battery** — charge, time remaining, power or battery health.
- **Temperature** — CPU, GPU, battery or SSD in °C or °F, with fan speed, system power or thermal state.
- **Fan** — speed in rpm, and how close the fans are to their maximum.
- **Dashboard** — two to four readings on one key (2 × 2 grid or rows), dial or infobar.

### Make it yours

- **Ten styles** per key: ring, sparkline, mini bars, area, gauge, line, bars, background, neon and solid.
- **Warnings** — yellow and red at your own thresholds (or off), your own colours, and an optional **flash while red**.
- **Refresh** every 1 to 10 seconds.
- **Press** to open Activity Monitor, refresh, or switch to the next drive, direction, sensor or fan.
- **Background** — your desktop picture, blurred and spread across the whole deck, or the built-in Aurora, Graphite or Black.

<p align="center"><img src="screenshots/styles.png" alt="The ten styles"></p>

### Stream Deck + and Stream Deck Neo

- Every statistic works on a **dial**: turn for the next option, push or tap for the press action. The **System Monitor** dial switches statistic as you turn.
- **Join two to four dials** for one wide graph across the touch strip, or readings side by side.
- Any statistic, or a dashboard, on the **Neo infobar**.

| | |
|---|---|
| ![Stream Deck +](screenshots/stream-deck-plus.png) | ![Stream Deck Neo and Dashboard](screenshots/stream-deck-neo-and-dashboard.png) |

![Ping and Speed Test](screenshots/ping-and-speed-test.png)

## Requirements

- macOS **13** or later, Apple silicon or Intel
- Stream Deck app **7.6** or later
- Dial actions need a Stream Deck + or + XL, the infobar a Stream Deck Neo

Temperatures and fans are read by a small helper built into the plugin. It needs **no administrator password** and no permissions. Macs without fans (such as MacBook Air) show "No fans" on the Fan key; Macs without a battery show "No battery".

## Reporting a bug or suggesting an idea

Use **[Issues → New issue](https://github.com/alexhensen/GlassStatsForMac/issues/new/choose)** and pick *Bug report* or *Feature request*. For bugs, please include your Mac model, macOS version, Stream Deck model and the plugin log:

- `~/Library/Logs/ElgatoStreamDeck/com.alexhensen.glassstatsformac0.log`

Please don't post personal information in logs or screenshots.

## Privacy

The plugin collects no data and has no accounts or analytics. Statistics are read on your Mac, only while they are on your deck. Your desktop picture is only used to draw the background on your own Stream Deck.

Only two actions use the internet:

- **Ping** sends probes to the host you enter.
- **Speed Test** downloads from and uploads to Cloudflare's speed test (speed.cloudflare.com). Cloudflare sees your IP address; a test uses up to about 150 MB on a fast connection. It only runs when you press the key or when you turned on automatic repeat.

## Legal

Mac and macOS are trademarks of Apple Inc. Cloudflare is a trademark of Cloudflare, Inc. Stream Deck and Elgato are trademarks of Corsair Memory, Inc. Glass Stats for Mac is an independent project and is not affiliated with, endorsed by or sponsored by Apple, Cloudflare or Elgato.

Made with love, late nights and a bit of AI.

© 2026 Alex Hensen. All rights reserved. The screenshots and text in this repository may not be reused without permission.
