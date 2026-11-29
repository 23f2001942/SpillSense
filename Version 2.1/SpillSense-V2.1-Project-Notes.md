# SpillSense V2.1: Project Notes

Read this at the start of every new chat about SpillSense V2.1. It is the single source of truth. Update it at the end of each stage.

(Renamed from `SpillSense-V2.1-Handoff.md` on 2026-11-27.)

Last updated: 2026-11-27 (Stage 1 schematic done and approved; Stage 2 next)

---

## 1. Project

- **SpillSense** (formerly WatchOutMilk): a boiling-milk overflow detector.
- **V1** is a school project (Arduino Nano). It lives in `Version 1/`, for reference only. Do not reuse its design.
- **`Version 2/`** was an earlier V2 attempt. Work on it has stopped and git ignores it. Leave it untouched.
- **Current work: `Version 2.1/`**, a fresh start in KiCad 10.
- **WiFi/IoT alerts** are **out of scope**.
- **Deliverables:** the PCB (KiCad) and a **3D-printed enclosure** (STEP export of the board for Fusion 360; see section 8).
- **Manufacturer: NOT decided.** Ask the user before setting board/fab rules. Do not assume LionCircuits or JLCPCB.

## 2. Files and repo

- **Repo:** `D:\SpillSense` (git, branch `main`, remote `origin`).
- **KiCad project:** `D:\SpillSense\Version 2.1\Hardware\SpillSense-V2.1.kicad_pro`, with `.kicad_sch` and `.kicad_pcb` beside it.
- **Commits:** `912dff0` "Start SpillSense V2.1 hardware: blank KiCad project", then `konnect.toml` and `.mcp.json`. Stage 1 (wired schematic) is to be committed by the user after this notes update.
- **`.gitignore`** excludes `Version 2/`, `*.lck`, `*-backups/`, `.history/`, `fp-info-cache` and `*.kicad_prl`.
- **The user makes all git commits.** Claude must never commit or push. Claude only says what to run, and reminds the user to commit before bulk edits.
- Some Version 1 files, LICENSE and README show as modified. This is probably CRLF line-ending noise. Leave them alone.

## 3. Tooling

- **KiCad 10.0.8** with "Enable KiCad API" on. kicad-cli: `C:\Program Files\KiCad\10.0\bin\kicad-cli.exe`.
- **Konnect-EDA v0.15.0** (commit 5a42924), installed via the Plugin and Content Manager. Executable:
  `C:\Users\DELL OPTIPLEX 3060\OneDrive\Documents\KiCad\10.0\3rdparty\plugins\com_github_mixelpixx_konnect\bin\konnect.exe`
- **IPC:** `ipc://C:\Users\DELLOP~1\AppData\Local\Temp\kicad\api.sock`.
- **MCP registration:** `D:\SpillSense\.mcp.json` starts Konnect for Claude Code chats in this folder (no `args`, no `cwd`).
- **Konnect config:** `D:\SpillSense\konnect.toml` sets `eager_toolsets = true` and `ipc_address`. Konnect reads only the first config file it finds.
- **Tool-list check (2026-11-27):**
  - ✅ All schematic tools are visible and callable in the Claude desktop app (via ToolSearch). Stage 1 was done with them.
  - ✅ **IPC fixed and verified (2026-11-27).** Konnect now loads `settings.json` from the plugin folder (`...\plugins\com_github_mixelpixx_konnect\settings.json`, saved via the KiCad plugin dialog). `get_installation_info`: `ipc.configured: true`, endpoint as above. `check_kicad_ui`: KiCad running, IPC responsive. Stage 3 is unblocked.
  - Note: because that `settings.json` is found first, `konnect.toml` is still ignored (so its `eager_toolsets` is not applied). Tools are callable anyway; if they go missing, add `"eager_toolsets": true` to the plugin `settings.json`.
  - Background (kept for reference; the original problem was `selected_path: null`, `ipc.configured: false`). From Konnect's official TROUBLESHOOTING.md:
    - Konnect looks for its config in this order: `konnect.toml`/`settings.json` in its working directory, then `settings.json` beside the binary (and one level up), then the platform config dir. Only the first file found is used. The app evidently does not start Konnect in `D:\SpillSense`.
    - The IPC address is resolved **once, at startup**: config `ipc_address`, then `KICAD_API_SOCKET`, then the default `<temp>\kicad\api.sock` named pipe, **but only if KiCad is already listening**. A Konnect started before KiCad stays unconnected for its whole life.
    - **Fix (recommended, official):** in KiCad, open **Tools → External Plugins → Konnect**, paste `ipc://C:\Users\DELLOP~1\AppData\Local\Temp\kicad\api.sock` into **IPC Socket**, click **Save**. Then start a fresh Claude chat.
    - **Fallback with no config:** open KiCad (API enabled, PCB Editor open) **before** starting the Claude chat, so auto-detect finds it.
    - Verify: `get_installation_info` (`ipc.configured`), then `open_project` / `check_kicad_ui` should say KiCad is running and IPC is available.
    - `eager_toolsets`: all tools became callable after it was added, but `get_installation_info` reports that no config file was loaded, so the setting may not be what fixed it. Keep `konnect.toml` as is. If tools go missing in a future chat, also add `"eager_toolsets": true` to the settings file the KiCad plugin dialog saves.
- **KiCad does not need to be open** for schematic file edits. The PCB stage uses KiCad's live API (IPC), so the PCB Editor must be open then.

## 4. Working rules (from the user)

- Work **one stage at a time**. After each stage, show the result and **wait for the user's OK**.
- **Schematic: DIRECT WIRES ONLY.** Use `connect_pins`, `batch_connect_pins`, `add_schematic_connection`, `add_wire` or `batch_add_wire`. **Never** use `connect_to_net`, `batch_connect_to_net`, `connect_passthrough`, `add_net` or any net-label tool, even if a tool suggests it. Power symbols (+5V, GND) are allowed.
- The user keeps the **Schematic Editor CLOSED** while Claude edits the schematic, then reopens it to review.
- After every wiring batch, run `find_shorted_nets`, `find_orphan_items`, `find_single_pin_nets` and `check_schematic_overlaps`, then render the schematic for the user.
- The authoritative netlist comes from `generate_netlist`, compared pin by pin against the GPIO map. Don't trust `run_design_review` alone; also run ERC.
- **Save before `run_drc`.** Live PCB edits can move locked items, so check after placement changes.
- The user's electronics background is limited. Explain electrical decisions **briefly and in plain terms**.

## 5. Hardware (confirmed)

### How each part is mounted

| Part | Mounting |
|---|---|
| XIAO ESP32-C3 | **Plug-in.** Two 1×7 female headers (2.54 mm) soldered to the PCB; the XIAO (with male pins) plugs in |
| MAX6675 HW-550 | **Plug-in.** 1×5 female header; the module's right-angle male pins plug in |
| SSD1306 OLED | **Plug-in.** 1×4 female header; the module's male pins plug in |
| RGB LED, 3 resistors, buzzer | **Soldered** directly to the PCB (through-hole) |

"Berg strip" = 2.54 mm pin header. Use **female** headers on the PCB so modules can be removed.

### Parts list

| Ref | Part | Notes |
|---|---|---|
| U1 | Seeed XIAO ESP32-C3 | Powered from USB-C. VBUS (pin 14) = 5V. Socketed (2 × 1×7 female headers, rows 15.24 mm apart — ✅ consistent with caliper: 14.29 mm between inner hole edges, 2026-11-27) |
| J1 | 1×5 female header for MAX6675 HW-550 | Breakout has a 2-way screw terminal (+ / −) for the thermocouple and an M3-size mounting hole |
| J2 | 1×4 female header for SSD1306 I2C OLED (0.96") | Onboard regulator and I2C pull-ups, so **no external pull-ups**. Module has 4 corner mounting holes |
| BZ1 | 12 mm **active** buzzer (sealed underside, confirmed 2026-11-27), + marked | Firmware: just ON/OFF (digitalWrite), no tone needed. Draws ~20–30 mA; driving it straight from a 3.3 V GPIO works but is marginal (quieter, near the pin's limit). **Decision (2026-11-27): keep it driven directly from the GPIO** (no transistor). ✅ Active confirmed by power test (continuous tone). ✅ Pin pitch measured 7.5–8 mm → use 7.62 mm |
| D1 | 5 mm RGB LED, common cathode, clear lens, 4 leads (staggered footprint: bend legs 2 and 4) | ✅ **Longest lead is the common cathode** (confirmed 2026-11-27: lights with it on GND). ✅ **Physical lead order (long lead 2nd from left): 1 R, 2 K, 3 G, 4 B.** Symbol `LED_RGBK` numbers pins 1 R, 2 G, 3 B, 4 K, so the Stage 2 footprint must map pads to match the physical order |
| R1–R3 | 220 Ω, THT axial | Solid colours only. Footprint `R_Axial_DIN0207_L6.3mm_D2.5mm_P7.62mm_Horizontal` |
| — | K-type thermocouple probe (not on PCB) | Stainless probe with threaded fitting and nut, ~1–2 m yellow cable, red/yellow ends into the MAX6675 screw terminal |

**Power:** XIAO VBUS (+5V) feeds the MAX6675 breakout and the OLED. PWR_FLAG on +5V and GND. XIAO 3V3 pin unused (no-connect).

### Module pin order (✅ confirmed from photos of the real modules, 2026-11-27)
- J1 MAX6675 HW-550: 1 GND, 2 VCC, 3 SCK, 4 CS, 5 SO
- J2 OLED: 1 GND, 2 VCC, 3 SCL, 4 SDA

## 6. GPIO map (chosen by Claude, approved by the user)

| Function | XIAO pin | GPIO |
|---|---|---|
| MAX6675 SCK | D8 | GPIO8 |
| MAX6675 SO (MISO) | D9 | GPIO9 |
| MAX6675 CS | D10 | GPIO10 |
| OLED SDA | D4 | GPIO6 |
| OLED SCL | D5 | GPIO7 |
| LED Red | D1 | GPIO3 |
| LED Green | D2 | GPIO4 |
| LED Blue | D3 | GPIO5 |
| Buzzer | D7 | GPIO20 |
| Free (no-connect flag) | D0 / GPIO2, D6 / GPIO21, 3V3 | — |

Why this map:
- SPI and I2C use the XIAO's default pins, so the libraries work with no pin setup.
- GPIO2 is a boot-strapping pin, so it is kept free.
- GPIO21 is UART TX and prints boot logs, so a buzzer there would chirp at power-up. It is kept free.
- The buzzer goes on quiet GPIO20.
- The LEDs are on adjacent pins (D1–D3) for tidy routing.
- GPIO8 and GPIO9 are strapping pins too, but they are safe here because the MAX6675 only drives SO while CS is low.

## 7. Stage 1 result (schematic) — ✅ approved 2026-11-27

- Symbols: U1 `Seeed_Studio_XIAO_Series:XIAO-ESP32-C3-DIP`, J1 `Connector_Generic:Conn_01x05`, J2 `Connector_Generic:Conn_01x04` (rotated 180°), BZ1 `Device:Buzzer`, D1 `Device:LED_RGBK` (pins 1 R, 2 G, 3 B, 4 K), R1–R3 `Device:R`.
- All wiring is direct wires. Power symbols: 2 × +5V, 4 × GND. PWR_FLAGs #FLG01 (GND, at D1 cathode) and #FLG02 (+5V, near J1). Junction at the U1 GND branch.
- Checks: 0 shorted nets, 0 orphans, 0 single-pin nets, 0 overlaps, ERC 0 errors / 0 warnings.
- Netlist matches the GPIO map pin by pin (+5V: U1.14, J1.2, J2.2; GND: U1.13, J1.1, J2.1, D1.4, BZ1.2).
- Cosmetic only: near J1 the +5V wire crosses the GND wire (no junction, not connected; netlist confirms), and the PWR_FLAG text sits on the SCK wire. Optional tidy-up later.
- Footprints still to assign: J1, J2, BZ1, D1 (Stage 2). U1 currently has the library's XIAO footprint; Stage 2 must check whether it matches socketing with female headers.

## 7a. Stage 2 result (footprints) — 2026-11-27, awaiting user OK

- D1 symbol swapped `Device:LED_RGBK` → `Device:LED_RKGB` (pin numbers 1 R, 2 K, 3 G, 4 B now match the physical lead order; pin positions identical so wires unchanged). Footprint `LED_THT:LED_D5.0mm-4_RGB`.
- BZ1 `Buzzer_Beeper:Buzzer_12x9.5RM7.6`, value `Active_Buzzer_12mm`.
- J1 `Connector_PinSocket_2.54mm:PinSocket_1x05_P2.54mm_Vertical`; J2 `...PinSocket_1x04_P2.54mm_Vertical`.
- R1–R3 unchanged (axial 7.62 mm).
- Checks: ERC 0/0, 0 shorted nets, 0 single-pin nets. Netlist: R1→D1.1 (R), R2→D1.3 (G), R3→D1.4 (B), D1.2 (K)→GND.
- U1: project footprint `SpillSense:XIAO_Socket_2x7_P2.54mm_Row15.24mm` (user approved 2026-11-27). Same pad numbers/positions as the library `XIAO-ESP32-C3-DIP`, but 1.0 mm drills, 1.7 mm pads, no SMD castellation pads. Library: `Version 2.1/Hardware/SpillSense.pretty`, registered in the project `fp-lib-table`. No 3D model yet (add one before the STEP export, Stage 6).

## 7b. Stage 3 result (outline + placement) — 2026-11-27, awaiting user OK

- Decisions (user): OLED lies **flat over the board**; board **~60 × 50 mm**; thermocouple cable exits **opposite the USB-C**.
- Footprints imported from schematic (8 added, nets match GPIO map). Outline: 60 × 50 mm rectangle, Edge.Cuts (100,100)–(160,150).
- **Revised layout (user, 2026-11-27):** MAX6675 is 30–35 mm long, too long for the bottom-left spot, so it swapped places with the OLED. The user accepts USB-C and the thermocouple cable on the **same (top) side**.
- Placement (board mm, all F.Cu):
  - U1 (115, 110.5) rot 90: pad 1 top-left, USB-C end flush with the **top edge**.
  - J1 MAX6675 (150.08, 132) rot 270 (moved up 2 mm for buzzer clearance): pin 1 (GND) on the right, pads 1→5 run right to left (x 150.08 → 139.92). Module (16 mm wide, ≈ x 137–153) sits upside down and extends **up towards the top edge** (≈ y 99–104 for a 35–30 mm module; up to ~1 mm past the top edge at 35 mm), so the screw terminal is at the top edge next to USB-C. User confirmed the pin order matches the flipped module.
  - J2 OLED (112.19, 124) rot 90: header just below the XIAO; the 28 × 28 mm module lies flat over the bottom-left (≈ x 102–130, y 122–150).
  - R1–R3 (110, 132 / 135.5 / 139), under the OLED (low parts).
  - D1 (134.5, 143.5), BZ1 (147.2, 143.5): bottom right, clear of both modules.
- Checks: `score_placement` 70/100, verdict pass, no courtyard overlaps, all parts inside outline (deductions only for J1/J2 being 15–16 mm from an edge, intentional: the modules reach the edges). Board saved.
- MAX6675 width measured ≈ 16 mm. Buzzer gap: socket body edge → buzzer body ≈ 4 mm on the board.
- Cosmetic for Stage 4: stray `REF**` text on the custom U1 footprint; R2/R3 reference text overlaps resistor bodies.
- **MAX6675 mounting decision (user, 2026-11-27): Option 3.** Remove the module's right-angle pins; fit a straight male header on the **clean (component-free) side**, pins pointing down; mount the module **upside down** (screw terminal + chip facing up, away from our PCB) into the vertical 1×5 female header J1. Reason: terminal and its solder tails make the module 2–5 mm thick, so a right-angle female socket (Option 2) would not line up. Flipping mirrors the pin order, so J1's orientation must be set from the real module (pending: module length/width, pin order as seen terminal-up).
- Not yet checked against real module sizes (MAX6675 HW-550 and OLED outlines are estimates). No mounting holes yet.

## 7c. Stage 4 progress (routing) — 2026-11-27, in progress

- Freerouting is not installed, and netclasses can't be edited while KiCad holds the board, so every trace was routed by hand with explicit widths: signals 0.25 mm, +5V 0.5 mm.
- R1–R3 reordered (R3 top y132, R2 y135.5, R1 bottom y139) and rotated 180° (LED side pad 1 on the right at x 117.62, GPIO side pad 2 on the left at x 110), so the lines don't cross.
- F.Cu: SDA/SCL (U1 interior → J2), GPIO3/4/5 lanes down the left edge (x 102 / 103.5 / 105) → R pad 2, R pad 1 → D1, SO/CS → J1.
- B.Cu: +5V (J2.2 → up x 114.73 → along y 102.88 → down x 147.54 → J1.2), SCK (U1.9 → J1.3), BZ+ (U1.8 → x 141.19 between J1 pads 4/5 → BZ1.1).
- GND: copper pours on F.Cu and B.Cu (inset 0.5 mm, clearance 0.3 mm, thermal reliefs).
- DRC (saved file): **0 unconnected items, 0 clearance errors.** 4 errors: D1's library pads have 0.085 mm annular ring (< 0.1 mm min; 1.27 mm-pitch footprint). Warnings: R2/R3 reference silk overlap, Description field mismatches (harmless).
- User tweaks (2026-11-27): D1 moved 3 mm left to (131.5, 143.5), away from J1; BZ1 moved 1.5 mm up to (147.2, 142); J2 moved 2 mm down to (112.19, 126), away from the XIAO. The OLED module may now reach ~2 mm past the bottom edge. Affected traces re-routed (LED lines now drop at x 131.5 / 134.04 / 135.31; J2 lines and +5V extended to y 126; BZ+ ends at y 142). DRC after refill: 0 unconnected, 0 clearance errors; only D1's 4 annular-ring errors remain.
- D1 footprint changed to `LED_THT:LED_D5.0mm-4_RGB_Staggered_Pins` (user, 2026-11-27; 0.45 mm annular ring). Assembly: bend LED legs 2 (K) and 4 (B) ~1.5 mm toward the zigzag holes. Pads: R (131.5, 143.5), K (133.278, 145.024), G (134.802, 143.5), B (136.326, 145.024). Done by deleting D1 and re-adding it from the schematic (the replace guard refused because the GND pour touched its pads), then re-routing G/B.
- DRC after this: **0 errors, 0 unconnected.** Warnings only: R2/R3 reference silk overlap, D1 silk arc clipped by pad 4, Description field mismatches (harmless).
- Silkscreen + holes (user request, 2026-11-27):
  - 4 × M3 mounting holes (`MountingHole_3.2mm_M3`, unplated) H1–H4 at (102.5, 102.5), (157.5, 102.5), (102.5, 147.5), (157.5, 147.5), 2.5 mm from each edge. H3 sits under the OLED, so the OLED must come off to reach that screw.
  - BZ1 moved left to (144.7, 142) so its courtyard clears H4; BZ+ trace end re-routed.
  - Silk labels added: "XIAO ESP32-C3", "OLED", "MAX6675", "RGB LED", "220R", "SpillSense V2.1".
- DRC: **0 errors, 0 unconnected.** Remaining warnings (cosmetic/harmless): R2/R3 reference text overlaps resistor outlines (Konnect can't move footprint text; the user can move it in KiCad), D1 silk arc clipped by pad, holes are "extra footprints" (not in schematic), Description mismatches.

## 7d. Stage 5 (DRC vs fab rules) — 2026-11-27, provisional

- Manufacturer still **not decided** (user). Checked against safe generic 2-layer limits most fabs accept: track ≥ 0.2 mm, clearance ≥ 0.2 mm, drill ≥ 0.3 mm, annular ring ≥ 0.15 mm, copper ≥ 0.3 mm from edge.
- Design values: tracks 0.25 / 0.5 mm; clearance ≥ 0.2 mm (DRC pass with the 0.2 mm netclass; pours 0.3 mm); smallest drill 0.8 mm (resistors); smallest annular ring 0.35 mm (U1/J1/J2 headers); no vias; nearest edge copper ≈ 1.9 mm (left GPIO lane); M3 holes 0.9 mm from edge. **All pass with margin.**
- Last DRC: 0 errors, 0 unconnected.
- When a fab is chosen: re-check its limits (they will be looser than the above) and set them in Board Setup with KiCad's board closed.

## 7e. Stage 6 (fab outputs) — 2026-11-27

- Folder: `Version 2.1/Hardware/fab/`.
  - `gerbers/`: RS-274X Gerbers (F/B Cu, F/B Mask, F/B Silkscreen, Edge.Cuts), job file, and Excellon drills `PTH.drl` (0.8 / 0.9 / 1.0 mm) + `NPTH.drl` (3.2 mm M3 holes). ✅ drill files confirmed present with tool sizes.
  - `SpillSense-V2.1-gerbers.zip`: all of the above, ready to upload to a fab.
  - `SpillSense-V2.1.step`: board 3D model for Fusion 360.
- STEP limits: the custom U1 socket footprint has no 3D model, and the plug-in modules (XIAO, MAX6675, OLED) are not modelled. Model their clearance by hand in Fusion (XIAO ~21 × 17.8 mm; OLED 28 × 28 mm flat at ~11 mm; MAX6675 16 × 30–35 mm upside down at ~11 mm, terminal to ~23 mm).
- Regenerate these files after any board change.

## 8. Enclosure requirements (for the enclosure stage)

- 3D printed. Designed in Fusion 360 from the board's STEP export.
- Openings/access for: XIAO **USB-C** (power), **OLED window**, **RGB LED** (visible), **buzzer** sound holes.
- Modules are plug-in, so leave **vertical clearance** for the XIAO, OLED and MAX6675 sitting in female headers, and allow them to be pulled out (removable lid or similar).
- **Thermocouple cable management:** the yellow K-type cable must not dangle. Add a cable holder on the enclosure: e.g. clip(s) or a wrap-around hook/spool to coil spare cable, plus a **strain-relief** slot/grommet where the cable enters, so a tug doesn't pull on the MAX6675 screw terminal. Consider a holder for the probe itself when not in use.
- Access to the MAX6675 screw terminal (or route the cable in once and strain-relieve it).

### 8a. Starting dimensions (Claude, 2026-11-27, from the final board; not yet confirmed)

Board coordinates: KiCad (100,100) = board top-left corner, x right, y down; "top edge" = USB-C / probe side.
- Board 60 × 50 × 1.6 mm. M3 holes 2.5 mm in from each corner (55 × 45 mm spacing). Standoffs ~4 mm (clears through-hole solder tails).
- Overhangs: OLED up to ~2 mm past the bottom edge; MAX6675 up to ~1 mm past the top edge. Inner cavity ≈ 62 × 56 mm (1 mm side gap), walls 2 mm → outer ≈ 66 × 60 mm.
- Heights above the board: XIAO top ≈ 12 mm; OLED glass ≈ 12–13 mm; MAX6675 terminal top ≈ 23 mm (tallest). Inner height ≈ 4 standoff + 1.6 board + 23 + 2 spare ≈ 31 mm.
- Openings:
  - USB-C: top wall, centred at board x ≈ 15 mm from the left edge, ≈ 12.5 mm above the board; ~10 × 5 mm slot.
  - Thermocouple: top wall at board x ≈ 45 mm from the left edge, ~15–20 mm above the board; slot/grommet for strain relief.
  - OLED window in the lid over the board's bottom-left quarter (module ≈ x 2–30, y 22–50 mm); confirm the active area on the real module.
  - RGB LED: lid hole or light pipe above board (34, 44) mm; the LED is only ~8.6 mm tall, so the lid is ~20 mm above it.
  - Buzzer: sound holes in the lid above board (48.5, 42) mm (12 mm buzzer).
- Lid removable (modules plug in; H3 screw is under the OLED).

## 9. Board (provisional; confirm the fab first)

- 2-layer. Tracks 0.25 mm signal, 0.5 mm power. Vias 0.8 / 0.4 mm.
- Clearance and minimum drill depend on the chosen manufacturer. **Ask the user.**
- Size the outline to fit the enclosure. XIAO USB-C at the board edge; headers placed so modules and the thermocouple cable reach their enclosure openings; LED and buzzer where they are visible/audible.
- Outputs: RS-274X Gerbers plus a separate Excellon `.drl`, zipped (confirm the `.drl` exists), and a STEP file for Fusion 360.

## 10. Stage plan and status

| Stage | Content | Status |
|---|---|---|
| 0 | Verify Konnect, install info, repo; create project | ✅ Done |
| 1 | Schematic: parts, direct wires, power symbols, PWR_FLAG, no-connects, checks, ERC, netlist vs GPIO map | ✅ Done, approved 2026-11-27 |
| 2 | Footprints: female-header sockets for XIAO (2 × 1×7), MAX6675 (1×5), OLED (1×4); THT LED (confirm lead order), buzzer (pitch, active/passive), resistors | ✅ Done 2026-11-27 (see section 7a), awaiting user OK |
| 3 | PCB outline and placement (Konnect IPC verified 2026-11-27) | ✅ Done 2026-11-27 (section 7b), awaiting user OK |
| 4 | Routing, GND pour, silkscreen | ✅ Done, approved 2026-11-27 (section 7c) |
| 5 | DRC with the chosen fab rules | 🔶 Provisional pass vs generic rules 2026-11-27 (section 7d); recheck once fab chosen |
| 6 | Gerber, drill and STEP export | ✅ Done, approved 2026-11-27 (section 7e) |
| 7 | 3D enclosure (section 8), in Fusion 360 from the STEP | — |
