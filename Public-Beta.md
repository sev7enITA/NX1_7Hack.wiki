# 7Hack 1.6.0 Beta 1

The public beta targets **Samsung NX1 on official firmware 1.41** and is distributed as an SD archive. The GitHub release includes the archive, the SHA-256 checksums and a laboratory evidence appendix. [Download Beta 1](https://github.com/sev7enITA/NX1_7Hack/releases/tag/v1.6.0-beta.1).

## Try the beta

1. Back up your camera SD and use a spare card for the beta. Review the [test and recovery guide](https://github.com/sev7enITA/NX1_7Hack/blob/v1.6.0-beta.1/docs/BETA-1.6.0-IT.md).
2. Choose XPan 65:24 or 21:9 on the rear LCD or in Web Studio. Export the latest JPEG to a separate file in `DCIM/1017HACK`. The source JPEG and SRW are preserved.
3. Before shooting remotely, select JPEG, SRW or JPEG+SRW. Web Studio waits for the selected output and recovers the result after reconnection.
4. Open **System → SD Test** to time a physical shot, measure SD write throughput or measure how long a burst takes to finish writing. The offline session report shows the capture, export and SD diagnostic logs.

## Test evidence

ARM emulation covered 48 panorama combinations, JPEG playback, write failure, cancellation and OTA confirmation and rollback with a test key. Browser testing used a simulated camera. Beta 1 still needs physical NX1 validation. [Lab results](https://github.com/sev7enITA/NX1_7Hack/blob/v1.6.0-beta.1/docs/ESITI-1.6.0-IT.md).

[Reproduce the Beta 1 tests with QEMU](Beta-1-QEMU-Test-Guide). The guide includes the commands, lab results and tests still needed on the NX1.

[Stable 1.5.4 GM](https://github.com/sev7enITA/NX1_7Hack/releases/tag/v1.5.4) · [Changelog](https://github.com/sev7enITA/NX1_7Hack/blob/main/CHANGELOG.md) · [Official project site](https://fabriziodegni.com/NX1/)
