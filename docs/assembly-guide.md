# ST-12 A/B Switch: Assembly Guide

This kit has 24 solder joints and takes about 20-30 minutes to build. There are no polarized parts, and the only thing you can get backwards is which side of the board the parts go on, so it makes a good first Eurorack build.

<img src="images/outline-bare-parts.svg" alt="The faceplate and the bare PCB, before assembly" width="260">

## What you need

### Kit contents

Check your kit against this list before you start (full details in the [BOM](BOM.md)).

- [ ] 1 x main PCB
- [ ] 1 x faceplate
- [ ] 6 x 3.5 mm jacks with nuts
- [ ] 2 x toggle switches, each with two nuts and a lockwasher

### Tools

- Soldering iron (about 330-360 °C for leaded solder, a little hotter for lead-free)
- Solder: 0.8 mm, flux-core
- Safety glasses, since solder can spit
- Multimeter with a continuity (beep) mode
- Two or three patch cables, for testing
- Small pliers (optional, for squaring up the jacks)
- Nut driver or wrench for the jack and switch nuts (optional, but less likely to scratch the panel than pliers)

## Before you start

- The jacks and switches go on the **front** of the PCB, the side with the part outlines (J201-J206, SW201, SW202). The back is printed "schenktronics.com", "ST-12 v1.0 / A/B Switch", and "CC BY-NC-SA 4.0", and that's the side you solder on.
- **Don't solder anything until the faceplate is on.** The faceplate holds the jacks and switches in line while you solder.

### First time soldering?

You only need the basics for this kit:

- Touch the iron to the pad and the pin at the same time, then feed solder into the joint, not onto the iron tip. A second or two is usually enough.
- A good joint is shiny and shaped like a small cone around the pin. A dull, lumpy blob usually means the pad didn't get hot enough. Reheat it, use some flux, and add a touch more solder if necessary.
- Keep the tip clean and lightly tinned. Wipe it on a damp sponge or brass wool between joints.
- Remember that solder flows toward the heat.
- Leaded solder (63/37 or 60/40 tin/lead) is easier to learn with than lead-free: it melts at a lower temperature and flows more easily. Lead-free works fine too, with a slightly hotter iron. Use whichever you prefer.
- If you use leaded solder, wash your hands when you're done, and don't eat, drink, or smoke while you're soldering. Wipe down your work surface afterward, and keep solder away from kids.
- Solder somewhere with some airflow, and keep your face to the side of the fumes, not right above them. The fumes primarily come from the flux, not the metals in the solder, but they can irritate your lungs.

## Step 1: Fit the jacks and switches

1. Take the nut off each jack, and the two nuts and the lockwasher off each switch. Set them aside.
2. Screw one nut back onto each switch, all the way down until it stops. Finger-tight is enough. The switches are shorter than the jacks, and this nut makes up the difference, so the faceplate has something to rest on. On some switches, the nut runs off the bottom of the thread and spins freely. That's fine: it means the nut is all the way down.
3. Insert the six jacks into J201-J206 from the front of the PCB. Make sure each one sits flat with all three legs through their holes.
4. Insert the two switches into SW201 and SW202 from the front. They fit either way around, and work the same both ways.
5. Don't solder anything yet.

<img src="images/assembly-1-parts.svg" alt="Front of the PCB with the six jack positions and the two switch positions outlined and named" width="340">

## Step 2: Fit the faceplate

1. Lower the faceplate over the jacks and switches. The "A/B" label goes at the top, next to J202.
2. Rubber bands or small spring clips can be helpful to hold the faceplate and the board together while you work.
3. Put the nuts back on the jacks and hand-tighten them for now.
4. Put the lockwasher on each switch, on top of the faceplate. It's slightly dished, put it on with the cupped side facing the panel. Then put the second nut on top of it and hand-tighten it. The faceplate is now held between the nut underneath and the lockwasher and nut on top.
5. Use a small pair of pliers to rotate the jack bodies as necessary to align them squarely with each other. This step is optional, but a nice touch.
6. Check that both levers stand straight and flip freely.

<img src="images/assembly-2-faceplate.svg" alt="Exploded side view: jacks and switches on the PCB with one nut screwed down onto each switch, the faceplate above them, and the rest of the nuts on top" width="720">

## Step 3: Solder

Turn the whole thing over and solder from the back of the PCB.

1. On each jack, solder only the square pad. On each switch, solder only the middle pin. Then check again that every jack and both switches sit flat on the board. If something has moved, reheat that joint and reseat the part.
2. Solder the other two pads on each jack and the other two pins on each switch (24 joints in all). Don't linger on the switch pins, or the plastic body may overheat.
3. Snug the nuts down. Don't overtighten: it can strip the threads or damage the panel.

<img src="images/assembly-3-solder.svg" alt="Back of the PCB: the six square jack pads and the two middle switch pins to tack first are filled red" width="200">

Look over every joint before moving on. Each should be shiny and cone-shaped, with no solder bridging neighboring pads.

## Step 4: Test

Set your multimeter to continuity mode. No power is needed. The easiest way to reach a jack's tip and sleeve is to plug in a patch cable and probe the plug at its free end.

Test switch 1 with nothing plugged into COM 2:

| Test | Expected result |
|------|-----------------|
| Sleeve of any jack <-> sleeve of every other jack | Beep |
| COM 1 tip <-> A 1 tip, lever **up** | Beep |
| COM 1 tip <-> A 1 tip, lever **down** | No beep |
| COM 1 tip <-> B 1 tip, lever **down** | Beep |
| COM 1 tip <-> B 1 tip, lever **up** | No beep |
| A 1 tip <-> B 1 tip, either lever position | No beep |
| Tip <-> sleeve, any jack, either lever position | **No beep.** A beep means a short: look for a solder bridge. |

Then test the normal and switch 2:

| Test | Expected result |
|------|-----------------|
| COM 1 tip <-> A 2 tip, switch 2 **up**, nothing in COM 2 | Beep (COM 1 feeds switch 2) |
| The same, with a cable plugged into COM 2 | No beep (the cable breaks the normal) |
| COM 2 tip <-> A 2 tip, switch 2 **up** | Beep |
| COM 2 tip <-> A 2 tip, switch 2 **down** | No beep |
| COM 2 tip <-> B 2 tip, switch 2 **down** | Beep |
| COM 2 tip <-> B 2 tip, switch 2 **up** | No beep |

## Step 5: Install

Mount the module in your case with two M3 screws. The [User Manual](manual.md) explains how to use it.

<img src="images/outline-iso-top-left.svg" alt="Assembled module, isometric view" width="160">

## Troubleshooting

| Symptom | Likely cause |
|---------|--------------|
| One jack is dead | A cold or missing joint on that jack. Reflow all three of its legs. |
| A switch does nothing, or only works in one position | A bad joint on that switch. Reflow its three pins. |
| A signal is shorted to ground | A solder bridge between a tip pad and a sleeve pad. |
| With COM 2 empty, COM 1's signal doesn't reach switch 2 | A bad joint on J204's middle pad (the pad between the square pad and the barrel), or on J201's tip pad. |
| A switch feels loose, or tilts when you flip it | Its top nut isn't tight, or the switch wasn't sitting flat on the board when it was soldered. Loosen the top nut, reheat its three pins, and reseat it. |
