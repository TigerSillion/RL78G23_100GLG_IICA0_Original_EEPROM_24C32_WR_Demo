# RL78/G23 IICA0: 24C32 EEPROM Write, Readback and Verification

[中文文档](README.md) · [IICA0 driver](src/smc_gen/Config_IICA0/Config_IICA0.c) · [Application](src/RL78G23_100GLG_IICA0_Original_EEPROM_24C32_WR_Demo.c)

## 1. Background and scope

A minimal RL78/G23 hardware IICA0 controller example using e² studio and Smart Configurator generated drivers to exercise a 24C32-compatible serial EEPROM. The demonstration covers a write to a specified word address, internal write-cycle delay, address-pointer setup, readback and a byte-by-byte comparison. It is useful for understanding the distinction between a 7-bit device address and an on-wire address byte, asynchronous interrupt-driven transfers and START timeout diagnosis.

The original repository description states “V1.0 function success”. This documentation is based on the committed source and project settings, not a new compile, board run or SCL capture. Expected values below are not measurements. **The example overwrites EEPROM locations 0x0008–0x0011. Use a disposable test part or back up its data first.**

## 2. Hardware connection

![IICA0 conceptual wiring](docs/iica0-wiring.svg)

Conceptual wiring, not the original PCB schematic or a measured waveform.

| Item | Project fact or connection guidance |
|---|---|
| MCU | Smart Configurator: R7F100GLGxFB; project name 100GLG; board type user_board |
| SCL | SCLA0, physical pin 17 in the checked-in pin assignment |
| SDA | SDAA0, physical pin 18 in the checked-in pin assignment |
| EEPROM | 24C32 family, 32 Kbit / 4096 bytes; exact vendor, package and voltage are not recorded |
| Address | Firmware uses write address byte 0xAE, corresponding to 7-bit address 0x57. Confirm address-selection straps against the actual EEPROM datasheet; do not enter 0xAE into a decoder expecting a 7-bit address. |
| Power & pull-ups | Wire compatible supplies and common ground. Provide suitable pull-ups on SCL and SDA to a compatible I/O rail. Confirm existing board pull-ups, voltage compatibility and write-protect state. Actual resistor values and board supply are not documented. |
| Debug | Use a debugger compatible with RL78/G23, e.g. E2 Lite, and its correct connections; actual probe not recorded. |

Before running the test, verify idle SCL and SDA are high. If either is held low, check wiring, target supply and pull-ups with power removed first; do not force the bus high using push-pull GPIO.

## 3. Software configuration

| Item | Verified repository setting |
|---|---|
| IDE / project | e² studio CDT + Smart Configurator; exact IDE release unrecorded |
| Compiler | CC-RL v1.12.01 (.cproject) |
| Build configuration | HardwareDebug; .scfg toolchain configuration marked release |
| Generated peripheral | Config_IICA0, Code Generator 1.5.0, FULL_API |
| CPU / fCLK | HOCO 32 MHz; fCLK = 32 MHz |
| IICA counting clock | fCLK/2 = 16 MHz |
| IICA speed mode | Standard; target 100000 Hz |
| IICWL0 / IICWH0 | 0x4C / 0x55 (76 / 85) |
| Own-address register | SVA0 = 0x10, not the EEPROM destination address |
| INTIICA0 | Level 3; transmit-end, receive-end and error callbacks generated |

See the [Smart Configurator project](RL78G23_100GLG_IICA0_Original_EEPROM_24C32_WR_Demo.scfg), [compiler configuration](.cproject) and [IICA0 macros](src/smc_gen/Config_IICA0/Config_IICA0.h).

The 16 MHz counting clock has a 62.5 ns tick. The ideal period of a 100 kHz SCL is 10 µs. Consult the device hardware manual for the actual register counting rules and internal delays; simply adding IICWL and IICWH is not an oscilloscope measurement. The voltage-domain, bus capacitance and rise time also matter.

## 4. Firmware and transactions

```mermaid
flowchart TD
    A["Initialize / EI()"] --> B["Prepare 00 08 + 20…29"]
    B --> C["Master_Send: 12 bytes"]
    C --> D["Start returned OK: wait 5 ms"]
    D --> E["Master_Send: 00 08"]
    C -->|Start error| E
    E --> F["Wait 1 ms; check return"]
    F -->|OK| G["Master_Receive: 10 bytes"]
    G --> H["Start returned OK: wait 5 ms"]
    H --> I{"Compare all bytes"}
    I -->|Match| J["compare_ok=1; success=0x88"]
    I -->|Mismatch| K["compare_ok=0"]
    F -->|Error| L["while(1)"]
    G -->|Start error| L
    J --> L
    K --> L
```

### Write transaction

```text
S  AE  ACK  00  ACK  08  ACK  20  ACK  ...  29  ACK  P
   write     high      low     10 payload bytes
```

The payload is 0x20–0x29 stored at 0x0008–0x0011. Master_Send is passed 12 bytes: two address bytes and ten payload bytes. Including the device address, 13 bytes require 117 SCL clocks (9 per byte including ACK). At an ideal 100 kHz this is approximately 1.17 ms, excluding START, STOP, software delays and clock stretching. The 5 ms software delay is a demo assumption; the actual write-cycle requirement depends on the EEPROM.

### Address-pointer setup and readback

```text
S AE ACK 00 ACK 08 ACK P   (software delay 1 ms)
S AF ACK 20 ACK 21 ACK ... 28 ACK 29 NACK P
```

This is an expected transaction sketch, not an instrument capture. Each send-end and receive-end callback requests STOP by setting SPT0. Therefore the pointer setup and read are separate transactions in this version, not a repeated START with no intervening STOP. For the last byte, the receive handler disables ACKE0, expecting a controller NACK before STOP. Verify the specific EEPROM's address-pointer behavior after STOP.

## 5. Source map and driver behavior

| Path | Purpose |
|---|---|
| [Application](src/RL78G23_100GLG_IICA0_Original_EEPROM_24C32_WR_Demo.c) | Test payload, three transfers, readback compare |
| [Config_IICA0.c](src/smc_gen/Config_IICA0/Config_IICA0.c) | Initialization, START detection, send/receive entry |
| [Config_IICA0_user.c](src/smc_gen/Config_IICA0/Config_IICA0_user.c) | INTIICA0 ISR, address ACK, transfer counters and STOP |
| [Config_IICA0.h](src/smc_gen/Config_IICA0/Config_IICA0.h) | API declarations and register macros |
| [Project settings](RL78G23_100GLG_IICA0_Original_EEPROM_24C32_WR_Demo.scfg) | Device, pins, clocks and generator component |
| [HardwareDebug](HardwareDebug/) | Existing generated build output, not a new successful build |
| [trash](trash/) | Historical generated-code snapshots, not current sources |

Master_Send / Master_Receive first inspect bus busy and master state, set STT0 to request START, poll STD0 for START detection, then load the address and the buffer state. Subsequent bytes are interrupt-driven. The wait=100 argument is a polling-loop count for START detection, not a delay of 100 ms; elapsed time is compiler, clock and interrupt dependent. MD_OK indicates the start phase did not report an error, not that the full transfer completed.

## 6. Build, flash, and verify

1. Install an e² studio version compatible with this project, RL78 CC-RL v1.12.01 and Smart Configurator. Keep a copy of the original project before upgrading.
2. Import this repository with Existing Projects into Workspace. Check target R7F100GLGxFB and the HardwareDebug build configuration.
3. Build existing sources before regenerating .scfg, to prevent overwriting user modifications. Save actual compiler results, compiler and generator versions.
4. Verify power, connections and use an EEPROM with disposable data. Download using a compatible debugger. Set a breakpoint after data comparison or in while(1). As halting may alter bus timing, capture the bus independently.
5. Inspect the following variables from the Expressions or Memory view, and simultaneously observe SCL/SDA to confirm actual ACK, STOP and timing.

| Observation | Expected value | Interpretation |
|---|---|---|
| write_data[0:1] | 00 08 | 16-bit word address, high first |
| write_data[2:11] | 20 21 22 23 24 25 26 27 28 29 | Test pattern |
| g_Rx_buff[0:9] | Same ten data bytes | Readback match |
| compare_ok | 1 | Comparison executed and matched |
| success | 0x88 | Demo completion marker |
| SCL/SDA | Idle high; target ACK; final read NACK | Confirm using a capture |

## 7. Troubleshooting and limits

| Symptom | First check |
|---|---|
| MD_ERROR1 | IICBSY0/MSTS0 and actual idle levels |
| MD_ERROR2 | STD0 after STT0; actual START on SCL/SDA |
| Address NACK | 7-bit vs 8-bit address, address straps, target supply and busy state |
| Readback shifted | 16-bit word-address order, pointer behavior, actual write completion |
| Intermittent mismatch | Capture unchanged signals; inspect completion timing and actual device write cycle before concluding root cause |

This is not a production EEPROM driver: error callback state is not propagated to the application, fixed delays are not a transfer-completion handshake, and ACK polling, page-boundary splitting, data-range protection, bus recovery and regression tests are absent. A production design should use explicit completion/error events, elapsed-time timeouts, ACK polling per EEPROM specifications, page-aware writes and bounded safe retries. Board BOM, measured logs and a host GUI are not supplied.

## 8. References and license scope

- Consult the corresponding hardware manual at the [Renesas RL78/G23 product page](https://www.renesas.com/en/products/rl78-g23), and the specific EEPROM manufacturer's datasheet.
- Existing Renesas copyright and use restrictions remain unchanged. This README grants no additional license to third-party software.
- Source/configuration review baseline: `3749f0d68f70dae54d16f64e6654b71058e43d4d`. This revision changes documentation and the original conceptual illustration only.
