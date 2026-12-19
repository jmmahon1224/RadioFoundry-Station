# Station audio alpha — DM-32UV

This is an experimental build for conventional analog FM dispatch monitoring. It is not a replacement for an approved dispatch receiver. Do not rely on the alpha for alerting until reception, squelch and paging are verified against your normal receiver.

- Continuous amplifier: GPIO enable is held while tuned to conventional FM, including closed squelch and ordinary FM scan/dual-watch retunes.
- FM audio uses the existing HR_C7000 codec playback path and closes its playback gate when receive audio is not requested. No change to squelch logic or RF limits.
- DMR/digital, AM, transmit and power-latch shutdown release the station amplifier hold. The normal amplifier users remain unchanged.
- Extra idle power draw and differences in codec playback level/noise are possible.
- This alpha is enabled at compile time (`make BOARD=dm32 STATION_AUDIO=1`). To restore normal routing, clean the build and rebuild with `STATION_AUDIO=0` or return to the known-good upstream firmware. No menu setting or codeplug layout change yet.

## Build and install

The workflow produces the raw application binary and its SHA-256. It does not contain the manufacturer's AMBE codec. Follow upstream's DM32 bring-up and installation instructions for merging your own original firmware codec (or an officially supported application-only update that retains the codec). Do not flash an unmerged image using a whole-image updater if digital voice is needed. Keep a backup of both flashes, your working firmware, stock firmware and codeplug; ensure you can enter recovery update mode before changing the radio.

## Bench test

1. Start at low PA volume, use a known-good independent receiver alongside the test radio. Confirm audio through the radio speaker and PA.
2. On a quiet FM channel the speaker should be silent. On a received signal check the opening and closing transient, level, intelligibility and idle noise.
3. With the debug link, observe `board.amp_users`: bit 0x08 should be set in FM receive even with squelch closed. Existing users may set other bits.
4. Repeat with CTCSS, two conventional FM channels in dual watch, and zone scan. Verify no missed initial alert tones or calls and no retune noise.
5. Confirm volume adjustment, local beeps, digital reception, and shutdown behave correctly. Compare radio temperature and idle current against stock.
6. If audio is distorted, quiet, noisy, or any calls are missed, stop the test and restore known-good firmware.

Only the host-side audio routing test has been run before publication; the physical radio and the resulting firmware must be tested.
