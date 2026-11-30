# postmarketOS for the Amazon Fire HD 8 (2017, "douglas")

Mainline Linux (6.1) and [postmarketOS](https://postmarketos.org) (Nura) with the Phosh
shell on the MediaTek MT8163-based Amazon Fire HD 8, 7th generation. Everything is built
by CI from this repository: the kernel, the device packages and the flashable images.
AI assistance was used throughout this port, so it cannot be submitted to postmarketOS, whose contribution policy excludes AI-generated code; it is published here instead.

<!-- video -->

## Support

✅ works · ❓ not tested · ❌ not working

| Component | Status |
|---|---|
| Display | ✅ 800x1280 panel, backlight control, automatic rotation |
| GPU | ✅ Mali-T720 with the open Panfrost driver, Phosh fully accelerated |
| Touchscreen | ✅ Goodix GT9271, multi-touch |
| Buttons | ✅ Power, Volume Up, Volume Down |
| Wi-Fi | ✅ 2.4 and 5 GHz, WPA2 |
| Bluetooth | ✅ pairing, audio, BLE |
| Speaker and headphone jack | ✅ automatic switching |
| Built-in microphone | ✅ |
| Headset microphone | ❓ |
| Battery and charging | ✅ charge level, 1.5 A charging over USB |
| Accelerometer | ✅ rotation |
| Ambient light sensor | ✅ automatic brightness |
| CPU frequency scaling | ✅ 600 to 1050 MHz with thermal throttling; the vendor's 1.3 GHz step is not enabled |
| Suspend and resume | ✅ from the power menu or the power button |
| USB | ✅ postmarketOS USB modes: networking (default), MTP, tethering, charging only |
| USB host (OTG) | ❓ |
| Internal storage | ✅ eMMC at HS200 (about 150 MB/s) |
| Real-time clock | ✅ keeps time while powered off |
| Hardware reset | ✅ holding Power for 8 seconds always resets the tablet |
| Cameras (front and rear) | ❌ |
| MicroSD slot | ❌ |
| Hardware video decoding | ❌ |

## Installing

### Prerequisites

- An Amazon Fire HD 8 2017 (model number SX034QT, codename `douglas`). Other Fire
  tablets use different hardware.
- An unlocked bootloader with TWRP installed. Use
  [amonet, branch `mt8163-douglas`](https://github.com/chaosmaster/amonet/tree/mt8163-douglas);
  it exploits the boot ROM, unlocks the bootloader and installs TWRP. Follow its README,
  it needs a Linux PC and a USB cable. This is independent of the Fire OS version.
- `adb` on your computer, and the two files from the
  [latest release](../../releases/latest): `douglas-pmos-boot.img` and
  `douglas-pmos-rootfs.img.gz`.

Installing replaces the Android user data partition. Fire OS itself stays on the device
and is not used; TWRP stays available by holding Power + Volume Down while the tablet
starts.

### Flashing

Boot the tablet into TWRP (hold Power + Volume Down from power-on), connect it, then:

```sh
adb shell "umount /data 2>/dev/null; true"
adb push douglas-pmos-boot.img /tmp/
adb shell "dd if=/tmp/douglas-pmos-boot.img of=/dev/block/mmcblk0p5 bs=1M conv=fsync && sync"
gunzip -c douglas-pmos-rootfs.img.gz | adb exec-in "dd of=/dev/block/mmcblk0p16 bs=4M; sync"
adb reboot
```

The second write is about 3 GB and takes roughly 15 minutes over USB 2. The first boot
grows the root filesystem to the whole partition and then starts Phosh.

Login: user `user`, password `douglas` (also for `sudo` and SSH). Change it with `passwd`.

### Updating

```sh
sudo apk upgrade
```

The image trusts this project's package repository, so kernel and device updates arrive
together with postmarketOS updates. A new kernel package writes the boot partition by
itself.

## Using it with pmbootstrap

The device is packaged like any other postmarketOS device. To build your own image, or to
pick another user interface, point pmbootstrap at the `amazon-douglas` branch of the
pmaports fork (upstream pmaports plus the `pmaports/` overlay from this repository, kept
in sync by CI):

```sh
git clone -b amazon-douglas https://github.com/bjesus/pmaports
pmbootstrap config aports "$PWD/pmaports"
pmbootstrap config mirrors.pmaports_custom https://bjesus.github.io/pmos-packages/amazon-douglas/
pmbootstrap init          # device: amazon-douglas
pmbootstrap install --no-recommends --password douglas
pmbootstrap export        # boot.img and amazon-douglas.img, flash as above
```

The overlay lives in `pmaports/`: `device-amazon-douglas`, `linux-amazon-douglas`
(kernel from [LibreEcho-Linux-6.1, branch `douglas`](https://github.com/bjesus/LibreEcho-Linux-6.1/tree/douglas);
the same changes as a patch in `kernel/`), `firmware-amazon-douglas` and
`amazon-douglas-config`. Prebuilt packages are published to
`https://bjesus.github.io/pmos-packages/amazon-douglas/edge` on every release.

## Firmware notice

`firmware-amazon-douglas` redistributes the MT6625L Wi-Fi/Bluetooth firmware, the Goodix
touch firmware and the MD32 blobs from the device's Amazon firmware, the same files that
[LibreEcho-mt8163-connectivity](https://github.com/aslater3/LibreEcho-mt8163-connectivity)
and the Amazon GPL kernel release ship. They are proprietary MediaTek/Amazon binaries,
included only so the images are installable.
