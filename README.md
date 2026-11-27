# 101 Password Logic

A Tiny Tapeout digital logic project by Aniket Dixit and Michael Vert.

Wokwi Project: https://wokwi.com/projects/478889023003507713

GDS viewer (1x1 chip with all transistors modeled): https://gds-viewer.tinytapeout.com/?pdk=sky130A&model=https%3A%2F%2Fskyvk18.github.io%2F101-password-lock%2F%2Ftinytapeout.oas

## Overview

101 Password Logic is a purely combinational 3-bit password lock designed at the gate level in Wokwi for silicon fabrication through Tiny Tapeout. It checks a 3-bit binary input against the target password 101 and lights up either a green unlocked LED or a red locked LED depending on whether the combination matches.

## Circuit Design

The entire lock circuit is implemented inside the chip using two NOT gates and two AND gates, with no clock required. The first NOT gate inverts bit 1 (ui[1]), and the two AND gates combine ui[0], inverted ui[1], and ui[2] to produce the unlocked signal on uo[0]. The second NOT gate inverts uo[0] to produce the locked signal on uo[1]. When the input is 101, uo[0] goes high and uo[1] goes low; for all other seven combinations, uo[0] stays low and uo[1] goes high.

## Pinout

ui[0]: Password Bit 0

ui[1]: Password Bit 1

ui[2]: Password Bit 2

uo[0]: Green LED (Unlocked)

uo[1]: Red LED (Locked)

## Testing

Open the Wokwi project link above and start the simulation, or test on the Tiny Tapeout demo board using the first three input switches. Set ui[0] ON, ui[1] OFF, and ui[2] ON (101) to confirm the green LED turns on and the red LED turns off. Changing any switch to any other pattern such as 000, 100, or 110 should turn the green LED off and the red LED on.

## Repository Files

info.yaml contains the Tiny Tapeout project metadata, Wokwi ID, and pinout configuration.
docs/info.md contains the project datasheet documentation.
