# Advanced Audio Processing for SDR# — Studio preview 0.8.1

Preset-driven listening EQ for compatible SDR# 1922 Beta / .NET 10 interfaces. The DLL is AnyCPU; Windows x64 SDR# is recommended. AnyCPU is not a guarantee of reliable 32-bit operation. Includes a traditional 15-band equalizer, MW/FM/NOAA Weather Radio presets, custom presets, A/B comparisons, quadrature listening modes, sideband preference, Pan and experimental model-based impulse repair.

## Install

1. Close SDR# and extract the **preview ZIP** into the folder containing `SDRSharp.exe`.
2. The plugin belongs at `Plugins/SDRSharp.AudioEQ/SDRSharp.AudioEQ.dll`. Keep one copy. Store backups outside SDR# and its Plugins folders.
3. Start SDR#. Open **Menu → Plugins → Audio : Advanced Audio Processing** and press the **Processing** power button.
4. Choose a preset in the compact panel, or select **Show AAP Studio** for the full controls.

The plugin starts disabled on first use. Enabled state, A/B tones, custom presets, Pan, trim and window preferences are saved on normal SDR# exit. It does not start the receiver or choose its frequency or bandwidth. The new synchronous modes require DSB and temporarily manage its carrier-lock, Binaural and Anti-Fading settings as described below.

Existing Audio EQ users: replace the same `SDRSharp.AudioEQ.dll` with this build. The internal filename and settings key stay the same so saved presets carry forward. Keep one DLL copy.

## Installed version

**0.8.1.0** is visible in both the compact docked panel and full interface, and in the floating-window title and Show/Hide caption.

## New in 0.8.1: Pulse Repair follows narrow bandwidths

A 2 MS/s recording can feed the IF repair at **7.8125 kS/s with a 6 kHz
filter**, or **15.625 kS/s with a 7.410 kHz filter**. Version 0.8.0 bypassed
the former because it was below its 8 kS/s input guard. The repair was enabled
but not processing. It could also retain stale activity values from a
previously supported rate.

Pulse Repair now accepts channel IQ at **1–192 kS/s**. Streams below 8 kS/s
are automatically resampled up to a suitable processing rate and back, without
changing SDR#'s bandwidth, center frequency or mode. In the tested 2 MS/s
case, both 3.90625 and 7.8125 kS/s use the established 15.625 kS/s engine.
Wider accepted streams can use a larger analysis frame. Existing 8–96 kS/s
processing paths retain their previous behavior. These are **channel IQ rates**,
not the full recording/receiver sample rate.

The Noise Repair card reports the automatic processing rate, added delay, or
the actual unavailable input rate. Invalid/bypassed rates no longer display
stale repair activity. Changing bandwidth rebuilds the repair automatically;
allow it to relearn briefly. Start around **50–75%**. Rate adaptation adds
latency at narrow settings, which the display reports; changing path delay can
require native CCC to settle again.

Native x64 SDR# tests cover the supplied converted Outer Banks file at filters
from 1 to 96 kHz and controlled wanted AM plus impulsive interference. See
VALIDATION.json for exact cases and scope. Processing support is not a promise
that every noise source disappears at every bandwidth. Very narrow filters
already smear impulses and discard useful noise-reference information. Very
wide inputs also need representative field tests. Extreme 100% settings can
affect wanted modulation, including clean control signals; moderate settings
preserve the tested controls much better. Filtered carrier-reference engines,
Buzz Kill and other independent processors retain their own rate limits.

## New in 0.8.0: live EQ spectrum and filtered carrier references

**Live audio** on the Equalizer page overlays actual incoming and outgoing AAP audio on the calculated gold EQ curve. Gray-blue **IN** and cyan **OUT** use the same right-hand **dBFS** scale; gold uses the left-hand **dB gain** scale. It is a frequency spectrum, not a time waveform. Stereo channels are combined as power, so opposite-phase binaural audio does not disappear through a mono sum. Input is aligned with AAP's fixed presentation delay for comparison. EQ filter phase, RMS matching, listening presentation, Pan, output trim and peak protection can all affect the actual output; gold remains the calculated tone/trim response, excluding dynamic matching/protection and listening effects.

The live display starts enabled, is remembered, and can be switched off for the response-only view. Analysis/capture stops when Studio is hidden or the EQ tab is not selected. With AAP processing off, the display can still compare native passthrough audio. Pausing playback retains the last traces with a no-fresh-audio label. The shared spectrum scale is derived from the incoming audio and is independent of the gold gain scale. Each plotted log-frequency bucket shows its strongest measured FFT bin; this is not an SNR meter or a noise-only measurement.

On **Listening modes**, select SAM, SAS or COH2-style, then choose **Carrier reference**:

- **Native · SDR#** is the default and retains the established native carrier-lock path.
- **Paired FIR · experimental** filters a narrow reference from channel IQ and explicitly delay-aligns the signal before unit-magnitude complex derotation.
- **FFT smooth · experimental** uses a native FFT reference filter with H6a-inspired unwrapped phase interpolation across hops. It preserves signal magnitude at that seam. This is an adaptation for SDR# and is not a complete port of Linrad's receiver or FFT/H6 pipeline.

Start with **100 Hz** reference width. The 20–300 Hz setting is nominal: FIR and FFT transition shapes differ. Narrower references reduce the range of offsets they can follow and take time to settle. Tune to the desired carrier first; selecting a reference does not separate co-channel programmes. Carrier fades, noise and a competing carrier inside the reference band can still give a poor result. Compare the same passage in Native, FIR and FFT rather than assuming one is always better.

Both experimental references operate in **DSB**, after native AM CCC and before demodulation/audio Neural NR, using channel IQ at **8–96 kS/s**. SDR#'s own carrier locker is temporarily disabled for these references so the signal is not locked twice. Leaving the synchronous family, disabling AAP or closing SDR# restores the DSB flags still owned by AAP; manual overrides are respected. Unsupported rates fall back to the native reference. The receiver is not retuned and its IF bandwidth/CCC settings are preserved. Changing reference/width, tuning or starting a stream resets reference history and can briefly interrupt audio.

The status reports acquisition, reference coasting and added **IF delay**. Coasting detects a reference magnitude collapse relative to recent history and continues the last phase/frequency estimate; it is not a verified RF-lock flag, SNR or station-ID confidence. Added delay depends on input rate/filter construction and is reported separately from AAP's audio presentation delay. SAM remains mono with Neural NR; SAS/COH2-style retain the existing mono fallback when native Audio Neural NR has collapsed the sidebands. The compact panel identifies an active FIR/FFT reference while keeping its existing controls.

The successful 0.7.2 power-line stream conditioning and all existing EQ, Pan/L-C-R, sideband preference/Equal, custom-preset deletion, Buzz Kill and drifting-interference controls are retained. The new references remain experimental; neither is a station canceller, broadcast-stereo decoder or guaranteed weak-speech improvement.

### 0.8.0 validation

The Release build completed with zero warnings and errors. Each new reference passed 52 native SDR# checks in the current 1922 host, covering settings ownership, supported-mode fallback, actual Baseband File Player playback, native AM CCC, Neural NR and calibrated live EQ capture. Controlled CCC rejection remained above 50 dB with wanted IF level within 0.2 dB; this is a fixture result, not a field-cancellation claim. Thirty native controlled carrier cases cover clean, offset, weak, fading and co-channel inputs at three reference widths, with finite output and zero measured steady managed allocation. Clean restart retains the new preferences. The dark and light Studio layouts were visually inspected.

An isolated March 1922 beta also passed the FFT-reference playback/CCC compatibility suite, without Neural NR (that host does not include it). Its COH2 reconstruction has an existing one-audio-sample L/R phase skew in the tested path: approximately 27 dB separation at 700 Hz and 19 dB at 1.7 kHz, with both Native and FFT references. The current host passes the stricter 40 dB controlled separation floor. The March compatibility check uses an explicitly lower 15 dB floor; it must not be read as matching the current host. For the best COH2 channel separation, use the current SDR# build. SAM and SAS playback are also checked. Pulse-repair DSP and its 0.7.2 rate adapter are unchanged.

These checks establish integration, calibration and bounded operation, not improved weak-speech intelligibility or superiority to Native. Physical live receivers, long sessions, every rate/DPI combination and real-world carrier fades remain field tests. See VALIDATION.json for the tested binary and exact scope.

## New in 0.7.2: automatic Pulse Repair stream conditioning

Pulse Repair now uses the incoming IQ rate and selected IF bandwidth to recognize an unnecessarily broad channel stream. Older SDR# beta builds can provide 57 kS/s at a 7.410 kHz bandwidth, while newer builds provide 14.25 kS/s. That wider input can make the same repair settings behave differently.

For an oversized stream, AAP uses SDR#'s native IQ resampler to narrow the input, runs the existing pulse-fit and predictive stages at the appropriate lower rate, and restores SDR#'s original stream rate and sample count. Normal-width streams retain the existing direct processing path. This follows bandwidth/rate changes automatically and preserves the full selected passband, including LSB/USB. No extra setting is required. Disabling Pulse Repair bypasses the entire stage; saved raw IQ is unchanged.

The module shows **Auto · 14.25 kS/s**, for example, when conditioning is active. **Status details** lists input/repair rates and total delay. In the tested March-beta KWRT case total delay is approximately **43.3 ms**, about 7.4 ms more than the direct repair path. A bandwidth/rate change or enabling the stage resets its history and can briefly interrupt audio. Unsupported input rates/modes or incompatible resampler framing are reported as bypassed.

Native checks cover the supplied October 13 KWRT passage at **1370 kHz, DSB / Native Audio, 7.410 kHz**, strengths 50/61/75/100%, and UI selection at 61%, in both March and New 64bit hosts. At 61% the older host's largest captured audio peaks fall by roughly 3 dB while overall RMS changes by less than 0.4 dB. These are mixed-audio measurements, not a noise-only or intelligibility score; remaining pops and wanted speech still need listening comparisons.

Sixteen controlled native cases cover clean AM modulation and added pulses at 14.25/57/64/96 kS/s, including a strong out-of-band AM neighbor. Tested clean-tone gain error is below 0.4 dB, with no non-finite output, adapter framing failures or measured steady managed allocation. Rate/bandwidth transitions and disabled sample preservation pass. The newer 14.25 kS/s path is unchanged in the recorded comparison. This does not claim a new CCC/Neural NR benchmark or complete removal of every noise source. See `VALIDATION.json` for the exact release-binary checks.

## New in 0.7.1: Studio presentation and narrow-dock fixes

The compact panel places Preset and Listening Mode on separate full-width rows. Selected listening modes use shorter closed labels; the open list and hover text retain the full descriptions. The launcher caption is shortened to AAP Studio. Slider handles, tracks, buttons and selectors now share Studio's gold accent and theme-aware surfaces.

The full interface restores horizontal navigation dividers, clearly marked tabs, shaded rounded repair modules, slim sliders and cleaner graph typography. Listening Modes includes separate **L / R routing cards** that update with the effective mode, including synchronous mono, split sidebands, I/Q, sum/difference presentations and native/Neural NR fallback. Pan annotations show when a channel is being mixed or muted. These cards describe routing; they are not audio-level meters or a measurement of stereo separation. The underlying processing is unchanged.

Each noise-repair module retains its existing settings. **Status details** expands the original selectable readout, keeping engineering diagnostics available without filling the normal view. Help tips wrap into small readable boxes, and clicking ? still opens a persistent explanation. Read-only repair spectra use one common vertical range derived from the unmodified input frame; changing Before/After/Removed views does not rescale the output independently. In 0.7.1 the EQ response was a calculated transfer curve only; 0.8.0 adds the optional live audio overlay described above.

## New in 0.7.0: Studio interface

Studio groups controls into **Equalizer**, **Listening**, and **Noise repair**. Universal power, A/B, Copy, EQ bypass, RMS level match, peak protection, preamp and output trim stay above the tabs. Power-icon buttons replace the master and repair enable checkboxes. The native SDR# theme is respected, with a contrasting gold accent for custom drawings.

All eleven factory presets, eight listening modes, numerical low/high cuts, custom presets and existing audio processing remain available. **Delete Custom** appears only when a saved custom preset is selected. Its confirmation preserves the current A/B tone values. **Sideband preference** remains separate from Pan and has an **Equal** reset; Pan retains its slider and one-click **L / C / R**. Buzz Kill retains **Narrow / Wavering Buzz**, **Auto / 50 / 60 Hz**, depth and its own **Relearn**.

Small **?** buttons show advice on hover or keyboard focus; click one to keep the explanation open. Pulse-repair help recommends starting at 50%, using 50–75% for normal cleanup, and reserving 80–100% for extreme interference.

The EQ plot computes the actual native tone-filter impulse response at the current audio rate. Before audio starts it uses a labeled 48 kS/s calculation. The shaded curve includes preamp, EQ, cuts and trim, but excludes dynamic RMS matching and output protection. It cannot restore audio outside the receiver's IF bandwidth.

Noise Repair offers live **Before**, **After**, **Overlay** and **Removed signal** spectra for the selected repair. Choose power-line pulses or drifting interference at the IF stage, or Buzz Kill at the audio stage. Buzz Kill can display either input channel (LSB/USB in native DSB binaural/SAS). Read-only display taps surround the selected processor; they do not modify the recording or receiver samples. Fixed frame delay is aligned for IF comparisons. The removed spectrum is calculated from the sample difference, not by subtracting two dB traces; it can contain wanted detail and filter phase changes. It is a diagnostic display, not an isolated noise estimate or a speech-quality score. These spectra are not an audio audition of the removed signal.

The repair plot uses a shared input-derived level scale and labels the current sample rate/bin spacing. With no running input, an inactive repair or stale input, it says so. Repair display analysis runs only while the full Noise Repair panel is visible; hiding Studio does not disable any repair. The original 0.7.0 UI release did not include the research carrier-reference engines; see 0.8.0 above for the new experimental choices.

### 0.7.1 validation

The Release build completed with **zero warnings and errors**. An isolated native SDR# 1922 instance passed 93 control/capture checks, including aligned full-width selectors at a 250-pixel dock width. Clean restart retained the custom preset, selected tab and processing preferences. Native mouse selection, slider click/wheel/keyboard behavior, reactive L/R cards and the dark/light surfaces were inspected. The eleven DSP/settings sources are byte-identical to 0.7.0; this is a presentation update. Long runs and every DPI scale remain field-test work. See `VALIDATION.json` for the exact tested binary and scope.

### Previous 0.7.0 validation

The Release build completed with **zero warnings and errors**. Inside an isolated native SDR# 1922 instance, 91 checks cover controls, factory-preset protection, custom preset save/delete APIs, retained A/B values, all listening choices, Pan/sideband independence, Equal reset, COH2 bypass, Buzz Kill style/family, master power and comparison taps. A known 17-sample delay fixture verifies display alignment; varied callback lengths produce no measured steady tap allocation. Actual Baseband File Player playback uses a 20-second excerpt from the supplied December 8 recording at **670 kHz, DSB/SAS, 7.410 kHz**. All three selected repair displays receive finite data with no graph-render exception. No hum pattern was acquired in that excerpt, so its zero input/output difference is expected; this is not a new hum-removal benchmark.

A clean restart retains the custom preset, selected tab, Pan, sideband preference, pulse strength and Buzz Kill style. Actual native mouse selection of Flat updates both the sliders and response plot. The EQ, Listening and Noise Repair pages and clickable pulse-help explanation were visually inspected in the native dark theme. The existing DSP/settings source files are byte-identical to 0.6.2. This release does not claim a new weak-signal improvement or a new RF/CCC benchmark. Long sessions, all DPI settings, older beta snapshots and light-theme visual inspection remain field-test work. See `VALIDATION.json` for exact scope and the tested binary hash.

**0.5.1 fixes preset choices reverting to the previous EQ.** Mouse/keyboard selections now apply on the dropdown's user-commit event before its close refresh. This applies to the compact panel and EQ tab, in Native audio and the other listening modes. Existing presets and noise-repair processing are retained.

## Drifting-interference repair

Open **Targeted Noise Repair → Drifting interference repair (experimental)**.
Enable **tracking interference repair**, leave **Interference side** on **Auto · both sides**, and start at **50%**. Allow 1–2 seconds to acquire a patch. **Below / Above tuned frequency** restrict processing to the chosen side; **Relearn** clears the current estimate. The new repair defaults off and saves its settings on normal exit.

This targets persistent, localized interference bands that wander in frequency, such as the supplied electronic-noise examples. It searches for broad asymmetric excess relative to the opposite sideband and nearby background, follows one eligible patch per side, and attenuates the affected IQ bins before demodulation. It does not identify the emitting device or reconstruct missing programme audio.

- **Strength** limits the cut: up to 15 dB at 50%, 22.5 dB at 75%, and 30 dB at 100%. Actual attenuation is also limited by the estimated background and mirror-sideband energy. Increasing strength may have little further effect after that estimate becomes the limit.
- The inner **±1.5 kHz** is protected. Candidate patches are approximately **150–1,750 Hz wide**, within the available channel and overlapping the listening passband. Broad noise across the whole channel, low hum and brief impulses use different repair models.
- Intended for AM broadcasts in **AM, DSB, LSB or USB**, at an IF rate of **8–96 kS/s**. It bypasses unsupported modes/rates, including WFM, NFM and RAW. It follows receiver bandwidth changes and relearns after tuning, mode, source-start or rate changes.
- The readout shows acquired offsets and widths, the maximum applied cut, and added framing delay. “No eligible asymmetric patch” is a valid result. It does not establish that the channel is interference-free.
- Carrier and mirror-sideband checks reduce false detections, but selective fading, stereo/sideband asymmetry or sustained programme features can still resemble interference. **Wanted speech/music within an attenuated patch can be reduced too.** Compare with the repair off; use Below/Above if Auto selects an unwanted patch.
- Runs before audio processing, so it can feed Native Audio, SAS/SAM/COH2-style and Audio Neural NR. It does not change the selected mode, frequency or bandwidth. Native AM CCC remains available; its cancellation depth has not been remeasured for this new combination.
- Independent of EQ bypass, pulse repair and hum repair. Master AAP disable turns it off. It does not edit IQ files or apply its mask to the RawIQ recording stream.

At the tested 23.046875 kS/s rate its additional framing delay is about **44 ms**, including at 0% strength while enabled. Off removes the stage. Switching the stage or relearning can briefly interrupt the delayed audio.

Initial controlled and recorded-IQ measurements accompany the ZIP in `VALIDATION.json`. Recorded-band energy reduction measures a mixture of wanted content and interference; it is not a verified intelligibility score. Physical live receivers, other interference sources and long unattended operation require field testing. Keep this feature experimental.

## Compact and full controls

The docked compact panel provides Enabled, preset selection, **Listening mode directly beneath Preset**, Pan with **L / C / R** shortcuts, output trim, and Show/Hide. Both listening-mode selectors stay synchronized. Switch back to Native audio or to a sideband mode after turning Neural NR off without opening the full interface. The same eight modes and NNR compatibility rules apply in both places.

Hiding the full window leaves processing and the compact controls working. Clear **Use compact Show/Hide panel** to dock the full interface instead. The full window can be resized. Universal controls stay above the tabs while each tab scrolls independently:

- **Header:** installed version, Enable, A/B, Copy, RMS level match, output peak protection, EQ bypass, Preamp, Output trim and level meter.
- **EQ:** presets, 15-band sliders, low/high cuts, Save As and Delete Custom.
- **Listening Modes:** SAM/SAS/COH2-style, audio/sideband quadrature, Pan, sideband preference and single-ear mix.
- **Targeted Noise Repair:** independent power-line pulse repair, drifting-interference tracking repair, and hum/buzz repair, each with its own enable, strength and live status.

The last selected tab is saved on normal exit. **Preamp (active A/B)** remains part of the selected tone and its saved preset; it is placed in the header for convenient access, not changed into a separate global gain. Output trim remains global. Hiding the full window or changing tabs does not disable processing.

The 15 vertical sliders cover **25, 40, 63, 100, 160, 250, 400, 630 Hz, 1, 1.6, 2.5, 4, 6.3, 10 and 16 kHz**, with ±12 dB adjustment. Neighboring bands overlap, so multiple sliders contribute to the resulting response. The individual slider labels are gain settings, not measurements of the entire response.

**Low cut / High cut** are second-order filters; 0 turns a cut off. Nonzero low cuts below 25 Hz normalize to 25 Hz; nonzero high cuts below 100 Hz normalize to 100 Hz. The low cut stays below the high cut. **Preamp** provides up to 18 dB of attenuation before EQ.

Edits change the active tone slot. Enter a custom name and choose **Save As…** to retain it in the preset list. Factory presets stay intact. Duplicate names receive a number. Choose **Flat** for neutral tone controls.

**Delete Custom…** sits beside Save As in the full interface. Select a saved custom preset, choose Delete Custom and confirm. Factory presets cannot be deleted. The saved entry disappears from both preset selectors; current A/B tone settings keep playing unchanged. If a slot was using the deleted preset, its selector reads **Current EQ (unsaved)**. Use Save As to keep that tone again under a new name. Preset changes are retained on normal SDR# shutdown/restart.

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

## Listening modes

The **Listening mode** selector works at Pan Center. It is separate from the single-ear Sum/Difference selector, which acts only when panning.

| Mode | Input and intended use |
| --- | --- |
| Native audio | Retain processed stereo/binaural L/R. In native DSB with Binaural on, L is LSB and R is USB. |
| Audio quadrature · I / Q | Derive an analytic pair from processed mono audio, including the output of Audio Neural NR. |
| Audio quadrature · I+Q / I−Q | Rotate that analytic pair into a different left/right listening presentation. |
| Sideband I / Q · Neural NR off | Reconstruct a complex listening pair from native DSB/binaural LSB and USB audio. |
| Sideband I+Q / I−Q · Neural NR off | Rotate the reconstructed sideband pair into sum/difference presentation. |
| SAM · synchronous AM mono | DSB with native carrier lock; coherent AM audio in both ears. Compatible with native Audio Neural NR. |
| SAS · synchronous LSB/USB | DSB with native carrier lock and Binaural; LSB left / USB right. Native Audio Neural NR must be off for split-sideband output. |
| COH2-style · coherent I/Q | DSB with native carrier lock and Binaural, followed by sideband-to-I/Q reconstruction; I left / Q right. Native Audio Neural NR must be off. |

**With Audio Neural NR enabled, start with either Audio quadrature mode.** Native Communications Heavy NR supplied identical mono L/R in the tested host. Mono has already lost the separate sideband information; audio quadrature creates a phase-based listening presentation, not recovered RF information or genuine stereo. It can give the ears a different presentation but is not a station separator or noise reducer.

**Sideband modes require DSB + Binaural and Audio Neural NR off.** These reconstruct from post-demodulation sideband audio; they do not expose original receiver I/Q. If those conditions are unavailable, the plugin uses Native and displays the reason. Your requested mode is retained so it can resume when conditions allow. The native Audio Neural NR status is checked every 500 ms; other plugins that collapse or alter stereo cannot be detected automatically.

### Synchronous reception in 0.5.0

Select **DSB** in SDR#, then choose SAM, SAS or COH2-style. AAP enables native **Carrier Lock**, disables native **Anti-Fading**, and sets Binaural off for SAM or on for SAS/COH2-style. It preserves the receiver's frequency, IF bandwidth and CCC controls. These modes use the native SDR# carrier reference; the status says that lock is enabled, not that a reliable carrier lock has been measured. Weak or fading carriers can still lose coherence or lock to an unwanted station.

On leaving this mode family, disabling AAP or closing SDR#, AAP restores the prior DSB flags it still owns. Manual overrides are respected. If you change these flags while a synchronous mode is selected, the status explains that the setup changed; choose Native and then reselect the synchronous mode to apply it again. In another detector mode, synchronous output falls back to native audio without forcing DSB. Returning to DSB resumes the requested setup.

**With native Audio Neural NR on, SAM remains synchronous mono; SAS/COH2-style use native processed mono instead of claiming to recover the lost two-channel information.** The requested selection stays saved and two-channel output resumes when NR is off. For a different stereo listening presentation with Neural NR, choose either Audio quadrature mode. The native NR status is polled every 500 ms.

**COH2-style is a coherent I/Q listening implementation, not a port of Linrad's full COH2 receiver.** Native remains the default reference; 0.8.0 adds optional Paired FIR and FFT smooth references before DSB demodulation. The final I/Q presentation still reconstructs from native sideband audio. Q is the quadrature component, not a full FM discriminator and not AM broadcast stereo. This feature does not replace the separate C-QUAM decoder. Sideband preference is bypassed during COH2-style to preserve its I/Q relationship; the stored preference is retained.

Changing native carrier-lock/Binaural settings can disturb CCC briefly. Let cancellation settle before comparing. A coherent reference does not separate every co-channel station or guarantee better intelligibility; compare the same weak ID in several listening modes.

**Sideband preference** operates in DSB + Binaural before Audio Neural NR: move toward LSB to reduce USB, or toward USB to reduce LSB, by up to 6 dB. The preferred side remains at unity gain; the other is attenuated. Center is equal weighting. In other receiver modes, preference is inactive. RMS matching later in the chain may compensate for the overall level change.

All enabled listening modes, including Native and EQ bypass, have the same presentation delay to keep mode changes aligned: approximately **23.2 ms at 44.1 kS/s and 21.3 ms at 48 kS/s**. The meter reports the actual delay. Full plugin disable removes this stage. This extra latency matters when matching SDR audio to an external Kiwi receiver.

## DSB, binaural and CCC

EQ, presentation, Pan and output protection run on **MonitorAF** after demodulation, de-emphasis and native Audio Neural NR. Sideband preference runs at **FilteredAudioOutput**, after the SAME decoder's DemodulatorOutput / PreAF taps and before native Audio Neural NR. Both stages are downstream of native CCC. The synchronous mode controller manages only the DSB flags described above; it does not set CCC offset/depth, receiver frequency or IF bandwidth. SAS/COH2-style keep Binaural enabled; SAM uses coherent mono while retaining DSB.

Native validation includes a controlled two-station AM fixture at 9.650 kHz DSB bandwidth, measured after native cancellation and before the carrier locker, plus native playback of a supplied MW recording. See `VALIDATION.json` for measured rejection and wanted-signal changes. This does not establish an intelligibility benefit or guarantee compatibility with every third-party audio processor.

## Adaptive power-line pulse repair - experimental in 0.4.1

On the **Targeted Noise Repair** tab, check **Enable targeted power-line pulse repair (experimental)** and start with **Repair strength 50%**. The stored setting is retained during upgrades. If you previously used 100%, lower it to 50% for the first comparison: this release has a stronger range. The independent checkbox works with EQ bypass; the main Enabled checkbox disables every AAP stage. New installs start with pulse repair off.

One slider controls a two-stage repair:

1. Frequency-selective strong-signal protection and complex pulse-template subtraction, using the shapes from 0.4.0. The noise estimate now samples the populated part of the native analysis frame.
2. A new complex linear-prediction stage that detects unexpected sample excursions and estimates short damaged sections from the surrounding IQ in both time directions. It can address residual pulses that do not fit the first stage's generic pulse shapes.

**50-75% is the intended everyday working range. 80-100% is the extreme range**, identified in the status readout. Increasing strength lowers the predictive detection threshold and permits longer repair spans and a larger per-frame repair budget. It does not represent a percentage of noise eliminated. Strong settings can affect wanted transients; compare the same passage and choose the lowest useful setting. The prediction stage limits each accepted replacement's energy and bypasses unsuitable models and spans. Replacement samples are estimates, not recovered original samples.

The curve is deliberately stronger through the middle: its predictive power threshold falls from 36 times the estimated residual noise at 0%, to 6 times at 50%, 3 times at 75%, 2.7 times at 80%, and 1.6 times at 100%. The actual result also depends on pulse shape, model fit, span length and spectrum. A quieter result alone does not establish better station identification.

Allow roughly **0.25 second** after tuning for learning. No 50/60 Hz selection is needed; irregular pulses can qualify. Previously saved mains-frequency settings remain for compatibility and do not affect these algorithms. The processor does not identify the physical RFI source. The pulse stage does not add a hum notch or router-specific suppression. Version 0.6.0 adds a separate audio hum tool, described below.

Supported modes are **AM, DSB, LSB and USB**, at a **channel IQ rate of 8-96 kS/s**. This is the decimated channel rate, not the receiver's full sample rate or audio-device rate. Unsupported modes/rates pass through. The repair itself does not change receiver mode, filter bandwidth, DSB/binaural or CCC parameters. The separately selected synchronous listening modes manage DSB flags as described above.

Processing stays at **PreIF**, after translation/decimation and before the channel filter, CCC and demodulation. It changes the listening channel and downstream decoder/audio taps. Full-band IQ recordings and Live Rewind IQ retain their original samples. This release does not enable the experimental full-band blanker studied during development.

Both stages add delay while enabled, shown in milliseconds. Their combined nominal delay is one FFTSize in samples: **35.9 ms at 14.25 kS/s**, **21.3 ms at 24/48/96 kS/s**, and **32.0 ms at 8 kS/s**. Enabling/disabling changes path delay and may temporarily disturb native CCC; allow **10-15 seconds** for it to settle before judging cancellation. Steady delay is not a recording time shift written to the original IQ file.

The readout shows **active windows (%)**, **protected bins (%)** and **delay (ms)**. Active windows is the greater of the two stages' smoothed fractions of frames containing an accepted repair. It is not their union, a percentage of erased audio, a pulse count or a confidence score. Protected bins describes the first stage's spectral protection. Neither readout proves an intelligibility improvement.

Linrad's strong/weak routing and reference-pulse concepts informed the first stage. The predictive stage is an independent implementation using SDR#'s native DFT and overlap framing; it does not incorporate WDSP source. Neither stage provides Linrad hardware calibration or a second-antenna noise reference. See the included acknowledgments.

This is an experimental listening aid. Original recordings remain the reference. Overload, long bursts and persistently masked information may remain unrecoverable. Listening tests on weak IDs are required before claiming a reception improvement.

## Hum and harmonic buzz repair — experimental in 0.6.0

Open **Targeted Noise Repair → Hum and harmonic buzz repair** and check **Enable tracking hum repair**. Start at **50%**; compare **65–75%** on stronger interference. Leave **Hum family** on Auto, or choose the 60 Hz or 50 Hz family. Enable is off on first install/upgrade. These settings are independent of pulse repair, EQ presets and EQ bypass; the main plugin Enable disables every stage.

The detector looks for persistent, narrow **100/120 Hz-spaced tone families**, including families shifted away from exact mains harmonics. It also checks the first three low harmonics of 50/60 Hz. A family requires at least three sharp spectral lines; it does not notch every harmonic blindly. It learns each input channel independently and follows slow changes. Allow about **2–3 seconds** after tuning or enabling; **Relearn** clears the current pattern. The live readout shows each channel's tracked-line count, spacing and shift. Those figures describe the detected pattern, not the identity of the electrical source or a percentage of noise removed.

Up to twelve notches per input channel act on the tracked lines. **Repair style → Narrow** uses approximately 3 Hz-wide notches; **Wavering Buzz** uses approximately 9 Hz-wide notches and more tolerant tracking through short detection gaps. Narrow remains the default for new and upgraded settings. Both styles target lines between roughly **45 and 1250 Hz**. The slider sets an ideal matched-line depth limit of **0–40 dB**: 50% corresponds to 20 dB, 65% to 26 dB, and 75% to 30 dB. Actual suppression can be lower because of drift, modulation, spectral width and detection gaps. Retuning a notch warms a second native filter and crossfades to it. No full-frame delay is added to the listening path; the analysis is a sidechain, and the IIR filters still have frequency-dependent phase response.

Processing runs at **FilteredAudioOutput**, after sideband preference and before native Audio Neural NR and AAP's final EQ/presentation. In SAS, the two input channels are LSB/USB; a left-only pattern can be repaired while the untracked right channel passes unchanged. In other modes, L/R have their native audio meaning. Hum filtering does not retune SDR#, change IF bandwidth or alter native CCC's IQ input. It does not modify saved IQ or Live Rewind samples. Turning on Neural NR still follows the existing SAS/COH2 mono-fallback rules; the new hum/NNR combination was not separately auditioned in this release.

Supported audio rates are **8–96 kS/s**; other rates bypass this stage with a visible explanation. Zero depth is dry. With no accepted pattern, the channel passes through. Speech harmonics, sustained musical notes and wanted tones can coincide with interference frequencies, so compare the same passage and disable the tool when it hurts the wanted audio. This is not a general remover of arbitrary whistles, moving carrier beats, broad buzz, ground loops or every kind of RFI.

In the supplied October 6 IQ, the strong lower-sideband families around 1140/1220/1200 kHz have 120 Hz spacing with a frequency shift. The same narrow components are visible in the raw IQ; the example is not explained solely by downstream sound-device hum. A mains-related repetition pattern does not establish the physical source. [ARRL's power-line-noise reference](https://www.arrl.org/power-line-noise) discusses common 120 Hz modulation; conducted/radiated equipment noise and transmitted hum can need different investigation.

## 0.6.0 hum validation

The Release build completes with zero warnings/errors. Controlled tests run inside native SDR# at 8, 24, 44.1, 48 and 96 kS/s. A shifted 120 Hz comb is suppressed by about 20 dB at 50% and 30 dB at 75%, while an unrelated 700 Hz wanted tone changes by less than 0.01 dB and the clean right channel stays bit-identical. An Auto 50 Hz-family fixture also passes. Clean 700/900 Hz tones, zero depth and unsupported-rate bypass are checked. The varied-callback test measures zero steady managed allocation after warmup.

Native-captured SAS audio from seven channel/time examples is processed on identical input. At 65%, several main 1140 kHz comb components fall by approximately 11–16 dB; one later component improves only about 4 dB and some 120 Hz residue remains. Main measured comb components on 1220/1200 improve by roughly 13–20 dB. The right-channel samples stay bit-identical in these excerpts. The October 6 example on 1260 does not show the same strong comb, and this mode does not provide broad cleanup there. These are narrow-component power measurements, not proof of better speech intelligibility.

Actual full-band file playback at 1140 kHz uses DSB/SAS, 7.410 kHz IF, Flat/EQ bypass and 65% hum depth. Native UI checks cover the family dropdown, independent pulse settings, master disable, preset mouse selection and tuning preservation; restart checks cover stored hum/SAS/tab settings. The new controls are checked in native Dark/Light themes. See VALIDATION.json for exact results and the tested DLL hash.

Existing pulse-repair, EQ, quadrature and synchronous-controller DSP sources are retained. Source changes add the new stage, settings and controls. The previously published validation is retained with its original hashes rather than claimed as a repeated RF/CCC benchmark. Physical receivers, long sessions, every recording/processor chain and all display scales remain field-test work. User installations and original IQ files are unchanged.

## Audio rate and recordings

The processor follows the actual audio-device rate, supporting **8–192 kS/s**. Unsupported rates pass through unchanged. EQ centers at or above 45% of the rate are omitted and their sliders are disabled; high cuts beyond that usable range are omitted. The received signal and SDR# filter can impose a much narrower bandwidth than the sound-device rate. At 192 kS/s, the native float filter's lowest band has slightly less accurate gain than at normal 44.1/48 kS/s rates.

IQ/baseband recordings retain their original samples. Listening EQ does not become part of those IQ files. The development comparison WAVs were captured by a separate MonitorAF hook registered after this plugin. Existing audio recorders can tap before it; their recording of processed EQ has **not** been verified. To record the final listening result, use an external recorder configured for the SDR# output device's loopback audio, and check a short bypass/EQ recording before relying on a scheduled capture. Loopback can include other apps sharing that device.

## Preview validation

`VALIDATION.json` identifies this release's tested DLL and native results. Historical 0.3.1 checks covered the new compact selector, synchronization with the full UI, native NNR on/off gating, retained listening/tuning settings and actual restart persistence inside SDR#. Those results describe the earlier release. Historical 0.4.0 checks are retained below for context; current 0.5.0 checks are identified separately in VALIDATION.json.

Live hardware, long listening sessions and real FM/NWR auditions remain to be tested. Please compare Graveyard, Clear Speech and Weak Signal against EQ bypass on the same difficult reception, with RMS matching on, and report whether IDs become easier to understand or whether the tone is too thin/harsh. Presets can then be refined from those listening results.

## Source

The **source ZIP** is for developers. Place its `AudioEQ` and `Shared` folders beside `lib` in Airspy's VDK. Follow the VDK runtime setup instructions for `AudioEQ/sdrsharp`, then run `dotnet build -c Release` from the AudioEQ project with the .NET 10 SDK. The source includes the shared window host used by the plugin.

SDR#, VDK reference binaries, receiver settings, recordings and development probes are excluded. The included VDK license applies to the template-derived code and is retained in both packages.

## 0.4.0 native validation

The Release build completed with zero warnings and zero errors. The final DLL was loaded in isolated native SDR# 1922 instances. Direct processor tests inside the host used 8, 14.25, 24, 48 and 96 kS/s, with varying callback lengths of 8, 113, 257 and 1024 samples. A controlled 119.7-pulse/s signal with timing jitter and strong AM components showed **8.4–9.7 dB lower mean-square error relative to its known clean reference**. Clean controls differed only at floating-point rounding scale. No steady managed allocations were measured after two seconds of warmup. These controlled figures are not an audio-intelligibility claim for real stations.

Five retained channel-IQ captures from the supplied dry-weather recording were processed inside the native host at 14.25 kS/s. At sensitivity 50%, the 120 Hz envelope component changed by approximately **−5.0 dB (910 kHz), −2.7 dB (920), −2.1 dB (960), +0.1 dB (1100), and −9.6 dB (1370)**. The strongest coherent component within ±30 Hz of nominal changed by less than 0.003 dB in these excerpts. This is a carrier/envelope measurement, not proof of speech preservation; 1100 kHz showed little benefit.

Actual Baseband File Player playback also used the original full-band IQ recording. Native DSB/binaural playback at 9.650 kHz bandwidth produced finite bounded audio with repair off/on on 910, 920 and 1370 kHz. Clear Speech plus Audio Quadrature I+Q/I−Q and native Neural NR was checked with repair off/on. These were functional audio-output checks; user listening evaluation remains necessary.

A separate clean native CCC fixture retained **75.2 dB rejection** after settling, versus 74.8 dB with repair off. The wanted sideband level changed by −0.015 dB, and no pulse fits were accepted on that clean fixture. Checks also covered RAW-mode bypass, returning to DSB, master disable, visible installed versions, and restoration of pulse settings, preset, listening mode and Pan after clean SDR# restart. The full playback sequence and the restart used the same release DLL. Earlier broad pulse models failed the wanted-signal test and are excluded from this build.

The EQ processor, factory presets/settings model and sideband preference fader are byte-identical to 0.3.1. Native runtime tests were isolated; existing user SDR# instances were not installed into or restarted. Physical receivers, older beta builds, long sessions, all display scales and simultaneous third-party processing chains were not revalidated. See VALIDATION.json for exact release hashes and results.


## 0.4.2 validation

The Release build completes with zero warnings/errors. Isolated native SDR# checks exercise the actual Yes/No deletion confirmation, protection of factory presets, synchronization of full/compact selectors, retained A/B tone values and unchanged DSP parameters, Save As after deletion, and persistence through restart. The new controls are visually checked in SDR#'s native themes. Audio processing and targeted pulse-repair source files are unchanged from 0.4.1; no new RF listening or noise-repair benchmark is claimed for this preset-management update. See VALIDATION.json for the exact tested scope and binary hash.

## Retained 0.4.1 native validation

The Release build completed with zero warnings and errors. The final DLL was loaded in isolated native SDR# 1922 instances; installed versions were checked in both panels. Real recording trials used 1320 kHz, DSB/binaural and 7.410 kHz bandwidth, including two separate passages from the supplied October 13 IQ. Repair strengths 50, 65, 75, 85 and 100% produced different output. In the later passage, the largest filtered-envelope peak at 75% was about 4.3 dB below 0.4.0 at 100%. Envelope peaks and mains components are diagnostic measures, not proof of better speech intelligibility; one passage's 120 Hz component increased despite lower impulse peaks.

A controlled voiced-AM/clustered-impulse test at 14.25 kS/s improved error against the known clean reference by about 8.8 dB at 50% and 9.0 dB at 75%. The corresponding 0.4.0 test at 100% improved error by about 2 dB. These figures apply to that fixture, not every signal. Tests at 8, 24, 48 and 96 kS/s produced finite output and zero measured steady managed allocation. Improvement was small in the 96 kS/s fixture. A separate weak-AM-plus-strong-adjacent fixture retained its quiet wanted tone to within 0.001 dB, but showed negligible impulse cleanup at 50-75% and only about 0.13 dB at 100%. That remains a limitation.

Actual file playback at 1320, 920 and 1370 kHz, with repair off/on at 75%, produced finite bounded audio while retaining DSB/binaural and 7.410 kHz bandwidth. Clear Speech plus Audio Quadrature I+Q/I-Q and native Neural NR was checked at 1320. These are functional checks; listening remains the deciding test.

On a clean native CCC fixture, 75% retained about 74.7 dB rejection and the wanted sideband changed by -0.13 dB after settling. At 100%, the wanted change was approximately -1 dB: the stricter 0.2 dB preservation target was not met at this extreme setting. See VALIDATION.json for the final 100% measurement. Native CCC remained locked with more than 60 dB rejection. Extreme strength carries this additional tradeoff; use 50-75% first. Settings, preset, Pan and listening presentation persisted across a clean restart.

Some more aggressive model variants removed additional interference but attenuated wanted modulation; those variants are excluded. This release does not claim complete power-line noise removal, a guaranteed ID improvement or equivalent performance to Jaguar/Linrad. Physical receivers, older beta snapshots, lengthy sessions and all third-party chains were not revalidated. Original IQ recordings and existing user SDR# instances were not modified.


## 0.5.0 validation and scope

The Release build completes with zero warnings/errors. Native SDR# checks cover coherent I/Q reference signals at zero and 8 Hz carrier offsets, SAM mono, SAS split sidebands, COH2-style I/Q separation, actual native Neural NR fallback/resume, DSB flag restoration/manual overrides, native CCC, and the supplied October 13 recording at 1320 kHz / 7.410 kHz bandwidth with Clear Speech and 65% pulse repair. See VALIDATION.json for exact results and the tested DLL hash. These are functional and controlled-signal checks, not proof of better intelligibility on every weak reception.

The power-line repair DSP and existing EQ/presentation DSP source are unchanged from 0.4.2. UI controls now live on tabs; synchronous modes select and manage the native coherent reference and existing presentation paths. Custom preset deletion remains available. No user installation or original IQ file is modified by the validation run.

Future targets such as switching-supply spurs, appliance buzz and lightning repair are research plans, not additional noise-removal modes in this release. Live hardware, long sessions, all display scales, older beta snapshots and every third-party chain were not revalidated. The COH2-style reference limitation described above is intentional and visible in the mode name.

## 0.5.1 preset-selection fix

In 0.5.0, a mouse selection could close the preset dropdown before the selection-change notification was handled. The close handler refreshed the old tone, so the new name appeared briefly and then reverted without applying the EQ. Version 0.5.1 commits the user's choice before that close refresh.

Native SDR# regression checks reproduce the failure on the unchanged 0.5.0 DLL, then verify native dropdown mouse choices in both compact/full panels across all eight listening modes on 0.5.1. Further checks cover all factory presets, a custom preset, closed-list keyboard selection, Escape cancellation, sliders and the published DSP tone. A controlled 100 Hz input processed inside native SDR# changes by approximately -27.9 dB from Flat to Graveyard with RMS matching/peak protection off, confirming that audio processing changes with the choice.

The DSP, synchronous-mode controller and tab layout source are unchanged from 0.5.0. Earlier 0.5.0 playback/CCC/Neural NR results are retained with their original binary hash in VALIDATION.json; those broad RF tests were not repeated for this dropdown-event fix. No user SDR# installation was modified or restarted.


## 0.6.1 — Wavering Buzz option for harder hum

For the October 6 **1100 kHz** example, open **Targeted Noise Repair → Repair style** and choose **Wavering Buzz**. Keep Hum family on Auto or 60 Hz and start at **50–65%**, then compare 65–75% if useful. The style change automatically relearns. Returning to Narrow restores the original style for steady hum such as the successful 1140 case. Existing saved settings load as Narrow; hum enable/depth/family are retained.

1100 contains the same 120 Hz-spaced family, but the main tones have nearby energy and more intermittent tracking. Raising depth alone does not address that surrounding energy. The optional style widens each notch and tolerates more movement and brief missed detections; peak acquisition and hum-family qualification are retained.

In identical native-captured audio at 7.410 kHz DSB/SAS, 65% Wavering improves the measured power around the dominant buzz by approximately **4–5 dB beyond Narrow**, in early and later 1100 excerpts. The bands here are ±10 Hz around each excerpt's dominant component near 464–467 Hz. A separate 9.650 kHz capture improves by about 9 dB beyond Narrow. Residue remains and these are signal-power measurements, not demonstrated intelligibility improvements.

Wider repair also affects more wanted audio close to a notch. A controlled wanted 509 Hz tone, only 4 Hz from a 505 Hz hum component, loses about **3.6 dB** at 65% Wavering. Use Narrow when it already works and compare the same weak words/ID before deciding whether Wavering is beneficial. An unrelated 700 Hz tone changes by less than 0.1 dB in the controlled wide-style tests; that does not guarantee preservation of every overlapping voice component.

The 0.6.1 Narrow path reproduces 0.6.0 output **bit for bit across eleven recorded regression excerpts**, including the original 1140 tests. Native controlled tests cover five audio rates, 50/60 Hz families, clean-channel preservation, bypass and zero steady managed allocation for each style. Actual 1100 playback checks the style dropdown, switching back to Narrow, master disable, preset selection, tuning retention and persistence through restart. Native theme checks cover the added selector. See VALIDATION.json for exact scope and hashes. Existing pulse-repair/EQ/quadrature/synchronous DSP modules are unchanged; no user SDR# installation was restarted or altered.
