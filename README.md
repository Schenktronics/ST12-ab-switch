<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/logo-light.png">
  <img src="docs/images/logo-dark.png" alt="Schenktronics" width="320">
</picture>

# ST-12 A/B Switch

A 3HP passive Eurorack module from **Schenktronics** with two identical A/B switches. Each switch has its own three jacks (COM, A, and B) and a toggle that connects COM to either A or B. Use it to send one signal to either of two places, or to pick one of two signals to send to one place. No power needed.

<img src="docs/images/outline-front.svg" alt="A/B Switch front panel" width="120">

## Features

- 3HP, 16 mm deep behind the panel (skiff-friendly), no power needed
- Two separate switches, each with one toggle: lever up connects COM to A, and lever down connects COM to B
- Works in either direction: one signal to either of two places, or a choice between two signals
- COM 2 is normalled to COM 1, so one source can feed both switches
- Passes audio, CV, gates, and clocks
- All through-hole, 24 solder joints, and no polarized parts: a good first kit

## Documentation

| Document | For | PDF |
|----------|-----|-----|
| [User Manual](docs/manual.md) | Using the module | [PDF](docs/pdf/ST-12_AB_Switch_User_Manual.pdf) |
| [Assembly Guide](docs/assembly-guide.md) | Building the kit | [PDF](docs/pdf/ST-12_AB_Switch_Assembly_Guide.pdf) |
| [Bill of Materials](docs/BOM.md) ([CSV](docs/BOM.csv)) | Parts and sourcing | |

## Repository layout

```
hardware/
  ST12_AB_Switch.step             3D model of the assembled module
  abswitch/                       Main PCB (KiCad 10)
    abswitch.kicad_sch              Schematic: the root sheet
    switch.kicad_sch                Schematic: the two switches and six jacks
    abswitch.kicad_pcb              PCB layout
    abswitch.step                   3D model
  panel/                          Faceplate (KiCad 10, made as an aluminum PCB)
    abswitch_faceplate.kicad_pcb    Faceplate layout
    abswitch_faceplate.step         3D model
  lib/                            Custom footprint: the toggle switch
  jig/                            3D-printable solder jig
docs/                             Manual, assembly guide, BOM, images
  pdf/                              PDF versions of the manual and assembly guide
```

The `.github/` folder holds the automation that builds the PDFs. You can ignore it.

## Fabrication

| Board | Size | Layers | Thickness | Notes |
|-------|------|--------|-----------|-------|
| Main PCB | 15 x 100 mm | 2 | 1.6 mm | Standard green is fine |
| Faceplate | 15 x 128.5 mm | 1 | 1.6 mm | Aluminum PCB, white solder mask, black silkscreen. Only the front copper layer is used, so FR4 works too. |

## Sourcing your own parts

The [BOM](docs/BOM.md) lists every part. The board takes PCB mount PJ398SM-style jacks only. Each toggle switch needs two nuts: one goes under the faceplate as a spacer, and one on top. The BOM says what an equivalent switch has to match.

## Solder jig (optional)

[`hardware/jig/ST-12_Solder_Jig.stl`](hardware/jig/ST-12_Solder_Jig.stl) is a 3D-printable jig (27 x 107 x 21 mm) that holds the six jacks and the two switches square and centered while you solder them. It replaces the faceplate as the alignment guide, so all eight parts can be soldered in one go.

1. Print it in PLA, pockets facing up. It needs no supports.
2. Take the nuts off the jacks, and both nuts and the lockwasher off each switch. With the jig, the switches go in with no nut on them.
3. Fit the jacks and the switches into the front of the PCB, the side with the part outlines, as in the [Assembly Guide](docs/assembly-guide.md). Don't solder anything yet.
4. Lower the jig over the parts, pockets down, with the end engraved "J202" over J202. Wiggle it until every jack and switch seats into its pocket. The pocket mouths are chamfered to guide the parts in, and the switch pockets leave room for the lever in either position.
5. Turn the whole stack over so the jig sits on the bench and the back of the PCB (printed "ST-12 v1.0") faces up. Solder all 24 joints. The board sits 4 mm above the jig, so the plastic stays well clear of the iron.
6. Lift the board out of the jig. Screw one nut onto each switch, all the way down until it stops, as in step 1 of the [Assembly Guide](docs/assembly-guide.md). Then fit the faceplate as in its step 2, and go on to step 4, Test.

The pockets are a close fit around the threads. If your printer makes holes small and the threads won't drop in, try a slightly larger horizontal-expansion or hole-compensation setting in your slicer.

## License

This hardware design and its documentation are licensed under [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/). See [LICENSE](LICENSE).

The Schenktronics name and logo are trademarks of Schenktronics LLC and are not covered by the CC BY-NC-SA 4.0 license.

## Links

- Shop: <https://schenktronics.com/product/st-12/>
- Docs page: <https://schenktronics.com/docs/st-12/>
- ModularGrid: <https://modulargrid.net/e/schenktronics-st-12-a-b-switch>
- Website: <https://schenktronics.com>
