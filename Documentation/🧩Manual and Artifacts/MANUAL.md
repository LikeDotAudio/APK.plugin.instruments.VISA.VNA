# Manual: VNA instruments

← [Manual and Artifacts](INDEX.md) · [Repo README](../../README.md)

## Purpose

This repository describes 8 vector network analysers for the APK.audio bench. It holds their panel, their records and their command specifications.

## Before you start

- You need a running APK.audio system with the VISA plugin.
- The vector network analyser must be reachable over LAN, GPIB, USB or serial.
- Command tables in this family: none.
- Without a table, the panel only shows data.

## Install and start

The family is data. You do not start it on its own.

1. Clone the parent repository with its submodules.
2. Keep this folder at `INSTRUMENT.VNA/` below the parent.
3. Start the APK.audio stacks that copy the instrument library.
4. Open the OS in a browser.

The node image and the OS API image hold a copy of the library. A change shows only after you build those images again.

## Operate

1. Find the analyser in the OS Instruments tab.
2. Open its touch panel.
3. Read the identity fields.
4. Use raw SCPI to set the sweep and read data.

> **CAUTION:** Check the port power before you connect an active device.


## Screen description

The panel shows ten read-only fields. It has no sweep control.

![The E5071C panel template, drawn by the Touch Panel runner from its BIM part. The picture has no connected unit.](../%F0%9F%93%B8Shots/panel-E5071C.png)

*The E5071C panel template, drawn by the Touch Panel runner from its BIM part. The picture has no connected unit.*

The red NO BUS mark and the TEMPLATE mark show that the page sends nothing.

## Troubleshooting

| Problem | Cause | Action |
|---|---|---|
| The panel shows no sweep or trace | No VNA model has a `.komand` table | Send raw SCPI through `POST /api/instrument/send` |
| Old HP models return errors for the baseline | One baseline serves eight different generations | Check the manual of your model before you send a command |
| The panel does not appear | The node holds an older copy of the library | Build the node image again |
| A new panel edit disappears | The panels are generated from the BIM library | Edit the BIM part, then run the panel generator |

## Limits

- No VNA model has a `.komand` table.
- The 8720ES and 8753E are older than the SCPI forms of the baseline. Their support is not proven.
- The baseline rows carry no `unverified` mark. That does not prove that an instrument answered them.
