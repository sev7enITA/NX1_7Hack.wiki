7Hack is an experimental SD-boot extension for the Samsung NX1 running Samsung firmware **1.41**.

## Release and test status

- [7Hack 1.6.0 Beta 2 Experimental](https://github.com/sev7enITA/NX1_7Hack/releases/tag/v1.6.0-beta.2) is the current SD prerelease for NX1 firmware 1.41. The refreshed ZIP includes six English guides, Web Studio, capture messages and the offline report. [English package and test checklist](Public-Beta) · [Touch menu preview](https://fabriziodegni.com/NX1/menu-beta2.html)

- [7Hack 1.6.0 Beta 1](https://github.com/sev7enITA/NX1_7Hack/releases/tag/v1.6.0-beta.1) was the previous SD prerelease for NX1 firmware 1.41. It adds XPan and 21:9 panorama guides and export, shot confirmation, automatic gallery refresh and SD diagnostics. [Beta 1 setup and test status](Public-Beta).
- [7Hack 1.5.4 GM](https://github.com/sev7enITA/NX1_7Hack/releases/tag/v1.5.4) is the stable release. A physical NX1 accepted and confirmed the signed OTA from 1.5.3 after menu, shutter, playback and SD JPEG checks.
- [Reproduce the Beta 1 tests with QEMU](Beta-1-QEMU-Test-Guide) for the commands, lab results and physical NX1 checklist.

## Web Studio and JPEG looks

Web Studio runs on camera loopback through the key-only SSH tunnel. In Beta 1, select JPEG, SRW or JPEG+SRW before shooting. Web Studio waits for the selected file or pair in DCIM and recovers the result after reconnection. Remote capture in Beta 1 awaits a physical NX1 test. See the [remote access guide](https://github.com/sev7enITA/NX1_7Hack/blob/main/sdcard/SSH-NX1.txt).

For colour, take a standard JPEG or RAW+JPEG first, then open **Preview Latest JPEG** to compare before and after. **Develop Latest JPEG Copy** saves a separate JPEG. Live LUT on the capture screen remains experimental.

## Before installing

Back up the SD card and check the camera firmware. Installation, updates and use are at your own risk. Review the [project site and risk notice](https://fabriziodegni.com/NX1/), [recovery instructions](https://github.com/sev7enITA/NX1_7Hack/blob/main/RESTORE.md) and [changelog](https://github.com/sev7enITA/NX1_7Hack/blob/main/CHANGELOG.md).
