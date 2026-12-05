# LumiMate V2 — First-Pass NFC Mutual-Coupling Model

**Status:** Analytical geometry study only. Not an electromagnetic simulation or proof of read range.  
**Purpose:** Estimate whether the 26 mm coil geometry has a reasonable first-order separation between the selected square and adjacent squares before the one PCB is fabricated.

## 1. Model assumptions

### Reader coil
- 26 mm × 26 mm outer square.
- 17.6 mm × 17.6 mm inner opening.
- Four turns.
- Turn centerline side lengths: 25.4, 23.0, 20.6, and 18.2 mm.
- First-pass self-inductance from ST square-loop formula: approximately 670.4 nH.

### Illustrative piece-tag coil
- 20 mm × 20 mm outer square.
- 12 mm × 12 mm inner opening.
- Four turns.
- Turn centerline side lengths: 19, 17, 15, and 13 mm.
- First-pass self-inductance from the same square-loop estimate: approximately 446.1 nH.

The tag dimensions are a study case only. The actual NTAG213 inlay geometry and inductance have not been selected.

## 2. Method

The mutual inductance between two filamentary loops is estimated using the Neumann integral:

\[
M=\frac{\mu_0}{4\pi}\oint\oint
\frac{d\vec l_1\cdot d\vec l_2}{r}
\]

Each square turn is divided into short straight segments. The sum is evaluated numerically for every segment pair. The coupling coefficient is:

\[
k=\frac{|M|}{\sqrt{L_1L_2}}
\]

This model includes the geometry and relative position of the loops, but not finite copper width/thickness, FR-4 loss, nearby planes, switch parasitics, ferrite, tag-chip loading, or enclosure materials.

## 3. Reader-coil to neighboring reader-coil coupling

For identical 26 mm reader coils in the same plane, with 36 mm center-to-center spacing:

| Relative position | Mutual inductance (approx.) | Coupling coefficient |
|---|---:|---:|
| Horizontal/vertical nearest neighbor, 36 mm center spacing | −11.27 nH | 1.68% |
| Diagonal neighbor, 36 mm × 36 mm offset | −3.36 nH | 0.50% |
| Two cells away, 72 mm horizontal offset | −1.08 nH | 0.16% |

The negative sign indicates opposite flux orientation in this coplanar geometry; the table reports the magnitude in the coupling coefficient.

## 4. Selected-square tag versus adjacent-square tag

For a tag coil centered over the reader coil, the model was evaluated at several vertical separations. The adjacent tag is offset by 36 mm horizontally.

| Reader-to-tag vertical separation | Centered coupling coefficient | Adjacent-square coupling coefficient | Adjacent / centered ratio |
|---:|---:|---:|---:|
| 1 mm | 54.73% | 1.01% | 1.85% |
| 2 mm | 46.68% | 0.99% | 2.13% |
| 3 mm | 39.88% | 0.97% | 2.42% |
| 5 mm | 29.40% | 0.89% | 3.01% |

At the 2 mm study separation, the idealized adjacent-tag coupling is about **2.1% of the centered-tag coupling**. This is encouraging for square-to-square separation, but it is not a guarantee that an adjacent NTAG213 will never respond. NFC activation depends on the actual tag antenna, tuning, chip sensitivity, reader field strength, and mechanical stack.

## 5. Numerical convergence check

The 2 mm vertical-separation calculation was repeated with increasing segment subdivisions per side:

| Segments per side per turn | Centered mutual inductance | Adjacent mutual inductance |
|---:|---:|---:|
| 40 | 255.324 nH | −5.439 nH |
| 80 | 255.290 nH | −5.438 nH |
| 120 | 255.283 nH | −5.438 nH |
| 160 | 255.281 nH | −5.438 nH |

The numerical result changes by much less than 0.1% between 80 and 160 subdivisions, so discretization error is small relative to the model's physical assumptions.

## 6. Engineering interpretation

- The 26 mm / 36 mm-pitch geometry has a first-order nearest-neighbor reader-coil coupling estimate of about 1.68%.
- The diagonal reader-coil coupling estimate is about 0.50%.
- The idealized adjacent-tag coupling is much smaller than the centered-tag coupling in the model.
- ST AN6121's grounding/isolation MOSFETs remain necessary; low mutual coupling does not replace inactive-coil suppression.
- The 26 mm coil is a stronger layout candidate than the 32 mm coil because it leaves a 10 mm corridor between neighboring coils and a 5 mm branch-component strip in each cell.

## 7. What this model cannot prove

It cannot prove:
1. NTAG213 read distance or activation margin.
2. Whether a neighboring tag can respond under worst-case field strength.
3. The effects of the actual inlay antenna, ferrite, metal, piece base, cover, and board thickness.
4. The effects of the 64 local switch circuits, shared RF bus, ground islands, and power planes.
5. The final antenna matching values, Q, EMC performance, or scan timing.

Next RF gate: use the exact selected NTAG213 inlay geometry and PCBWay stack-up in ST's antenna matching workflow, then review the 64-coil branch/bus network with extracted parasitics. Do not order the PCB based on this analytical model alone.
