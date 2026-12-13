# Kiisu-UNLSHD
### Unleashed firmware fork for Kiisu v4b/v4br - with U2F and rolling code support

> **Note:** Kiisu-UNLSHD is a community fork of [Unleashed FW](https://github.com/DarkFlippers/unleashed-firmware) for Kiisu.

## Why choose this over other forks? 
> Actually, are there any Unleashed forks for Kiisu other than this one?

- **Up-to-date** - Actively maintained and synced with upstream Unleashed weekly, plus the latest tweaks and apps from upstream Kiisu FW.

- **Rolling code & U2F support** - Adds rolling code and U2F support that stock Unleashed lacks on Kiisu hardware. The firmware covers most rolling code manufacturers from upstream Unleashed, but not all. If you find a missing manufacturer key, please [contribute here](https://github.com/HiennNek/non-flipper-rolling-code-support#-missing-keys).

- **Kiisu assets** - Replaces all Flipper assets with Kiisu branding. Also, the original Kiisu assets have minor visual issues (noise, low-res images); this firmware ships with fixed assets redrawn by hand. Found a missing or incorrect asset? [Open an issue](https://github.com/HiennNek/kiisu-unlshd/issues).

## How to install

### Option 1: Using web installer (recommended)

1. Visit [kiisu-web-updater.pages.dev](https://kiisu-web-updater.pages.dev/)
2. Choose `Unleashed (Kiisu-UNLSHD)`
3. Select `INSTALL` (or `UPDATE`)

<img width="500" alt="image" src="https://github.com/user-attachments/assets/8288a882-9c6f-41ae-afed-593b32173665" />

### Option 2: Using qUnleashed (also recommended, installs faster)

1. Download [qUnleashed](https://github.com/DarkFlippers/qUnleashed)
2. Choose `Update Channel`: `Custom`
3. Select `Install` and choose the downloaded file

## How to build

Clone the repository:

```bash
git clone --recursive --jobs 8 https://github.com/HiennNek/kiisu-unlshd.git
cd kiisu-unlshd/
```

Flash directly to your Kiisu (the device must be connected via USB with qFlipper or any other USB serial app closed):

```bash
./fbt COMPACT=1 DEBUG=0 flash_usb_full
```

Compile a TGZ package:

```bash
./fbt COMPACT=1 DEBUG=0 updater_package
```

Build and launch a single app:

```bash
./fbt COMPACT=1 DEBUG=0 launch APPSRC=your_appid
```

## FAQ

> Don't see your question answered here? [Open an issue](https://github.com/HiennNek/kiisu-unlshd/issues).

### Common issues
<details>
<summary><b>Screen glitching after installation</b></summary>
Just restart your Kiisu.
</details>
<details>
<summary><b>Things broke after switching from another firmware (qFlipper or Flipper Lab shows it as incompatible, etc.)</b></summary>

Back up any captured files and downloaded databases, then delete everything else on your SD card and reinstall the firmware.

If you can't flash the firmware normally, try flashing it in DFU mode. (Turn off Kiisu, then hold the `OK` button while plugging it into your PC. qFlipper and lab.flipper.net will recognize it as being in DFU mode.)

You can find the DFU file in the latest [releases](https://github.com/HiennNek/kiisu-unlshd/releases).
</details>
<details>
<summary><b>qFlipper can't install the firmware (Unknown error occurred, timeout error, etc.)</b></summary>

Use [qUnleashed](https://github.com/DarkFlippers/qUnleashed). If it does not work, try putting it in DFU mode and flashing the DFU file.

How to enter DFU mode: Turn off your Kiisu, then hold the `OK` button while connecting through USB. Flipper Lab/qFlipper will recognize it as being in DFU mode.
</details>
<details>
<summary><b>U2F doesn't work</b></summary>
Try deleting all files in <code>SD Card/u2f/</code>. It will regenerate the certificate files.
If it still doesn't work, then you're using an older version of Kiisu that doesn't ship with Kiisu's secret keys.
</details>
<details>
<summary><b>Why can't Sub-GHz copy my remote?</b></summary>
The upstream firmware might not support your remote.
If you believe your remote is supported by upstream firmware, check <a href="https://github.com/HiennNek/non-flipper-rolling-code-support#-missing-keys">non-flipper-rolling-code-support</a>.
If you think it should be supported, <a href="https://github.com/HiennNek/kiisu-unlshd/issues">open an issue</a>.
</details>
<details>
<summary><b>Windows Defender flags the firmware as a virus</b></summary>

~~Use Linux~~

Windows Defender uses heuristic detection, which can produce false positives

You can verify the files on VirusTotal.
</details>

### General

<details>
<summary><b>What is Kiisu-UNLSHD?</b></summary>

Kiisu-UNLSHD is a community-maintained fork of [Unleashed Firmware](https://github.com/DarkFlippers/unleashed-firmware) built specifically for the Kiisu device. It adds rolling code and U2F support that aren't available in official Unleashed firmware on Kiisu hardware, ships hand-redrawn Kiisu-branded assets, and is synced weekly with upstream Unleashed, along with the latest Kiisu-specific tweaks and apps.

</details>

<details>
<summary><b>Is this an official Unleashed or Kiisu firmware?</b></summary>

No. Kiisu-UNLSHD is **not** an official Unleashed branch, and it isn't the stock Kiisu firmware either - it's a separate, independently maintained community fork.

</details>

### Installation & Updates

<details>
<summary><b>How do I install Kiisu-UNLSHD?</b></summary>

See [How to install](#how-to-install).
</details>

<details>
<summary><b>Can I switch back to stock firmware or another fork later?</b></summary>

Yes - switching is just a matter of flashing a different firmware file the same way, via qFlipper or lab.flipper.net.

</details>

<details>
<summary><b>How often is it updated?</b></summary>

Weekly. Check the [Releases](https://github.com/HiennNek/kiisu-unlshd/releases) page for the latest build.

</details>

### Features

<details>
<summary><b>What is rolling code support, and why does it matter for Kiisu?</b></summary>

Rolling code is the security scheme used by many garage door openers, gate remotes, and car key fobs, where each transmission uses a new code instead of a static one. Official Flipper firmware needs factory-provisioned keys to handle certain rolling-code protocols - and since Kiisu hardware isn't produced by Flipper Devices Inc., it doesn't ship with those keys. Kiisu-UNLSHD implements its own support so these protocols work on Kiisu anyway.

</details>

<details>
<summary><b>Which rolling code manufacturers are supported?</b></summary>

Most manufacturers supported by upstream Unleashed, though not all.

</details>

<details>
<summary><b>What if my remote/manufacturer isn't supported?</b></summary>

You can contribute the missing manufacturer key to the companion repo: [non-flipper-rolling-code-support](https://github.com/HiennNek/non-flipper-rolling-code-support#-missing-keys).

</details>

<details>
<summary><b>What is U2F, and why didn't it work before?</b></summary>

U2F (Universal 2nd Factor) is a hardware authentication standard used for two-factor login. Like rolling code support, U2F needs Kiisu-compatible certificates that other firmware doesn't ship with. Kiisu-UNLSHD adds its own support (including certificate generation), so U2F works on Kiisu.
</details>

<details>
<summary><b>What's different about the Kiisu-themed assets in this fork?</b></summary>

All visuals are Kiisu-branded rather than Flipper-branded, and the original Kiisu asset set - which had some noise and low-resolution artifacts - has been redrawn by hand to fix those issues.

</details>

### Kiisu-UNLSHD vs. Other Firmware

<details>
<summary><b>How is this different from stock Kiisu firmware?</b></summary>

Kiisu-UNLSHD brings Unleashed's broader feature set on top of Kiisu, stays actively synced with upstream, and includes the hand-corrected assets - none of which are part of stock Kiisu firmware.

</details>




