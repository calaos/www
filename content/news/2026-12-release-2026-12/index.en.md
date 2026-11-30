---
title: "Calaos 2026.12: scheduled heating and rollback"
slug: "calaos-2026-12"
date: 2026-11-30
summary: "Calaos 2026.12 brings a weekly heating schedule right into the interface, and a way back to a previous Calaos OS version when an update goes wrong."
description: "Calaos 2026.12: weekly schedule for thermostats and air conditioners, and Calaos OS rollback from the admin interface."
---

Calaos 2026.12 brings, for everyday life, heating that follows your week, a safety net for updates and a screen that turns off at night.

## Heating that follows your week

No more writing rules to lower the heating at night. Every thermostat or air conditioner can now carry a **weekly program**: for each day you set periods with their temperature, and Calaos does the rest. Heating and cooling each have their own program.

- Up to 10 different temperatures over the week, from 7 to 30 °C.
- A default temperature when no period is active.
- Pause in one tap, and copy a day to the others.
- The program can be edited in the web interface, in the mobile app and on the wall panel; heating rules are still there for absence, an open window or frost protection.

![The program editor of a thermostat: a 24-hour bar for each day of the week, with the heating periods and their temperature.](/media/program-editor-en.webp)

The program requires at least calaos_base 4.9.0, calaos-web-app 4.3.0 and calaos_mobile 4.6.0. Everything is explained on the [Weekly program](https://doc.calaos.fr/en/calaos_installer/devices/program/) page.

## Rolling back, simply

An update went wrong? Calaos OS records the state of the system before every update, and regularly over time. These restore points, the **snapshots**, are listed in the **Admin** tab of the web interface.

![The Snapshots admin page: the list of previous system versions, with their date, type and a button to reboot on them.](/media/snapshots-list-en.webp)

You first reboot on a snapshot **in trial mode**: nothing is kept on disk, and a plain reboot brings back the current system. If it is the right one, a banner offers to **make the rollback permanent**, after an explicit confirmation.

![Rescue mode: a banner warns that the system runs on a snapshot, with buttons to make the rollback permanent or go back to the normal system.](/media/rollback-rescue-en.webp)

Mind that rolling back also restores your Calaos configuration. Set it aside before confirming; the [Rolling back](https://doc.calaos.fr/en/calaos_os/rollback/) page details the steps.

## A screen that turns off at night

Calaos rules get two new actions for remote_ui screens: `set_screensaver_timeout N` sets the screensaver delay in seconds, and `reset_screensaver_timeout` goes back to the value configured in the editor. A typical use: switch the screen off at night and back on in the morning, hands free.

- `N` ranges from 0 to 86400 seconds; with `0`, the screensaver is disabled and the screen wakes up.
- The value is kept when the server restarts.
- The action is available in calaos-server 4.9.2 and in the rules editor of calaos_installer 4.9.0.

## calaos_installer 4.9.0

[Version 4.9.0](https://github.com/calaos/calaos_installer/releases/tag/v4.9.0) of the configuration editor is available for Windows, macOS and Linux (Flatpak). It brings:

- the remote_ui screensaver actions in the rules editor;
- editing of the weekly heating program, including offline;
- KLF200 support;
- the weekly heating program translated into French;
- the screen flashing console fixed on Windows, with a terminal font;
- several Windows fixes and the administrator password kept for the duration of the session.

## Calaos OS 2026.12

The `calaos` 2026.12 meta-package brings these versions together: calaos-server 4.9.2 or later, calaos-home 4.6.2 or later, calaos-web-app 4.3.0 or later and calaos-container 1.10.0 or later. It is installed by the [calaos-build 4.5.2](https://github.com/calaos/calaos-build/releases/tag/4.5.2) image; an already installed box updates from the **Admin** tab.

## What's next

To ask a question or show off your heating program, the [Discord](https://discord.gg/FpBT9yhZxp) is open to everyone.
