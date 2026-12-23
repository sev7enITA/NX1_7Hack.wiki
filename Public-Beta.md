# 7Hack 1.6.0 Beta 2 Experimental

The public SD package targets the Samsung NX1 running **Samsung firmware 1.41**. [Download the English SD ZIP](https://github.com/sev7enITA/NX1_7Hack/releases/download/v1.6.0-beta.2/NX1-7Hack-1.6.0-beta.2-sdcard.zip) · [Checksums](https://github.com/sev7enITA/NX1_7Hack/releases/download/v1.6.0-beta.2/SHA256SUMS-1.6.0-beta.2.txt) · [Preview all 98 actions](https://fabriziodegni.com/NX1/menu-beta2.html)

On 23 December 2026 the SD archive was replaced with English documentation, Web Studio controls, capture messages and an English session report. The version remains 1.6.0-beta.2 and all 28 files in `7hack/bin` are unchanged. [English package source](https://github.com/sev7enITA/NX1_7Hack/tree/6427c43cb5cb450a58baf2b082ad61f4b27cc757).

SD ZIP SHA-256 `bc51fcf6323b13313aad13ca5b76501532a33e159a0615b7f07c568ea7b30066`

## English guides in the archive

- [WARNINGS.txt](https://github.com/sev7enITA/NX1_7Hack/blob/6427c43cb5cb450a58baf2b082ad61f4b27cc757/sdcard/WARNINGS.txt) covers risks and liability. Read it before use.
- [TEST-NX1.txt](https://github.com/sev7enITA/NX1_7Hack/blob/6427c43cb5cb450a58baf2b082ad61f4b27cc757/sdcard/TEST-NX1.txt) explains setup and physical checks.
- [7hack/USER-GUIDE.txt](https://github.com/sev7enITA/NX1_7Hack/blob/6427c43cb5cb450a58baf2b082ad61f4b27cc757/sdcard/7hack/USER-GUIDE.txt) covers touch navigation, JPEG looks and job cancellation.
- [RESTORE.txt](https://github.com/sev7enITA/NX1_7Hack/blob/6427c43cb5cb450a58baf2b082ad61f4b27cc757/sdcard/RESTORE.txt) explains how to disable startup and restore saved preferences.
- [SSH-NX1.txt](https://github.com/sev7enITA/NX1_7Hack/blob/6427c43cb5cb450a58baf2b082ad61f4b27cc757/sdcard/SSH-NX1.txt) covers optional private access and Web Studio.
- [REVIEW-SESSION.txt](https://github.com/sev7enITA/NX1_7Hack/blob/6427c43cb5cb450a58baf2b082ad61f4b27cc757/sdcard/REVIEW-SESSION.txt) explains how to generate the offline HTML report.

## First checks

Back up your data and extract the SD package to a clean spare card. Confirm 1.6.0-beta.2 in About. Check shutdown and LCD behaviour first with network services off. Stop testing if the camera fails to shut down. Never remove the card or battery during writes. Use Mods → Power & Diagnostics to save the power report.

ARM emulation covered 104 workflows across 98 actions, including six expected refusals. Physical shutdown, AF light, display, touch and JPEG output still need validation on an NX1. [Release notes](https://github.com/sev7enITA/NX1_7Hack/releases/tag/v1.6.0-beta.2) · [Lab instructions](https://github.com/sev7enITA/NX1_7Hack/blob/main/docs/BETA-2-LAB.md).

## Previous release · 7Hack 1.6.0 Beta 1

The public beta targets **Samsung NX1 on official firmware 1.41** and is distributed as an SD archive. The GitHub release includes the archive, the SHA-256 checksums and a laboratory evidence appendix. [Download Beta 1](https://github.com/sev7enITA/NX1_7Hack/releases/tag/v1.6.0-beta.1).

### Try Beta 1

1. Back up your camera SD and use a spare card for the beta. Review the [test and recovery guide](https://github.com/sev7enITA/NX1_7Hack/blob/v1.6.0-beta.1/docs/BETA-1.6.0-IT.md).
2. Choose XPan 65:24 or 21:9 on the rear LCD or in Web Studio. Export the latest JPEG to a separate file in `DCIM/1017HACK`. The source JPEG and SRW are preserved.
3. Before shooting remotely, select JPEG, SRW or JPEG+SRW. Web Studio waits for the selected output and recovers the result after reconnection.
4. Open **System → SD Test** to time a physical shot, measure SD write throughput or measure how long a burst takes to finish writing. The offline session report shows the capture, export and SD diagnostic logs.

### Beta 1 test evidence

ARM emulation covered 48 panorama combinations, JPEG playback, write failure, cancellation and OTA confirmation and rollback with a test key. Browser testing used a simulated camera. Beta 1 still needs physical NX1 validation. [Lab results](https://github.com/sev7enITA/NX1_7Hack/blob/v1.6.0-beta.1/docs/ESITI-1.6.0-IT.md).

[Reproduce the Beta 1 tests with QEMU](Beta-1-QEMU-Test-Guide). The guide includes the commands, lab results and tests still needed on the NX1.

[Stable 1.5.4 GM](https://github.com/sev7enITA/NX1_7Hack/releases/tag/v1.5.4) · [Changelog](https://github.com/sev7enITA/NX1_7Hack/blob/main/CHANGELOG.md) · [Official project site](https://fabriziodegni.com/NX1/)
