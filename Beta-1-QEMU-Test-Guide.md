# Reproduce the 7Hack Beta 1 tests with QEMU

These steps cover [7Hack 1.6.0 Beta 1](https://github.com/sev7enITA/NX1_7Hack/releases/tag/v1.6.0-beta.1), tag `v1.6.0-beta.1`, commit `b302100`. The hardware target is the **Samsung NX1 with official Samsung firmware 1.41**.

The lab ran individual 32-bit ARM executables under QEMU user-mode in Docker, using the NX1's own loader and libraries. The shell tests used synthetic files and camera events in a temporary SD directory. Web Studio also had a separate browser test against a simulated camera. The [on-camera checklist](#tests-still-needed-on-the-nx1) covers the hardware work that remains.

## Prepare the build environment

You'll need Git, Docker with `linux/amd64` container support, and a local copy of the official Samsung 1.41 `NX1.bin`. Docker downloads the build dependencies. The firmware file is used locally to prepare the sysroot. The Samsung 1.41 image used in the lab has SHA-256 `a88454a2e69556c2d65c89bebeb7a90eb3366671d3b2edd1abd2cd34e83e1929`.

Run the commands in one host shell. Set `NX1_FIRMWARE` to the absolute path of your firmware file.

```sh
git clone --branch v1.6.0-beta.1 --single-branch \
  https://github.com/sev7enITA/NX1_7Hack.git
cd NX1_7Hack
git rev-parse --short HEAD
NX1_FIRMWARE="/absolute/path/to/NX1.bin"
mkdir -p build/camera-root build/beta1-evidence

docker build --platform linux/amd64 -t 7hack-beta1-build toolchain
docker run --rm --platform linux/amd64 \
  -v "$PWD:/work" \
  -v "$PWD/build/camera-root:/camera-root" \
  -v "$NX1_FIRMWARE:/input/NX1.bin:ro" \
  7hack-beta1-build make FW=/input/NX1.bin SYSROOT=/camera-root sysroot
```

The original lab used an existing 1.41 sysroot mounted at `/camera-root`. The preparation step above gives a fresh checkout the same layout. Use the same mount path for extraction and testing so that any absolute links inside the sysroot resolve consistently.

```sh
LAB="$(docker run --detach --platform linux/amd64 \
  -v "$PWD:/work" \
  -v "$PWD/build/camera-root:/camera-root:ro" \
  7hack-beta1-build sleep infinity)"

docker exec "$LAB" sh -ec '
  apt-get update -qq
  apt-get install -y --no-install-recommends     qemu-user-static busybox python3-pil openssl
  test -r /camera-root/lib/ld-2.13.so
  make SYSROOT=/camera-root build/dyn/7h-hud build/dyn/7h-stack     build/dyn/7h-viewer build/dyn/7h-ota-verify build/bin/7h-ctl
'
```

## Run the panorama, capture and SD tests

`PANO_RUNNER` is the QEMU command used in the original run. It starts the camera's dynamic loader with the 1.41 library directories. The small `TEST_JOB_CTL` wrapper runs the statically linked ARM job controller for the shell fixtures. The commands below use the same test entry points as the release run and write the generated samples and logs under `build/beta1-evidence`.

```sh
docker exec -i "$LAB" sh -eu <<'LAB_SCRIPT'
cat > /tmp/7h-ctl-test <<'CTL'
#!/bin/sh
exec qemu-arm-static /work/build/bin/7h-ctl "$@"
CTL
chmod +x /tmp/7h-ctl-test

export TEST_JOB_CTL=/tmp/7h-ctl-test
export PANO_RUNNER='qemu-arm-static /camera-root/lib/ld-2.13.so --library-path /camera-root/lib:/camera-root/usr/lib'
export PANO_EVIDENCE=/work/build/beta1-evidence
export PANO_SESSION="$PANO_EVIDENCE/sessione-fixture-SD"

python3 tests/test_panorama.py -v

export CAPTURE_JPEG="$PANO_EVIDENCE/720x480-o1.JPG"
export CAPTURE_SESSION="$PANO_SESSION"
sh tests/test_verified_capture.sh
LAB_SCRIPT
```

Expect four passing Python tests and four `PASS` lines from the capture fixture. The 48 panorama combinations are cases within the JPEG test, covering two crop presets, three source dimensions and eight EXIF orientations.

If your host has Python 3 and FFmpeg on its PATH, generate the same HTML report from the fixture outputs. Open it to review the synthetic JPEG/SRW inventory, export outcomes and SD timings.

```sh
python3 tools/review-session.py build/beta1-evidence/sessione-fixture-SD \
  --output build/beta1-evidence/session.html \
  --title "7Hack Beta 1 lab results"
```

## Rehearse update and rollback locally

The original lab built the SD archive and passed it to a local update rehearsal. To repeat the rehearsal with the public artifact, download the verified ZIP into the existing checkout. The following fixture creates a temporary signing key and uses it only in its temporary bootstrap and feed. It exercises the ARM verifier and the update state machine entirely inside the container.

```sh
docker exec -i "$LAB" sh -eu <<'OTA_SCRIPT'
release=https://github.com/sev7enITA/NX1_7Hack/releases/download/v1.6.0-beta.1
archive=NX1-7Hack-1.6.0-beta.1-sdcard.zip
fixture=$(mktemp -d)
trap 'rm -rf "$fixture"; rm -f /tmp/7h-ota-healthy' 0
umask 077
cd "$fixture"
curl -fsSLO "$release/$archive"
curl -fsSLO "$release/SHA256SUMS-1.6.0-beta.1.txt"
awk -v name="$archive" '$2 == name { print }' SHA256SUMS-1.6.0-beta.1.txt | sha256sum -c -
unzip -tq "$archive"
cd /work

mkdir -p "$fixture/old/scripts" "$fixture/old/state" \
  "$fixture/bootstrap/bin" "$fixture/bootstrap/ota"
openssl genpkey -algorithm RSA -pkeyopt rsa_keygen_bits:3072 \
  -out "$fixture/sign.pem"
openssl pkey -in "$fixture/sign.pem" -pubout -out "$fixture/bootstrap/ota/trusted.pem"
printf '15\n' > "$fixture/bootstrap/ota/SEQUENCE"
printf '1.41\nNX1\n' > "$fixture/version.info"
printf '1.5.4\n' > "$fixture/old/VERSION"
printf 'kept\n' > "$fixture/old/state/rehearsal"
printf '#!/bin/sh\nexit 0\n' > "$fixture/old/init"
chmod +x "$fixture/old/init"
touch "$fixture/old/.complete"
cp sdcard/7hack/payload/scripts/ota.sh "$fixture/old/scripts/ota.sh"

cat > "$fixture/bootstrap/bin/7h-ota-verify" <<'VERIFY'
#!/bin/sh
exec qemu-arm-static /camera-root/lib/ld-2.13.so \
  --library-path /camera-root/lib:/camera-root/usr/lib \
  /work/build/dyn/7h-ota-verify "$@"
VERIFY
chmod +x "$fixture/bootstrap/bin/7h-ota-verify"

export SEVENH_D="$fixture/old" SEVENH_OTA_BOOTSTRAP="$fixture/bootstrap"
export SEVENH_OTA_BUSYBOX=/usr/bin/busybox SEVENH_VERSION_INFO="$fixture/version.info"
export SEVENH_OTA_LOCK="$fixture/lock"
ota() { sh sdcard/7hack/payload/scripts/ota.sh "$@"; }
stage() {
  dir="$fixture/feed/releases/$1"
  { printf '%04d' "$(wc -c < "$dir/manifest")"; cat "$dir/signature" "$dir/manifest" "$dir/payload.tar"; } | ota receive
}
for seq in 16 17; do
  python3 tools/nx1-ota.py publish --package "$fixture/$archive" \
    --feed "$fixture/feed" --sign-key "$fixture/sign.pem" \
    --sequence "$seq" --expires "$(date -u -d '+30 days' +%F)"
done
stage 16
ota boot
ota status | grep '^stage=trial'
test "$(cat "$fixture/old/state/rehearsal")" = kept
touch /tmp/7h-ota-healthy
ota confirm
ota status | grep '^stage=confirmed'
ota rollback
ota boot
ota status | grep '^version=1.5.4'
if stage 16; then exit 1; fi
stage 17
ota boot
ota status | grep '^stage=trial'
ota boot
ota status | grep '^version=1.5.4'
printf '%s\n' 'PASS ARM verification, trial, confirmation and both rollback paths'
OTA_SCRIPT
```

When you've finished running the examples, remove the disposable container. The reports remain in the checkout.

```sh
docker rm -f "$LAB"
```

## Beta 1 lab results

| Area | Result |
| --- | --- |
| Panorama and HUD | All 48 combinations produced centered, decodable crops with the expected dimensions and normalized EXIF orientation. The ARM playback decoder opened selected outputs. Synthetic live-view tests also checked the placement of the XPan guide, and a separate 28 MP XPan export opened in the emulated viewer. |
| Export and cleanup | Distinct export names were generated. A simulated write failure and cancellation left only completed copies. The source JPEG and SRW remained byte-for-byte identical. |
| Capture and SD fixtures | A JPEG+SRW request waited for a late RAW, and retrying the same request ID triggered a single shutter event. The fixture reported missing RAW, truncated JPEG and a full card. It logged simulated write throughput and burst drain as separate measurements. |
| Web Studio | Chrome at desktop and 390 px widths used a separate simulated camera. The lab checked the portrait XPan guide, recovery after a disconnect, JPEG+SRW gallery grouping and JPEG preview. |
| Update and rollback | The ARM verifier accepted the package signed with the temporary test key. The rehearsal covered trial boot, confirmation, state preservation, scheduled rollback, automatic rollback of an unconfirmed trial and rejection of a reused release sequence. |
| Legacy suite | The broader suite was interrupted by a missing `sdcard/7hack/bin` directory in the clean-checkout installer fixture. The same issue reproduced on the 1.5.4 GM tag. |

The release appendix contains the original logs, synthetic grids, derived JPEGs, screenshots and a sample session report. [Download the evidence appendix](https://github.com/sev7enITA/NX1_7Hack/releases/download/v1.6.0-beta.1/7Hack-1.6.0-beta.1-appendice.zip) · [Read the tagged lab results](https://github.com/sev7enITA/NX1_7Hack/blob/v1.6.0-beta.1/docs/ESITI-1.6.0-IT.md)

## Tests still needed on the NX1

Use a backed-up spare SD card on a Samsung NX1 running official firmware 1.41. Keep the stable card available and follow the [Beta 1 setup and recovery instructions](Public-Beta).

1. **Framing and playback.** Shoot a grid in 3:2, 16:9 and portrait. Compare the rear LCD and Web Studio guides with the exported 65:24 and 21:9 JPEGs. Open each export in camera playback and verify EXIF dimensions, orientation and original JPEG/SRW integrity.
2. **Capture and gallery.** Exercise the physical shutter and Web Studio in JPEG, SRW and JPEG+SRW. Check delayed files, timeout, cancellation, a nearly full and full SD card, and reconnection during a remote shot. Check gallery refresh and pair grouping after single shots and a burst.
3. **SD diagnostics.** Repeat the write and burst tests five times on each of two supported cards. Keep camera settings and scene fixed. Record sustained write throughput and the time from shutter-button release to stable files separately.
4. **Restart and recovery.** Check the menu, selected guide, SSH and Web Studio after cold boot, standby and wake, battery removal with the camera off, and startup without the beta SD card.
5. **On-camera update rehearsal.** When a dedicated signed test package is available, check trial, confirmation and rollback on a 1.41 body running the stable 1.5.4 baseline. Check the menu, physical shutter, JPEG playback and SD readback before and after.

For a report, include the 7Hack and Samsung firmware versions, lens, SD card model and capacity, capture format, steps, expected and observed behavior, and relevant files or session logs.
