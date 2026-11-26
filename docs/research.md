# PTZ Control for Canon XF400 on Bescor MP-101: Research Notes

*Research date: 2026-11-26. Updated the same day with the AVKANS AV-JOY-PRO manual, site details and project decisions (§1.1), then with LANC electrical/firmware findings (§5) and pre-packaged node hardware (§7.5). Status: research complete; bench measurements next (§9). Project overview: [README](../README.md).*

## 1. Goal and site facts

| Item | Detail |
|---|---|
| Cameras | **3 ×** Canon XF400, HDMI → SDI converter → ATEM |
| Pan/tilt heads | 3 × Bescor MP-101, currently on MP-101 wired remotes |
| Zoom | Currently a separate 2.5 mm LANC zoom remote per camera |
| Controller | **AVKANS AV-JOY-PRO** ("Pro PTZ Camera Joystick Controller"), already owned |
| Switcher | **ATEM 4 M/E Constellation HD**; only **M/E 1** matters |
| Scope | Pan, tilt and zoom only. Focus stays in camera auto-focus (the lenses are close to parfocal). No presets or scene recall. |
| Later | Red/green tally per camera, driven from M/E 1 program/preview |

### 1.1 Decisions (2026-11-26)

| # | Decision | Consequence |
|---|---|---|
| 1 | PoE Ethernet is available at all three camera positions | Nodes use Ethernet + PoE. The RS-485 serial fallback (§3.4) is not needed. |
| 2 | Follow PVW is deferred | No desk box for now; the AV-JOY-PRO tally port stays unused (§3.3, §6.3). Each node connects to the ATEM directly for tally. |
| 3 | Tally = M/E 1 program/preview background only | Keyers and DSKs don't count. Nodes use M/E 1 `PrgI` / `PrvI` (§6.2). |
| 4 | The MP-101 wired remotes will be retired | The node plugs into the head's DIN connector directly; no parallel wiring. Keep one remote until the head is characterized (§4.3). |
| 5 | The heads are always run at the slowest speed | Pan/tilt runs at a fixed, trimmable slow speed. Joystick speed bytes are ignored at first (§4.3). |
| 6 | Zoom only; focus stays in camera AF | No LANC focus commands (§5). |
| 7 | Status/tally display = an M5StickS3 per camera, wired to its node (Grove UART + 5 V) | The node stays the only ATEM client (3 connections total), and the sticks need no Wi-Fi (§6.4, §7.4). |
| 8 | **Preferred:** zoom over the camera's own network (Browser Remote), if the bench test passes | No LANC hardware. Probably one zoom speed, so variable-speed zoom may be lost. LANC stays the fallback (§5.7). |

## 2. Recommendation

Build one small **ESP32 "camera node" per camera**. Each node appears to the AV-JOY-PRO as an ordinary VISCA-over-IP PTZ camera.

- **Pan/tilt:** the node turns pan/tilt commands into the button and speed signals the MP-101 expects from its wired remote.
- **Zoom:** the node turns zoom commands into the camera's own Browser Remote HTTP requests over Ethernet or the camera's Wi-Fi AP (preferred, decision 8, §5.7), or into LANC commands on the XF400's 2.5 mm REMOTE jack (fallback).
- **Status and tally:** the node drives an M5StickS3 display wired to it (decision 7). Later, it follows M/E 1 tally from the ATEM over the same Ethernet cable and shows red/green on that display.

A fourth ESP32, the **desk box**, could later feed the ATEM's program/preview state into the AV-JOY-PRO's tally port. That would enable the controller's *Follow PVW* mode: putting a camera in preview on the ATEM automatically selects it on the joystick (§3.3). **Deferred (decision 2).**

No existing open-source project does this combination, but each piece has working prior art (§8).

```mermaid
flowchart LR
    J[AVKANS AV-JOY-PRO] -- "VISCA over IP, UDP 52381" --> SW[(PoE switch)]
    ATEM[ATEM 4 M/E Constellation HD] -- "ATEM protocol, UDP 9910" --> SW
    SW --> N1[ESP32 node · Cam 1]
    SW --> N2[ESP32 node · Cam 2]
    SW --> N3[ESP32 node · Cam 3]
    N1 -- "7-pin DIN: up/down/left/right + speed" --> H1[Bescor MP-101]
    N1 -- "zoom: HTTP (preferred)<br/>or 2.5 mm LANC (fallback)" --> C1[Canon XF400]
    N1 -- "Grove: UART + 5 V" --> T1[M5StickS3 tally/status]
    C1 -- HDMI --> X1[HDMI→SDI] --> ATEM
    SW -.-> D[Desk box · deferred]
    D -. "PGM/PVW contact closures<br/>(HD-26 tally port)" .-> J
```

## 3. AVKANS AV-JOY-PRO

Source: *AV-JOY-PRO User Manual* (rev. 241022).

### 3.1 Relevant facts

- **Ports:**
  - 1 × RJ45 LAN (100 Mb; the controller can be PoE/PoE+ powered)
  - 4 × RS-422/485 on RJ45
  - 1 × RS-232 (DB9)
  - 1 × tally GPIO (26-pin high-density D-sub; mating connector included)
  - USB-C for firmware updates
- **LAN protocols:** VISCA-IP, VISCA-SONY, ONVIF; NDI on the NDI version only.
- **Serial protocols:** VISCA, Pelco-D/P at 2400–115200 baud (default 9600). Camera address defaults to 1.
- **Per-camera settings:** Group / Cam (10 × 10), Model ("Mode 1" default, "for compatibility with different brands"), Name, PROTO, IP, **Port (default 52381)**, TP (UDP shown).
- **Search** "only searches for cameras with VISCA-IP port number 52381". Manual **Add** works for anything else, so the nodes don't need to support discovery (nice-to-have only).
- **Custom commands** CMD1–5 (up to 6 bytes of hex) go only to ports 52381 and 1259.
- **Controls we use:**
  - Joystick X/Y = pan/tilt, scaled by the **PT SPEED** knob.
  - Joystick twist = zoom, enabled with *Custom → Other → P.Zoom*.
  - **Zoom seesaw** with a **ZOOM SPEED** knob. The panel labels it ZOOM, though the manual's text calls it focus; likely a manual error.
  - *PT Invers* setting.
  - The top button on the joystick locks pan/tilt.
- **Controls we ignore** (the node ACKs and takes no action): presets, HOME, CAM PWR, CAM OSD, exposure/white-balance knobs, AF buttons. Track recording starts by recalling a preset, which the open-loop MP-101 can't do.
- **Correction to the first draft:** a forum post said the AVKANS uses UDP 1259. The manual's default is **UDP 52381**.

### 3.2 "VISCA-IP" vs "VISCA-SONY"

The manual doesn't define these. The likely meanings:

- **VISCA-SONY:** Sony's VISCA-over-IP framing, an 8-byte header followed by the VISCA payload.
- **VISCA-IP:** raw VISCA bytes in a UDP packet (PTZOptics/Lilliput style).

The node will **auto-detect per packet**:

- A packet starting `01 00`, `01 10`, `01 20` or `02 00` with a matching length field is Sony-framed.
- A packet starting `8x` is raw VISCA.

It replies in the same framing. Sony replies use payload type `01 11` and echo the 4-byte sequence number; a Sony control `02 00` (sequence reset) gets a `02 01` reply. Confirm both modes with a packet capture (§9).

### 3.3 Tally GPIO port

| Pins | Function |
|---|---|
| 1–9 | PGM IN/OUT 1–9 |
| 10 | PGM (IN/OUT 10) |
| 11–20 | PVW IN 1–10 |
| 21–23 | GND |
| 24–26 | n/c |

**Settings:**

- *PGM Signal*: Off / PGM In / PGM Out.
- *Signal Follow*: Off / For PGM / For PVW.

With **Follow → For PVW**, the controller automatically selects the camera the switcher has on preview. The operator punches a camera into preview and the joystick is already driving it. The controller's screen also shows red/green tally for the selected camera.

**Not specified in the manual:**

- The input electrical characteristics. Presumably they are pulled up and activate on closure to GND; measure before connecting anything.
- How input *N* maps to a camera (camera *N* of the current group?).

The ATEM Constellation HD has no built-in tally contacts. Blackmagic's GPI and Tally Interface adds 8 relay closures, which are program tally as far as we found, so it can't drive the PVW inputs. A small ESP32 **desk box** on the ATEM network can drive PGM 1–3 and PVW 1–3 through photoMOS relays. See §6. **Status: deferred (decision 2).**

### 3.4 Serial alternative

- **RS-422/485 RJ45 pinout:** 1 = TX+, 2 = TX−, 3 = RX+, 6 = RX−; other pins n/c.
- **Port selection:** each camera entry picks its port: RS422, or RS485 1–4.
- **One port per camera:** with 3 cameras, each node could have its own RS-485 port at address 1, so no daisy chain or address assignment is needed.
- **Trade-off:** this is useful if Ethernet can't reach a camera position. Power and tally would then need separate cabling.

**Not needed:** PoE Ethernet is available at all three camera positions (decision 1). Kept here for reference only.

### 3.5 VISCA commands the node handles

Standard Sony VISCA, address 1 shown as `81`:

| Function | Command | Node action |
|---|---|---|
| Pan/tilt drive | `81 01 06 01 VV WW 0p 0t FF`<br>VV = pan speed 01–18h, WW = tilt speed 01–14h<br>p/t: 1 = left/up, 2 = right/down, 3 = stop | Close direction contacts. Speed bytes are ignored; the head runs at the fixed slow speed (decision 5). |
| Pan/tilt stop | `81 01 06 01 VV WW 03 03 FF` | Open all contacts |
| Zoom stop | `81 01 04 07 00 FF` | Stop LANC zoom |
| Zoom tele/wide (standard) | `81 01 04 07 02 FF` / `… 03 FF` | LANC zoom, medium speed |
| Zoom tele/wide (variable) | `81 01 04 07 2p FF` / `… 3p FF` (p = 0–7) | **The 8 VISCA speeds map 1:1 to the 8 LANC zoom speeds** |
| Power, OSD, presets, home, exposure, AF, etc. | various | ACK (`90 41 FF`) + Completion (`90 51 FF`), no action |
| Inquiries `81 09 …` | various | Plausible answers (e.g. power on = `90 50 02 FF`); the capture shows which ones are polled |

It is not yet known whether the twist and the seesaw send variable-speed zoom (`2p`/`3p`) or standard zoom with speed taken from the ZOOM SPEED knob; the capture will show.

## 4. Bescor MP-101 control interface

This is the weakest-documented part of the system. Several hobbyist write-ups exist (2012–2021), and they **contradict each other on wire colors, polarity and speed lines**. Treat every pinout below as a hint, not a spec.

### 4.1 What the sources agree on

- **Connector:** the head is controlled by its wired remote through a multi-pin DIN cable. frozentime.se says **7-pin DIN**; a 2021 Arduino forum build numbers 6 pins.
- **Signals:** **four direction lines** (up, down, left, right), a **speed** line from the remote's slider or pot, a **supply** rail, and **ground/common**.
- **No position feedback:** the motors run on/off per direction, at a speed set by the pot. Presets aren't possible without modification, which is fine since scene recall isn't needed.
- **Prior drive method:** 5 V Arduinos have driven the head directly, with direction pins HIGH = move and PWM on the speed wire.
- **Supply:** the head runs on 4×AA or a DC supply of about 6 V. One builder measured **6.2 V** on the connector, so it is not a clean 5 V rail.

### 4.2 Where sources disagree

| Signal | protechy V2 (2012) | protechy comments (2013) | Arduino forum (2021) | VISCA_converter code |
|---|---|---|---|---|
| Up | White | Black | Black (pin 5) | Black |
| Down | Blue | Blue | Blue (pin 3) | Blue |
| Left | Yellow | Yellow | Yellow (pin 2) | Yellow |
| Right | Green | Green | White (pin 6) | Green |
| Ground | Black | Red | Red (pin 1) | White ("COM") |
| Supply | Red = 5 V | White | Purple = 6.2 V (pin 4) | — |
| Speed | Purple (one shared) | — | (not used) | **Red = tilt speed, Purple = pan speed** |

Other conflicts:

- **Polarity.** Some builds drive direction lines HIGH to move. One forum user says the original remote ties each line to ground through a resistor. Another says one wire is a common +6 V and the inputs are effectively active-low.
- **Speed lines.** One shared speed line or separate pan and tilt lines, possibly depending on head or remote revision.
- **Speed range.** One builder reported the head stalls near the slow end. Another capped PWM at 115/255 and found that above about 195/255 the head froze. That suggests the speed input wants a voltage below the full rail.
- **Variants.** Some units (e.g. MP-101b or 24 VAC versions) may differ entirely.

### 4.3 Approach: characterize, then replace the remote

**Characterize**, using the original remote before it is retired (decision 4):

1. **Pass-through breakout:** DIN male ↔ DIN female with test points, between the head and the original remote.
2. **Per pin:** idle voltage; voltage while each button is pressed; speed-wire voltage at slider min and max; pot resistance (power off); current sunk or sourced on a pressed direction line.
3. **Slow-speed setting:** record the speed-wire voltage with the slider at its **slowest** position, which is the speed always used (decision 5). Check whether one speed wire or two.
4. **Speed response:** scope the speed line during a slider sweep, and note where the head stalls and where it stops increasing speed.

**Then replace the remote** (decision 4):

- **Connection:** the node connects straight to the head's control connector with a 7-pin DIN cable (a mating plug, or a cut-down MP-101 extension cable). Anything the remote provided internally (pull resistors, a speed-pot supply) the node must now provide.
- **Direction lines: PhotoMOS solid-state relays** (e.g. Panasonic AQY212, Toshiba TLP222A), one per direction.
  - Until polarity is confirmed, these are the safe choice. They are isolated, polarity-agnostic "button contacts".
  - They keep the ESP32's 3.3 V logic away from the head.
  - Once the head is characterized, simple transistor drivers may be enough.
- **Speed line: fixed slow speed** (decision 5).
  - Reproduce the measured "slowest" voltage.
  - **Simplest: a trimmer pot (or fixed resistors) across the head's own supply**, set to that voltage. This is what the remote's slider does, it needs no node output at all, and it is what makes an off-the-shelf relay box usable (§7.5). The trimmer can live in the DIN cable's adapter or a small inline box. Trimming is by screwdriver, once per head.
  - Only if trimming from the config page is wanted:
    - a **digital potentiometer**: SPI/I²C, with a high-voltage part such as MCP41HV31 if the rail is about 6 V, since standard MCP41xx parts are 5.5 V max; or
    - **PWM → RC filter → op-amp**, or an I²C DAC (MCP4725) plus an op-amp.
  - On a classic ESP32 with RMII Ethernet, the internal DAC pins (GPIO25/26) are taken by the PHY.
- **Relay type:** if the node uses mechanical relays (as most boxed controllers do, §7.5), compare the direction-line current measured in step 2 against the relay's minimum switching load. Power relays (5–10 A contacts) can become unreliable when switching only µA–mA signals, because the contacts need some current to stay clean. Signal relays or photoMOS have no such limit.
- **Joystick speed:** ignored at first; deflection past a deadband = move. If proportional speed is wanted later, map it onto the range between the stall point and the slow setting.

## 5. Canon XF400 zoom via LANC

LANC needs **no relays**. It is a timed serial signal on one wire, so it needs a transistor (or level shifter) and firmware that keeps in step with the camera.

### 5.1 Confirmed

- **The jack:** the XF400 manual lists the REMOTE terminal as a "2.5 mm stereo sub-mini jack, input only". Canon never calls it LANC.
- **Camera setting:** **[System Setup] > [REMOTE Terminal]** offers **[RC-V100 (REMOTE A)]** (Canon's own remote protocol) or **[Standard]** ("for commercially available remote controls"). **Set it to [Standard]** for LANC.
- **Compatibility lists:** Manfrotto's 2022 chart lists the XF400/XF405 (and XA40–XA55) as LANC-compatible; Datavideo's PTR-10 MARK II chart lists the XF405 under LANC. The existing zoom remote already works on these cameras.
- **Variable speed:** per the manual, a remote that supports variable zoom gets "variable zoom according to the remote control's settings"; otherwise zoom runs at a constant speed. **[Camera Setup] > [Zoom Speed Level]** (Slow/Normal/Fast) sets the overall range; whether it scales LANC speeds is not documented.
- **Not known:** how many of the 8 LANC zoom speeds the XF400 actually distinguishes. Bench test (§9).
- Focus stays in camera AF, so no focus commands are needed.

### 5.2 LANC protocol (boehmel.de reference)

- **Signaling:** bidirectional, open-collector, single data line. The **camera is master** and generates the frames.
- **Framing:**
  - 9600 baud (104 µs/bit), inverted logic, LSB first.
  - Each frame is 8 bytes; each byte is a start bit, 8 data bits and a long stop.
  - Bytes are spaced about 1.2–1.4 ms apart, and frames repeat every **16.6 ms (NTSC) / 20 ms (PAL)**.
- **Controller writes:** **bytes 0 and 1** in each frame. A command takes effect after **3–4 consecutive frames**; keep sending it for continuous zoom.
- **Plug:** 2.5 mm, tip = data, ring = camera +V, sleeve = ground. This is the common convention; **verify on the XF400**.
- **Canon caveat:** "Some Canon camcorders also have a LANC-Plug, but only few commands are implemented." The existing zoom remote proves zoom works; capturing its bytes tells us exactly which codes the XF400 accepts.

| Function | Byte 0 | Byte 1 |
|---|---|---|
| Zoom tele, variable (slow → fast) | `0x28` | `0x00, 0x02, 0x04, 0x06, 0x08, 0x0A, 0x0C, 0x0E` |
| Zoom wide, variable (slow → fast) | `0x28` | `0x10, 0x12, 0x14, 0x16, 0x18, 0x1A, 0x1C, 0x1E` |
| Zoom tele/wide fixed (fallback) | `0x28` | `0x35`/`0x37` slow, `0x39`/`0x3B` fast |

### 5.3 Electrical

| Item | Value | Confidence |
|---|---|---|
| Data line idle | about 5 V; "depends on model and battery" (boehmel) | Secondary sources |
| Ring (+V) | +5…8 V depending on model; a Canon XF300's ring measured +5 V | Secondary sources |
| Camera pull-up | about 4.7 kΩ or 10 kΩ (old Sony data) | Unverified |
| Current to pull low | about 1 mA at 5 V through 4.7–10 kΩ | Inference |
| Ring current budget | "100 mA" in old Sony notes | Unverified; don't rely on it |

**Design for up to about 9 V** on the line, and **don't power the ESP32 from the ring** (Wi-Fi/Ethernet peaks are hundreds of mA). Using the ring only to sense that the camera is on is fine.

### 5.4 Interface circuit

| Part | Purpose |
|---|---|
| **Pull-down:** N-MOSFET (2N7002 / BSS138) or NPN (BC547 / 2N3904, base via ~4.7 kΩ) | Sinks ≥2 mA to below 0.5 V when the ESP32 sends a 0 bit |
| **Input:** divider + clamp, or a level-shifter channel | Reads the line into a 3.3 V GPIO; ESP32 pins are not 5 V tolerant |
| **Protection:** 100–220 Ω series resistor and a TVS on the tip | Hot-plug and ESD |
| **Plug:** 2.5 mm TRS, tip = data, ring = +V, sleeve = GND | Fully seated, with strain relief |

**Off-the-shelf front end (bench-verify).** A common **BSS138 bidirectional level-shifter breakout** (the kind sold for I²C, about $3) is the same open-drain, wired-AND topology LANC uses:

- High-voltage side: the channel to the tip, the HV reference to the ring (+V).
- Low-voltage side: 3.3 V reference; one ESP32 pin in **open-drain** mode both pulls low and reads. Never drive it high.
- We found no LANC project that does this, so test it on the bench first.

**Optional isolation:** an I²C isolator IC (ADuM1250 / ISO1540) is the isolated version of the same circuit, with its camera side powered from the ring through an LDO.

### 5.5 Firmware

- **No mature ESP32 LANC library exists.** The AVR projects (Julusian/arduino-lanc, GPL-3.0; nibble-arts/lanc; LibLanc; L-Rosen "Serial to LANC") show the timing. One ESP32 port (xRubby/DJI-Ronin-S-LANC-Remote-Control-ESP32-Bluetooth) busy-waits with interrupts off for about 100 ms per command; avoid that pattern.
- **Best deterministic reference:** an RP2040 PIO program driving an open-drain LANC line (jitenshap/cmf06-lanc-zoom-servo).
- **Approach on ESP32:**
  - Find the inter-frame gap (>5 ms idle), and measure the frame rate (50/60 Hz) rather than assuming it.
  - Re-sync on the falling edge of each start bit for bytes 0 and 1 (GPIO interrupt), then place the 8 inverted, LSB-first data bits with a hardware timer or RMT. Release the line before the stop bit.
  - Repeat the command every frame while zooming; it takes effect after 3–5 frames.
  - Monitoring with a UART: start and stop bits match TTL serial, but data bits are inverted, so a plain UART reads each byte as its complement (~byte).
- **ESP32 gotchas:**
  - Flash writes (NVS, OTA) stall the cache on both cores; only IRAM interrupt handlers keep running. Put the LANC handler in IRAM and avoid flash writes while zooming.
  - Pin the LANC task to the core not running the network stack.
  - Fallback if timing proves hard: offload LANC to a small coprocessor (RP2040 or ATtiny) over UART.
- **Dead-man stop:** stop zooming if no network command arrives for about 250 ms.

### 5.6 Pre-packaged LANC interfaces

| Product | What it is | Fit |
|---|---|---|
| ELM624 (Elm Electronics) | RS-232 ↔ LANC IC | **Discontinued**; Elm no longer sells ICs |
| Skaarhoj ETH-LANC Link V2 | PoE box: zoom, iris, record "via UDP from a SKAARHOJ device core" | Needs a Skaarhoj controller; no public protocol; about $746 (unverified) |
| Cyanview CI0 | IP gateway with LANC support | Needs a Cyanview RCP |
| bazcontrollers PTZ (IF) Interface | Serial VISCA → MP-101 + LANC (§8) | Whole-head interface, not a LANC-only box |

No box takes generic VISCA or IP commands and outputs LANC. **Conclusion:** a small front end (§5.4) on the node is the practical route.

### 5.7 Alternative: zoom over the camera's own network (Browser Remote)

The XF400/XF405 has **built-in Wi-Fi and a gigabit RJ45 port** (Canon spec sheet), with **Browser Remote** web control over HTTP. This is the preferred direction if the bench test passes (decision 8), because it removes the LANC hardware. Source: the XF400/XF405 instruction manual for firmware 1.0.5.0 ("IM"), the latest firmware.

**How the camera connects** (IM p.125, 128–136, 154, 159):

| Connection | Browser Remote? | Notes |
|---|---|---|
| **Wired (RJ45)** | **Yes** | "Wi-Fi or wired using the (Ethernet) terminal" (IM p.135). DHCP or manual IP. |
| **Camera Access Point** (camera is the Wi-Fi AP) | **Yes** | "Direct connection to one Wi-Fi-enabled device". Band selectable, **2.4 GHz** (channels 1–13) or 5 GHz, so the ESP32-S3 (2.4 GHz only) can join. Defaults: SSID `XF400-xxxx_Canon0C`, password **`12345678`** (change it), WPA2-PSK/AES. |
| Infrastructure (camera joins an existing Wi-Fi network) | **No** | The manual's troubleshooting: "You may have selected an Infrastructure connection by mistake" (IM p.159). |

- **Setup:** Network Settings → Connection Settings → a profile (up to 4) → Ethernet or Camera AP; Browser Remote Settings sets only the port (default 80) and a camcorder ID; then Activate → Browser Remote. It is mutually exclusive with IP streaming.
- **No login is configured** on the XF400 (the menu has credentials only for FTP). Companion's note that the XF405 needs a username/password is probably carried over from the XF705.
- **One client at a time.** Companion reports "Browser Remote is unavailable" while it's connected and handles an `errsession` reply; a C100 II write-up mentions a 30-second cooldown between sessions (unverified for the XF400). With the node as the client, nobody else can use Browser Remote on that camera.

**Zoom controls (IM p.141–142): probably one speed.**

- The page has **6 fixed zoom-position buttons** with a position marker, and **one pair of manual zoom buttons with a single chevron**. Focus, by contrast, has 3 speed levels.
- No slider, no speed choice. The manual notes "when using a slow zoom speed, it may take some time until the lens starts moving", so a menu setting may govern the speed.
- Not documented: whether a manual zoom request runs continuously until stopped or moves one step, and what the stop request is.

**HTTP API, as used by open-source clients:**

| Request | Effect | Confidence |
|---|---|---|
| `GET /api/acnt/login` | Returns `{"res":"ok"}` and session cookies (`acid`, …) | High for the endpoint |
| `GET /api/cam/getcurprop?seq=N` | Long-poll status; only changes after `seq=0`. Includes `Ozoom.pos` and `Ozoom.speed`. Keeps the session alive. | Medium |
| `GET /api/cam/drivelens?zoom=tele1` / `wide1` | Manual zoom; step vs continuous unknown | Medium that it's accepted; behavior unknown |
| `GET /api/cam/drivelens?stepzoom=1…6` | Go to a fixed zoom position | High on XF705, likely on XF400 |
| `zoom=tele2/tele3`, `zoom=stop`, start/stop suffixes | Not found in any code | Unverified |

Sources: [companion-module-canon-xf](https://github.com/bitfocus/companion-module-canon-xf) (`src/api.js`, `src/actions.js`, [issue #12](https://github.com/bitfocus/companion-module-canon-xf/issues/12)); [Julian Schroden, Canon Browser Remote API part II](https://julianschroden.com/post/2023-01-22-initializing-the-connection-and-polling-for-updates-canon-browser-remote-api-part-ii/); [bakedpanda/canon-browser-remote-dashboard](https://github.com/bakedpanda/canon-browser-remote-dashboard) (recent, partly speculative).

**Node design if it works:**

1. `GET /`, read the product ID from the page path; `GET /api/acnt/login`; keep the cookies.
2. Hold one `getcurprop` long-poll open at all times on its own connection (keeps the session alive, gives zoom position).
3. Send `drivelens` commands on a second connection; VISCA stop → the page's stop request.
4. Re-login on `errsession`; on link loss, assume the camera may keep zooming until we know otherwise.

**Trade-off against LANC:**

| | Browser Remote | LANC |
|---|---|---|
| Hardware | None (wired: a second network port at the camera; Wi-Fi: none) | Small front end + 2.5 mm cable |
| Zoom speeds | Probably **one** (maybe set by the camera menu) | Up to 8, if the XF400 honors them |
| Zoom position feedback | **Yes** (`Ozoom.pos`; could show on the node's display) | No |
| Timing-critical firmware | No; plain HTTP | Yes |
| Stop on link loss | Unknown, test | Stops when the node stops sending (command lapses after a few frames) |

**Getting the network to the camera:**

- **Wired:** each position has one PoE drop, so it needs a small **PoE-powered switch with PoE pass-through** (PoE in, one PoE port to the node, one plain port to the camera), or a second drop. The upstream port must supply enough power for pass-through (likely 802.3at). Product choice open.
- **Camera Access Point:** the node joins its own camera's 2.4 GHz AP as a second interface while staying on Ethernet for VISCA. No extra cable; a private 1 m link, but in the crowded 2.4 GHz band. Test with the room full.

**Bench test (about 15 minutes per mode):**

1. Activate Browser Remote over Ethernet; open it in Chrome with DevTools → Network, "Preserve log" on.
2. Capture the login: credentials sent? Cookies returned?
3. Tap, then hold each manual zoom button. Note the requests on press, during the hold and on release, and the stop request. Save a HAR file.
4. Save the page's JavaScript and search it for `drivelens` and `zoom` to find every accepted value (speeds, stop).
5. Close the tab, wait 30 s, then with curl: send `zoom=tele1` once (does it stop by itself?); try `tele2`, `tele3`, `stop`; watch `Ozoom.speed`/`Ozoom.pos` in `getcurprop`.
6. Start a zoom, then pull the cable or stop polling: **does the zoom stop?**
7. Change [Zoom Speed Level] and [Wireless Ctrlr Zoom Speed] in the menu; does the Browser Remote zoom speed change? Measure command latency.
8. Repeat 3 and 6 over Camera Access Point on 2.4 GHz.

**Decision rule:** use Browser Remote if zoom runs continuously until stopped, stops reliably (including on link loss), and its speed (possibly set in the menu) is slow enough to use on air. Otherwise use LANC. The StamPLC's spare Grove port keeps LANC available either way.

### 5.8 Practical notes

- **Hot-plugging:** Canon says to turn the camera off before connecting a remote. Connect the node first, then power the camera.
- **Check each camera's jack** with the existing remote before debugging the node; one XF305 owner found a faulty REMOTE port.
- **Cable length** is not a concern ("can easily exceed 10 m"), but keep the lead short anyway.
- **Ground:** the LANC sleeve ties the node's ground to the camera chassis and the HDMI/SDI chain. A PoE-powered node is isolated from the switch (802.3af requires PD isolation), so this should not create a loop; an isolator (§5.4) is the belt-and-braces option.
- **No zoom position feedback** over LANC.

## 6. Tally from the ATEM 4 M/E Constellation HD (M/E 1 only)

### 6.1 Facts

- The Constellation HD has **no built-in tally contacts**. Its tally on SDI outputs reaches Blackmagic cameras only, so it doesn't help the Canons.
- Blackmagic's **GPI and Tally Interface** adds 8 relay closures to ground over Ethernet.
- ESP32s can talk to the ATEM directly using the **ATEM network protocol (UDP 9910)** via SKAARHOJ-derived Arduino libraries. AronHetLam/ATEM_tally_light_with_ESP8266 (GPL-3.0) supports ESP32. The Arduino-ESP32 UDP class runs over the Ethernet interface as well as Wi-Fi.
- ATEM switchers allow only about **5–8 simultaneous network clients**, depending on model; the exact Constellation HD figure wasn't found. ATEM Software Control, panels, Companion, etc. use some of those slots.

### 6.2 Defining "on air" for M/E 1

- **Decided (decision 3):** use the switcher's M/E 1 **program** and **preview** background sources (ATEM protocol `PrgI` / `PrvI` for M/E index 0). A camera used on an M/E 1 keyer or a DSK does not light.
- If keyers ever need to count, switch to the tally-by-index state (`TlIn`). We have not verified whether `TlIn` on a 4 M/E reflects M/E 1 only.
- **During a mix** both sources are on air, but `PrgI` updates only at the end of the transition. Minor open item: should the incoming camera go red when the transition starts (transition-position state) or when it completes?

### 6.3 Architecture options

1. **Desk box is the single ATEM client.** Deferred (decision 2).
   - It drives the AV-JOY-PRO tally inputs (PGM 1–3, PVW 1–3) through photoMOS relays.
   - It pushes the same state to the three camera nodes over UDP.
   - The ATEM sees one connection.
2. **Each camera node connects to the ATEM directly. Chosen for now (decision 2).** That is three client slots, probably acceptable for 3 cameras; check what else already connects (ATEM Software Control, panels, Companion) to confirm there is headroom. It gives no Follow PVW and no tally on the controller's screen.

### 6.4 Lights: M5StickS3 display (decision 7)

- **Device:** each node drives an **M5StickS3** over a short Grove cable (§7.4). Specs: ESP32-S3-PICO-1-N8R8, 1.14″ 135×240 ST7789 LCD, 2 buttons, 250 mAh battery, magnetic back.
- **Talent side:** full-screen red (program) / green (preview) with a large camera number.
- **Crew side:** status (IP, controller and ATEM links) on a button press.
- **Rejected:** sticks connecting to the ATEM over Wi-Fi themselves. That would double the ATEM connections to six and add a Wi-Fi dependency.
- **Visibility:** if the 1.14″ screen is too small for talent at distance, add an LED strip on the stick's Hat2 bus.
- **XF400 tally lamp:** we found no documented way to drive it externally.

## 7. Proposed hardware

### 7.1 Camera node (×3), DIY reference design

This is the bare-board design. §7.5 covers pre-packaged alternatives, which are now the leading direction.

| Function | Suggested part | Notes |
|---|---|---|
| MCU + network | **Olimex ESP32-POE-ISO** (Ethernet + isolated 802.3af PoE) | The isolation avoids ground loops through LANC ground → camera → HDMI/SDI chain. Its 5 V output is limited to about 400 mA, too little to also power an M5StickS3 at full load; the ESP32-POE2 (802.3at, 5 V 1.5 A out) doesn't have that limit. |
| MP-101 directions | 4 × PhotoMOS (AQY212 / TLP222A) | Polarity-agnostic button emulation; may simplify to transistors once characterized |
| MP-101 speed | Trimmer pot across the head's supply (simplest), or digital pot (MCP41HV31) / PWM + RC + op-amp for config-page trim | Holds a fixed, trimmable slow speed (decision 5, §4.3) |
| LANC | MOSFET/NPN pull-down + input clamp or BSS138 level shifter, 2.5 mm TRS plug | §5.4 |
| Status/tally display | M5StickS3 + Grove cable | Decision 7; see §7.4 |
| Connectors | 7-pin DIN plug (to head), 2.5 mm TRS (to camera), RJ45 | Replaces both the MP-101 remote and the LANC zoom remote |
| Power | PoE for the node; MP-101 keeps its own supply | Revisit after measuring head current |

### 7.2 Desk box (×1, deferred)

- ESP32-POE-ISO.
- 6 × photoMOS relays to the AV-JOY-PRO HD-26 tally port: PGM IN 1–3 on pins 1–3, PVW IN 1–3 on pins 11–13, GND on pins 21–23.

### 7.3 Firmware modules (node)

- **VISCA-over-IP server:** UDP 52381 (and 1259), auto-detecting raw vs Sony framing; parser and reply generator.
- **MP-101 driver:** direction contacts with a joystick deadband; fixed, trimmable slow speed.
- **LANC engine:** frame sync and byte 0/1 injection.
- **Tally client** and **display link** to the M5StickS3.
- **Web config page:** IP, axis invert, speed curves, LANC test buttons.
- **OTA updates.**
- **Safety stop:** stop all motion on link loss, and on a command timeout if the capture shows the controller re-sends commands while the joystick is held.

### 7.4 M5StickS3 display link (decision 7)

- **Physical:** the stick's Grove port PORT.A (G9, G10, 5 V, GND) connects to two node GPIOs as a UART, plus 5 V and GND from the node.
- **Power:** M5Stack's docs say the Grove 5 V pin is an input or output depending on the stick's EXT_5V_EN setting, and that in output mode power must come in through USB-C or the Hat2 bus 5VIN pin. **Verify** the stick can be powered through Grove; otherwise feed 5VIN or USB-C. Budget up to about 0.5 A at full load (4.2 V @ 519 mA per the docs, speaker on); much less with only the display.
- **Protocol:** simple framed messages at 115200 baud.
  - Node → stick: tally state, camera number, status (IP, controller activity, ATEM link). The node re-sends state periodically, so a re-plugged stick recovers.
  - Stick → node: button events.
- **Buttons:** KEY1/KEY2 actions to be decided (e.g. cycle status pages, run a test move). Make them lockable so nothing changes mid-service.
- **Failure mode:** if the stick is unplugged or crashes, the node keeps controlling the camera.
- **Node pin budget (DIY design, §7.1):** Ethernet takes many ESP32-POE-ISO pins. The node needs 4 photoMOS outputs, 2 LANC pins and 2 display UART pins (plus 1 PWM pin or I²C only if a digital speed pot is used). If that's tight, put the photoMOS drivers on an I²C expander. On the StamPLC (§7.5) the stick goes on PORT.A and LANC on PORT.C.
- **Library support:** the StickS3 is new (schematic dated 2025-11). Confirm Arduino/PlatformIO support before committing.
- **Why a cable and not just USB-C:** the stick's 250 mAh battery won't last a long event with the screen on, so it needs a power cable anyway. Grove lets that one cable carry the data link too.

### 7.5 Pre-packaged node options

**Goal:** a finished-looking box per camera instead of a bare board. Each node needs:

- PoE Ethernet;
- **4 contact closures** for the MP-101 directions (speed comes from a trimmer, §4.3, so no output is needed for it);
- **2 raw GPIOs** for LANC, wired directly to the ESP32. LANC timing can't go through an I²C expander;
- optionally 2 more GPIOs + 5 V for an M5StickS3, or a display of its own.

| Product | MCU | Network / PoE | Outputs | Raw GPIO for LANC | Display | Enclosure | ~USD |
|---|---|---|---|---|---|---|---|
| **M5Stack StamPLC (K141) + StamPLC PoE module (A165)** | ESP32-S3 | W5500 over SPI, 802.3af, 13 W max | 4 mechanical relays, 5 A 250 VAC / 28 VDC, via an I²C expander; min load not stated | **Yes:** PORT.A (G1/G2) and PORT.C (G4/G5), Grove with 5 V | **1.14″ LCD**, 3 buttons, buzzer | DIN-rail case, 72×80×33 mm, plus 77×38×27 mm module | $43 + $19 ≈ **$61** |
| Waveshare ESP32-S3-POE-ETH-8DI-8RO | ESP32-S3 | W5500, 802.3af | 8 power relays, 10 A, via TCA9554; min load not stated | Probably, on a 28-pin header; check the schematic | None | DIN case, 175×90×40 mm, 0.4 kg | $50–73 |
| Waveshare ESP32-S3-POE-ETH-8DI-8DO | ESP32-S3 | W5500, 802.3af | 8 opto-isolated Darlington sinks, 500 mA; silent | As above | None | As above | ~$42 (unverified) |
| Olimex ESP32-POE2 + BOX, or LILYGO T-ETH-Elite, + a 4-ch photoMOS board | ESP32 / ESP32-S3 | 802.3at (POE2) / 802.3af (Elite) | photoMOS, silent, no min load | Plenty | None | Small box, but you add the relay board | ~$40–60 + enclosure |
| bazcontrollers PTZ (IF) Interface | — | **Serial only** (RS-422/485, VISCA / Pelco); 7–12 V or USB power, no PoE | Drives the MP-101 7-pin DIN via a $95 cable that includes LANC | n/a | None | Finished commercial box | **$345 + $95 per head** |

**Ruled out:** M5Stack PoESP32 Unit (only 2 GPIOs, 6 W PoE cap); AtomS3 + Atomic PoE Base (no raw GPIO left once the relays take the Grove port); CoreS3 + LAN base + 4-Relay unit (bulky, ~$125); KinCony KC868-A4/A6/A8 (12 V, no PoE); KinCony E16P (16 × 16 A relays, large); NORVI ENET and Industrial Shields ESP32 PLCs (24 V, no PoE); Waveshare ESP32-S3-Relay-6CH (Wi-Fi only).

**Leading candidate: M5Stack StamPLC + StamPLC PoE.** It is the only finished, enclosed product found that covers everything for about $61 per camera:

- One PoE cable in; the relay terminals go to the MP-101 DIN cable; PORT.C carries the LANC front end; PORT.A is free for an M5StickS3.
- The built-in 1.14″ LCD (the same panel as the M5StickS3) can be the crew status display. The stick then becomes optional, kept only if talent needs a tally light near the lens.

Things to verify on one unit before buying three:

1. **The PoE module powers the StamPLC** over the stacking bus (docs list PoE as the module's power input, but don't say so explicitly).
2. **Relays vs. the MP-101 signal current:** they click on every move, and with no stated minimum load they may not stay reliable at mA-level currents (§4.3). Measure the direction-line current first.
3. **Relay terminal layout:** independent COM per relay, or a shared common. A shared common is fine if the four MP-101 direction lines switch against one common.
4. **Known software gotchas** (M5Stack docs): the W5500 shares its reset line with the LCD (pass RST = -1 to the Ethernet driver), and its interrupt line can hang the I/O expander (use the documented configuration).
5. **Mounting:** a short DIN-rail section on a tripod clamp or cheese plate.

**What isn't off the shelf in any option:** the LANC front end (§5.4) and the MP-101 speed trimmer (§4.3). Both are a few parts and can live in small inline adapters on the cables, e.g. a Grove-to-2.5 mm LANC dongle and a DIN cable with the trimmer in a small inline box.

**The fully commercial route** is the bazcontrollers interface (§8). The AV-JOY-PRO has four RS-422/485 ports, so it could drive one per camera directly. But that needs serial cable runs (or IP-to-serial bridges) and separate power at each camera, costs about $440 per head plus shipping, and the vendor's page was last updated in January 2021. Speed control on the MP-101 isn't described.

## 8. Prior art reviewed

| Project | What it does | Useful for |
|---|---|---|
| [mson0129/VISCA_converter](https://github.com/mson0129/VISCA_converter) | Despite its name, a 1 KB Arduino test sketch: no VISCA parsing, no LANC, no license | MP-101 wire-color hints (two speed lines) |
| [Brainy-Bits wireless PTZ](https://www.brainy-bits.com/post/wireless-arduino-controlled-ptz-camera-system) | Arduino Nano + hobby RC radio → MP-101 (on/off, full speed); zoom by switching a hacked LANC remote's buttons with a 4066 | Proves the concept; no speed control |
| [frozentime.se Bescor remote](https://frozentime.se/cam_trig/bescor_remote.html) | 433 MHz keyfob → MP-101 7-pin DIN, on/off only | Confirms 7-pin DIN and 5 V-ish direct drive |
| [protechy.com MP-101 + Arduino](https://protechy.com/bescor-mp-101-and-arduino-tutorial/) (+ [V2](http://protechy.com/bescor-mp101-arduino-v2/), [part 2](http://protechy.com/bescor-mp-101-hack-part-2/)) | Nunchuck → Arduino → MP-101 with PWM speed | Speed via PWM works; stall/freeze limits; conflicting wire colors |
| [Arduino forum MP-101 build (2021)](https://forum.arduino.cc/t/camcorder-ptz-controller-using-nano-project-stalled-out/939129) | Nano → MP-101 by pin number | Pin-numbered pinout, 6.2 V supply measurement |
| [DanTappan/Visca2Pelco](https://awesome.ecosyste.ms/projects/github.com%2Fdantappan%2Fvisca2pelco) | ESP32 (MicroPython) VISCA-over-IP → Pelco-D pan/tilt; supports WT32-ETH01 | Closest architecture match; VISCA-over-IP handling on ESP32 |
| [AronHetLam/ATEM_tally_light_with_ESP8266](https://github.com/AronHetLam/ATEM_tally_light_with_ESP8266) | ESP8266/ESP32 Wi-Fi ATEM tally, TallyServer relay mode (GPL-3.0) | ATEM client code, client-limit workaround |
| [Kardinia-Church/Blackmagic-ATEM-Tally](https://github.com/Kardinia-Church/Blackmagic-ATEM-Tally) | Server + ESP tally with M/E filtering (MIT, unfinished) | M/E selection logic |
| [Tally Arbiter](https://josephdadams.github.io/TallyArbiter/docs/usage/sections/listener-clients) + [ESP32 listener](https://github.com/JamieK0/Tally-Arbiter-ESP32-Listener) | Tally hub with many sources and ESP32 clients (MIT) | Alternative tally hub |
| [Julusian/arduino-lanc](https://github.com/Julusian/arduino-lanc) | Serial ↔ LANC on AVR (GPL-3.0) | LANC timing reference |
| [jjkd/esp32-and-mp-101-for-ptz](https://gitlab.com/jjkd/esp32-and-mp-101-for-ptz) | ESP32 over Wi-Fi → MP-101 via an interface board on the DIN; LANC through an ELM624 chip | Closest ESP32 + MP-101 build; README gives no DIN pinout or drive method |
| [jitenshap/cmf06-lanc-zoom-servo](https://github.com/jitenshap/cmf06-lanc-zoom-servo) | RP2040 PIO driving an open-drain LANC line | Deterministic LANC timing reference |

**Off-the-shelf comparison:**

- **[Datavideo PTR-10 MARK II](https://fullcompass.com/prod/600607-datavideo-ptr-10mark-ii-robotic-pan-tilt-head):** a robotic head with VISCA control and LANC output for camcorders. It is listed at about $2,199 per head (×3), with mixed availability.
- **[bazcontrollers](https://bazcontrollers.com/) PTZ (IF) Interface:** "a PTZ (pan, tilt, zoom) with IF (iris, focus) interface for a Bescor MP101". VISCA / Pelco-D / Pelco-P over RS-422/485 (9-pin D), 7–12 V or USB power, $345, plus a $95 cable to the MP-101 7-pin DIN that "also has the LANC connector". The page is inconsistent about whether LANC zoom ships today or is a future firmware update, says nothing about pan/tilt speed, and was last updated January 2021. Ordering is by email. The same vendor's ATEM2PTZ ($490) turns ATEM camera-control PTZ data into MP-101 or VISCA commands.
- **DIY nodes** should cost well under $100 each in parts (about $61 for the packaged StamPLC route, §7.5), reusing the MP-101s.

## 9. Proposed phases

### Phase 0: measure and capture

- **MP-101:** breakout and characterization with the original remote, before retiring it (§4.3). Record the speed-wire voltage at the slowest slider position.
- **LANC:** logic-analyzer capture of an existing zoom remote driving an XF400 (REMOTE Terminal = Standard). Record idle line voltage, ring voltage, frame timing, and the bytes sent at each zoom speed; these are the known-good codes.
- **XF400 network zoom (§5.7):** run the Browser Remote bench test over Ethernet and over Camera Access Point (2.4 GHz). This decides Browser Remote vs LANC (decision 8).
- **Packaging (§7.5):** buy one StamPLC + PoE module; confirm it boots on PoE alone, check the relay terminal layout, and test the relays against the measured MP-101 direction-line current.
- **AV-JOY-PRO:**
  - Point a camera entry at a laptop and log UDP 52381 with Wireshark, or with a small listener that ACKs so the controller doesn't time out.
  - Capture with PROTO = VISCA-IP and again with VISCA-SONY.
  - Record: joystick moves, twist zoom, seesaw zoom, the speed knobs, Call, CAM PWR.
  - Note whether moves repeat while the joystick is held.
- *(Deferred with Follow PVW)* AV-JOY-PRO tally port: open-circuit voltage and short-circuit current on PGM IN 1 and PVW IN 1 to GND.

### Phase 1: bench node, pan/tilt

ESP32 receives VISCA over IP and drives one MP-101.

### Phase 2: LANC zoom

Variable-speed zoom from the joystick twist and seesaw.

### Phase 3: harden

PCB/enclosure, PoE, connectors, web config, safety stop, M5StickS3 status display. Build all three nodes.

### Phase 4: tally

M5StickS3 tally colors from M/E 1 program/preview, with each node connecting to the ATEM directly. The desk box and Follow PVW can come later.

## 10. Open items

The earlier open questions are answered in §1.1. What remains is settled by measurement or by a small choice:

1. **MP-101 electricals:** pinout, direction-line polarity, number of speed wires, slowest-speed voltage (Phase 0).
2. **XF400 LANC codes:** which zoom codes the XF400 accepts; capture the existing zoom remote (Phase 0).
3. **AV-JOY-PRO traffic:** VISCA-IP vs VISCA-SONY framing, polled inquiries, whether moves repeat while held (Phase 0).
4. **ATEM client headroom:** how many network clients already connect, and is there room for three more?
5. **Tally during a mix:** red at transition start or at completion.
6. **Network addressing:** static IPs (or DHCP reservations) for the three nodes on the controller's subnet.
7. **M5StickS3:** whether it can be powered through its Grove port, and library support for this new model (§7.4). Optional if the StamPLC's own LCD is enough (§7.5).
8. **Node packaging:** StamPLC + PoE module (leading), Waveshare, or semi-DIY (§7.5). Depends on the MP-101 direction-line current vs. mechanical relays. Also asked bazcontrollers (2026-11-26) what they currently offer; awaiting a reply.
9. **XF400 network zoom (decision 8):** Browser Remote works over the wired port and the camera's own AP. Still unknown: continuous vs stepped zoom, the stop request, behavior on link loss, and whether the single speed is slow enough. If wired, choose a PoE pass-through switch for each camera (§5.7).
10. **LANC front end:** confirm a BSS138 level-shifter breakout works as the LANC interface on the bench (§5.4).

## Sources

- **AVKANS:** *AV-JOY-PRO User Manual* rev. 241022 (PDF supplied by the project owner); [Newegg listing](https://www.newegg.com/p/0Z2-05XY-00024); [AVKANS Pro product page](https://avkans.com/products/avkans-proptzcamerajoystickcontroller); [OBS forum, AVKANS UDP 1259 report](https://obsproject.com/forum/threads/ptz-control.168808/) (superseded by the manual's 52381 default)
- **Canon XF400:** [Canon Europe spec sheet](https://canon-europe.com/video-cameras/xf-405-and-xf-400/specifications); [XF400/XF405 instruction manual (firmware 1.0.5.0)](https://gdlp01.c-wss.com/gds/1/0300028421/06/xf400-405-im6-p-en.pdf); [XF400 manual p.62 (ManualOwl)](https://www.manualowl.com/m/Canon/XF400/Manual/617769?page=62); [Manfrotto camcorder compatibility chart](https://www.manfrotto.com/media/downloadable/manual/Compatibility-Chart_Manfrotto-Camcorder.pdf); [Datavideo PTR-10 MKII compatibility chart](https://shop.ccisolutions.com/StoreFront/jsp/pdf/DAV-PTR10MKII_compatibilityChart.pdf); [Bitfocus companion-module-canon-xf](https://github.com/bitfocus/companion-module-canon-xf); [Julian Schroden, Canon Browser Remote API part II](https://julianschroden.com/post/2023-01-22-initializing-the-connection-and-polling-for-updates-canon-browser-remote-api-part-ii/); [bakedpanda/canon-browser-remote-dashboard](https://github.com/bakedpanda/canon-browser-remote-dashboard); [B&H Revo VRS-LANC listing](https://www.bhphotovideo.com/c/product/981223-REG/revo_vrs_lanc_video_remote_for_sony.html/reviews); [Canon community, XF605 2.5 mm LANC](https://community.usa.canon.com/t5/Professional-Video/LANC-port-on-XF605-camcorder/td-p/430578)
- **LANC:** [boehmel.de LANC reference](https://boehmel.de/lanc.htm); [Julusian/arduino-lanc](https://github.com/Julusian/arduino-lanc); [nibble-arts/lanc](https://github.com/nibble-arts/lanc); [sensslen/LibLanc](https://github.com/sensslen/LibLanc); [jitenshap/cmf06-lanc-zoom-servo (RP2040 PIO)](https://github.com/jitenshap/cmf06-lanc-zoom-servo); [fred-dev/arduino_lanC (Sony LANC notes)](https://github.com/fred-dev/arduino_lanC); [controlyourcamera: XF300 REMOTE +5 V](https://controlyourcamera.blogspot.com/2011/02/arduino-controlled-video-recording-over.html); [DVinfo XF305 LANC problems](https://www.dvinfo.net/forum/canon-xf-series-4k-hd-camcorders/489729-problems-lanc-control-xf305.html); [Skaarhoj ETH-LANC Link V2 datasheet](https://pid.skaarhoj.com/ext/SKAARHOJ_datasheet-ETH-LANC-LINK-V2.pdf); [ESP-IDF flash concurrency](https://docs.espressif.com/projects/esp-idf/en/stable/esp32/api-reference/peripherals/spi_flash/spi_flash_concurrency.html); [L-Rosen Serial to LANC](https://projecthub.arduino.cc/L-Rosen/serial-to-lanc-control-l-9b5d02); [EasyEDA LANC remote](https://easyeda.com/asokolsky/LANC_Remote-16b32bb3b177447e8e83a37397195c66); [DVinfo HC-X20 LANC findings](https://www.dvinfo.net/conf/showthread.php?p=1971948)
- **Bescor MP-101:** [frozentime.se](https://frozentime.se/cam_trig/bescor_remote.html); [Brainy-Bits](https://www.brainy-bits.com/post/wireless-arduino-controlled-ptz-camera-system); [protechy tutorial](https://protechy.com/bescor-mp-101-and-arduino-tutorial/); [protechy V2](http://protechy.com/bescor-mp101-arduino-v2/); [protechy part 2](http://protechy.com/bescor-mp-101-hack-part-2/); [Arduino forum 2021](https://forum.arduino.cc/t/camcorder-ptz-controller-using-nano-project-stalled-out/939129); [electronics-lab forum thread](https://www.electronics-lab.com/forums/threads/bescor-mp-101-camera-pan-tilt-head-with-arduino-question.269023/) (search excerpt only); [mson0129/VISCA_converter](https://github.com/mson0129/VISCA_converter)
- **ATEM / tally:** [ATEM Constellation tech specs](https://www.blackmagicdesign.com/products/atemconstellation/techspecs/W-ABP-09); [ATEM tech specs index](https://www.blackmagicdesign.com/products/atem/techspecs); [GPI and Tally Interface](https://www.blackmagicdesign.com/products/gpiandtallyinterface); [AronHetLam ATEM tally](https://github.com/AronHetLam/ATEM_tally_light_with_ESP8266); [Kardinia-Church ATEM tally](https://github.com/Kardinia-Church/Blackmagic-ATEM-Tally); [Tally Arbiter listener docs](https://josephdadams.github.io/TallyArbiter/docs/usage/sections/listener-clients); [Tally Arbiter ESP32 listener](https://github.com/JamieK0/Tally-Arbiter-ESP32-Listener)
- **VISCA over IP prior art:** [DanTappan/Visca2Pelco](https://awesome.ecosyste.ms/projects/github.com%2Fdantappan%2Fvisca2pelco); [Jon Skeet, Variations in the VISCA protocol](https://codeblog.jonskeet.uk/2023/11/25/variations-in-the-visca-protocol/)
- **Off-the-shelf:** [Datavideo PTR-10 MARK II (Full Compass)](https://fullcompass.com/prod/600607-datavideo-ptr-10mark-ii-robotic-pan-tilt-head); [bazcontrollers PTZ (IF) Interface and ATEM2PTZ](https://bazcontrollers.com/)
- **Node hardware:** [M5Stack StamPLC](https://docs.m5stack.com/en/core/StamPLC); [StamPLC PoE](https://docs.m5stack.com/en/stamplc/StamPLC_PoE); [Waveshare ESP32-S3-ETH-8DI-8RO](https://www.waveshare.com/wiki/ESP32-S3-ETH-8DI-8RO); [Waveshare ESP32-S3-POE-ETH-8DI-8DO](https://www.waveshare.com/wiki/ESP32-S3-POE-ETH-8DI-8DO); [Olimex ESP32-POE-ISO](https://www.olimex.com/Products/IoT/ESP32/ESP32-POE-ISO/open-source-hardware); [Olimex ESP32-POE2](https://www.olimex.com/Products/IoT/ESP32/ESP32-POE2/open-source-hardware); [LILYGO T-ETH-Elite](https://lilygo.cc/en-bg/products/t-eth-elite-1); [M5Stack PoESP32](https://docs.m5stack.com/en/unit/poesp32); [M5Stack Atomic PoE Base](https://docs.m5stack.com/en/atom/Atomic_PoE_Base); [KinCony E16P](https://www.kincony.com/16ch-esp32-poe-ethernet-relay-module-kincony-e16p.html); [NORVI ENET (CNX)](https://www.cnx-software.com/2021/03/15/norvi-enet-din-rail-esp32-industrial-controller-adds-ethernet-port/); [jjkd/esp32-and-mp-101-for-ptz](https://gitlab.com/jjkd/esp32-and-mp-101-for-ptz)
