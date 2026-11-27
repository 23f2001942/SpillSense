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
  - ❌ **Konnect is NOT reading `konnect.toml`.** `get_installation_info` shows `configuration.selected_path: null`, `source: "defaults"`, `ipc.configured: false`. Likely cause: Konnect is not started with `D:\SpillSense` as its working directory, so it never sees the file.
  - **Must fix before Stage 3 (PCB)**, which needs IPC. From Konnect's official TROUBLESHOOTING.md:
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
| U1 | Seeed XIAO ESP32-C3 | Powered from USB-C. VBUS (pin 14) = 5V. Socketed (2 × 1×7 female headers, rows 15.24 mm apart — confirm on the real board) |
| J1 | 1×5 female header for MAX6675 HW-550 | Breakout has a 2-way screw terminal (+ / −) for the thermocouple and an M3-size mounting hole |
| J2 | 1×4 female header for SSD1306 I2C OLED (0.96") | Onboard regulator and I2C pull-ups, so **no external pull-ups**. Module has 4 corner mounting holes |
| BZ1 | 12 mm **active** buzzer (sealed underside, confirmed 2026-11-27), + marked | Firmware: just ON/OFF (digitalWrite), no tone needed. Draws ~20–30 mA; driving it straight from a 3.3 V GPIO works but is marginal (quieter, near the pin's limit). **Decision (2026-11-27): keep it driven directly from the GPIO** (no transistor). Pin pitch ~7.6 mm, check on the real part |
| D1 | 5 mm RGB LED, common cathode, clear lens, 4 leads | The **longest lead is the common cathode** (2nd lead). Usual order: R, K, G, B — confirm with a meter/coin cell before Stage 2 |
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

## 8. Enclosure requirements (for the enclosure stage)

- 3D printed. Designed in Fusion 360 from the board's STEP export.
- Openings/access for: XIAO **USB-C** (power), **OLED window**, **RGB LED** (visible), **buzzer** sound holes.
- Modules are plug-in, so leave **vertical clearance** for the XIAO, OLED and MAX6675 sitting in female headers, and allow them to be pulled out (removable lid or similar).
- **Thermocouple cable management:** the yellow K-type cable must not dangle. Add a cable holder on the enclosure: e.g. clip(s) or a wrap-around hook/spool to coil spare cable, plus a **strain-relief** slot/grommet where the cable enters, so a tug doesn't pull on the MAX6675 screw terminal. Consider a holder for the probe itself when not in use.
- Access to the MAX6675 screw terminal (or route the cable in once and strain-relieve it).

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
| 2 | Footprints: female-header sockets for XIAO (2 × 1×7), MAX6675 (1×5), OLED (1×4); THT LED (confirm lead order), buzzer (pitch, active/passive), resistors | ⏳ Next |
| 3 | PCB outline and placement (fix Konnect config/IPC first, section 3) | — |
| 4 | Routing, GND pour, silkscreen | — |
| 5 | DRC with the chosen fab rules | — |
| 6 | Gerber, drill and STEP export | — |
| 7 | 3D enclosure (section 8), in Fusion 360 from the STEP | — |
