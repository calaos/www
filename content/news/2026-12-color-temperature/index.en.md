---
title: "Light color temperature, everywhere"
slug: "color-temperature"
date: 2026-12-15
summary: "Set the warm or cool white of your lights from the server, the web interface, the mobile app and the remote_ui screens. Zigbee lamps also get their state back after a restart, favorites show their room, and several fixes and security updates are included."
description: "Light color temperature in calaos-server 4.10.0, the web interface, the mobile app and remote_ui screens; Zigbee lamp state kept; Windows installer fixed."
---

This update brings **color temperature** control for lights to every Calaos screen, along with several everyday improvements. There is no new Calaos OS image this time: packages update on an already installed box.

## From warm to cool white, everywhere

Lights that can tune their white (Zigbee bulbs, MQTT lights) can now be set from warm to cool, in the same place as brightness and color:

- the server handles color temperature in its API, its events, its rules and the MCP server;
- the web interface and the mobile app add the setting to the light's detail;
- remote_ui screens show it on tiles and in the detail view, with a white mode.

Color temperature requires calaos-server 4.10.0: a newer screen or app talking to an older server simply ignores the setting. The [MQTT](https://doc.calaos.fr/en/hardware/mqtt/) and [Zigbee](https://doc.calaos.fr/en/hardware/zigbee/) documentation pages explain how to declare your lights.

## Zigbee lamps get their state back

When the server restarts, Calaos now reads the state of Zigbee lamps back instead of starting from scratch: no more false events triggering rules at startup. The zigbee2mqtt package moves to version 2.14.4 and keeps device state.

## Favorites with their room

In the mobile app, each favorite now shows the room the device is in, which removes the ambiguity between several lights with the same name. Thanks to Nicolas for this contribution!

## Windows installer fixed

Version [4.9.2](https://github.com/calaos/calaos_installer/releases/tag/v4.9.2) of the calaos_installer configuration editor fixes a problem on Windows.

## Security updates

Dependencies of the server, the web interface and the build workflows have been updated, including several security fixes.

## Versions

- calaos-server 4.10.0
- calaos-home 4.7.0
- calaos-web-app 4.4.0
- remote_ui firmware: 1.3.0 (waveshare-86-panel) and 0.3.0 (touchlcd 7, 8 and 10 inch)
- zigbee2mqtt 2.14.4
- calaos_installer 4.9.2

## How to update

From the **Admin** tab of the web interface, start the update. If you prefer the command line, on the box:

    sudo apt update && sudo apt upgrade

remote_ui screens update over the air. calaos_installer is available on the [releases page](https://github.com/calaos/calaos_installer/releases/tag/v4.9.2).

## What's next

To ask a question or show off your scenes, the [Discord](https://discord.gg/FpBT9yhZxp) is open to everyone.
