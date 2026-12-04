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

## 30-second judge demo script

1. **0 to 8 seconds:** Open the live demo and click **Run 30s Judge Demo** in the first screen. The live proof card computes the routing, placement, BOM cost, firmware duty/current sweep, and SHA-256 verification from the committed board files.
2. **8 to 14 seconds:** Point to the title strip facts and click `2D board`. The inspector and layout are generated from the same KiCad-derived data rather than retyped marketing claims.
3. **14 to 20 seconds:** In `Nets and routing`, click a row marked `routed`. The net highlights in the board view and stays synchronized with the readiness lab.
4. **20 to 25 seconds:** In `Board readiness lab`, switch among `Ambient auto-dim`, `Breathing pulse`, and `Blinking beacon`; then click `Verify digest` and `Tamper demo` to show the proof response.
5. **25 to 30 seconds:** Click `Run self-tests`, point to the pass-count badge, and mention that JSON, CSV, and Markdown exports share the same canonical proof payload. Downloads remain visible below for fabrication and CAD evidence.

## Evidence and limits

The static geometric audit, routing analysis, BOM audit, and test suite are bounded software evidence. They do not replace KiCad DRC, fabricator CAM review, physical bring-up, or silicon testing. The README states that the board has not been physically fabricated or tested on real silicon.

## AI assistance disclosure

AI tools assisted with drafting, implementation, and review. Aariv Patel directed the design, checked the outputs, and remains responsible for the repository. Automated checks are bounded evidence, not proof of manufacturing success or real-world performance.
