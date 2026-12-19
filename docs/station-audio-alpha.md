# DM-32UV Station Alpha 2

Settings > Sound > Monitor/Scanner defaults to On. Off restores upstream handheld FM routing. The choice is saved in sound_flags bit 2 (set means Off). Changing it requests a retune, so change it between calls. Dual watch remains a separate control.

With Monitor/Scanner on, keep the speaker amplifier on in analog FM receive and the speaker on the codec path. Close FM playback before tuning, suppress the modem setup's temporary playback enable, and avoid rewriting unchanged playback gain. No added squelch delay. The feature does not change transmit permissions or channel programming.

Use the original stock backup for codec merging. Keep the Alpha 1 installer for rollback. Bench test independently of station alerting at low volume.

1. Confirm the setting survives a restart in each position. Re-enable it for the remaining tests.
2. Compare idle audio on one channel and on two FM channels in dual watch for at least 15 minutes each. Compare with Alpha 1.
3. Compare initial paging tones and speech with a separate receiver. Check volume, squelch, idle noise, local beeps and battery temperature. Stop using the test build if calls or tones are lost.
4. Record the active channel, receive indicator and any clicks during silent retunes. Report whether they occur on the internal speaker or only through the PA.
