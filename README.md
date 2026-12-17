# STM32G474 A/B Bootloader

An A/B bootloader in C for the NUCLEO-G474RE (STM32G474, ARM Cortex-M4). It chooses between two application slots, validates each image and boots the other valid slot when one fails. New images boot on trial under the independent watchdog and are marked bad after 3 unconfirmed attempts. Boot metadata is CRC32-checked and stored on alternating flash pages, so a power loss mid-write leaves the last good record intact.

Development started in June 2026 with research into bootloader design and getting familiar with the board. This repository holds the code from October 2026 onward.

## Features

- **Dual-slot boot with fallback.** Starts with the active slot, skips slots marked `BAD`, and boots the other slot if the first one is invalid.
- **Image validation.** On every boot, checks the vector table (initial stack pointer inside SRAM, Thumb reset handler inside the slot). When an image's size and CRC32 are recorded in the metadata, the whole image is CRC-checked too.
- **Watchdog-supervised trial boots.** A `PENDING` image boots with the independent watchdog running (about 4 s). The application confirms itself after 5 s of healthy running. After 3 unconfirmed attempts, the slot is marked `BAD` and the other slot is used.
- **Power-loss-safe metadata.** Saves alternate between two flash pages, and the validity marker is written last. The newest valid copy wins, and sequence-number wraparound is handled.
- **Clean handoff to the application.** SysTick, HAL, RCC and NVIC teardown, `VTOR` relocation, MSP load and a jump to the application's reset handler.
- **No flash wear on normal boots.** Metadata is only written when something changes.
- **Safe stop.** If neither slot is bootable, the bootloader stays running and reports it over UART.

## Status

Implemented: boot selection, vector-table validation, fallback to the other slot, CRC32 image checks, trial-boot and confirmation logic, metadata storage and the bootloader-to-app handoff.

In progress: an image-install tool that writes an application to the inactive slot, records its size and CRC32, and marks it `PENDING`. Until it is added, images flashed with the debugger are checked by vector table only, and trial boots can't be started from the flashing steps below.

## Fault-injection test plan

| Test | Method | Expected result | Needs install tool |
| --- | --- | --- | --- |
| Erase one slot | Erase slot A or B with STM32CubeProgrammer | Boots the other slot | No |
| Erase both slots | Erase slots A and B | Prints "No bootable slot" and stays in the bootloader | No |
| Corrupt the newest metadata page | Edit one byte of that page with STM32CubeProgrammer | Loads the previous metadata page | No |
| Corrupt both metadata pages | Edit one byte of each page | Resets to defaults (slot A active, both slots `EMPTY`) | No |
| Power loss during a metadata save | Reset or cut power while `meta_save()` runs | The previous record still loads | No |
| Corrupt one byte inside an image | Edit a byte past the vector table | CRC fails, slot marked `BAD`, other slot boots | Yes |
| Interrupted image flashing | Stop programming partway through | CRC fails, slot marked `BAD`, other slot boots | Yes |
| Image that never confirms | Build an application that hangs before 5 s | 3 watchdog resets, then slot marked `BAD` and other slot boots | Yes |

Results and UART logs will be added here as each test is run.

## Roadmap

- Image-install tool: write an application to the inactive slot, record its version, size and CRC32, then mark it `PENDING`.
- Update transport over UART or CAN.
- Handle flash ECC errors (NMI) when reading a page that was interrupted mid-write, so a power loss can't hang the boot.
- Run the fault-injection test plan and publish the results with UART logs.

## Repository layout

| Folder | Description |
| --- | --- |
| [`bootloader/`](bootloader) | STM32CubeIDE project for the bootloader. Runs from the start of flash. |
| [`application/`](application) | STM32CubeIDE project for the application loaded by the bootloader. Can be linked for slot A or slot B. |
| [`shared/`](shared) | Code used by both projects (the boot metadata). Linked into each project as the `Shared` folder. |

Both are standard STM32CubeIDE projects. The repository root is the IDE workspace folder, so both projects can be imported from it.

## Flash memory map

The layout assumes the STM32G474RE's default dual-bank mode (option byte `DBANK = 1`): two 256 KB banks with 2 KB pages. The bootloader prints a warning at startup if the chip is in single-bank mode.

| Bank | Region | Start address | Size | Defined in |
| --- | --- | --- | --- | --- |
| 1 | Bootloader | `0x08000000` | 32 KB | `bootloader/STM32G474RETX_FLASH.ld` |
| 1 | Application slot A | `0x08008000` | 224 KB | `application/STM32G474RETX_FLASH_A.ld` |
| 2 | Metadata page 0 | `0x08040000` | 2 KB | `shared/metadata.h` |
| 2 | Metadata page 1 | `0x08040800` | 2 KB | `shared/metadata.h` |
| 2 | Spare | `0x08041000` | 28 KB | — |
| 2 | Application slot B | `0x08048000` | 224 KB | `application/STM32G474RETX_FLASH_B.ld` |

Both slots start at offset `0x8000` inside their bank.

The application has two build configurations, **SlotA** and **SlotB**. Each uses the matching linker script and `VECT_TAB_OFFSET`, so the same source can run from either slot. SlotB also defines `APP_SLOT_B`.

## Boot metadata

The bootloader keeps its state in a `Metadata_t` record (`shared/metadata.h`):

| Field | Purpose |
| --- | --- |
| `seq` | Incremented on every save. The valid page with the highest `seq` is the current one. |
| `active_slot` | Slot to boot first (`SLOT_A` or `SLOT_B`). |
| `boot_attempts` | Trial boots of a `PENDING` slot that haven't been confirmed yet. |
| `state[]` | Per slot: `EMPTY`, `PENDING`, `CONFIRMED` or `BAD`. |
| `version[]` | Image version per slot (0 = unknown). |
| `size[]`, `crc[]` | Image length and CRC32. When `size` is 0 (for example when flashed with the debugger), only the vector table is checked. |
| `meta_crc` | CRC32 of the record itself. |

Saves alternate between the two metadata pages, and the magic word is written last. If power is lost during a save, the previous copy is still valid. On first boot (both pages erased) the bootloader writes defaults: slot A active, both slots `EMPTY`. Holding the user button during reset also resets the metadata to defaults.

## Boot flow

1. Start with `active_slot`. Skip a slot that is `BAD`. A slot whose vector table (or CRC, if `size` is set) is invalid is marked `BAD`, unless it is `EMPTY`. Then try the other slot.
2. A `CONFIRMED` or `EMPTY` slot with a valid image boots straight away, with no flash write.
3. A `PENDING` slot is a trial boot. The bootloader increments `boot_attempts`, saves, starts the independent watchdog (about 4 s) and jumps. After `META_MAX_BOOT_ATTEMPTS` (3) unconfirmed attempts, the slot is marked `BAD` and the other slot is used.
4. The application refreshes the watchdog in its main loop. After running for 5 s, it calls `meta_confirm_slot()`, which changes a `PENDING` slot to `CONFIRMED` and clears `boot_attempts`. If the application hangs, the watchdog resets the chip and the attempt counts against the slot.

`JumpToApp()` stops SysTick, deinitializes the BSP, GPIO, RCC and HAL, disables and clears all NVIC interrupts, points `SCB->VTOR` at the slot, loads the main stack pointer and branches to the reset handler. The application re-enables interrupts at the start of `main()`.

## Building and running

1. Open this folder as the workspace in STM32CubeIDE, then import `bootloader` and `application` (*File → Import → Existing Projects into Workspace*).
2. Build `bootloader` and flash it to the board.
3. Build `application` with the **SlotA** and/or **SlotB** configuration and flash it. Each image is linked to its own slot, so it doesn't overwrite the bootloader or the other slot.
4. Open the ST-LINK virtual COM port. The bootloader blinks the green LED, prints a message, and after a few seconds jumps to the active slot.

## License

[GPL-3.0](LICENSE)
