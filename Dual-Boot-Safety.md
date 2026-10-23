# Dual-Boot Architecture and Safety Mechanisms

## 1. Overview in Plain English

One of the greatest fears when porting an operating system to a smartphone is "bricking" the device — leaving it in an unbootable state where user data is lost or the bootloader locks up.

HelioDarwin uses a non-destructive dual-boot setup: the test build is written only to slot A, so Android on slot B — its apps, data and system partitions — is left untouched. This keeps risk low, but bare-metal bring-up is never truly zero-risk; treat it as experimental.

---

## 2. The 1-Try Watchdog Mechanism

Modern Android devices use **A/B seamless updates**. The flash storage has two sets of boot partitions:
* **Slot A**: `boot_a`, `vendor_boot_a`
* **Slot B**: `boot_b`, `vendor_boot_b`

Android normally boots and runs on **Slot B**. When we test a new HelioDarwin kernel:
1. `boot-xnu.ps1` writes our new shim image **only to `boot_a`**.
2. It modifies the hardware Boot Control Block (`bctl`) partition, setting Slot A with **exactly 1 try** (`tries = 1, successful = 0`):
   ```text
   [{'slot': 'A', 'priority': 15, 'tries': 1, 'successful': 0},
    {'slot': 'B', 'priority': 14, 'tries': 1, 'successful': 1}]
   ```
3. The phone reboots into Slot A and starts HelioDarwin.
4. If the kernel encounters any issue or finishes its session, the hardware bootloader automatically decrements `tries` to 0, marks Slot A unbootable, and **instantly falls back to Android on Slot B**!

Because slot A gets only one try, a bad build falls back to Android on the next reboot instead of bootlooping. The mechanism is designed to avoid soft-bricking — it is not an absolute guarantee.

---

## 3. Persistent Logging via `pstore`

When Darwin runs, hardware UART serial logs can be difficult to capture without opening the phone and soldering debug wires. 

Instead, HelioDarwin mirrors all kernel `printf` and `IOLog` messages into the SoC's hardware **RAM console (`pstore`)**:
* Address: `0x4811f000` (MT6789 ramoops carveout).
* When Darwin reboots back into Android, the kernel console buffer is preserved in RAM.
* `boot-xnu.ps1` immediately reads `/sys/fs/pstore/console-ramoops` via ADB and saves the full trace to `xnu-<RunID>.log`.

---

## 4. Flash and Boot Command Reference

```powershell
# Flash kernel artifact to Slot A with 1-try watchdog and collect logs
pwsh x676c/tools/boot-xnu.ps1 -Run <RUN_ID>
```
