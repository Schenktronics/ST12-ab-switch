# Bill of Materials: ST-12 A/B Switch v1.0

A machine-readable copy is in [BOM.csv](BOM.csv).

| Qty | Reference | Part | Manufacturer / Part No. | Notes |
|----:|-----------|------|--------------------------|-------|
| 6 | J201-J206 | 3.5 mm mono switched jack, vertical PCB mount, with nut | QingPu WQP-PJ398SM, or equivalent | [Datasheet / product page](http://www.qingpu-electronics.com/en/products/WQP-PJ398SM-362.html). The board takes PCB mount PJ398SM-style jacks only. The switched (normalling) lug is used on J204 (COM 2) and not on the others. |
| 2 | SW201, SW202 | Toggle switch, SPDT ON-ON, sub-miniature, PC pins, 10-48 bushing | Dailywell 2MS1T1B1M2QES, or equivalent | Each switch needs two 10-48 nuts: one goes under the faceplate as a spacer, and one on top. Check that yours come with two. The lockwasher is optional: it can go on top of the faceplate, under the top nut. The switch fits either way around. Rated 3 A at 28 VDC. An equivalent must have three pins in a row at 2.54 mm pitch, a 10-48 bushing that passes through the 5.0 mm panel hole, and a body no taller than 8.64 mm. The ON-OFF-ON version, 2MS3T1B1M2QES, fits the same holes and adds a center position that disconnects COM from both A and B. |
| 1 | | Main PCB, 15 x 100 mm, 2-layer, 1.6 mm FR4 | Schenktronics | |
| 1 | | Faceplate, 3HP (15 x 128.5 mm), 1.6 mm aluminum PCB | Schenktronics | Single-sided, so it can also be made in FR4. |

## Not included

| Qty | Part | Notes |
|----:|------|-------|
| 2 | M3 rack screws | Supplied with most Eurorack cases. |

No power cable is needed. The module is passive.
