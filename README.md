# Volvo Sensus Homebrew Repository

Add this repository in Homebrew:

`mrban2011-pixel/volvo-sensus-repo`

Volvo Sensus is a Vietnamese Volvo-style fork of Android Auto+ for Volvo
Sensus IHU 3.2, with Google Maps navigation, Vietmap Live warning
integration, Gemini button, driver-display map/music, HUD turn-by-turn
(off by default) and remote-access client.

Current release: **3.6.0-vi21**, versionCode **81**, plus Volvo Sensus CarPlay **1.0.17-vi2**, versionCode **58**, based on Android Auto+
3.6.0 with the experimental HUD guidance from Android Auto+ beta 3.8.0
separated onto the stable base. HUD is off by default and has not yet been
verified in a real car. All pages use one Scandinavian light theme. The
floating Gemini button on the map is a small fading edge tab; it calls the
Android Auto assistant (`session_voice()`), not Gemini Live on the phone.
Gemini Live needs a separate phone companion and is not claimed as working.

vi16 selectively adds four upstream fixes: spoken directions are heard
without music first, after reconnect and after a call; the microphone is
opened as the car's own Android Auto does instead of being claimed; the
live DIM map no longer blinks black at day/night changes (Auto requires a
stable 10-second signal); and DIM map zoom is adjustable from 60% to 170%
(density changes at the next connection). It does not include the
experimental `live_map_touch` pinch test, wireless/tile DevRepo changes or
IHU 3.0 work.

Install/update through Homebrew Apps. Keep the previous Android Auto+
package available for rollback. Back up NOR+eMMC before first installation
and before enabling HUD.

Source corresponding to the binary is published at
`source/volvo-sensus-3.6.0-vi21-source.zip and source/volvo-sensus-carplay-1.0.17-vi2-source.zip`. Upstream:
aaayd/SensusAndroidAutoPlus. License: GPL-3.0.

## Backup tool

`tools/sensusprobe-rh/` is the current backup tool: an unmodified copy of
SensusProbe RH from pengee/sensus-apps (MIT, pengee), with Vietnamese safety
notes, SHA-256 sums and the upstream license. It contains the current
Homebrew/SPAppstore zip (ApplicationVersion 2) and the upstream RH VBF
(letters RH, ApplicationVersion 1). It is not part of the Volvo Sensus
Homebrew catalog. `tools/sensusprobe-rd/` is the older RD copy, kept only
for history/rollback reference. Restore/write-back from a capture is not
proven.
