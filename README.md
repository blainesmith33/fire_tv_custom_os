# Fire TV 2 (Sloane) — complete offline custom-OS procedure

> **Repository status (2026-12-08):** Documentation only. Preparation results below are historical records; the current offline kit and successful installation have not been independently verified.

This guide is for the exact unit already identified:

- Amazon Fire TV (2nd generation), model `DV83YW`
- Codename `sloane` / product `AFTVS`
- Stock firmware observed: Fire OS 5.2.9.5, build `686800820`
- Host: Steam Deck
- Unlock route: Amonet v1.1 hardware BootROM method
- Custom OS: `lineage-12.1-20200413-UNOFFICIAL-sloane.zip`

The Steam Deck **can** perform the unlock and installation. The Fire TV must be opened because this unrooted firmware is too new for the old software-only `mtk-su` route.

## What is already finished — do not repeat it

- The 7.5 GB FireISO USB was written and verified byte-for-byte.
- FireISO SHA-256: `bcbe8070f7ac821bed1c9c5ad06811d30b04f3da5273566c519fe840cade742b`.
- `amonet-sloane-v1.1.zip` was downloaded and passed `unzip -t`.
- The Lineage ZIP was downloaded.
- Lineage MD5: `7f04d70a025dd42fb4e42ce2a4c5f447`.
- The stock full-update file was downloaded.
- Stock full-update MD5: `7306a97d4d59d1a81189fc00fcdbc8a6`.
- The XDA thread was saved as PDF and text.

Do **not** recreate the FireISO USB, redownload these three files, or use the incomplete Git source clone in place of the Amonet release ZIP.

---

# Part 1 — finish this at the library

Everything in Part 1 happens before leaving internet access. Nothing in this part modifies the Fire TV.

## 1. Required remaining download: full-resolution Sloane DAT0/GND photograph

This is the only required item that is not yet confirmed in the offline kit.

1. Open [XDA's Sloane unlock thread](https://xdaforums.com/t/unlock-root-twrp-unbrick-firetv-2-sloane.4222331/).
2. Go to **post #2**, titled **Unbricking / Unlocking with non-rooted Firmware**.
3. At the bottom of that post, after **Checking USB connection**, open the attachment named `sloane.jpg`.
4. Open the original/full-resolution image, not its thumbnail.
5. Save it as:

```text
/run/media/deck/blAIne-476GB-SAM/fire-tv-sloane-offline-kit/docs/sloane-DAT0-GND.jpg
```

6. Disconnect from Wi-Fi temporarily and open the saved image. Zoom in and verify that both the DAT0 point and GND point are unambiguous.

Do not use a Fire Stick, Fire tablet, Fire TV Cube, or other Fire TV board photograph.

## 2. Optional download: Google Play package

Lineage will boot without Google Apps. The ROM already contains a Leanback TV launcher and Leanback keyboard, but no Play Store.

Download this now if you want the option to add Google Play while still offline at home. It is an old Android 5.1 package; Google services on Android 5.1 may be limited in 2026.

```bash
KIT="/run/media/deck/blAIne-476GB-SAM/fire-tv-sloane-offline-kit"
GAPPS="$KIT/downloads/open_gapps-arm64-5.1-tvmini-20220503.zip"

mkdir -p "$KIT/downloads"
curl -L --fail --retry 5 \
  -o "$GAPPS" \
  "https://downloads.sourceforge.net/project/opengapps/arm64/20220503/open_gapps-arm64-5.1-tvmini-20220503.zip"

echo "1c7dbf21e0432ad583b0f41e214b5dcb  $GAPPS" | md5sum -c -
unzip -t "$GAPPS"
```

The final two commands must both succeed. `tvmini` is smaller than `tvstock` and preserves more of the ROM's included TV interface.

## 3. Extract the verified Amonet release

This uses the release ZIP that contains the required binary payloads. It does not use the incomplete source clone.

```bash
KIT="/run/media/deck/blAIne-476GB-SAM/fire-tv-sloane-offline-kit"
ZIP="$KIT/downloads/amonet-sloane-v1.1.zip"
DEST="$KIT/amonet-v1.1"

mkdir -p "$DEST"
unzip -q -o "$ZIP" -d "$DEST"
test -f "$DEST/amonet/bootrom-step.sh" &&
test -f "$DEST/amonet/fastboot-step.sh" &&
test -f "$DEST/amonet/bin/preloader.bin" &&
test -f "$DEST/amonet/bin/tz.img" &&
test -f "$DEST/amonet/bin/lk.bin" &&
test -f "$DEST/amonet/bin/twrp.img" &&
test -f "$DEST/amonet/brom-payload/build/payload.bin"
```

Only if the last command returns without an error:

```bash
chmod +x "$DEST/amonet/"*.sh "$DEST/amonet/modules/"*.py
echo "Amonet v1.1 release is ready"
sync
```

## 4. Final offline-kit audit

Run this before leaving the library:

```bash
KIT="/run/media/deck/blAIne-476GB-SAM/fire-tv-sloane-offline-kit"
ROM="$KIT/lineage-12.1-20200413-UNOFFICIAL-sloane.zip"
STOCK="$KIT/update-kindle-full_sloane-36.6.8.6_user_686800820.bin"

test -f "$KIT/docs/sloane-DAT0-GND.jpg" || echo "MISSING: full-resolution board image"
test -f "$KIT/amonet-v1.1/amonet/bootrom-step.sh" || echo "MISSING: extracted Amonet release"
echo "7f04d70a025dd42fb4e42ce2a4c5f447  $ROM" | md5sum -c -
echo "7306a97d4d59d1a81189fc00fcdbc8a6  $STOCK" | md5sum -c -
unzip -t "$KIT/downloads/amonet-sloane-v1.1.zip"
sync
```

The Lineage and stock lines must report `OK`; the Amonet test must end with `No errors detected`; neither `MISSING` warning may appear.

Finally, download this GitHub repository as a ZIP and save it under the kit's `docs/` directory. That gives you this entire guide when the internet is unavailable.

---

# Part 2 — complete offline procedure at home

Part 2 assumes Part 1 passed. It starts where the actual home work begins.

## 1. Tools and physical setup

Have all of these present before opening the Fire TV:

- Steam Deck and its dock/hub
- verified FireISO USB
- SAM drive containing `fire-tv-sloane-offline-kit`
- USB keyboard and mouse
- USB A-to-A **data** cable
- original Fire TV power supply
- HDMI cable and TV/display
- precision screwdriver and plastic opening tools
- fine insulated tweezers or another controlled tool for the momentary DAT0-to-GND bridge
- the saved full-resolution `sloane-DAT0-GND.jpg`

Opening the case and working on the board can damage the box. Do not touch random points, do not drag a tool across components, and do not apply power until the procedure says to do so.

## 2. Open the Sloane and expose the documented contacts

1. Disconnect the Fire TV from wall power, HDMI, Ethernet, and USB.
2. Open the Fire TV carefully.
3. Expose the exact board area shown in `sloane-DAT0-GND.jpg`.
4. Identify the exact DAT0 contact and exact GND contact before connecting anything.
5. Position the box where the shorting tool cannot slip onto neighboring components.

## 3. Boot the already-prepared FireISO USB

1. Power the Steam Deck completely off.
2. Connect the FireISO USB, SAM drive, keyboard, mouse, and A-to-A cable to the Deck's dock.
3. Leave the Fire TV end of the A-to-A cable disconnected.
4. Hold **Volume Down**, press **Power**, and select the FireISO USB from the Steam Deck boot manager.
5. Open a terminal in FireISO.

FireISO normally opens a root shell. Confirm it:

```bash
id -u
```

It must print `0`.

Find the SAM mount automatically and enter the extracted release directory:

```bash
SAM="$(findmnt -nr -S LABEL=blAIne-476GB-SAM -o TARGET)"
test -n "$SAM" || { echo "SAM drive not mounted"; false; }
cd "$SAM/fire-tv-sloane-offline-kit/amonet-v1.1/amonet"
pwd
test -f ./bootrom-step.sh &&
test -f ./fastboot-step.sh &&
test -f ./bin/twrp.img &&
echo "Correct Amonet v1.1 directory"
```

Do not continue unless the final confirmation appears.

Stop ModemManager if it exists:

```bash
systemctl stop ModemManager 2>/dev/null || true
```

## 4. Enter hardware BootROM mode and unlock

1. Confirm again that the Fire TV has no power.
2. In the Amonet directory, run:

```bash
./bootrom-step.sh
```

3. Wait for:

```text
Waiting for bootrom
```

4. Connect the A-to-A data cable to the Fire TV.
5. Using only the Sloane photograph, bridge the documented DAT0 point to the documented GND point.
6. While maintaining that bridge, connect the Fire TV's original power supply.
7. When the script explicitly tells you to remove the short, remove it.
8. Press Enter once when requested.
9. Do not disconnect power or USB while the script writes. Wait for it to finish.

The correct USB BootROM identity is:

```text
0e8d:0003
```

If you see `0e8d:2000`, that is preloader mode, not BootROM. Disconnect Fire TV power and USB and restart this section. If detection is unreliable, XDA recommends a different USB port, preferably USB 2.0.

The script should finish with the Fire TV in hacked fastboot mode, commonly shown by a static white Amazon logo and blinking white LED.

## 5. Install unlocked TWRP

Before running the fastboot step, open a second FireISO terminal and leave this waiting:

```bash
adb wait-for-recovery && adb shell setprop twrp.usb.mode 0
```

Return to the first terminal, still in the Amonet directory, and run:

```bash
./fastboot-step.sh
```

It flashes the Amonet TWRP image to `recovery_x`, sets the recovery boot request, and reboots. Do not disconnect anything.

When TWRP appears, confirm ADB from the second terminal:

```bash
adb devices
```

One device must appear as `recovery` or `device`, not `unauthorized`.

## 6. Format data once

The Amonet Sloane guide requires this after the unlocked TWRP is installed.

Either use TWRP's screen:

```text
Wipe > Format Data > type YES
```

or run the equivalent from FireISO:

```bash
adb shell twrp format data
```

Then restart TWRP, preserving USB ADB again:

```bash
adb shell twrp reboot recovery
adb wait-for-recovery
adb shell setprop twrp.usb.mode 0
```

## 7. Verify and transfer the Sloane Lineage ROM

In the FireISO terminal:

```bash
SAM="$(findmnt -nr -S LABEL=blAIne-476GB-SAM -o TARGET)"
KIT="$SAM/fire-tv-sloane-offline-kit"
ROM="$KIT/lineage-12.1-20200413-UNOFFICIAL-sloane.zip"

echo "7f04d70a025dd42fb4e42ce2a4c5f447  $ROM" | md5sum -c -
adb push "$ROM" /sdcard/lineage-sloane.zip
```

Do not install if the MD5 check fails.

The actual ZIP was independently inspected. It:

- asserts that the device is `sloane`;
- identifies itself as Android 5.1.1 for ARM64;
- contains Leanback Launcher and Leanback IME;
- formats and writes the Sloane `/system` partition;
- contains and writes its own `boot.img`.

Amonet's unlocked TWRP remaps boot/recovery image writes to the new `boot_x`/`recovery_x` layout, as documented by the Amonet author.

## 8. Install Lineage

Run:

```bash
adb shell twrp install /sdcard/lineage-sloane.zip
```

Read the complete output. Continue only if TWRP reports a successful installation. If it reports an assertion, mount, write, or signature error, do not reboot; use the recovery section below.

## 9. Optional: install Google Apps before the first Lineage boot

Skip this section if you want Lineage without Google Play.

If you downloaded the optional package at the library, flash it **now, before the first Lineage boot**:

```bash
GAPPS="$KIT/downloads/open_gapps-arm64-5.1-tvmini-20220503.zip"
echo "1c7dbf21e0432ad583b0f41e214b5dcb  $GAPPS" | md5sum -c -
adb push "$GAPPS" /sdcard/open-gapps-tvmini.zip
adb shell twrp install /sdcard/open-gapps-tvmini.zip
```

Do not reboot between Lineage and GApps. If the GApps installer fails, return to the clean-install procedure: format data, reinstall Lineage, and boot without GApps.

## 10. Finish and perform the first boot

After every selected ZIP reports success:

```bash
adb shell twrp wipe cache
adb shell twrp wipe dalvik
adb shell twrp reboot
```

Leave power connected. The first Lineage boot can take substantially longer than later boots; allow up to 20 minutes before treating it as stuck.

Expected result: the Lineage/Cyanogen Android TV setup and Leanback launcher. If you skipped GApps, there will be no Play Store; APKs can be sideloaded later.

---

# Offline recovery and rollback

## Save the TWRP log before rebooting after any installation failure

```bash
mkdir -p "$KIT/logs"
adb pull /tmp/recovery.log "$KIT/logs/recovery-$(date +%Y%m%d-%H%M%S).log"
```

## Return to TWRP from a boot loop

If the Amonet boot exploit is still present, connect the powered Fire TV to FireISO over the A-to-A cable, enter the Amonet v1.1 directory, and run:

```bash
./boot-recovery.sh
```

XDA documents this as the recovery-entry command after unlocking. If it is not detected, disconnect Fire TV power, start the command again, and reconnect power.

Then restore persistent recovery ADB:

```bash
adb wait-for-recovery && adb shell setprop twrp.usb.mode 0
```

For a failed first Lineage boot, the clean retry is:

1. Format data again.
2. Reboot recovery.
3. Reinstall Lineage.
4. Omit GApps on the retry.
5. Wipe cache and Dalvik.
6. Reboot and wait up to 20 minutes.

## Return to the saved stock Fire OS build

Use only the saved **full** Sloane update. Do not individually flash its partition images.

From TWRP:

```bash
STOCK="$KIT/update-kindle-full_sloane-36.6.8.6_user_686800820.bin"
echo "7306a97d4d59d1a81189fc00fcdbc8a6  $STOCK" | md5sum -c -
adb push "$STOCK" /sdcard/stock-sloane-686800820.zip
adb shell twrp install /sdcard/stock-sloane-686800820.zip
```

The `.bin` is a full update ZIP; the destination is deliberately named `.zip` for TWRP. The XDA author states that unlocked TWRP protects LK, Preloader, and TZ while installing full stock updates. Incremental updates must not be used.

Only after TWRP reports success:

```bash
adb shell twrp format data
adb shell twrp wipe cache
adb shell twrp wipe dalvik
adb shell twrp reboot
```

If stock Fire OS boots but unlocked TWRP is later lost or the bootloader behavior changes, the hardware BootROM procedure can be repeated with the saved Amonet release.

## If TWRP is inaccessible

- If `lsusb` shows `0e8d:0003`, the box is already in BootROM; rerun `bootrom-step.sh` without guessing at other flash commands.
- If it shows `0e8d:2000`, retry the documented DAT0-to-GND BootROM entry.
- Once hacked fastboot is restored, rerun `fastboot-step.sh` to restore unlocked TWRP.
- Do not flash generic boot, recovery, GPT, LK, TZ, or preloader images manually.

---

# Files that are intentionally not part of the normal procedure

- `step-1.sh` / `step-2.sh`: the ADB + temporary-root route; not applicable to this stock, unrooted Fire OS 5.2.9.5 unit.
- `bootrom-step-minimal.sh`: belongs to the already-rooted/TWRP downgrade route, not the full non-rooted hardware path being used here.
- the old `amonet-sloane` Git clone: source-only checkout without the v1.1 release payloads.
- `amonet-sloane-gptfix.zip`: not needed for the normal unlock/install and should not be improvised as a repair.
- prerooted Fire OS ROMs: XDA warns they can disable unlocked TWRP.

# Primary references

- [XDA: Fire TV 2 Sloane unlock/root/TWRP/unbrick](https://xdaforums.com/t/unlock-root-twrp-unbrick-firetv-2-sloane.4222331/)
- [Amonet Sloane source](https://github.com/chaosmaster/amonet-sloane)
- [FireISO releases](https://github.com/amonet-kamakiri/fireiso/releases)
- [AndroidFileHost: Sloane Lineage files](https://androidfilehost.com/?flid=301842&w=files)
- [Lineage Sloane build page and MD5](https://androidfilehost.com/?fid=4349826312261770104)
- [FTVDB: exact stock build 686800820 and MD5](https://ftvdb.com/firetv/firmware/com.amazon.sloane.android.os/7306a97d4d59d1a81189fc00fcdbc8a6-686800820/)
- [Official TWRP command-line guide](https://twrp.me/faq/openrecoveryscript.html)
- [OpenGApps ARM64 archive](https://sourceforge.net/projects/opengapps/files/arm64/20220503/)

This is an offline execution guide, not a claim that the operation is risk-free. Stop on any unexpected error rather than substituting a similarly named script or image.
