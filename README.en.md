# 24C32 EEPROM on RL78/G23: follow one write all the way down to SDA

[简体中文](README.md) · [Application](src/RL78G23_100GLG_IICA0_Original_EEPROM_24C32_WR_Demo.c) · [Generated driver](src/smc_gen/Config_IICA0/Config_IICA0.c)

Imagine you have only two scope probes and want to know whether byte `0x20` really made it into EEPROM location `0x0008`. This small e² studio project makes a useful first experiment: ten consecutive bytes are written, the address pointer is set back to the beginning, and the ten bytes are read and compared. It uses the **dedicated IICA0 peripheral** rather than manually toggling GPIO. The interesting part is what happens between the API returning and the wire transaction ending.

> The repository's description says “V1.0 function success.” The checked-in source, configuration and historical build artifacts were inspected for this guide; no new board run or logic-analyzer capture is claimed. Use a disposable test EEPROM: the demo overwrites locations 0x0008–0x0011.

## 1. Two wires, three different addresses

![Conceptual wiring between IICA0 and the EEPROM](docs/iica0-wiring.svg)

The configured target is R7F100GLGxFB on a user_board. Connect the selected physical pins, not just an arbitrary I²C header:

| RL78/G23 | EEPROM | Notes |
|---|---|---|
| SCLA0, physical pin 17 | SCL | Pull up to a mutually compatible I/O rail |
| SDAA0, physical pin 18 | SDA | Bidirectional open-drain bus; pull up separately |
| VSS | GND | Common reference |
| Compatible supply/decoupling | VCC | Check both data sheets; board rail and resistor values are not recorded |
| — | A2, A1, A0, WP | Verify address straps and disable write protection for this experiment |

A typical 24C32 stores 32 Kbit = 4096 bytes. A standard 24C32 addressing scheme with A2:A0 = 111 produces seven-bit address 0x57; verify it for your actual part. The bus is high when idle because both devices release the lines and pull-ups raise them. START is a high-to-low transition of SDA while SCL is high; STOP is the opposite. Data normally changes during SCL low. On a ninth clock, the receiver either pulls SDA low (ACK) or leaves it released (NACK).

The two device-address bytes are not two EEPROMs: `0x57 << 1 = 0xAE` (write) and `0xAE | 1 = 0xAF` (read). An analyzer configured for seven-bit addresses displays 0x57. The following `00 08` is a different kind of address: the location inside the EEPROM. And `SVA0 = 0x10` is the controller's own address register, not the target address.

## 2. The transaction you should see

![Source-derived frame map and idealized address-byte timing](docs/iica0-transaction.svg)

Each colored block is one byte followed by its ninth clock. Write: the controller sends AE, 00, 08 and 20…29. The EEPROM is expected to ACK. A STOP requests the end of the write transaction; the EEPROM can then be internally busy. Pointer setup sends AE, 00, 08 and STOP. The following read begins a new transaction with AF: the EEPROM sends ten data bytes; the MCU generates nine ACKs and a final NACK. This is **not** a combined transaction with repeated START, because the driver's completion callbacks request STOP. Verify that your exact EEPROM permits this separate pointer-set/read sequence in its data sheet.

At a nominal 100 kHz, a byte plus its acknowledge consumes 90 µs. These are ideal clock-only budgets, not bench measurements:

| Phase | Bytes on wire including device address | SCL pulses | Ideal clock time |
|---|---:|---:|---:|
| Write 10 bytes | 13 | 117 | 1.17 ms |
| Pointer setup | 3 | 27 | 0.27 ms |
| Read 10 bytes | 11 | 99 | 0.99 ms |

The main function delays 5 ms after successfully starting the write, not 5 ms after observing STOP. A simple estimate with no extra overhead leaves 5 − 1.17 ≈ 3.83 ms after the write clocks; the actual interval also depends on START/STOP, ISR timing, any stretching and the BSP delay. Do not assume this satisfies a device with a 5 ms maximum internal write cycle. In particular, a second address NACK could mean a still-busy EEPROM, rather than damaged hardware. Use completion + ACK polling (per the actual device data sheet) in a robust implementation.

## 3. Reproducing the project without guessing the settings

| Setting | Checked-in value |
|---|---|
| Development environment | e² studio CDT + Smart Configurator; exact IDE release not recorded |
| Target / board | R7F100GLGxFB / user_board |
| Compiler | CC-RL v1.12.01, HardwareDebug project configuration; .scfg toolchain configuration release |
| IICA component | Code Generator 1.5.0, FULL_API, master on channel 0 |
| System clock | HOCO/fCLK = 32 MHz |
| IICA count clock | fCLK/2 = 16 MHz, 62.5 ns/count |
| SCL configuration | Standard mode, target 100000 Hz; IICWL0=0x4C, IICWH0=0x55 (76 and 85) |
| Interrupt | INTIICA0 level 3 with TX-end, RX-end and error callbacks enabled |

The source uses `PMCE6`, `CCDE`, `P6` and `PM6` to route/configure pins and `IICA0EN` / `IICE0` to enable the module. [See the actual Create function](https://github.com/TigerSillion/RL78G23_100GLG_IICA0_Original_EEPROM_24C32_WR_Demo/blob/8e15ba3069057a7d4efd188d72be21e1c3e6a9c7/src/smc_gen/Config_IICA0/Config_IICA0.c#L59-L89), [pin assignments](https://github.com/TigerSillion/RL78G23_100GLG_IICA0_Original_EEPROM_24C32_WR_Demo/blob/8e15ba3069057a7d4efd188d72be21e1c3e6a9c7/RL78G23_100GLG_IICA0_Original_EEPROM_24C32_WR_Demo.scfg#L231-L235), [peripheral settings](https://github.com/TigerSillion/RL78G23_100GLG_IICA0_Original_EEPROM_24C32_WR_Demo/blob/8e15ba3069057a7d4efd188d72be21e1c3e6a9c7/RL78G23_100GLG_IICA0_Original_EEPROM_24C32_WR_Demo.scfg#L269-L325), [header constants](src/smc_gen/Config_IICA0/Config_IICA0.h) and [.cproject](.cproject). At 16 MHz the count interval is 62.5 ns, but the actual SCL high and low times require the hardware's counter rules and input/output timing; do not simply add the two register values and call that a measurement.

1. Install compatible e² studio, CC-RL and Smart Configurator. Import the repository with **Existing Projects into Workspace**, keep HardwareDebug active, verify the selected MCU.
2. Build the existing source first; record console output and compiler version. Save a copy before regenerating the configuration, as generated/user driver changes may otherwise be lost.
3. Check the EEPROM is expendable, wiring and power levels are correct, and both bus lines are high at idle. Use a supported debugger, e.g. E2 Lite (the original probe isn't documented), then download.
4. Connect two probes referenced to circuit ground. Let the transfer run without interrupt breakpoints for the first capture, then inspect variables after the comparison or in the final infinite loop. Breakpoints in an ISR can disturb timing.

## 4. From C to the pins: why does the API return before the EEPROM is finished?

[Application lines 45–77](https://github.com/TigerSillion/RL78G23_100GLG_IICA0_Original_EEPROM_24C32_WR_Demo/blob/8e15ba3069057a7d4efd188d72be21e1c3e6a9c7/src/RL78G23_100GLG_IICA0_Original_EEPROM_24C32_WR_Demo.c#L45-L77) prepare the actual bytes and start two of the phases. The final compare is [lines 81–115](https://github.com/TigerSillion/RL78G23_100GLG_IICA0_Original_EEPROM_24C32_WR_Demo/blob/8e15ba3069057a7d4efd188d72be21e1c3e6a9c7/src/RL78G23_100GLG_IICA0_Original_EEPROM_24C32_WR_Demo.c#L81-L115). In shortened form, following the successful-start path:

```c
write_data[0] = 0x00; write_data[1] = 0x08;
// write_data[2..11] = 0x20..0x29
status = R_Config_IICA0_Master_Send(sladr8, write_data, 12, 100);
// successful start: R_BSP_SoftwareDelay(5, BSP_DELAY_MILLISECS)
// addr_buf = {0x00, 0x08}; then:
status = R_Config_IICA0_Master_Send(sladr8, addr_buf, 2, 100);
// 1 ms delay, successful start leads to:
status = R_Config_IICA0_Master_Receive(sladr8, g_Rx_buff, 10, 100);
```

Boot initializes the peripheral via [R_Systeminit](https://github.com/TigerSillion/RL78G23_100GLG_IICA0_Original_EEPROM_24C32_WR_Demo/blob/8e15ba3069057a7d4efd188d72be21e1c3e6a9c7/src/smc_gen/general/r_cg_systeminit.c#L53-L60); main enables interrupts with `EI()`. In [Master_Send](https://github.com/TigerSillion/RL78G23_100GLG_IICA0_Original_EEPROM_24C32_WR_Demo/blob/8e15ba3069057a7d4efd188d72be21e1c3e6a9c7/src/smc_gen/Config_IICA0/Config_IICA0.c#L128-L166) and [Master_Receive](https://github.com/TigerSillion/RL78G23_100GLG_IICA0_Original_EEPROM_24C32_WR_Demo/blob/8e15ba3069057a7d4efd188d72be21e1c3e6a9c7/src/smc_gen/Config_IICA0/Config_IICA0.c#L183-L223), the driver masks INTIICA0, checks `IICBSY0 == 1 && MSTS0 == 0`, then either returns MD_ERROR1 (busy while not master) or requests START via STT0, unmasks the interrupt and polls STD0 (START detection). Failure to detect START within the countdown yields MD_ERROR2. **100 is a loop-counter argument, not 100 ms**. Timing depends on compiled instructions, CPU frequency and interruptions; compiler assembly or an instrumented elapsed time is needed to quantify it. STD0 is the hardware START-detection flag, not an interrupt itself.

After START is detected, the driver initializes pointers and counters and writes the address byte to IICA0 (clear bit 0 for Send, set bit 0 for Receive). MD_OK now returns. Nothing in that path waits for EEPROM ACK or all data bytes. This is where `INTIICA0` takes over.

| Event in a successful write | ISR / driver behavior | What to observe |
|---|---|---|
| Address transmitted | master status from IICS0, ACKD0=1 sets address-complete flag | AE is followed by SDA low on ninth clock |
| First payload and later bytes | TRC0=1; write *gp_iica0_tx_address to IICA0; pointer++; tx_cnt-- | 00, 08, 20…29 in order |
| Last byte has been loaded | tx_cnt reaches zero before transmission itself ends | Zero count is not a STOP observation |
| Next appropriate interrupt | send-end callback requests SPT0=1 | SDA transitions low→high while SCL high |

The [ISR and master handler](https://github.com/TigerSillion/RL78G23_100GLG_IICA0_Original_EEPROM_24C32_WR_Demo/blob/8e15ba3069057a7d4efd188d72be21e1c3e6a9c7/src/smc_gen/Config_IICA0/Config_IICA0_user.c#L109-L220) also implement receive-side timing: after address ACK in receive mode (TRC0=0), `ACKE0=1`, `WTIM0=0`, `WREL0=1` allow data reception with an eight-clock wait event. Each byte is copied from IICA0 into `g_Rx_buff` through the receive pointer. At count 10 it sets `ACKE0=0`, `WTIM0=1` and releases the wait; the ninth clock is expected to carry NACK. The next receive-end callback requests STOP. [Both STOP callbacks](https://github.com/TigerSillion/RL78G23_100GLG_IICA0_Original_EEPROM_24C32_WR_Demo/blob/8e15ba3069057a7d4efd188d72be21e1c3e6a9c7/src/smc_gen/Config_IICA0/Config_IICA0_user.c#L72-L102) contain `SPT0 = 1U`; the error callback is empty.

## 5. What to look for in the debugger

| Item after the expected transfer | Expected, not measured here |
|---|---|
| write_data[0..1] | 00 08 |
| write_data[2..11] | 20 21 22 23 24 25 26 27 28 29 |
| g_Rx_buff[0..9] | 20 21 22 23 24 25 26 27 28 29 |
| g_iica0_rx_cnt / g_iica0_tx_cnt | 10 / 0, respectively, on successful normal sequence |
| compare_ok / success | 1 / 0x88 |
| SDA / SCL | idle high after STOP; read data ACKs, final NACK |

The source initializes `compare_ok = 1` only on entering the comparison, clears it at the first mismatch, and sets `success = 0x88` if all ten match. It otherwise falls into the same final infinite delay loop; there is no external LED/UART indication. A first successful comparison using a fixed pattern does not establish a fresh write: old EEPROM contents could coincidentally match. Repeat on a known blank/different disposable data area, or use two distinct patterns in a test variant and verify both captures. Record actual firmware and EEPROM part, supply/pull-ups, cold/warm start and both traces to close the test.

## 6. The shortest troubleshooting path

| Symptom | First evidence to collect / why |
|---|---|
| Both lines are high but MD_ERROR1 occurs | Read IICBSY0 and MSTS0; compare software bus state with wire |
| SDA/SCL stuck low | Check supply, straps, pull-ups, shorts and any device holding bus low; never force a push-pull high |
| MD_ERROR2 | Check STT0/STD0 and whether an actual START appears; no START versus a late flag are different problems |
| AE is present but NACK | Compare seven-bit decoder setting 0x57 and physical address pins; if this is immediately after a write, check internal busy time |
| ACK then wrong read address/data | Confirm 00 08 on SDA, byte position/STOP sequence, and whether target permits this pointer-setting method |
| Last transmit byte is NACKed | Inspect the branch: NACK produces error only if tx_cnt is nonzero; at zero the current implementation can call send-end instead |
| Status reports success but data invalid | Observe the ISR and completion flags, not a stale local status; current error callback does not propagate its flag |

This program is deliberately small. The second call is issued even if the first fails to start; the one-millisecond and five-millisecond delays substitute for completion synchronization; status is not refreshed before the comparison. The error callback does not update the application or itself request STOP. Before using it in production, adopt separate completed/error states, real-time deadlines, ACK polling, page-boundary splitting (verify page size of the exact EEPROM), buffer ownership through completion, protected data ranges and bounded bus recovery/retries. The current 0x0008–0x0011 test fits a conventional 32-byte page; do not generalize this to arbitrary part/page/address combinations.

## 7. Where the files came from

- [Main application](src/RL78G23_100GLG_IICA0_Original_EEPROM_24C32_WR_Demo.c) is the one-shot experiment. [Config_IICA0.c](src/smc_gen/Config_IICA0/Config_IICA0.c) is initialization/entry; [Config_IICA0_user.c](src/smc_gen/Config_IICA0/Config_IICA0_user.c) is ISR and callbacks. [General helper](src/smc_gen/general/r_cg_iica_common.c) provides peripheral clock/reset APIs, not another EEPROM transaction engine.
- [Smart Configurator](RL78G23_100GLG_IICA0_Original_EEPROM_24C32_WR_Demo.scfg) is the source of the selected pin/clock/config; [HardwareDebug](HardwareDebug/) contains previously committed object/dependency/linker outputs, `.abs` and map. Its existence is not evidence of a newly successful build. Commit [2396bcc](https://github.com/TigerSillion/RL78G23_100GLG_IICA0_Original_EEPROM_24C32_WR_Demo/commit/2396bcccdf91524b0026228b118869c9eddcaad4) added build artifacts; [3749f0d](https://github.com/TigerSillion/RL78G23_100GLG_IICA0_Original_EEPROM_24C32_WR_Demo/commit/3749f0d68f70dae54d16f64e6654b71058e43d4d) enabled stack usage output and updated the debug configurations/comment. [trash](trash/) contains generated snapshots; the archived IICA0 C and user C files have identical blob hashes to active files. It is not the active entry.
- No PCB schematic, board BOM, original capture, measured timing or GUI is included. Both figures are conceptual/source-derived, not target measurements.
- For electrical/register timing details consult the [RL78/G23 product page](https://www.renesas.com/en/products/rl78-g23) hardware manual and your exact EEPROM data sheet. The existing Renesas copyright and software use restrictions remain unchanged; the README grants no new software license. Source review baseline: `8e15ba3069057a7d4efd188d72be21e1c3e6a9c7`. This revision changes only documentation and an original explanatory figure.
