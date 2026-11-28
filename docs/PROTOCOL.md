# Vitamix Ascent / Venturist BLE Protocol Specification

This document describes the Bluetooth Low Energy (BLE) GATT interface, proprietary Modbus-style bridge framing, and internal register maps used by Bluetooth-enabled **Vitamix Ascent** and **Venturist** blenders.

---

## 1. BLE GATT Service & Characteristics

* **Advertised Device Name Prefix:** `Vitamix_1.4` (varies by firmware revision)
* **Primary Service UUID:** `53480001-a05f-422f-9464-57600282796a`
* **Write Characteristic (Client → Blender):** `53480002-a05f-422f-9464-57600282796a`
* **Notify Characteristic (Blender → Client):** `53480003-a05f-422f-9464-57600282796a`
* **Max Payload Size:** 20 bytes per BLE write packet (supports up to 7 × 16-bit words per packet).

### Flow Control & Transport Rules
* Subscribe to notifications on `53480003-...` before issuing any read or write commands.
* **Single-flight queue:** Only **one** request packet may be in flight at a time. Wait for the corresponding notification response before transmitting the next packet; sending back-to-back writes without waiting for ACKs causes the internal serial bridge to drop packets.

---

## 2. Wire Framing (Proprietary Bridge Wrapper)

Vitamix does **not** use standard Modbus RTU or Modbus TCP on the BLE link. Instead, it wraps an internal Modbus-addressed register map inside a custom 5-byte bridge header with **mixed endianness**:

* **Register addresses** are encoded **big-endian** (`reg_hi`, `reg_lo`).
* **16-bit data words** are encoded **little-endian** (`val_lo`, `val_hi`).
* No CRC-16 trailer is appended (BLE link-layer CRC is used instead).

### Request Packet Layout (`53480002-...`)

| Byte Offset | Field | Size | Encoding / Values | Description |
| :--- | :--- | :--- | :--- | :--- |
| `0` | **Opcode** | 1 byte | `0x01` = Write, `0x02` = Read | Bridge operation |
| `1` | **Slave ID** | 1 byte | `0x02`, `0x03`, `0x04`, or `0x67` | Internal bus target address |
| `2..3` | **Register** | 2 bytes | **Big-Endian** (`reg >> 8`, `reg & 0xFF`) | Starting 16-bit register address |
| `4` | **Word Count** | 1 byte | `1` to `7` | Number of 16-bit registers to read or write |
| `5..5+2N-1` | **Payload** | 2N bytes | **Little-Endian** (`val & 0xFF`, `val >> 8`) | Register values (Write requests only) |

### Response Packet Layout (`53480003-...`)

* **Write Response:** `00` (1 byte; `0x00` indicates success).
* **Read Response:** `02 00 <w0_lo> <w0_hi> [<w1_lo> <w1_hi> ...]` (2-byte `02 00` status header followed by `N` little-endian 16-bit words).

---

## 3. Panel Architecture & Detection Sequence

Vitamix blenders use one of three front-panel/bus variants (`PanelType 1`, `2`, or `3`). Upon connecting and enabling notifications, clients detect the hardware variant as follows:

1. **Probe C-Panel (`PanelType 1`):** Send `Read(Slave=0x02, Reg=0x081a, Count=1)`.
   * **ACK received:** Device is a **C-Panel (`PanelType 1`)**.
   * **Timeout (~300–500 ms):** Device belongs to the **B-Panel family (`Slave 0x67`)**.
2. **Distinguish B-Panel (`PanelType 2`) vs. Old B-Panel (`PanelType 3`):**
   * Write unlock key: `Write(Slave=0x67, Reg=0x34fc, Words=[0x0009])`.
   * Read firmware info: `Read(Slave=0x67, Reg=0x34fc, Count=2)`.
   * Read NFC container ID: `Read(Slave=0x67, Reg=0x3482, Count=1)`.
   * If `0x3482 == 0x0000` (legacy firmware without NFC container reporting), treat as **`PanelType 3`**; otherwise **`PanelType 2`**.

---

## 4. Register Maps by Panel Type

### A. PanelType 2 — B-Panel (e.g., Ascent A2500, A2300)

* **Architecture:** All BLE traffic routes through a single front-panel bridge (`Slave 0x67`), which enforces interlocks, reads the NFC reader and rotary encoder, runs the 4-step timer, and drives the motor controller.
* **Write Constraint:** Multi-register writes (`count > 1`) are not supported on `0x67`; write 1 word per packet (`count = 1`).
* **Physical Dial Interlock:**
  * At **Standby (`12 o'clock`)**, a staged program (`0x0200 = 3`) is suppressed and the 7-segment display remains `0:00`.
  * Turning the rotary dial clockwise into the **Variable Speed (`1–10`)** encoder zone activates the staged program and displays its total countdown time.
  * Pressing the momentary **Start/Stop** toggle runs the curve; when finished, the panel automatically clears `0x0200` back to `0`.

| Slave | Register | R/W | Words | Description & Values |
| :--- | :--- | :--- | :--- | :--- |
| `0x67` | `0x0100` | R | 1 | Motor/fault status (`0` = idle/OK) |
| `0x67` | `0x0200` | R/W | 1 | Recipe state (`3` = program staged/ready, `0` = none/canceled/completed) |
| `0x67` | `0x0201` | W | 1 | Program total duration — **minutes** (`Math.floor(totalSec / 60)`) |
| `0x67` | `0x0202` | W | 1 | Program total duration — **seconds** (`totalSec % 60`) |
| `0x67` | `0x0203..0x0205` | W | 3 | Step 1: `[RPM, duration_sec, ramp]` |
| `0x67` | `0x0206..0x0208` | W | 3 | Step 2: `[RPM, duration_sec, ramp]` |
| `0x67` | `0x0209..0x020b` | W | 3 | Step 3: `[RPM, duration_sec, ramp]` |
| `0x67` | `0x020c..0x020e` | W | 3 | Step 4: `[RPM, duration_sec, ramp]` |
| `0x67` | `0x347f` | R | 1 | Power-on standby lockout (`1` = cold Standby at connect, clears to `0` once dial turns) |
| `0x67` | `0x3480` | R | 2 | Word 0: Container seated (`1` = present, `0` = absent); Word 1: Container slot (`1..4`) |
| `0x67` | `0x3482` | R | 1 | Raw 16-bit NFC container hardware ID (e.g., `0x031D` = 64 oz Low-Profile) |
| `0x67` | `0x3483` | W | 1 | Allowed container bitmask (`1 << (slot - 1)`, e.g., `0x0001` for slot 1) |
| `0x67` | `0x34fc` | R/W | 1 / 2 | Remote session unlock (`0x0009` written on init; reads `[0x0009, fw_version]`) |

---

### B. PanelType 1 — C-Panel (Touchscreen Models: e.g., Ascent A3500, Venturist V1200)

* **Architecture:** Exposes three separate internal slaves over BLE: Motor Controller (`0x02`), NFC Reader (`0x03`), and Touchscreen UI (`0x04`). Supports multi-word block writes (`count` up to `7`).
* **Operational Behavior:** No mechanical dial interlock exists. Writing a program immediately updates the touchscreen recipe view (`0x04`) and arms the motor controller (`0x02`).

| Slave | Register | R/W | Words | Description & Values |
| :--- | :--- | :--- | :--- | :--- |
| `0x02` | `0x0001` | R | 2 | Motor controller ID |
| `0x02` | `0x0818` | R | 3 | Motor controller status block (`0x081a` probed during panel detection) |
| `0x02` | `0x3201` | W | 1 | Motor remote program enable (`1` = armed/ready, `0` = canceled/cleared) |
| `0x02` | `0x3202` | W | 7 | Curve block 1: `[rpm0, sec0, ramp0, rpm1, sec1, ramp1, rpm2]` |
| `0x02` | `0x3209` | W | 7 | Curve block 2: `[sec2, ramp2, rpm3, sec3, ramp3, 100, 0]` |
| `0x02` | `0x3220` | R | 4 | Live motor telemetry |
| `0x03` | `0x0001` | R | 2 | NFC module ID |
| `0x03` | `0x3640` | R | 1 | Raw 16-bit NFC container hardware ID |
| `0x04` | `0x0001` | R | 2 | Touchscreen UI controller ID |
| `0x04` | `0x0100` | R | 5 | UI & handshake state (`4` = program loaded/ready, `5` = active/running) |
| `0x04` | `0x020c` | W | 7 | Recipe header: `[minutes, seconds, containerMask, 0, 0, 0, 0]` |
| `0x04` | `0x347f` | R | 1 | Start/Stop state |
| `0x04` | `0x34fc` | R/W | 1 / 2 | Remote session unlock (`0x0009` written on init; reads `[0x0009, fw_version]`) |

---

### C. PanelType 3 — Old B-Panel (Legacy Firmware Variant)

* **Architecture:** Uses `Slave 0x67` with single-word writes, but encodes speed as percentage (`0..100%`), omits `[minutes, seconds]`, pads unused steps with `[100, 0, 1]`, and byte-swaps every 16-bit word to big-endian.

| Slave | Register | R/W | Words | Description & Values |
| :--- | :--- | :--- | :--- | :--- |
| `0x67` | `0x3406..0x3411` | W | 12 | 4 steps × 3 big-endian words: `[pct_speed, duration_sec, ramp]` |
| `0x67` | `0x3405` | W | 1 | Allowed container bitmask (big-endian word) |
| `0x67` | `0x3404` | W | 1 | Remote program enable (`1` = enable, `0` = disable) |
| `0x67` | `0x0200` | W | 1 | Commit / cancel (`3` = commit staged program, `0` = cancel) |

---

## 5. Program Encoding & Speed Mapping

### Dial-to-RPM Lookup Table
Dial settings `0..10` map via linear interpolation across the following motor RPM curve:

| Dial Setting | `0` | `1` | `2` | `3` | `4` | `5` | `6` | `7` | `8` | `9` | `10` |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Motor RPM** | `0` | `1400` | `2700` | `4000` | `5400` | `6800` | `8200` | `11000` | `14500` | `18500` | `22500` |

### Step Packing & Padding Rules
1. **Header (`PanelType 1` & `2` only):** Prepend `[Math.floor(totalSec / 60), totalSec % 60]`.
2. **60-Second Step Splitting:** Hardware steps cap individual step durations at `60` seconds. Any step longer than `60` seconds is split into consecutive `60`-second chunks (up to 4 total hardware steps).
3. **4-Step Padding:** Unused step slots up to 4 total steps are padded with:
   * `PanelType 1` & `2`: `[2000, 0, 1]`
   * `PanelType 3`: `[100, 0, 1]`
4. **Known NFC Container Hardware IDs (`0x3482` / `0x3640`):**
   * `0x031D` — 64 oz Low-Profile Container (Slot `1`, Mask `0x0001`)
   * `0x031E` — 48 oz Container (Slot `2`, Mask `0x0002`)
   * `0x031F` — 20 oz Blending Cup (Slot `3`, Mask `0x0004`)
   * `0x0320` — 8 oz Blending Bowl (Slot `4`, Mask `0x0008`)
