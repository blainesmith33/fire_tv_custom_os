# Fire TV 2 (Sloane) Custom OS - Offline Recovery and Unlock Guide

> **Status:** Hardware BootROM unlock procedure verified against the Sloane XDA guide and Amonet v1.1 release.  
> **Custom ROM installation status:** **Not yet approved for execution.** The LineageOS ZIP is device-matched, but its complete installation requirements have not yet been independently verified. Stop at the TWRP checkpoint described below.

## Exact target

- Device: Amazon Fire TV (2nd generation)
- Amazon model: DV83YW
- Device codename: `sloane`
- Current firmware observed: Fire OS 5.2.9.5, build 686800820
- Current state: stock, unrooted, ADB/USB debugging enabled
- Host computer: Steam Deck
- Host live environment: FireISO 2.0.0
- External kit drive in SteamOS: `/run/media/deck/blAIne-476GB-SAM/`
- External kit drive previously observed in FireISO: `/run/media/root/blAIne-476GB-SAM/`

## Why this unit requires the hardware BootROM route

The ADB + temporary-root path in Amonet's `step-1.sh` requires root access. When root is absent, that script attempts to use `mtk-su`. Confirmed support for `mtk-su` on the Fire TV 2 ends at Fire OS 5.2.6.9. This unit is on 5.2.9.5 and is not already rooted.

Therefore, do **not** run:

- `step-1.sh`
- `step-2.sh`
- `bootrom-step-minimal.sh`
- an independently downloaded `mtk-su`

The applicable procedure is the non-rooted hardware BootROM path from post #2 of the Sloane XDA guide:

1. `bootrom-step.sh`
2. Momentarily bridge the documented DAT0 point to the documented GND point during power-up.
3. `fastboot-step.sh`
4. Reach unlocked TWRP.

## Destructive-action warning

This process intentionally writes the Fire TV's preloader, trusted firmware, bootloader, partition table, recovery, and related boot data. It also requires formatting user data.

- A wrong contact point or interrupted write can brick the Fire TV.
- Use only the full-resolution **Sloane-specific** DAT0/GND board image attached to post #2 of the XDA thread.
- Do not use a diagram for a Fire Stick, Fire tablet, or another Fire TV generation.
- Do not begin unless the original Fire TV power supply, the Steam Deck, FireISO media, SAM kit drive, A-to-A **data** cable, keyboard, mouse, and opening/contact tools are all present.
- Keep the Fire TV's power disconnected until the exact step that calls for it.
- Do not disconnect power or USB while an Amonet script is writing.

## Prepared and verified artifacts

Local kit directory:

```text
/run/media/deck/blAIne-476GB-SAM/fire-tv-sloane-offline-kit/
```

Known artifacts:

| Artifact | Verification/status |
|---|---|
| `fireiso-2.0.0-amd64.iso` | SHA-256 `bcbe8070f7ac821bed1c9c5ad06811d30b04f3da5273566c519fe840cade742b`; source image and written USB matched byte-for-byte |
| `downloads/amonet-sloane-v1.1.zip` | ZIP integrity test passed; includes preloader, TZ, LK, TWRP, recovery, GPT, and BootROM payload |
| `lineage-12.1-20200413-UNOFFICIAL-sloane.zip` | MD5 `7f04d70a025dd42fb4e42ce2a4c5f447`; AndroidFileHost lists it for Amazon Fire TV 2; installation sequence still pending verification |
| `update-kindle-full_sloane-36.6.8.6_user_686800820.bin` | MD5 `7306a97d4d59d1a81189fc00fcdbc8a6`; retained as stock firmware material, not an instruction to flash it |
| Saved XDA PDF/text | Offline reference copy |

The old `amonet-sloane` Git source clone is **not** the flashing package because it lacks the release-only `bin/` payloads. Use the extracted **v1.1 release ZIP** only.

## One-time preparation in SteamOS

These commands prepare the verified Amonet release on the SAM drive. They do not touch the Fire TV.

```bash
KIT="/run/media/deck/blAIne-476GB-SAM/fire-tv-sloane-offline-kit"
ZIP="$KIT/downloads/amonet-sloane-v1.1.zip"
DEST="$KIT/amonet-v1.1"

unzip -t "$ZIP"
mkdir -p "$DEST"
unzip -q -o "$ZIP" -d "$DEST"
chmod +x "$DEST/amonet/"*.sh "$DEST/amonet/modules/"*.py

test -f "$DEST/amonet/bin/preloader.bin" &&
test -f "$DEST/amonet/bin/tz.img" &&
test -f "$DEST/amonet/bin/lk.bin" &&
test -f "$DEST/amonet/bin/twrp.img" &&
test -f "$DEST/amonet/brom-payload/build/payload.bin" &&
echo "Amonet v1.1 BootROM kit ready"

sha256sum "$ZIP" | tee "$KIT/amonet-sloane-v1.1.sha256"
sync
```

Before leaving internet access, save the full-resolution `sloane.jpg` attached near the bottom of **post #2**, after the "Checking USB connection" section:

```text
/run/media/deck/blAIne-476GB-SAM/fire-tv-sloane-offline-kit/docs/sloane-DAT0-GND.jpg
```

Open the saved image locally and confirm that the DAT0 and GND labels are readable before proceeding.

## Offline hardware unlock procedure

### Phase 1 - Start FireISO and verify the kit

1. Leave the Fire TV disconnected from wall power.
2. Leave the Fire TV end of the A-to-A cable disconnected.
3. Boot the Steam Deck from the verified FireISO USB.
4. Connect the SAM drive, keyboard, mouse, and A-to-A cable to the Steam Deck dock. Do not connect the other end to the Fire TV yet.
5. Open a terminal.
6. Confirm the SAM drive's actual FireISO mount path:

```bash
findmnt -t ext4
```

The path was previously `/run/media/root/blAIne-476GB-SAM`, but use the path shown during the current boot if it differs.

7. Enter the extracted release directory:

```bash
cd "/run/media/root/blAIne-476GB-SAM/fire-tv-sloane-offline-kit/amonet-v1.1/amonet"
pwd
test -f ./bootrom-step.sh &&
test -f ./fastboot-step.sh &&
test -f ./bin/twrp.img &&
echo "Correct Amonet directory"
```

Do not continue unless the final confirmation appears.

8. FireISO normally opens a root shell. Confirm:

```bash
id
```

The result must show `uid=0(root)`.

9. Stop ModemManager if it exists:

```bash
systemctl stop ModemManager 2>/dev/null || true
```

### Phase 2 - Enter the Fire TV's BootROM mode

1. With the Fire TV still unpowered and its USB cable still disconnected, start:

```bash
./bootrom-step.sh
```

2. Wait until the script reports:

```text
Waiting for bootrom
```

3. Connect the A-to-A data cable to the Fire TV.
4. Using the full-resolution Sloane diagram, bridge **only** the documented DAT0 contact to the documented GND contact.
5. While maintaining that bridge, connect the Fire TV's original power supply.
6. When the script explicitly tells you to remove the short:
   - remove the DAT0-to-GND bridge;
   - press Enter once.
7. Do not disconnect power or USB. Wait for the script to finish.

Correct BootROM USB identity:

```text
0e8d:0003  MediaTek Boot ROM
```

The XDA guide shows it as:

```text
ID 0e8d:0003 MediaTek Inc. MT6227 phone
```

Wrong mode:

```text
0e8d:2000 MediaTek Preloader
```

If `0e8d:2000` appears, do not run `fastboot-step.sh`. Disconnect Fire TV power and USB, then restart the BootROM-entry sequence from its beginning. The XDA guide recommends trying another USB port, preferably USB 2.0, if detection is unreliable.

The BootROM script should finish by placing the Fire TV into hacked fastboot mode. The guide describes this as a static white Amazon logo with a blinking white LED.

### Phase 3 - Install and boot unlocked TWRP

The XDA guide states that TWRP exposes USB ADB for only a short window unless a property is set. Before running the fastboot step, open a second FireISO terminal and leave this exact command waiting:

```bash
adb wait-for-recovery && adb shell setprop twrp.usb.mode 0
```

Return to the first terminal, which must still be in the Amonet v1.1 directory, and run:

```bash
./fastboot-step.sh
```

Do not disconnect the Fire TV. The script should install and boot unlocked TWRP. Confirm that the second terminal completes without an error and then check:

```bash
adb devices
```

Expected state: one device listed as `recovery` or `device`, not `unauthorized`.

### Phase 4 - Required TWRP data format

The Sloane guide requires formatting data after reaching unlocked TWRP:

- In TWRP, choose **Wipe > Format Data**.
- Enter `YES` when prompted.
- This erases the Fire TV's internal user data.

The thread documents mouse/keyboard input, ADB, and TWRP's ADB command line as interaction options. If the TWRP interface cannot be controlled safely, stop and preserve TWRP/ADB access instead of improvising.

## Mandatory stop point

**Stop after unlocked TWRP is running and data has been formatted.**

Do not install the Lineage ZIP yet based solely on the earlier ChatGPT-generated PDF. That PDF clipped command paths and included a ROM-installation sequence that was later withdrawn.

Before ROM installation is added here, verify all of the following from the actual Sloane Lineage package or its original release thread:

- required wipe set and order;
- required base/stock firmware;
- whether Google Apps are supported or must be omitted;
- whether the ROM includes its own boot image;
- whether any Sloane-specific partition target is required;
- whether installation should use TWRP UI, ADB sideload, or a pushed ZIP;
- first-boot behavior and rollback procedure.

## Recovery notes from the Sloane XDA guide

- If the device has no display output or stops at the white Amazon logo, use post #2's BootROM/unbrick procedure rather than the ADB-root procedure.
- If a type-1 brick automatically enumerates as `0e8d:0003`, opening/shorting may not be necessary for that recovery attempt.
- `0e8d:2000` is preloader mode, not the required BootROM mode.
- After the unlock, the new layout places real boot/recovery images in `boot_x` and `recovery_x`; the exploit occupies the original boot/recovery partitions.
- Do not flash boot or recovery images from Fire OS unless their Sloane-specific targets have been confirmed.
- Keep the stock full-update file and Amonet release available; do not flash either as an improvised repair.

## Authoritative references

- [Sloane unlock/root/TWRP/unbrick thread](https://xdaforums.com/t/unlock-root-twrp-unbrick-firetv-2-sloane.4222331/)
- [Amonet Sloane source](https://github.com/chaosmaster/amonet-sloane)
- [FireISO releases](https://github.com/amonet-kamakiri/fireiso/releases)
- [LineageOS 12.1 Sloane files on AndroidFileHost](https://androidfilehost.com/?flid=301842&w=files)
- [Official TWRP command-line guide](https://twrp.me/faq/openrecoveryscript.html)

## Evidence status

| Statement | Status |
|---|---|
| Amonet v1.1 archive is intact and contains release payloads | Verified locally from the user's output |
| FireISO USB matches the downloaded ISO | Verified locally from the user's hashes |
| Fire OS 5.2.9.5 cannot use the confirmed Fire TV 2 mtk-su range | Verified against the published supported-device range |
| Full BootROM procedure requires Sloane DAT0-to-GND contact unless the box already enumerates in BootROM | Verified from XDA post #2 |
| `bootrom-step.sh` followed by `fastboot-step.sh` reaches unlocked TWRP | Verified from XDA post #2 and release scripts |
| Lineage ZIP is named for and hosted under Amazon Fire TV 2/Sloane | Verified from AndroidFileHost |
| Exact Lineage installation procedure | **Pending; do not execute** |

---

This document deliberately stops where the evidence stops. Update the ROM-installation section only after validating the actual Sloane package and its original installation guidance.
