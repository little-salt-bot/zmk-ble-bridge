# How ZMK works, for the BLE bridge

Read against ZMK commit `4dd95d78` (Zephyr `v4.1.0+zmk-fixes`) on 2026-12-14.
Every claim below was read from source, not from a blog. Paths are relative to
`app/`.

## 1. A key press becomes one HID report

```
behavior_key_press         src/behaviors/behavior_key_press.c:43,49
  raise_zmk_keycode_state_changed_from_encoded(param, pressed, ts)
hid_listener               src/hid_listener.c:99-112
  ZMK_LISTENER + ZMK_SUBSCRIPTION(zmk_keycode_state_changed)
  zmk_hid_press / zmk_hid_release          src/hid.c
  zmk_endpoint_send_report(page)           src/hid_listener.c:55
transport                  src/endpoints.c:250-262
  USB  -> src/usb_hid.c:187-212   (hid_int_ep_write, device "HID_0")
  BLE  -> src/hog.c:325-357       (bt_gatt_notify on the HID report characteristic)
```

Consequences:

- The HID report is a **single global buffer** (`src/hid.c:344`). State is not
  per transport.
- Exactly **one** transport is written per report: `send_keyboard_report()`
  switches on `current_instance.transport` and returns inside the case
  (`src/endpoints.c:176-211`). There is no fan-out and no config symbol for
  one, at this commit.
- The BLE write is queued (`zmk_hog_keyboard_msgq` + work item). The USB write
  takes a semaphore with a 30 ms timeout and can block (`src/usb_hid.c:197`).
  Never call the HID path from a BT callback or an ISR.

## 2. Endpoints

- Not a devicetree driver. `enum zmk_transport { NONE, USB, BLE }` plus a
  compile-time switch (`include/zmk/endpoints_types.h:13-17`,
  `src/endpoints.c:176-211`).
- Selection: preferred transport (persisted under settings `endpoints`),
  then readiness. USB preferred and ready wins; otherwise BLE if a bonded
  profile is connected (`src/endpoints.c:408-455`).
- `&out` behavior maps to `zmk_endpoint_set_preferred_transport()`
  (`src/behaviors/behavior_outputs.c:64-77`).
- **Relevant trap:** `is_ble_ready()` is
  `zmk_ble_active_profile_is_connected()` (`src/ble.c:121-142`). A phone
  connected to our own service without bonding does not touch the profile
  table, so it cannot divert the endpoint. A *bonded* phone becomes the active
  profile and does.

## 3. Injecting text from a module

The public, documented path (`docs/docs/development/events.md`):

```c
#include <zmk/event_manager.h>
#include <zmk/events/keycode_state_changed.h>

raise_zmk_keycode_state_changed_from_encoded(encoded, /*pressed=*/true, k_uptime_get());
raise_zmk_keycode_state_changed_from_encoded(encoded, /*pressed=*/false, k_uptime_get());
```

- `encoded` is `(mods << 24) | (usage_page << 16) | usage_id`
  (`include/dt-bindings/zmk/modifiers.h`, `include/dt-bindings/zmk/hid_usage_pages.h`).
- A shifted character is **modifier in the top byte plus the unshifted usage**
  — there is no per-key shift flag. `!` is `LS(NUMBER_1)`, `A` is `LS(A)`
  (`include/dt-bindings/zmk/keys.h:108`, `:25`).
- Event dispatch is a synchronous loop over registered listeners, no queue and
  no locks (`src/event_manager.c:20-48`). Therefore it must run on one thread
  only, and not in the BT RX thread.
- Known limit we must respect: any key release clears **all** implicit
  modifiers (`src/hid.c:266-278`, comment at `src/hid_listener.c:81-86`). One
  press/release at a time per character, never overlap two shifted keys.

Precedents for synthetic presses outside a behavior:
`src/behaviors/behavior_key_toggle.c:37-43`,
`src/behaviors/behavior_sticky_key.c:340-366`,
`src/behaviors/behavior_key_repeat.c:33-65`.

Do **not** reuse `zmk_behavior_queue_add()`: it runs its first item inline in
the caller's thread (`src/behavior_queue.c:77-79`).

## 4. BLE: adding our own service

- ZMK registers its HID service with `BT_GATT_SERVICE_DEFINE`
  (`src/hog.c:252-301`).
- ZMK Studio is the in-tree proof that a second service works:
  `src/studio/gatt_rpc_transport.c:89-95`, gated on
  `CONFIG_ZMK_STUDIO_TRANSPORT_BLE`, registered with no core hook.
- A static service in a module object file is picked up automatically:
  `BT_GATT_SERVICE_DEFINE` writes into the linker section that
  `bt_gatt_init()` walks at boot. No registration call, no devicetree.
- Permissions are per attribute. HID and Studio attributes use
  `*_ENCRYPT`; ours can use plain `BT_GATT_PERM_WRITE` so an unbonded phone can
  write. `CONFIG_BT_GATT_AUTO_SEC_REQ` is not set, so ZMK does not force
  security on connect.

Profiles and connections (verified on a nice!nano build):

| Setting | Value | Meaning |
| --- | --- | --- |
| `CONFIG_BT_MAX_CONN` | 5 | simultaneous links |
| `CONFIG_BT_MAX_PAIRED` | 5 | this is also `ZMK_BLE_PROFILE_COUNT` |
| `CONFIG_BT_L2CAP_TX_MTU` | 65 | ATT MTU 65 → **62-byte writes** |
| `CONFIG_BT_ATT_PREPARE_COUNT` | 0 | no long writes at all |
| `CONFIG_BT_EXT_ADV` | not set | one legacy advertising set |

An unbonded central uses a connection slot and **no** profile slot. Bonding
writes into the *active* profile (`src/ble.c:106`, `:645-666`), so a bonded
phone would take over one keyboard pairing. Pairing is refused once all
profiles are taken (`src/ble.c:631-643`).

Advertising: ZMK advertises whenever the active profile is open or not
connected (`src/ble.c:177-196`). The packet carries appearance, flags and the
16-bit HIDS/BAS UUIDs (`src/ble.c:72-78`) — no room for a 128-bit UUID. The
phone therefore connects by device name and then discovers services. A second
extended-advertising set is possible later (`CONFIG_BT_EXT_ADV=y`,
`CONFIG_BT_EXT_ADV_MAX_ADV_SET=2`, `bt_le_ext_adv_create/start`) if we ever
need to advertise our service while a BLE host is connected.

## 5. Threading rules for our module

| Context | Allowed work |
| --- | --- |
| GATT write callback (BT RX thread) | copy bytes, `k_work_submit`. Nothing else |
| Work item on the system queue | raise keycode events, small delays |
| Dedicated thread (`K_THREAD_DEFINE`) | long typing sessions, `k_msleep` between characters |

Same shape as ZMK's own code: `src/split/bluetooth/central.c:205,298,386`
(notify → `k_msgq_put` + `k_work_submit`) and
`src/studio/rpc.c:242` (dedicated low-priority thread).
ZMK also exposes `zmk_workqueue_lowprio_work_q()` (`include/zmk/workqueue.h`).

## 6. Build facts for this board

- Board target form `nice_nano//zmk`; a bare board fails, a shield is required.
- `CONFIG_ZMK_USB=y` selects `USB_DEVICE_HID`; the HID device is the Zephyr
  device named `HID_0` (`src/usb_hid.c:239`). No devicetree node needed.
- Deep sleep never fires while USB power is present
  (`src/activity.c:78`, `is_usb_power_present()`), so a USB-powered dongle
  stays awake by construction.
- USB sends fail with `-ENODEV` when the host is not configured or the bus is
  suspended (`src/usb_hid.c:187-206`) — a typing session must tolerate that
  and keep the queue, not drop the text.

## Open research items

- Does ZMK have a board definition for a bare nRF52840 USB dongle, or do we
  need to write one (board + USB node)?
- Behaviour of `update_advertising()` while an unbonded phone is connected and
  no profile is in use — confirm it keeps advertising.
- Whether 8 ms tap / 8 ms gap is safe on a 1 ms USB interval, or whether the
  10/10 default should stay.
