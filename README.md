# Advanced Audio Processing for SDR# — experimental preview 0.3.1

Preset-driven listening EQ for SDR# 1922 Beta on Windows x64 / .NET 10. Includes a traditional 15-band equalizer, MW/FM/NOAA Weather Radio presets, custom presets, A/B comparisons, quadrature listening modes, sideband preference, Pan and experimental mains-related pulse repair.

## Install

1. Close SDR# and extract the **preview ZIP** into the folder containing `SDRSharp.exe`.
2. The plugin belongs at `Plugins/SDRSharp.AudioEQ/SDRSharp.AudioEQ.dll`. Keep one copy. Store backups outside SDR# and its Plugins folders.
3. Start SDR#. Open **Menu → Plugins → Audio : Advanced Audio Processing** and check **Enabled**.
4. Choose a preset in the compact panel, or select **Show Advanced Audio Processing** for the full controls.

The plugin starts disabled on first use. Enabled state, A/B tones, custom presets, Pan, trim and window preferences are saved on normal SDR# exit. It does not start the receiver or choose its frequency, mode or bandwidth.

Existing Audio EQ users: replace the same `SDRSharp.AudioEQ.dll` with this build. The internal filename and settings key stay the same so saved presets carry forward. Keep one DLL copy.

## Compact and full controls

The docked compact panel provides Enabled, preset selection, **Listening mode directly beneath Preset**, Pan with **L / C / R** shortcuts, output trim, and Show/Hide. Both listening-mode selectors stay synchronized. Switch back to Native audio or to a sideband mode after turning Neural NR off without opening the full interface. The same five modes and NNR compatibility rules apply in both places.

Hiding the full window leaves processing and the compact controls working. Clear **Use compact Show/Hide panel** to dock the full interface instead. The full window can be resized; smaller windows scroll to reach the remaining controls.

The 15 vertical sliders cover **25, 40, 63, 100, 160, 250, 400, 630 Hz, 1, 1.6, 2.5, 4, 6.3, 10 and 16 kHz**, with ±12 dB adjustment. Neighboring bands overlap, so multiple sliders contribute to the resulting response. The individual slider labels are gain settings, not measurements of the entire response.

**Low cut / High cut** are second-order filters; 0 turns a cut off. Nonzero low cuts below 25 Hz normalize to 25 Hz; nonzero high cuts below 100 Hz normalize to 100 Hz. The low cut stays below the high cut. **Preamp** provides up to 18 dB of attenuation before EQ.

Edits change the active tone slot. Enter a custom name and choose **Save As…** to retain it in the preset list. Factory presets stay intact. Duplicate names receive a number. Choose **Flat** for neutral tone controls.

## Presets

These are starting curves for listening trials, rather than validated intelligibility improvements:

| Preset | Intended use |
| --- | --- |
| MW — Graveyard | Reduce low-frequency roar and upper-frequency hiss, with restrained speech emphasis |
| MW — Clear Speech | Reduce boom and muddiness while retaining speech detail |
| MW — Weak Signal | A narrower speech-focused listening band |
| MW — Full Sound | Warmth and available detail for programming and music |
| MW — AM Stereo | Tone shaping of stereo audio already decoded by the receiver chain |
| MW — Talk | Comfortable speech listening |
| FM — DX Speech | Speech emphasis and reduced hiss |
| FM — Music | Gentle shaping while retaining stereo |
| NWR — Clear Voice | Reduce rumble and upper-frequency harshness |
| NWR — Weak Signal | A narrower voice-focused listening band |

EQ cannot separate voices occupying the same audio frequencies or restore detail removed by the receiver filter. Graveyard is an EQ/filter preset; it does not perform station separation or adaptive noise reduction. AM Stereo does not decode C-QUAM or create missing stereo information.

## A/B and bypass

**A** and **B** hold independent tone settings. Select a slot to hear and edit it. **Copy to other slot** copies the active tone to the other slot. Preset changes, slider edits, A/B, EQ bypass, Pan and output trim use short transitions.

**RMS level match** compares each tone's stereo energy against the incoming audio and adjusts it, with about a one-second averaging time and a ±12 dB correction limit. This makes comparisons less dependent on simple gain changes. It is an energy match, not a perceptual-loudness or speech-only match; noise and changing programming affect it. Disable it to hear the preset/preamp gains without normalization.

**Bypass EQ** bypasses only the tone filters: listening presentation, sideband preference, pulse repair, Pan, output trim and peak protection retain their settings. Uncheck **Enabled** to disable every AAP processing stage.

## Pan and receiver comparisons

At **Center**, the selected listening presentation retains its left/right routing. Moving Pan toward **L** or **R** progressively folds the selected listening mix into that ear; at the endpoint the opposite ear is silent.

The full window offers two explicit single-ear mixes:

- **Sum:** `(L+R)/2`, the default.
- **Difference:** `(L−R)/2`, useful when binaural/phase relationships make Sum lose audio.

These are audio-channel combinations, not LSB/USB selection. Stereo or binaural phase differences can cancel content in either combination. The center position bypasses this fold and preserves the selected listening presentation. Single-ear level depends on the source's channel correlation; use output trim to match your external receiver.

For the Kiwi comparison workflow, select **L** here and route the Kiwi to the right ear in its own player, then adjust **Output trim** manually. This plugin controls only the audio within its SDR# instance. Pan and trim stay fixed when changing presets, A/B slots or EQ bypass.

For predictable left/right routing, leave SDR#'s own downstream pan centered. Windows output settings and other audio processors can also change the result.

**Protect output peaks** applies the same gain reduction to both channels when needed to keep this plugin's output within ±0.98, with an 80 ms release. The meter is before SDR# volume and downstream processing. Those later stages can still change levels. Disable protection if you want an unprotected output for comparisons.

## Listening presentation — new in 0.2.0

The **Listening mode** selector works at Pan Center. It is separate from the single-ear Sum/Difference selector, which acts only when panning.

| Mode | Input and intended use |
| --- | --- |
| Native audio | Retain processed stereo/binaural L/R. In native DSB with Binaural on, L is LSB and R is USB. |
| Audio quadrature · I / Q | Derive an analytic pair from processed mono audio, including the output of Audio Neural NR. |
| Audio quadrature · I+Q / I−Q | Rotate that analytic pair into a different left/right listening presentation. |
| Sideband I / Q · Neural NR off | Reconstruct a complex listening pair from native DSB/binaural LSB and USB audio. |
| Sideband I+Q / I−Q · Neural NR off | Rotate the reconstructed sideband pair into sum/difference presentation. |

**With Audio Neural NR enabled, start with either Audio quadrature mode.** Native Communications Heavy NR supplied identical mono L/R in the tested host. Mono has already lost the separate sideband information; audio quadrature creates a phase-based listening presentation, not recovered RF information or genuine stereo. It can give the ears a different presentation but is not a station separator or noise reducer.

**Sideband modes require DSB + Binaural and Audio Neural NR off.** These reconstruct from post-demodulation sideband audio; they do not expose original receiver I/Q. If those conditions are unavailable, the plugin uses Native and displays the reason. Your requested mode is retained so it can resume when conditions allow. The native Audio Neural NR status is checked every 500 ms; other plugins that collapse or alter stereo cannot be detected automatically.

**Sideband preference** operates in DSB + Binaural before Audio Neural NR: move toward LSB to reduce USB, or toward USB to reduce LSB, by up to 6 dB. The preferred side remains at unity gain; the other is attenuated. Center is equal weighting. In other receiver modes, preference is inactive. RMS matching later in the chain may compensate for the overall level change.

All enabled listening modes, including Native and EQ bypass, have the same presentation delay to keep mode changes aligned: approximately **23.2 ms at 44.1 kS/s and 21.3 ms at 48 kS/s**. The meter reports the actual delay. Full plugin disable removes this stage. This extra latency matters when matching SDR audio to an external Kiwi receiver.

## DSB, binaural and CCC

EQ, presentation, Pan and output protection run on **MonitorAF** after demodulation, de-emphasis and native Audio Neural NR. Sideband preference runs at **FilteredAudioOutput**, after the SAME decoder's DemodulatorOutput / PreAF taps and before native Audio Neural NR. Both stages are downstream of native CCC; neither changes its IF/IQ input or sets tuning, mode, bandwidth or CCC parameters. DSB and binaural can remain enabled.

Native validation includes a controlled two-station AM fixture at 9.650 kHz DSB bandwidth, measured at a read-only PostIF tap with CCC active, plus native playback of a supplied MW recording. See `VALIDATION.json` for measured rejection and wanted-signal changes. This does not establish an intelligibility benefit or guarantee compatibility with every third-party audio processor.

## Power-line pulse repair — experimental in 0.3.0

Pulse repair is **off by default**, including when upgrading. In the full window, check **Power-line pulse repair (experimental)**. Select the local mains frequency: **60 Hz** for North America or **50 Hz** where applicable. Start at **Sensitivity 50%**, allow about **two seconds** to learn after tuning, then compare the same passage with the pulse checkbox off and on. The checkbox operates independently of EQ presets, EQ bypass and listening presentation; the main Enabled checkbox disables everything.

The first version supports **AM, DSB, LSB and USB**, at a **channel IQ rate of 8–96 kS/s**. This is the decimated channel rate, not the receiver's full sample rate or sound-device rate. Unsupported modes/rates pass through unchanged and the full window explains the bypass. There is no automatic detector-mode change; DSB, Binaural, CCC, Neural NR and audio quadrature can remain in use.

The detector learns how short-term complex-IQ changes vary across the doubled mains cycle (100/120 Hz), then looks for unusually large short events in its stronger phase regions. Periodicity alone does not trigger a repair. A phase-diversity guard rejects nearly one-dimensional IQ changes, protecting coherent AM modulation; this conservative guard can also leave some coherent electrical impulses untreated. Accepted regions are reconstructed with bounded, eighth-order forward/backward prediction from nearby IQ; an unstable prediction falls back to bounded endpoint interpolation. The maximum region is 0.7 ms plus six samples of padding, and accepted repair starts share a 12% time budget per 250 ms block. Long or continuously corrupted regions are not replaced wholesale.

Processing runs at **PreIF**, after channel translation/decimation and before the channel filter and native CCC. It affects this listening channel and its subsequent demodulation/decoder taps. Original wideband IQ recording and Live Rewind samples remain untouched. Disabling it removes its extra delay; enabling adds a few milliseconds (reported separately from the audio presentation delay). Tuning or changing rate restarts learning. Timing discontinuities when toggling can require native CCC to settle again: recovery took about ten seconds in the controlled fixture. When comparing with CCC in use, allow 10–15 seconds after a toggle and watch its native lock status. Other signals can settle differently.

The readout shows **mains-pattern contrast in dB**, recent **repaired sample percentage**, and **delay in ms**. Contrast is the strongest learned phase-bin power relative to the mean of all bins. It is not a source-identification confidence score. No activity may mean there are no eligible short bursts; increasing sensitivity cannot recover information lost to receiver overload.

The supplied dry-weather sample has a common mains-related signature on separated MW channels, consistent with arcing. This does not prove a utility fault: other electrical sources can follow mains timing. The [ARRL power-line noise FAQ](https://www.arrl.org/power-line-noise-faq) describes the characteristic twice-mains burst pattern. This is an independently implemented experimental repair algorithm, not a general noise suppressor or a guaranteed intelligibility improvement. It can alter wanted modulation during repaired regions; lower sensitivity or disable it if speech becomes rougher or new artifacts appear.

**Hum/beat-tone removal and router-specific suppression are not included.** EQ presets remain tone curves; the new pulse stage is separate from them.

## Audio rate and recordings

The processor follows the actual audio-device rate, supporting **8–192 kS/s**. Unsupported rates pass through unchanged. EQ centers at or above 45% of the rate are omitted and their sliders are disabled; high cuts beyond that usable range are omitted. The received signal and SDR# filter can impose a much narrower bandwidth than the sound-device rate. At 192 kS/s, the native float filter's lowest band has slightly less accurate gain than at normal 44.1/48 kS/s rates.

IQ/baseband recordings retain their original samples. Listening EQ does not become part of those IQ files. The development comparison WAVs were captured by a separate MonitorAF hook registered after this plugin. Existing audio recorders can tap before it; their recording of processed EQ has **not** been verified. To record the final listening result, use an external recorder configured for the SDR# output device's loopback audio, and check a short bypass/EQ recording before relying on a scheduled capture. Loopback can include other apps sharing that device.

## Preview validation

`VALIDATION.json` identifies this release's tested DLL and native results. The 0.3.1 checks cover the new compact selector, synchronization with the full UI, native NNR on/off gating, retained listening/tuning settings and actual restart persistence inside SDR#. The audio and pulse-repair algorithms are unchanged from 0.3.0; earlier DSP validation is historical evidence, not a repeated test of this DLL. This update does not revise the experimental RFI reducer.

Live hardware, long listening sessions and real FM/NWR auditions remain to be tested. Please compare Graveyard, Clear Speech and Weak Signal against EQ bypass on the same difficult reception, with RMS matching on, and report whether IDs become easier to understand or whether the tone is too thin/harsh. Presets can then be refined from those listening results.

## Source

The **source ZIP** is for developers. Place its `AudioEQ` and `Shared` folders beside `lib` in Airspy's VDK. Follow the VDK runtime setup instructions for `AudioEQ/sdrsharp`, then run `dotnet build -c Release` from the AudioEQ project with the .NET 10 SDK. The source includes the shared window host used by the plugin.

SDR#, VDK reference binaries, receiver settings, recordings and development probes are excluded. The included VDK license applies to the template-derived code and is retained in both packages.
