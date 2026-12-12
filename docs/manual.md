# ST-12 A/B Switch: User Manual

<img src="images/outline-front.svg" alt="A/B Switch front panel" width="120">

## Overview

The A/B Switch is a 3HP passive module with two toggle switches. Each switch has its own three jacks: COM, A, and B. With the lever up, COM is connected to A. With the lever down, COM is connected to B. Use it to send one signal to either of two places, or to pick one of two signals to send to one place.

There's nothing on the board but jacks and switches, so it doesn't need power.

## Specifications

| | |
|---|---|
| Format | Eurorack, 3HP |
| Panel | 15 x 128.5 mm |
| Depth | 16 mm behind the panel (skiff-friendly) |
| Power | None |
| Jacks | 6 x 3.5 mm mono (TS) |
| Switches | 2 x toggle, single pole, on-on (up = A, down = B), rated 3 A / 28 VDC |
| Normalling | COM 2 is normalled to COM 1: it gets COM 1's signal until you plug a cable into COM 2 |

## Panel layout

<img src="images/panel.svg" alt="Panel layout: for each switch, the A jack, the toggle, the B jack, and the COM jack, top to bottom. A line runs from COM 1 down to COM 2" width="440">

From top to bottom, each switch has its A jack, the toggle, its B jack, and its COM jack. The lever points toward the jack that's connected to COM. The line down the right side, marked NORM, shows that COM 1 also feeds COM 2 until you plug something into COM 2.

## Using the module

### One signal to either of two places

Patch a source into COM, and patch A and B to two destinations. With the lever up, the source goes to A. With the lever down, it goes to B. The jack that isn't selected is disconnected, so whatever is patched to it gets no signal.

### Choosing between two signals

Patch two sources into A and B, and patch COM to one destination. With the lever up, the destination gets the signal from A. With the lever down, it gets the signal from B.

### An on/off switch

Patch a source into A and a destination into COM, and leave B empty. With the lever up, the source is connected to the destination. With the lever down, COM is connected to the empty B jack, so the signal is switched off. If you'd rather have the lever down for on, use B and leave A empty.

### Signals in any direction

None of the jacks are inputs or outputs. Each switch is just a mechanical contact, so a signal can pass through it in either direction. It works with any signal in your case: audio, CV, gates, and clocks.

### What happens when you flip a switch

The switch disconnects one side before it connects the other. For a few milliseconds while the lever moves, COM isn't connected to either side.

When you switch between two signals at different voltages, the output jumps instantly from one to the other. On CV and gates, that's usually what you want. On audio, you may hear the jump as a click.

### Normalled COM 2: one source for both switches

COM 2 is normalled to COM 1. With nothing plugged into COM 2, a source patched into COM 1 feeds both switches, and each switch sends it to its own A or B jack.

Plugging a cable into COM 2 breaks the normal, and the two switches are independent again.

### Choosing the source and the destination

Leave both COM jacks empty. Patch two sources into A 1 and B 1, and two destinations into A 2 and B 2. The normal connects COM 1 to COM 2, so switch 1 chooses the source and switch 2 chooses the destination.

## Patch examples

Each drawing shows the modules sending signals on the left and the modules receiving them on the right. A gray cable shows the side that the switch has disconnected.

### One source, two destinations

<img src="images/patch-1-route.svg" alt="An LFO patched into COM 1. A 1 goes to a filter's cutoff input and B 1 to a VCA. The lever is up, so the LFO goes to the filter" width="440">

Patch an LFO into COM 1, A 1 into a filter's cutoff input, and B 1 into a VCA. Flip the lever to move the LFO from the filter to the VCA without repatching.

### Choose between two sources

<img src="images/patch-2-select.svg" alt="VCO 1 patched into A 1 and VCO 2 into B 1. COM 1 goes to a filter. The lever is down, so the filter hears VCO 2" width="440">

Patch two oscillators into A 1 and B 1, and COM 1 into a filter. The lever chooses which oscillator the filter hears, so you can compare two sounds through the same filter settings.

### Switch a signal on and off

<img src="images/patch-5-onoff.svg" alt="An LFO patched into A 1, with nothing in B 1. COM 1 goes to a VCO's FM input. The lever is up, so the LFO reaches the VCO" width="440">

Patch an LFO into A 1 and COM 1 into a VCO's FM input, and leave B 1 empty. With the lever up, the LFO adds vibrato. Flip the lever down to switch the vibrato off.

### One source into both switches

<img src="images/patch-3-shared.svg" alt="An envelope patched into COM 1, with nothing in COM 2. Switch 1 sends it to VCA 1 or VCA 2, and switch 2 sends it to filter 1 or filter 2" width="440">

Patch an envelope into COM 1 and leave COM 2 empty. Switch 1 sends the envelope to one of two VCAs, and switch 2 sends the same envelope to one of two filters. Here the envelope is driving two modules at once, as it would through a multiple.

### Choose the source and the destination

<img src="images/patch-6-both.svg" alt="VCO 1 patched into A 1 and VCO 2 into B 1. A 2 goes to filter 1 and B 2 to filter 2. Both COM jacks are empty. Switch 1 is up and switch 2 is down, so VCO 1 goes to filter 2" width="440">

Patch two oscillators into A 1 and B 1, and patch A 2 and B 2 into two filters. Leave both COM jacks empty. Switch 1 chooses the oscillator, and switch 2 chooses the filter it goes to. You can also patch a third destination into COM 1, but not COM 2: a cable in COM 2 breaks the normal.

### Two separate switches

<img src="images/patch-4-independent.svg" alt="Switch 1 chooses between a clock and a clock divider for a sequencer. Switch 2 sends a keyboard's gate to one of two envelopes" width="440">

With a cable in COM 2, the two switches are independent. Here switch 1 chooses between a clock and a divided clock for a sequencer, and switch 2 sends a keyboard's gate to one of two envelopes.

## Good practice

- **Outputs patched together.** When a source is patched into COM, A and B should both go to inputs. If one of them goes to another module's output instead, the two outputs are connected together whenever that side is selected. Most Eurorack outputs have protection resistors and will survive it, but what comes out is a mix of the two signals.
- **Choosing between sources on both switches.** Patch a cable into COM 2 as well as COM 1. If COM 2 is empty, it's still connected to COM 1, and the two selected sources end up connected together.
- **Audio.** The switch cuts hard, so switching audio can click. To avoid the click, flip the switch during a quiet moment, or while a VCA later in the patch is closed.
- **Pitch CV (V/oct).** The switch has no buffer, but it adds almost no resistance, so a pitch CV going to one destination isn't affected. When COM 1 feeds both switches, one source drives two destinations, which can drop a pitch CV slightly, as a passive multiple does.
- **A disconnected input.** The input on the side that isn't selected still has a cable plugged in, but the cable isn't connected to anything. Most inputs sit at 0 V when that happens. A module that needs a signal at that input will act as if nothing were plugged in.
- **A switch that crackles.** As with any mechanical switch, the contacts can tarnish over time, especially if the switch isn't flipped often. If a signal crackles or drops out, flip the lever back and forth a dozen times. The contacts wipe against each other as they move, which cleans them.
- **Grounds.** The sleeves of all six jacks are always wired together, regardless of the switch positions.

## Installation

1. Turn your case off. This module doesn't need power, but you shouldn't be working in a powered case anyway.
2. Put the module in any free 3HP space. There's no ribbon cable to connect.
3. Secure it with two M3 rack screws. Don't overtighten them.

## Circuit

Each toggle's middle pin is wired to its COM jack's tip, and its two outer pins are wired to the tips of its A and B jacks. All six sleeves are wired together. COM 2's switched lug, the contact that touches the tip when no plug is in the jack, is wired to COM 1's tip, which makes the normalled connection. The other five switched lugs aren't used. The schematic is in [hardware/abswitch/abswitch.kicad_sch](../hardware/abswitch/abswitch.kicad_sch) (KiCad 10).
