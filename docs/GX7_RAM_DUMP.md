# GX7 RAM dump procedure

This document records the RAM acquisition used for research on the **original Panasonic Lumix DMC-GX7 (2013)**.

## Reference project

The service-mode procedure and USB readout workflow are the same as those documented by the [Lumix TZ100/ZS100 USB Service project](https://github.com/buttonquails/lumix-tz100-zs100-usb-service). That project provides the probe script and implementation; this document records its use with the original GX7.

The TZ100/ZS100 firmware, encryption key and model-specific findings do **not** apply automatically to the GX7.

## Requirements

- Original Panasonic Lumix DMC-GX7.
- USB data cable.
- Windows and Python 3.12.
- The upstream `zs100_probe.py` script.
- Zadig, to install WinUSB for the service USB device.
- PyUSB and libusb-package.

Follow the setup instructions in the upstream project's [README](https://github.com/buttonquails/lumix-tz100-zs100-usb-service#reproduce). The camera exposes the service USB interface as `04DA:2370`.

## Enter service mode

The same button sequence used by the TZ100/ZS100 procedure was used on the GX7:

1. Set the mode dial to **P**.
2. Hold **DISP + AF/AE LOCK + Right** while switching the camera on.
3. Press **Playback**.
4. Hold **AF/AE LOCK + Up** and switch the camera off.

The upstream project documents the procedure and its context. This is included here as the procedure used during the GX7 acquisition, not as a claim that the two camera models share firmware or internal architecture.

## Prepare USB access

In Zadig, select the camera service device `04DA:2370` and install the **WinUSB** driver. Then install the Python USB dependencies:

```powershell
py -3.12 -m pip install pyusb libusb-package
```

## Read 8 MiB of RAM

Run the probe from the directory containing `zs100_probe.py`:

```powershell
py -3.12 zs100_probe.py dump 0x80000000 8192 ram_80000000.bin --send
```

This reads 8192 blocks from base address `0x80000000`, producing an 8 MiB dump. Keep the camera awake during acquisition; the upstream instructions recommend periodically tapping the screen to prevent sleep.

The probe workflow uses read-only RAM access. Do not use undocumented write/program operations or experiment with write opcodes.

## Verify the dump

Expected file size:

```text
8,388,608 bytes
```

SHA-256 of the GX7 dump used in this research:

```text
0cb1a8b55fd6975d95b67ecebfcbb91cba354f46500ad5dab5de6783fcc1b47a
```

Verify a locally acquired dump in PowerShell:

```powershell
Get-FileHash .\ram_80000000.bin -Algorithm SHA256
```

Do not commit the RAM dump, decrypted firmware partitions or Panasonic firmware update binaries to this repository. The recovered GX7 v1.3 AES key is documented separately in [GX7_AES_KEY.md](GX7_AES_KEY.md).

## Leave service mode

The upstream TZ100/ZS100 procedure documents the following exit/reset sequence:

1. Set the mode dial to **P**.
2. Hold **MENU/SET + Right** and switch the camera off.
3. Press **DISP**, then **Right**, then **Right**.

This sequence was used as part of the documented workflow. Follow the upstream notes about the settings reset.

## Credits

The USB service probe and underlying readout workflow originate from [buttonquails/lumix-tz100-zs100-usb-service](https://github.com/buttonquails/lumix-tz100-zs100-usb-service). Please consult that repository for its source code, dependencies, usage notes and licence. This GX7 repository documents the use of that upstream workflow; it does not redistribute the upstream scripts.
