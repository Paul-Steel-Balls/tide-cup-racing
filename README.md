# Tide Cup Racing

An original arcade kart racer by **Human Error Studios**: hop into a powerslide, time your boosts, grab items, and race eight karts over twelve tracks. This is a **playtest build** for Windows only.

## Download and play

1. Open **[Releases](../../releases/latest)** and download the newest `TideCupRacing-....zip`.
2. Right-click the zip, choose **Extract All**, and pick a folder.
3. Open the extracted folder and double-click **TideCupRacing.exe**.
4. If Windows shows "Windows protected your PC" (SmartScreen), click **More info**, then **Run anyway**. The game isn't code-signed yet, so Windows doesn't recognise it.

Controllers work. Up to four players can share one screen: on a mode's setup screen choose **ADD A LOCAL PLAYER**, and everyone presses a button on their own controller to join.

## Playing online together (Tailscale)

Online play connects computers directly, so everyone joins the same private network with [Tailscale](https://tailscale.com):

1. Each player installs Tailscale, signs in, and joins the host's tailnet (the host invites them from the Tailscale admin page).
2. Each player runs `Allow-Online-Play.ps1` from the game folder once. Right-click it and choose **Run with PowerShell**, then approve the admin prompt. It lets the game through Windows Firewall.
3. Everyone uses the same build.
4. **The host** presses start, picks a mode, and on its setup screen chooses **INVITE AN ONLINE FRIEND**. The game shows the address friends join with; the Tailscale one starts with `100.`.
5. **Everyone else** presses start, goes down to **JOIN A FRIEND** under the mode cards, types that address and presses **CONNECT**.
6. Everybody picks a racer and presses ready; the host presses again to start.

The full player guide is `Player-Guide.md` inside the zip.

## Rights

All rights reserved. Free to download and play; please don't redistribute.
