# LoS Frame 5 inch

5 inch line-of-sight (LoS) quad frame designed by Team Uvira, AeRobotics Centre (ARC), KPRIET.

![LoS frame](images/isometric.png)

## Files
| Folder | Contents |
|---|---|
| `svg/` | Cutting outlines: arm, top plate, bottom plate (true size, mm) |
| `dxf/` | Same parts as DXF for laser / CNC routing |
| `stl/` | 3D models of each plate (reference or 3D-printed prototype) |
| `step/LOS frame.step` | Full frame assembly |
| `cad/LOS frame.f3d` | Fusion design |
| `images/` | Renders |

## Specifications
| Item | Value |
|---|---|
| Prop size | 5 inch |
| Motor-to-motor diagonal | 218 mm |
| Motor spacing | 138 mm side to side, 169 mm front to back (stretched X) |
| Overall size | 194.7 x 163.7 x 36.8 mm |
| Arms | 2 pieces, 5 mm thick, each carries 2 motors (cut 2 of `arm`) |
| Top plate | 80 x 40 x 2 mm |
| Bottom plate | 82 x 43 x 2 mm |
| Plate spacing | 24 mm (M3 x 24 brass hex standoffs, female-female) |
| Motor mount | 4 x M3 (3.2 mm) on a 16 mm circle, 7 mm centre hole for the shaft clip |
| Stack mount | 30.5 x 30.5 mm and 20 x 20 mm, M3 (3.1 mm holes) on the bottom plate |
| Frame screws | 4 x M3 x 16 through bottom plate and arms into the standoffs, 4 x M3 x 5 on the top plate |
| Material in CAD | FR4 (cut in carbon fibre or FR4 / GFRP) |

## Parts to cut
| Part | Qty | Thickness |
|---|---|---|
| Arm | 2 | 5 mm |
| Bottom plate | 1 | 2 mm |
| Top plate | 1 | 2 mm |

## Hardware
| Item | Qty |
|---|---|
| M3 x 24 brass hex standoff (F-F) | 4 |
| M3 x 16 screw | 4 |
| M3 x 5 screw | 4 |
| Motor screws M3 (length to suit motor and 5 mm arm) | 16 |

## Assembly
1. Place the two arms on the bottom plate, lining up the four M3 holes at the standoff positions.
2. Fit the M3 x 16 screws up through the bottom plate and arms into the four standoffs.
3. Mount the flight stack on the 30.5 x 30.5 or 20 x 20 holes.
4. Close with the top plate using the M3 x 5 screws.
5. Mount motors at the arm ends with M3 screws on the 16 mm circle.
