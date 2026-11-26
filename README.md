# PTZ Camera Control

Joystick pan, tilt and zoom (and later tally) for three Canon XF400 camcorders on Bescor MP-101 motorized heads, driven from an AVKANS AV-JOY-PRO PTZ controller.

Each camera gets a small ESP32 **camera node**. The node makes a camcorder on a pan/tilt head behave like a network PTZ camera.

> **Status (2026-11-26):** research complete, decisions recorded. Next step: bench measurements and protocol captures (Phase 0).
> Detailed research, conflicting sources and references: [docs/research.md](docs/research.md).

## The problem

Each of the three cameras is operated today with **two separate handheld remotes**:

- the Bescor MP-101 wired remote for pan/tilt;
- a 2.5 mm LANC remote for zoom.

That is six remotes for three cameras, each with its own feel, and no tally.

The goal is **one consistent control surface**: the AVKANS AV-JOY-PRO joystick controller (already owned) for pan, tilt and zoom on all three cameras. Later, talent-facing tally lights at each camera will be driven by the ATEM.

## Current setup

| Item | Detail |
|---|---|
| Cameras | 3 × Canon XF400 (HDMI out) |
| Video path | HDMI → SDI converter → ATEM 4 M/E Constellation HD |
| Pan/tilt | 3 × Bescor MP-101 head, each with its wired remote, always run at the slowest speed |
| Zoom | 3 × 2.5 mm LANC zoom remote on the XF400's REMOTE jack |
| Controller | AVKANS AV-JOY-PRO (owned, not yet in use) |
| Network | PoE Ethernet available at each camera position |

## Requirements

### Must have

1. Select any of the three cameras on the AV-JOY-PRO (CAM 1–3) and pan/tilt it with the joystick.
2. Zoom with the joystick twist and/or the zoom rocker, at variable speed where the camera allows it (zoom over the camera's network probably offers one speed; see the [decisions log](#decisions-log)).
3. Pan/tilt at a fixed slow speed that matches the MP-101 remote's slowest setting, trimmable per head.
4. All motion stops if the network link drops or commands stop arriving.
5. One Ethernet cable per camera carries both control and power (PoE).
6. The node replaces both handheld remotes. The MP-101 remotes and LANC zoom remotes are retired.

### Later (Phases 3–4)

7. Each camera has an **M5StickS3** wired to its node as a status display for the crew: IP address, controller link, ATEM link.
8. Tally on that display: full-screen **red** = on M/E 1 program, **green** = on M/E 1 preview, with a large camera number for talent. Keyers and DSKs don't count.

### Out of scope

- Presets, home position, scene recall and track playback. The MP-101 has no position feedback.
- Focus control. Cameras stay in auto-focus; the lenses are close to parfocal.
- Exposure, white balance, record start/stop.
- Follow PVW (the controller auto-selects whichever camera is on ATEM preview). Deferred; see [Future ideas](#future-ideas).

## How it works

```mermaid
flowchart LR
    J[AVKANS AV-JOY-PRO] -- "VISCA over IP, UDP 52381" --> SW[(PoE switch)]
    ATEM[ATEM 4 M/E Constellation HD] -- "ATEM protocol, UDP 9910<br/>(Phase 4)" --> SW
    SW -- "PoE" --> N1[ESP32 node · Cam 1]
    SW -- "PoE" --> N2[ESP32 node · Cam 2]
    SW -- "PoE" --> N3[ESP32 node · Cam 3]
    N1 -- "7-pin DIN: up/down/left/right + speed" --> H1[Bescor MP-101]
    N1 -- "zoom: HTTP to the camera (preferred)<br/>or 2.5 mm LANC (fallback)" --> C1[Canon XF400]
    N1 -- "Grove: UART + 5 V" --> T1[M5StickS3<br/>tally + status]
    C1 -- HDMI --> X1[HDMI→SDI] --> ATEM
```

Each camera node:

- **listens** for VISCA-over-IP commands from the AV-JOY-PRO, as if it were a PTZ camera;
- **pans/tilts** the MP-101 through the head's 7-pin DIN control connector, the same way the wired remote does: four direction "buttons" plus a speed line held at the slow setting;
- **zooms** the XF400, preferably over the camera's own network (Browser Remote HTTP), with LANC on its 2.5 mm REMOTE jack as the fallback;
- **drives an M5StickS3** over a short wired link as its status display, and (Phase 4) as its tally light;
- **(Phase 4)** connects to the ATEM over the network and watches M/E 1.

### Joystick → node: VISCA over IP

**Transport.** The AV-JOY-PRO sends VISCA over **UDP, default port 52381**. It has two network modes, "VISCA-IP" and "VISCA-SONY", which its manual doesn't define. They most likely differ only in whether packets carry Sony's 8-byte header. The node auto-detects the framing per packet and replies in kind.

**Commands the node acts on:**

| Joystick action | VISCA command | Node action |
|---|---|---|
| Pan/tilt | `81 01 06 01 VV WW 0p 0t FF` | Close the matching direction contacts. Speed bytes are ignored; fixed slow speed. |
| Release joystick | `81 01 06 01 VV WW 03 03 FF` | Open all contacts |
| Zoom (twist or rocker) | `81 01 04 07 2p FF` (tele) / `3p` (wide), p = 0–7 | LANC zoom at the matching speed |
| Zoom (standard) | `81 01 04 07 02 FF` / `03 FF` | LANC zoom, medium speed |
| Zoom stop | `81 01 04 07 00 FF` | Stop LANC zoom |

**Everything else** (presets, home, power, OSD, exposure, AF, …) gets an ACK (`90 41 FF`) and Completion (`90 51 FF`) and no action. Inquiries get plausible answers.

### Node → MP-101 pan/tilt

The head's control connector is a 7-pin DIN carrying:

- four direction lines;
- a speed line (the remote's slider);
- a supply rail (about 6 V; 6.2 V was measured on one unit);
- ground/common.

Published hobbyist pinouts disagree on wire colors, polarity, and whether there are one or two speed lines. **The heads must be measured before the interface is finalized** (Phase 0).

Planned interface:

- **Direction lines:** 4 × photoMOS relays (AQY212 / TLP222A). These are isolated, polarity-agnostic "buttons" that work however the head's inputs are wired. They may simplify to transistors once the head is characterized.
- **Speed line:** a trimmer pot across the head's own supply, set to the measured "slowest" voltage, just as the remote's slider does. It needs no output from the node, which is what lets an off-the-shelf relay box do the job. A digital pot (MCP41HV31) is only needed if speed should be trimmable from the config page.
- **No position feedback:** "move" is simply a direction contact closed for as long as the joystick is deflected past a deadband.

### Node → XF400 zoom: LANC (fallback)

**Physical layer:**

- 2.5 mm TRS: tip = data, ring = camera +V, sleeve = ground (common convention; verify on the XF400).
- Single-wire, open-collector, and clocked by the camera: 9600 baud, 8-byte frames every 16.6 ms (NTSC).

**Commands.** The controller writes bytes 0 and 1 of each frame and repeats them for as long as the zoom continues. A command takes effect after 3–4 frames.

| Function | Byte 0 | Byte 1 |
|---|---|---|
| Zoom tele, speed 0–7 | `0x28` | `0x00, 0x02, … 0x0E` |
| Zoom wide, speed 0–7 | `0x28` | `0x10, 0x12, … 0x1E` |

- The 8 VISCA zoom speeds map 1:1 onto the 8 LANC speeds.
- Canon implements only some LANC commands. Capturing the existing zoom remote on an XF400 tells us exactly which codes work.

**Circuit.** LANC needs no relays. It's a timed serial signal, so it needs a pull-down transistor and firmware that keeps in step with the camera's frames:

- A MOSFET or NPN pulls the line low; a clamp or level shifter reads it into a 3.3 V GPIO. A $3 BSS138 level-shifter breakout may do both (bench-verify).
- Design for up to about 9 V on the line. Don't power the node from the camera's ring.
- No mature ESP32 LANC library exists; the firmware uses a GPIO interrupt plus a hardware timer/RMT, with the handler in IRAM so flash writes don't stall it.
- Nobody sells a LANC box driven by generic commands (the ELM624 chip is discontinued; Skaarhoj's ~$746 unit needs a Skaarhoj controller), so this small front end is built, not bought.

**Camera setup:**

- **System Setup → REMOTE Terminal → Standard** (the other choice is Canon's RC-V100 protocol).
- With a variable-speed remote the camera follows the remote's zoom speed; **Camera Setup → Zoom Speed Level** sets the overall range.
- Connect the node before powering the camera (Canon's advice for remotes).

### Preferred: zoom over the camera's own network (Browser Remote)

If the bench test passes, the node zooms the XF400 over HTTP instead of LANC (decision 8), which removes the LANC hardware. LANC stays the fallback. Details in [research §5.7](docs/research.md#57-alternative-zoom-over-the-cameras-own-network-browser-remote).

**What's confirmed (XF400 manual, firmware 1.0.5.0):**

- Browser Remote works over the **wired RJ45** and over **Camera Access Point** Wi-Fi, where the camera is its own access point for one device and can run on 2.4 GHz. It does **not** work when the camera joins an existing Wi-Fi network.
- No login is configured on the camera. One client at a time, so the node becomes that client.
- The status feed reports **zoom position**, which the node's display could show.

**What's not confirmed:**

- The page offers one pair of manual zoom buttons (no speed choice) plus 6 fixed zoom positions, so expect **one zoom speed**, possibly set in the camera menu. Variable speed from the joystick may be lost.
- Whether a zoom request runs until stopped or moves one step, what the stop request is, and whether the zoom stops if the link drops.

**Getting the network to the camera:**

- **Wired:** one PoE drop per position, so add a small PoE-powered switch with PoE pass-through at each camera (or a second drop).
- **Camera Access Point:** the node joins its own camera's 2.4 GHz AP while staying on Ethernet for the joystick. No extra cable, but in the crowded 2.4 GHz band. Change the default AP password (`12345678`).

### ATEM → node: tally (Phase 4)

- **Connection:** each node connects to the ATEM directly over the ATEM network protocol (UDP 9910). That uses three of the switcher's roughly 5–8 client slots, so check what else already connects.
- **What lights:** tally follows **M/E 1 program and preview background only** (`PrgI` / `PrvI` for M/E 1).
- **Minor open item:** during a mix, should the incoming camera go red when the transition starts or when it completes?

### Node → M5StickS3: status and tally display

**Why wired, not Wi-Fi:** the node stays the only ATEM client, so the switcher sees three connections instead of six. The sticks need no Wi-Fi, and each is powered by its node.

**Link:**

- The stick's Grove port (PORT.A: G9, G10, 5 V, GND) connects to two node GPIOs as a UART, plus 5 V and ground from the node.
- **Node → stick:** tally state, camera number, status (IP, controller activity, ATEM link). The node re-sends state periodically, so a re-plugged stick recovers on its own.
- **Stick → node:** button events.

**Power:** the stick normally runs and charges from USB-C, but its 250 mAh battery won't last a long event with the screen on, so it needs a power cable anyway. A Grove cable (a 4-wire latching cable: GND, 5 V and two signal lines) lets that one cable carry the data link too. Per M5Stack's docs, the stick's Grove 5 V pin is an input or an output depending on its EXT_5V_EN setting. **Verify** the stick can be powered through Grove; if not, feed its 5VIN pin or USB-C. Budget up to about 0.5 A at full load (speaker on), much less with only the display.

**May become optional:** if the node is an M5Stack StamPLC (see [Hardware](#hardware)), its own 1.14″ LCD can be the crew status display, and the stick is kept only as a talent-facing tally near the lens.

**Display:**

- **Talent side:** full-screen red / green / black with a large camera number.
- **Crew side:** status details on a button press.
- If the 1.14″ screen isn't visible enough to talent at distance, add an LED strip on the stick's Hat2 bus.

**Buttons:** KEY1/KEY2 actions to be decided (e.g. cycle status pages, run a test move). They should be lockable so nothing changes mid-service.

**Failure mode:** if the stick is unplugged or crashes, the node keeps controlling the camera.

## Hardware

### What each camera node needs

| Function | Needs | Notes |
|---|---|---|
| Network + power | ESP32 with Ethernet and 802.3af PoE | One cable per camera |
| MP-101 directions | **4 contact closures** (relays) | Emulate the remote's four buttons. Isolated contacts work whatever the head's polarity turns out to be. |
| MP-101 speed | A trimmer pot across the head's own supply | Fixed slow speed; no node output needed |
| LANC zoom | **2 raw GPIOs** + a small transistor/level-shifter front end + 2.5 mm TRS cable | Not a relay job (see above). Timing-critical, so the pins must be direct, not behind an I²C expander. |
| Status/tally display | A small LCD: built into the node, or an M5StickS3 on 2 more GPIOs + 5 V | |
| Cables | RJ45 (PoE), 7-pin DIN plug (to head), 2.5 mm TRS (to camera) | Replaces both handheld remotes |
| Head power | MP-101 keeps its own supply | Revisit after measuring head current |

### Packaging options (decision pending)

The goal is a finished-looking box per camera rather than a bare board. Full comparison in [research §7.5](docs/research.md#75-pre-packaged-node-options).

| Option | What you get | ~Cost per camera | Catch |
|---|---|---|---|
| **M5Stack StamPLC + StamPLC PoE module** (leading) | ESP32-S3 in a DIN-rail case: PoE Ethernet, 4 relays, 1.14″ LCD, 3 buttons, buzzer, two Grove ports (one for LANC, one for an optional M5StickS3) | ~$61 | Mechanical relays click and may not like mA-level signals; confirm PoE powers the whole unit |
| Waveshare ESP32-S3-POE-ETH-8DI-8RO / -8DO | ESP32-S3, PoE, 8 relays (or 8 silent sinking outputs), DIN case | $42–73 | 175 mm / 0.4 kg box on a tripod; no display; -8DO only works if the head's inputs are active-low |
| Semi-DIY: Olimex ESP32-POE2 or LILYGO T-ETH-Elite + 4-ch photoMOS board in an enclosure | Silent, no minimum-load issue, plenty of pins | ~$40–60 + enclosure | Not pre-packaged; you build the relay board in |
| Commercial: bazcontrollers PTZ (IF) Interface | Finished box driving the MP-101 DIN with LANC, VISCA/Pelco over RS-422/485 | ~$440 + shipping | Serial, not network (needs serial runs or bridges); 7–12 V power, no PoE; small vendor, page last updated 2021 |

**Built, not bought, in every DIY option:** the LANC front end and the speed trimmer. Each is a few parts and can live in a small inline adapter on its cable.

### Bench tools

- Multimeter.
- Logic analyzer (a ~$10 USB clone is enough for LANC).
- DIN pass-through breakout with test points.
- Wireshark on a laptop for VISCA captures.

## Controller setup (planned)

On the AV-JOY-PRO, for each camera:

1. **System → Net:** static IP on the same subnet as the nodes.
2. **Manage → Add:**
   - Group 1, Cam 1 / 2 / 3
   - PROTO: VISCA-IP or VISCA-SONY (whichever Phase 0 shows works best)
   - IP: the node's address; Port 52381; TP: UDP
   - Then **Call** to save.
3. **Custom → Other → P.Zoom: On** to zoom by twisting the joystick. Set **PT Invers** if needed.
4. **System → Tally:** leave PGM and Follow **Off** (Follow PVW is deferred).

## Roadmap

### Phase 0: measure and capture

- [ ] MP-101: characterize the control connector with the original remote, before retiring it. Record pinout, idle/pressed voltages, speed-wire voltage at the slowest setting, and pot value.
- [ ] XF400 LANC: set REMOTE Terminal = Standard, then logic-analyzer capture of the existing zoom remote. Record line and ring voltages, frame timing, and bytes per zoom speed.
- [ ] XF400 Browser Remote bench test, over Ethernet and over Camera Access Point (2.4 GHz): capture the page's zoom requests in browser DevTools, find the stop request, test press-and-hold, pull the link mid-zoom, and check whether the menu zoom-speed settings change the speed. This decides Browser Remote vs LANC ([research §5.7](docs/research.md#57-alternative-zoom-over-the-cameras-own-network-browser-remote)).
- [ ] Buy one StamPLC + PoE module: confirm it runs on PoE alone, check the relay terminal layout, and test the relays against the MP-101's measured direction-line current.
- [ ] AV-JOY-PRO: point a camera entry at a laptop and capture UDP 52381 traffic in both VISCA-IP and VISCA-SONY modes. Cover joystick, twist zoom, rocker zoom, speed knobs, Call, and CAM PWR. Note whether moves repeat while the joystick is held.
- [ ] ATEM: count the network clients already connected.

### Phase 1: bench node, pan/tilt

- [ ] The bench node (StamPLC if it passes the Phase 0 checks) receives VISCA over IP and drives one MP-101 at the fixed slow speed.
- [ ] Safety stop on link loss and command timeout.

### Phase 2: LANC zoom

- [ ] Variable-speed zoom from the joystick twist and zoom rocker.

### Phase 3: harden and build three

- [ ] Schematic/PCB and enclosure.
- [ ] Web config page (IP, speed trim, axis invert, LANC test).
- [ ] OTA updates.
- [ ] M5StickS3 status display over the Grove link (IP, controller link, last command, buttons).
- [ ] Build and install three nodes; retire the handheld remotes.

### Phase 4: tally

- [ ] Each node connects to the ATEM and tracks M/E 1 program/preview.
- [ ] M5StickS3 shows full-screen red/green with the camera number.

## Open items

1. MP-101 electricals: pinout, direction-line polarity, one or two speed wires, slowest-speed voltage.
2. Which LANC zoom codes the XF400 accepts.
3. AV-JOY-PRO framing (VISCA-IP vs VISCA-SONY), which inquiries it polls, and whether it repeats move commands.
4. ATEM client-slot headroom for three more connections.
5. Tally during a mix: red at transition start or at completion.
6. Network addressing for the three nodes (static IPs or DHCP reservations).
7. M5StickS3: whether it can be powered through its Grove port (EXT_5V input mode), and library support for this new model (schematic dated 2025-11). Optional if the node has its own LCD.
8. Node packaging: StamPLC + PoE module (leading), Waveshare, or semi-DIY. Asked bazcontrollers what they currently offer; awaiting a reply.
9. Browser Remote zoom: continuous vs stepped, the stop request, behavior on link loss, whether one zoom speed is acceptable on air, and wired (PoE pass-through switch) vs Camera Access Point.
10. LANC front end: confirm a BSS138 level-shifter breakout works on the bench.

## Decisions log

| Date | Decision | Why |
|---|---|---|
| 2026-11-26 | One ESP32 node per camera, acting as a VISCA-over-IP PTZ camera | Uses the AV-JOY-PRO as-is; each camera is independent |
| 2026-11-26 | Ethernet + PoE to each camera; no serial | PoE is available at all three positions |
| 2026-11-26 | Pan, tilt and zoom only; focus stays in camera AF | Lenses are close to parfocal |
| 2026-11-26 | No presets or scene recall | Not needed; the MP-101 has no position feedback anyway |
| 2026-11-26 | Retire the MP-101 wired remotes and LANC zoom remotes | One control surface |
| 2026-11-26 | Fixed slow pan/tilt speed, trimmable per head | The heads are always run at the slowest speed |
| 2026-11-26 | Tally from M/E 1 program/preview background only | Only M/E 1 matters; keyers and DSKs excluded for now |
| 2026-11-26 | Follow PVW deferred | Not needed yet; would require a desk box on the controller's tally port |
| 2026-11-26 | M5StickS3 per camera as status + tally display, wired to its node (Grove UART + 5 V) | Node stays the only ATEM client; no Wi-Fi; status visible to the crew at each camera |
| 2026-11-26 | Prefer zoom over the camera's network (Browser Remote) if the bench test passes; LANC as fallback | No LANC hardware; zoom position feedback. Likely costs variable zoom speed. |

## Future ideas

- **Follow PVW.** A fourth ESP32 at the desk closes the AV-JOY-PRO's PGM/PVW tally inputs from ATEM state. Selecting a camera on ATEM preview would then select it on the joystick, and the controller's screen would show tally. See [research §3.3](docs/research.md#33-tally-gpio-port).
- **Proportional pan/tilt speed**, if the head's usable speed range allows it.
- **Discovery support**, so the AV-JOY-PRO's Search button finds the nodes.
- **Off-the-shelf alternative considered:** the Datavideo PTR-10 MARK II robotic head (VISCA + LANC), at about $2,199 per head.

## Repository layout

```
README.md          Project overview (this file)
docs/research.md   Research notes, conflicting sources, protocol details, references
```

Planned:

- `firmware/node/`: camera node (hardware pending; StamPLC leading)
- `firmware/display/`: M5StickS3 status/tally display
- `hardware/`: schematics, PCB, enclosure
- `tools/`: VISCA capture and test scripts
