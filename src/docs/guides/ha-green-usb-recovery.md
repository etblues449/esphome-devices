---
slug: ha-green-usb-recovery
title: Home Assistant Green — Factory Reset via USB Stick (No SD Card Needed)
---

## Overview

The official Home Assistant documentation describes using a micro SD card to recover a Green unit, but **a standard USB
stick works just as well**. This guide walks through the full factory-reset-and-reinstall process using only a USB
drive, tested on HA Green with HAOS 17.x.

### When you need this

- Device is in a boot loop (LEDs: solid left, heartbeat middle, rapid-flashing right)
- `homeassistant.local:8123` / the device's IP never opens port 8123
- Device is reachable on the network (e.g. shows up in Fing) but only with port 111 (rpcbind) open
- A failed update corrupted the eMMC installation

---

## What you need

| Item | Notes |
|------|-------|
| USB stick (any size ≥ 2 GB) | FAT32 or exFAT — either works |
| A phone or PC to flash the image | EtchDroid (Android), balenaEtcher, or Raspberry Pi Imager |
| The HAOS image for HA Green | Download from the [official release page](https://github.com/home-assistant/operating-system/releases) — look for `haos_green-<version>.img.xz` |
| Your HA Green unit + power cable | USB-C power |

> **Tip:** You do **not** need a micro SD card. The HA Green's recovery mode reads directly from a USB drive.

---

## Step 1 — Download the image

Download the file named exactly:

```
haos_green-<version>.img.xz
```

Example for 17.2: `haos_green-17.2.img.xz`

Save it to your phone or PC. Leave it compressed (`.img.xz`) — balenaEtcher and EtchDroid can flash it without
unzipping.

---

## Step 2 — Flash the image to the USB stick

### Option A — Android (EtchDroid)

1. Open **EtchDroid** → tap **Flash an OS image**.
2. Select `haos_green-<version>.img.xz`.
3. Select your USB drive.
4. Confirm and wait for the write + verify to finish (~5–10 min).

### Option B — PC (balenaEtcher)

1. Open **balenaEtcher** → **Flash from file** → select the `.img.xz`.
2. Select your USB drive as the target.
3. Click **Flash** and wait for completion.

> After flashing, your PC may say the drive is unreadable — that is normal. The image is a raw disk image, not a
> standard filesystem.

---

## Step 3 — Put HA Green into recovery mode

This is the part that differs from a normal boot — you must trigger the hardware recovery sequence.

1. **Unplug power** from HA Green completely.
2. **Insert the flashed USB stick** into either USB port on the Green. Both ports work; the USB-A ports are on the back.
3. **Hold the small button** on the back of the unit (the recessed button, not the power button).
4. While holding the button, **plug in power**.
5. Keep holding for **~5 seconds** until the LEDs change pattern, then release.

### LED confirmation — recovery mode active

| LED state | Meaning |
|-----------|---------|
| Solid white LEFT | Recovery mode is active |
| Flashing MIDDLE + RIGHT | Writing image to eMMC |

If recovery mode does not activate on the first try, repeat the sequence. Sometimes a second or third attempt is needed
— the button timing is sensitive.

> **Do not unplug the device while the middle and right LEDs are flashing.** This indicates the write is in progress.
> Interrupting it will corrupt the eMMC again.

---

## Step 4 — Wait for the flash to complete

The write from USB to eMMC typically takes **5–15 minutes** depending on USB speed. When it finishes:

- All three LEDs will go solid, then the unit reboots automatically.
- The USB stick can be removed after the reboot begins.

---

## Step 5 — First boot after recovery

1. Wait **3–5 minutes** after the reboot for HAOS to expand the filesystem and start services.
2. Open a browser and go to `http://homeassistant.local:8123` **or** your device's IP on port 8123.
3. You should see the Home Assistant onboarding screen — this confirms a successful factory reset.

> If you had a static IP configured on your router (e.g. 192.168.0.50), check whether the device has re-acquired that
> reservation. Some routers re-assign it automatically; others may need the DHCP lease renewed. Use a network scanner
> like Fing to find the current IP if needed.

---

## Step 6 — Restore your configuration

After completing the onboarding wizard, restore your previous configuration:

- **From a backup:** Settings → System → Backups → Upload backup → restore.
- **From YAML files:** Copy your ESPHome device configs and HA YAML into the appropriate directories via the file editor
  or SSH add-on.

---

## Troubleshooting

### Recovery mode won't trigger

- Try holding the button a full second **before** plugging in power, not simultaneously.
- Try the USB stick in the other USB port.
- Try a different USB stick — some USB 3.x drives are not recognised by the bootloader. USB 2.0 sticks are more
  reliable.
- Confirm the image was flashed correctly by re-flashing and verifying in EtchDroid/balenaEtcher.

### Port 8123 never opens after recovery

- Wait the full 5 minutes — HAOS first-boot filesystem expansion takes time.
- Check the current IP with a network scanner; the device may have a different IP until your DHCP reservation
  re-applies.
- If the left LED is solid green (not white) after reboot, HAOS has booted normally — give it more time.

### USB stick not detected

- Flash a fresh image to the stick and retry.
- Use a USB 2.0 stick or a USB 3.x stick in the USB 2.0 port (the port closer to the power connector).

---

## LED reference — HA Green

| Pattern | State |
|---------|-------|
| Solid left, heartbeat middle, rapid-flash right | Boot loop / stuck boot |
| Solid white left, flashing middle + right | Recovery flash in progress |
| All three solid, then normal boot sequence | Flash complete, rebooting |
| Solid green left, heartbeat right | HAOS running normally |
