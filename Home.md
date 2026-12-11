7Hack is an experimental SD-boot extension for the Samsung NX1 running Samsung firmware **1.41**.

## Release and test status

- The latest [public SD archive](https://github.com/sev7enITA/NX1_7Hack/releases/tag/v1.5.1) is the experimental **v1.5.1** build.
- A private NX1 reported **7Hack 1.5.3 confirmed**. Confirmation records the installed version. The revised Web Studio shutter still needs a physical test that produces a new file on the NX1 SD card.
- The 1.5.3 JPEG stack changes preserve spaces in folder and file names and base minimum-frame checks on the number of images.
- ARM emulation covered all six JPEG stack commands with paths containing spaces, shutter release, and simulated JPEG and SRW saves. A capture command that returned without creating a file produced an error.

## Web Studio and JPEG looks

Web Studio runs on camera loopback through the key-only SSH tunnel. The revised remote shutter waits for a new JPEG or SRW in DCIM before reporting that a photo was saved. See the [remote access guide](https://github.com/sev7enITA/NX1_7Hack/blob/main/sdcard/SSH-NX1.txt).

For colour, take a standard JPEG or RAW+JPEG first, then open **Preview Latest JPEG** to compare before and after. **Develop Latest JPEG Copy** saves a separate JPEG. Live LUT on the capture screen remains experimental.

## Before installing

Back up the SD card and check the camera firmware. Installation, updates and use are at your own risk. Review the [project site and risk notice](https://fabriziodegni.com/NX1/), [recovery instructions](https://github.com/sev7enITA/NX1_7Hack/blob/main/RESTORE.md) and [changelog](https://github.com/sev7enITA/NX1_7Hack/blob/main/CHANGELOG.md).