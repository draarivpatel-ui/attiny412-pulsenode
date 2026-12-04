# ATtiny412 PulseNode Devpost submission

## Tagline

A transparent KiCad board inspector that turns a compact ATtiny412 sensor node into checkable fabrication evidence.

## Live demo

[Open the live demo](https://aariv.xyz/attiny412-pulsenode/)

## What judges should notice

- The inspector is generated from the committed KiCad board data, so the page presents measured board facts rather than retyped marketing claims.
- The 3D and 2D viewer, net table, readiness lab, and download bench all use the same board data.
- The readiness proof ties the board analysis, BOM audit, firmware-mode model, exports, and browser self-tests to one SHA-256 digest.
- The repository includes the KiCad project, firmware, BOM, Gerbers, drill file, STEP and FreeCAD assembly, STL meshes, and a PCB render.

## 60-second judge demo script

1. **0 to 8 seconds:** Open the live demo. When the data loads, point to the title strip: Board reads `36 x 26 x 1.6 mm`, Layers reads `2 copper, FR-4`, and Routing reads `fully routed`.
2. **8 to 18 seconds:** In Viewer, click `2D board`. The SVG labeled `Board layout drawn from the KiCad file` appears. The inspector lists Outline, Thickness, Footprints, Nets, Track segments, Unrouted, Board volume, and STEP valid.
3. **18 to 28 seconds:** In `Nets and routing`, click a row marked `routed`. The page lights that net in the 2D board view, and the same selection is reflected in the readiness lab table.
4. **28 to 40 seconds:** In `Board readiness lab`, click `Ambient auto-dim`, `Breathing pulse`, and `Blinking beacon`. The PWM chart, mode note, and readout change for each firmware mode.
5. **40 to 50 seconds:** Click `Verify digest`; the proof note starts with `Verified: the displayed SHA-256 recomputed identically`. Click `Tamper demo`; the note explains that the payload claims one extra open connection.
6. **50 to 56 seconds:** Click `Run self-tests` and point to the pass-count badge. Mention that `JSON`, `CSV`, and `Markdown` export the same canonical proof payload.
7. **56 to 60 seconds:** Scroll to Downloads and point to Fabrication, 3D and CAD, and KiCad and firmware. Each download row is backed by a repository file and a SHA-256 value when available.

## Evidence and limits

The static geometric audit, routing analysis, BOM audit, and test suite are bounded software evidence. They do not replace KiCad DRC, fabricator CAM review, physical bring-up, or silicon testing. The README states that the board has not been physically fabricated or tested on real silicon.

## AI assistance disclosure

AI tools assisted with drafting, implementation, and review. Aariv Patel directed the design, checked the outputs, and remains responsible for the repository. Automated checks are bounded evidence, not proof of manufacturing success or real-world performance.
