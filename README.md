# ThinkPad X1 — OpenCore Hackintosh EFI

[![OpenCore](https://img.shields.io/badge/OpenCore-1.0.8-blue.svg)](https://github.com/acidanthera/OpenCorePkg) [![Platform](https://img.shields.io/badge/Platform-Intel-lightgrey.svg)](https://ocboot.com) [![Models](https://img.shields.io/badge/Models-14-green.svg)](https://ocboot.com)

<!-- Optional: place banner.webp in this _github/ folder and uncomment the line below -->
<!-- ![Banner](./banner.webp) -->

Tested OpenCore **1.0.8** EFI configurations for **ThinkPad X1** (Laptop, Intel).
All configurations are maintained and updated at **[ocboot.com](https://ocboot.com)**.

## Supported Models

| Model | CPU | GPU | Verified macOS | Download |
|---|---|---|---|---|
| **ThinkPad X1 Carbon 2nd** | - | - | macOS | [Download 7z](https://github.com/ocboot/ThinkPad-X1-Hackintosh-EFI/releases/download/latest/ThinkPad-X1-Carbon-2nd-EFI.7z) · [Details](https://ocboot.com/thinkpad-x1-carbon-2nd-efi/) |
| **ThinkPad X1 Carbon 3rd** | - | - | macOS | [Download 7z](https://github.com/ocboot/ThinkPad-X1-Hackintosh-EFI/releases/download/latest/ThinkPad-X1-Carbon-3rd-EFI.7z) · [Details](https://ocboot.com/thinkpad-x1-carbon-3rd-efi/) |
| **ThinkPad X1 Carbon 4th** | - | - | macOS | [Download 7z](https://github.com/ocboot/ThinkPad-X1-Hackintosh-EFI/releases/download/latest/ThinkPad-X1-Carbon-4th-EFI.7z) · [Details](https://ocboot.com/thinkpad-x1-carbon-4th-efi/) |
| **ThinkPad X1 Carbon 5th** | - | - | macOS | [Download 7z](https://github.com/ocboot/ThinkPad-X1-Hackintosh-EFI/releases/download/latest/ThinkPad-X1-Carbon-5th-EFI.7z) · [Details](https://ocboot.com/thinkpad-x1-carbon-5th-efi/) |
| **ThinkPad X1 Carbon 6th** | - | - | macOS | [Download 7z](https://github.com/ocboot/ThinkPad-X1-Hackintosh-EFI/releases/download/latest/ThinkPad-X1-Carbon-6th-EFI.7z) · [Details](https://ocboot.com/thinkpad-x1-carbon-6th-efi/) |
| **ThinkPad X1 Carbon 7th** | - | - | macOS | [Download 7z](https://github.com/ocboot/ThinkPad-X1-Hackintosh-EFI/releases/download/latest/ThinkPad-X1-Carbon-7th-EFI.7z) · [Details](https://ocboot.com/thinkpad-x1-carbon-7th-efi/) |
| **ThinkPad X1 Carbon Gen 8** | - | - | macOS | [Download 7z](https://github.com/ocboot/ThinkPad-X1-Hackintosh-EFI/releases/download/latest/ThinkPad-X1-Carbon-Gen-8-EFI.7z) · [Details](https://ocboot.com/thinkpad-x1-carbon-gen-8-efi/) |
| **ThinkPad X1 Tablet Gen2** | - | - | macOS | [Download 7z](https://github.com/ocboot/ThinkPad-X1-Hackintosh-EFI/releases/download/latest/ThinkPad-X1-Tablet-Gen2-EFI.7z) · [Details](https://ocboot.com/thinkpad-x1-tablet-gen2-efi/) |
| **ThinkPad X1 Tablet Gen3** | - | - | macOS | [Download 7z](https://github.com/ocboot/ThinkPad-X1-Hackintosh-EFI/releases/download/latest/ThinkPad-X1-Tablet-Gen3-EFI.7z) · [Details](https://ocboot.com/thinkpad-x1-tablet-gen3-efi/) |
| **ThinkPad X1 Yoga 1st** | - | - | macOS | [Download 7z](https://github.com/ocboot/ThinkPad-X1-Hackintosh-EFI/releases/download/latest/ThinkPad-X1-Yoga-1st-EFI.7z) · [Details](https://ocboot.com/thinkpad-x1-yoga-1st-efi/) |
| **ThinkPad X1 Yoga 2nd** | - | - | macOS | [Download 7z](https://github.com/ocboot/ThinkPad-X1-Hackintosh-EFI/releases/download/latest/ThinkPad-X1-Yoga-2nd-EFI.7z) · [Details](https://ocboot.com/thinkpad-x1-yoga-2nd-efi/) |
| **ThinkPad X1 Yoga 3rd** | - | - | macOS | [Download 7z](https://github.com/ocboot/ThinkPad-X1-Hackintosh-EFI/releases/download/latest/ThinkPad-X1-Yoga-3rd-EFI.7z) · [Details](https://ocboot.com/thinkpad-x1-yoga-3rd-efi/) |
| **ThinkPad X1 Yoga 4th** | - | - | macOS | [Download 7z](https://github.com/ocboot/ThinkPad-X1-Hackintosh-EFI/releases/download/latest/ThinkPad-X1-Yoga-4th-EFI.7z) · [Details](https://ocboot.com/thinkpad-x1-yoga-4th-efi/) |
| **ThinkPad X1 Yoga Gen 5** | - | - | macOS | [Download 7z](https://github.com/ocboot/ThinkPad-X1-Hackintosh-EFI/releases/download/latest/ThinkPad-X1-Yoga-Gen-5-EFI.7z) · [Details](https://ocboot.com/thinkpad-x1-yoga-gen-5-efi/) |

## Model Notes & BIOS Settings

### ThinkPad X1 Carbon 3rd

ThinkPad X1 Carbon 3rd (5th Gen Broadwell platform, i7-5600U) Hackintosh. There are many X1 Carbon generations, so make sure to match your exact model. 5th Gen platforms support up to Monterey 12 maximum, and overall EFI support is decent.

Specs: 2560x1440 display, ALC292 audio.

### ThinkPad X1 Carbon 4th

ThinkPad X1 Carbon 4th (2016, 6th Gen Skylake platform) Hackintosh.

Before installing, you MUST update the BIOS to version 1.48 or higher!

Built-in audio stutters/crackles intermittently (unresolved)—using a USB audio adapter is recommended.

### ThinkPad X1 Carbon 6th

Thunderbolt 3 is configured with hot-plug support, and the overall build is fairly complete with most hardware working. Notes: Supports 2K and 1080p display variants only; 4K panels are not supported.

### ThinkPad X1 Carbon 7th

Theoretically compatible with all 8th Gen ThinkPad X1 Carbon 7th models. Note that the "7th" naming is confusing as there is also a 10th Gen CPU (i7-10710U) variant under the same name (theoretically compatible with 10th Gen and X1C8 as well). Under Ventura, Wi-Fi works while Bluetooth may not; previous issues with low maximum brightness and low speaker volume have been fixed in the updated EFI.

BIOS settings: Set Security Chip, Fingerprint, Secure Boot, and Intel SGX all to Disabled; set UEFI Only and CSM disabled.

Officially targets ThinkPad X1 Carbon 7th 8th Gen Whiskey Lake models.

### ThinkPad X1 Carbon Gen 8

External display is untested, though it should generally work.

If HiDPI is enabled, waking from lid-close may shrink the display to a quarter of the screen—closing and reopening the lid again resolves it; if this bothers you, disable HiDPI.

Wi-Fi and Bluetooth work properly. This EFI only includes Intel Wi-Fi kexts; if you have a Broadcom card, modify the config accordingly.

Built on a 2K display + i7-10610U unit; should work across X1 Carbon Gen 8 1080p models as well, except the i7-10710U CPU variant and 4K display variants.

EFI is cross-compatible with X1 Carbon Gen 8 and X1 Yoga Gen 5, and may also work on X1 Carbon Gen 7 and X1 Yoga Gen 4.

Make sure to update to the latest BIOS version n2wuj39w 1.42, otherwise Wi-Fi may fail to work.

Touchscreen works properly. Potential bug on X1 Yoga Gen 5: Wi-Fi may occasionally drop after rebooting on Sequoia 15.

### ThinkPad X1 Tablet Gen3

Works on any Kaby Lake-R variant with the 3K display; supports Sonoma only.

Working: Red TrackPoint, Thunderbolt, Wi-Fi, Bluetooth, automatic HiDPI on the internal display.

Known Issues:
- Either the touchscreen or the trackpad may work randomly upon boot (never reliably both—you only find out after booting into macOS).
- Audio stops working after rebooting from Windows; shut down completely and cold-boot directly into macOS.
- Sleep/wake does not work (untested/assumed broken).
- External display is untested, though theoretically it should work.

### ThinkPad X1 Yoga 1st

Lenovo X1 Yoga 2016 (1st Gen). As a 6th Gen laptop, Monterey 12 is the maximum and best-suited version. Works on the 2K display without needing to modify DVMT.

### ThinkPad X1 Yoga 2nd

X1 Yoga 2nd Gen with 7th Gen Core i5 and no dGPU—standard hardware configuration, installs smoothly on Ventura 13.5.

### ThinkPad X1 Yoga 3rd

2-in-1 convertible laptop with UHD 620 iGPU only. Under Big Sur, trackpad, touchscreen, and Bluetooth all work—practically everything works, so Big Sur is recommended.

The owner swapped in an OOB Broadcom BCM94360Z3 Wi-Fi card; kexts and config entries for the original Intel Wi-Fi card are also included in the EFI so you can enable whichever matches your hardware.

---

## Usage

1. Download the `.7z` archive for your exact model from the **[Releases](https://github.com/ocboot/ThinkPad-X1-Hackintosh-EFI/releases)** page.
2. Generate your own unique SMBIOS (`PlatformInfo -> Generic`) using GenSMBIOS before booting (serial numbers are intentionally cleared).
3. Refer to the model-specific notes above for BIOS configuration.

Maintained by **[OCBoot](https://ocboot.com)**.
