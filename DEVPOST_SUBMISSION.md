# halflife-hardware-suite Devpost submission

## Elevator pitch

Five hardware design studies become one zero dependency browser workbench: PCB copper, printable CAD geometry, an R-2R music ladder, display framebuffers, and a gate level ALU can all be inspected instead of merely described. The project is built around evidence, including source files, deterministic artifacts, exhaustive model checks, and an explicit fabrication warning where the boards are not ready.

## Links

- Live workbench: <https://aariv.xyz/halflife-hardware-suite/>
- Repository: <https://github.com/draarivpatel-ui/halflife-hardware-suite>

## 60-second judge demo script

**30-second fast path.** Press **Run 30s Judge Demo** at the top of the workbench. One click drives the live INA219, R-2R ladder, display scan, exhaustive ALU vectors, and suite audit in the browser, then reports real computed power, voltage, vector counts, BOM arithmetic, and the proof digest in the accessible proof card. Use the timed path below when a full minute is available.

**0 to 8 seconds - Fast proof and PCB tab.** If time is short, press **Run 30s Judge Demo** first; otherwise open the live workbench on **BenchRail-INA**. Start with the visible warning: the PCB artifacts are reference material, not fabrication-ready uploads. In the **LIVE LAYER INSPECTOR**, toggle copper and silkscreen layers, then move **Load current** and **Bus voltage** to update the INA219 telemetry model.

**8 to 17 seconds - CAD tab.** Click **CAD / HelicalDesk**. Use **Part selector**, **Shaded / Wireframe**, **Spin: ON**, and **Reset view**. The turntable parses the checked-in ASCII STL geometry and reports half-edge pairing, connected components, signed volume, and normal agreement.

**17 to 26 seconds - Music tab.** Click **MUSIC / PocketChime-R2R**. Move **DAC code**, **Attack**, **Decay**, **Sustain**, and **Release**. The R-2R staircase and oscilloscope are live models. Point out **Audio: MUTED (click to opt in)**: no audio object is created unless the checkbox is enabled, and sound still requires the separate play control.

**26 to 35 seconds - Display tab.** Click **DISPLAY / GlyphMatrix-128**. Edit **Panel 0 text**, then move **Bar offset**, **LED glyph ASCII**, and **Scan row**. Click **Invert panels**. Both SSD1306 page buffers and the 74HC595 8x8 scan redraw from the same browser model.

**35 to 46 seconds - Logic tab.** Click **LOGIC / DiscreteALU-74HC**. Toggle operand bits, choose **ADD**, **SUB**, **AND**, **OR**, or **XOR**, then press **Verify 512 + 1280 vectors**. The output reports the exhaustive ADD/SUB table and full five opcode table. Press **Clock 74HC161** to step the counter.

**46 to 60 seconds - Lab tab.** Click **LAB / Suite Audit**. Move **Resistor tolerance** or **Bus voltage**, then press **Verify digest**, **1-unit tamper demo**, and **Run self-tests**. Close on the proof brief: the on-page fingerprint and the JSON, CSV, and Markdown exports stamp the same canonical SHA-256 digest for the current state.

## Inspiration

Half Life rewards five very different hardware tracks, but hardware projects are often presented as photos and hopeful claims. This suite asks a better question: what if every week shipped as inspectable source, deterministic artifacts, live models, and tests a judge can rerun without installing anything?

## What it does

The repository contains five design studies. BenchRail-INA is a USB-C dual rail current and voltage monitor. HelicalDesk is a parameterized three part snap-fit stand and detent dial. PocketChime-R2R is an 8-bit ladder chiptune synthesizer. GlyphMatrix-128 combines dual SSD1306 OLED panels with a shift-register LED matrix. DiscreteALU-74HC is a nine IC breadboard arithmetic unit and step counter.

The browser workbench parses or models the checked-in artifacts directly. It renders KiCad copper layers, STL geometry, the R-2R transfer curve, ADSR and DDS waveforms, OLED page buffers, the LED scan, ALU signal flow, pin maps, budget comparisons, tolerance sweeps, and an audited proof brief.

Just as important, the page and README carry the current fabrication warning. Weeks 1, 3, and 4 have incomplete copper connectivity, and weeks 3 and 4 do not yet have board-derived copper tracks in their copper Gerbers. Those zips are reference artifacts only and must not be uploaded for fabrication.

## How we built it

The suite uses plain HTML, CSS, and JavaScript with no runtime dependencies. KiCad sources, Gerbers, drill files, BOMs, OpenSCAD source, STL and OBJ geometry, firmware, a netlist, and font tables are checked in. A seeded generator can regenerate the deterministic artifacts byte for byte.

Shared browser modules implement the engineering models. The test harness checks KiCad structure, Gerber and drill syntax, BOM arithmetic, manifold geometry, R-2R monotonicity, display memory behavior, the ALU truth tables, CSV formula escaping, the fail-closed state codec, and digest parity across export formats.

## Challenges

The hardest challenge was staying honest about the difference between a model, a design artifact, and a fabrication-ready board. The static connectivity audit showed real PCB defects, so the project now leads with that warning rather than hiding it behind polished renders.

Another challenge was making interactive hardware simulations safe and deterministic. Audio stays muted behind two explicit user actions, exports escape spreadsheet formulas, lab state decodes through a whitelist, and the digest is cached only after canonical serialization.

## Accomplishments

- Five distinct hardware tracks are represented as source plus inspectable browser models.
- The ALU verifier exhaustively checks 512 ADD/SUB cases and the full 1280 vector five opcode table.
- STL geometry checks include half-edge pairing, positive component volume, and normal agreement.
- The lab compares all five weeks, solves tolerance sensitivity patterns, sweeps INA219 operating points, and exports a digest-stamped proof brief.
- The autoplay guard keeps the music bench silent until two separate user choices.
- The fabrication warning is prominent in both the README and the workbench instead of being buried.

## What we learned

A credible hardware demo is not a render; it is a chain of evidence. When the chain breaks, the most useful feature is a clear warning. Small pure models also scale surprisingly well: the same arithmetic can drive the browser, deterministic tests, exports, and bookmarkable state without a framework or backend.

## What's next

- Reroute the week 1, 3, and 4 boards and regenerate copper plots from real board geometry.
- Independently revalidate connectivity before any fabrication upload.
- Add signed geometry comparison reports for future CAD revisions.
- Expand firmware-in-the-loop checks for the music and display weeks.
- Add printable bring-up checklists for each hardware build.

## Assistance disclosure

Human-directed automated coding assistance was used during implementation and documentation. The author reviewed the source, artifact generation, tests, and final copy. The shipped workbench does not generate live content, does not use a remote inference service, and makes no network calls for its models.

## Local verification

Exact test command documented in the README:

```sh
node --test
```

No package install is required.
