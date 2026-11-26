---
title: "Calaos 2026.12: scheduled heating and rollback"
slug: "calaos-2026-12"
date: 2026-11-26
draft: true
summary: "Calaos 2026.12 brings a weekly heating schedule right into the interface, and a way back to a previous Calaos OS version when an update goes wrong."
description: "Calaos 2026.12: weekly schedule for thermostats and air conditioners, and Calaos OS rollback from the admin interface."
---

Two additions in Calaos 2026.12, made for everyday life: heating that follows your week, and a safety net for updates.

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

## What's next

To ask a question or show off your heating program, the [Discord](https://discord.gg/FpBT9yhZxp) is open to everyone.
