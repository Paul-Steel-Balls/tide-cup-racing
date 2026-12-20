# Tide Cup Racing

An original arcade kart racer by **Human Error Studios**: hop into a powerslide, time your boosts, grab items, and race eight karts over twelve tracks. This is a **playtest build** for Windows only.

## Download and play

1. Open **[Releases](../../releases/latest)** and download the newest `TideCupRacing-....zip`.
2. Right-click the zip, choose **Extract All**, and pick a folder.
3. Open the extracted `TideCupRacing` folder and double-click **TideCupRacing.exe**.
4. If Windows shows "Windows protected your PC" (SmartScreen), click **More info**, then **Run anyway**. The game isn't code-signed yet, so Windows doesn't recognise it.

Controllers work. Up to four players can share one screen.

## Playing online together (Tailscale)

Online play connects computers directly, so everyone joins the same private network with [Tailscale](https://tailscale.com):

1. Each player installs Tailscale, signs in, and joins the host's tailnet (the host invites them from the Tailscale admin page).
2. Each player runs `Allow-Online-Play.ps1` from the game folder once. Right-click it and choose **Run with PowerShell**, then approve the admin prompt. It lets the game through Windows Firewall.
3. Everyone uses the same build. The host sets the MODE row to **Host online game** and reads their Tailscale address (`100.x.y.z`) from the Tailscale app. Everyone else sets MODE to **Join online game**, types that address and presses Start.

The full player guide is `README.md` inside the zip.

## Rights

All rights reserved. Free to download and play; please don't redistribute.
