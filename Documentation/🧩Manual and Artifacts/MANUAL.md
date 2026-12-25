# Manual: LCR instruments

← [Manual and Artifacts](INDEX.md) · [Repo README](../../README.md)

## Purpose

This repository describes 1 LCR meters for the APK.audio bench. It holds their panel, their records and their command specifications.

## Before you start

- You need a running APK.audio system with the VISA plugin.
- The LCR meter must be reachable over LAN, GPIB, USB or serial.
- Command tables in this family: 4263A.

## Install and start

The family is data. You do not start it on its own.

1. Clone the parent repository with its submodules.
2. Keep this folder at `INSTRUMENT.LCR/` below the parent.
3. Start the APK.audio stacks that copy the instrument library.
4. Open the OS in a browser.

The node image and the OS API image hold a copy of the library. A change shows only after you build those images again.

## Operate

1. Find the meter in the OS Instruments tab.
2. Connect the part to the test fixture.
3. Open the touch panel.
4. Push FETCH READING.
5. Read the status, the primary value and the secondary value.
6. Open the SETUP tab to set the beeper, reset the meter or read its identity.

## Screen description

The first tab has one button and one result field. The second tab is SETUP.

![The 4263A panel template, drawn by the Touch Panel runner from its BIM part. The picture has no connected unit.](../%F0%9F%93%B8Shots/panel-4263A.png)

*The 4263A panel template, drawn by the Touch Panel runner from its BIM part. The picture has no connected unit.*

The red NO BUS mark and the TEMPLATE mark show that the page sends nothing.

## Troubleshooting

| Problem | Cause | Action |
|---|---|---|
| The meter returns -211 Trigger ignored | The trigger source is internal and the message holds `*TRG` | Use a rig command first, then the matching nab command |
| A bare `:FETCh?` returns nothing for 30 seconds | No fresh result exists (-230 and -420) | Use `Measure_Reading`, which triggers first |
| The function or parameter does not change | The setting was not proven on the unit | Read `4263A/SOURCES.md` and the command note |
| The panel does not appear | The node holds an older copy of the library | Build the node image again |
| A new panel edit disappears | The panels are generated from the BIM library | Edit the BIM part, then run the panel generator |

## Limits

- The family has one model.
- The 4263A manual was not found. Paths come from the 4263B manual and from the learn string of the unit.
- Many settings remain unverified.
