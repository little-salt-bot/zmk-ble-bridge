# ZMK BLE Bridge — action plan

Status: research done, nothing built yet. Owner: Derek. Repo: fork of
`zmkfirmware/zmk` (`upstream`), branch `master`.

## Goal

An nRF52840 runs ZMK. It plugs into the computer over USB and behaves as a
normal HID keyboard. The Android dictation app connects to the same board over
BLE and sends finished text. The board types that text into the computer.

```
Android app  --BLE GATT (text in, status out)-->  nRF52840 / ZMK  --USB HID-->  computer
```

Hard rule: **as close to zero changes to ZMK source as possible.** Target is
zero. Everything we add lives in files ZMK does not ship, so upstream merges
stay trivial.

## What ZMK already gives us (verified, see `docs/zmk-notes.md`)

- USB HID keyboard to the computer, no extra code.
- A full Zephyr BLE stack, so a custom GATT service is plain C.
- An event-driven HID path: raising `zmk_keycode_state_changed` types a key.
  This is the documented "raise an event" API, not a hack.
- Precedent for an extra BLE service inside ZMK itself: ZMK Studio.

## What ZMK does not give us (and what we do about it)

| Gap | Fact | Our answer |
| --- | --- | --- |
| HID fan-out | One report goes to exactly one selected endpoint (`src/endpoints.c:176-211`) | We never need fan-out. PC = USB, phone never receives HID |
| Text input | ZMK has no "type this string" API | Our module raises keycode events per character |
| App transport | No generic data-in service | Our module defines one GATT service |
| Advertising UUID | ZMK's adv packet is full (HIDS + BAS) | Phone connects by name and then discovers services |

## Delivery rule

All our code lives under `bridge/`, which is an out-of-tree ZMK module. The
build passes `-DZMK_EXTRA_MODULES=<repo>/bridge`. No upstream file is edited.

Acceptance check for every milestone: `git diff upstream/master --stat` lists
only added files.

## Layout

```
ACTION_PLAN.md              this file
docs/zmk-notes.md           research: how ZMK works, with file:line evidence
build.sh                    west build wrapper, board + shield + module flags
bridge/
  zephyr/module.yml         makes this a ZMK/Zephyr module
  CMakeLists.txt
  Kconfig                   BRIDGE_* options (queue size, tap/gap ms)
  src/bridge_ble.c          GATT service, ring buffer, work item
  src/bridge_typing.c       char -> (usage, shift) table, press/release pump
  include/bridge_protocol.h UUIDs, opcodes, event codes
  boards/shields/ble_bridge/
    Kconfig.shield
    Kconfig.defconfig
    ble_bridge.overlay      1 debug button, physical layout
    ble_bridge.keymap       button types a fixed test string
    ble_bridge.conf         CONFIG_ZMK_USB=y, CONFIG_ZMK_BLE=y, BRIDGE_*
    ble_bridge.zmk.yml
```

## Protocol v1 (draft)

Service `d1f0e000-8f6a-4a3f-9b57-0b6a2c1f9e10`

- `d1f0e001-…` RX, write without response: `[opcode:1][payload]`
  - `0x01 APPEND` — UTF-8 bytes, appended to the queue
  - `0x02 ABORT` — drop the queue, release every held key
  - `0x03 PING` — no-op, answered on TX
- `d1f0e002-…` TX, notify: `[event:1][arg:1]`
  - `0x80 READY` — arg = free queue space divided by 16
  - `0x81 DONE` — queue empty, all keys released
  - `0x82 FULL` — queue is full, app must wait for DONE
  - `0x83 ERROR` — arg = 1 unsupported byte, 2 queue overflow

Writes are one ATT write each: 62 bytes of payload maximum at the current
config (`CONFIG_BT_L2CAP_TX_MTU=65`). The app segments.

## Milestones

| # | Goal | Done when |
| --- | --- | --- |
| M0 | Repo, plan, research notes | This file and `docs/zmk-notes.md` pushed |
| M1 | Shield builds, USB HID only, no BLE input | One button on the board types a fixed string into the PC; `zmk.uf2` flashed from `build.sh` |
| M2 | Custom GATT service, queue, typing pump | Write `hello` from nRF Connect, PC shows `hello`; no core patch |
| M3 | Protocol v1 complete | Append/abort/ping, DONE and FULL events, 2 KB queue survives a 4 KB paste |
| M4 | Endpoint safety | With the phone connected, every keystroke still goes to USB; a second BLE host pairing cannot steal the output |
| M5 | Android lane | App writes text over the bridge (tracks in the dictation app repo, not here) |
| M6 | Hardening + CI | Actions workflow builds the firmware; typing rate tuned; security decision applied |

M1 is deliberately BLE-free so a failure points at exactly one thing.

## Key decisions to make

1. **Hardware.** nice!nano v2 for bring-up (already owned, USB + UF2). Product
   form factor probably a bare nRF52840 USB dongle; ZMK has no dongle board
   definition yet, so that is work for M4+.
2. **Security model.** Two options:
   - Unbonded phone, plain-permission characteristic. Simplest, consumes no
     pairing slot, but any nearby device could type into the PC.
   - Bonded phone with encrypted characteristic. Secure, costs one of five
     pairing profiles, and ZMK then counts the phone as "BLE connected".
   Recommendation: unbonded for M2/M3, decide before M6. A short shared secret
   in the payload is the cheap middle ground.
3. **Typing rate.** Defaults 10 ms tap, 10 ms gap (~50 chars/s). Faster risks
   dropped characters in slow host apps.

## Risks

- **Endpoint diversion.** If a BLE HID host ever becomes the selected
  endpoint, keystrokes vanish into a HID characteristic the phone ignores.
  Mitigation: prefer USB explicitly, and test the phone-connected case at M4.
- **Shift handling.** ZMK clears all implicit modifiers on any key release, so
  shifted characters must be typed strictly one press/release at a time. Our
  pump does that by construction.
- **Non-ASCII.** The map is US layout ASCII only. Accented text needs either
  dead keys or a switch to composing input on the host side.
- **Queue starvation.** The BT RX thread must never do HID work; it copies
  bytes and submits a work item. This mirrors ZMK Studio and the split path.

## Out of scope

- Text-to-speech, model inference, or anything audio on the board.
- Being a BLE keyboard for the PC. USB is the PC link.
- Multi-device switching UI, displays, RGB.
