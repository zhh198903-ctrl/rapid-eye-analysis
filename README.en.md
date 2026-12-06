**English** · [中文](README.md)

# REA — Rapid Eye Analysis

> S-parameters in, eye diagram and margin out

Computes eye diagrams straight from S-parameters. Normal and Expert share FFE / DFE / CTLE optimization, with independent floating FFE/DFE tap search. Handles optical eyes, TDECQ and EECQ in addition to electrical, and reports pre- and post-FEC BER. Drivable over SCPI for automated test flows.

## 📥 Download

**This repository does not ship the software itself.** It is a commercial product with closed source; this repo is only a description and download entry.

### Windows · [REA_dist_v2_0_60.zip](http://106.14.76.130/REA/2.0.60/REA_dist_v2_0_60.zip)

| Version | Size | Released | SHA-256 |
|---|---|---|---|
| v2.0.60 | 253.9 MB | 2026-12-07 | `e1579fd55cf0613b8af63fafb2ee1b5ebdda7d40a322a12e4600b775e3dd5924` |

**Mac (Apple silicon)** · [REA 2.0.59, build 20261206.0415](http://106.14.76.130/REA-Mac/2.0.59/REA-Mac_dist_v2_0_59.zip) · 247.2 MB · SHA-256 `3e022a1e32e749faff5e466c2249dc8e53ddedc5cb393a74508722c24c489b34`

All tools: http://106.14.76.130

The download site supports resumable downloads (HTTP Range).

### Companion AI skill (Claude Code / Codex)

[Download REA skill v2.0.60](http://106.14.76.130/REA-Skill/2.0.60/REA-Skill_dist_v2_0_60.zip) · 120.7 kB · SHA-256: `5787166b20d0ed49da6b1f3a69a49f5c9b303d63aecf0663e7cf95278c958073`

Extract the archive and copy the `rea-scpi` folder to `~/.agents/skills/` (Codex) or `~/.claude/skills/` (Claude Code). The skill matches v2.0.60 and does not change REA licensing requirements.

## 🔑 License

**Commercial · free trial**

This software is proprietary; the source code is not published.

**Get a trial key straight from the [download site](http://106.14.76.130).** Send your Host ID in the chat box at the bottom right and you will get one on the spot. You can also reach the author through the WeChat official account **高速通信杂谈** (High-Speed Comms Notes).

## ✨ Features

`S-parameter eye` · `FFE / DFE / CTLE` · `Pre/post-FEC BER` · `TDECQ` · `SCPI remote` · `EECQ` · `IBIS-AMI`

## 📋 Specifications

| | |
|---|---|
| License | Commercial; free trial available, send your Host ID in the chat box at the bottom right to get a trial key instantly |
| Equalization | FFE / DFE / CTLE · shared Normal / Expert optimization · independent floating FFE/DFE tap search · joint FFE+DFE solution · CPU/GPU result checks · 802.3 family presets with tap limits · optimization summary and events |
| Optical | Optical eye · TDECQ · EECQ · 802.3dj D3.1 reference-equalizer primary method (15 FFE + 1 DFE, Table 180-16 limits) |
| Device models | IBIS 8.0 / IBIS-AMI (Expert-mode node) |
| Patterns | PRBS7-31 · PRBSnQ (Gray quaternary) · SSPR / SSPRQ · custom |
| FEC | BER before and after correction · 802.3dj D3.1 / 802.3ck / 802.3bs Cl 119 / Cl 91 KR4 / Cl 74 BASE-R · PCIe 6/7/8 FLIT · 802.3dj IM-DD optical Inner FEC (TDECQ reference-equalized eye) |
| Remote control | SCPI over TCP/IP |
| Output | Eye height / eye width / margin |


## v2.0.60 changes

- Noise Spectrum adapts to samples per UI and record duration. Set peak resolution and total samples independently.
- Inspect finer peak detail and actual sample and segment counts, with controls that wrap in narrow windows.
- Pressing Enter on a frequency marker in an enlarged probe no longer opens the export dialog.

## v2.0.59 changes

- Adjust noise spectrum segment length with sample rate for more accurate low-frequency peaks and integrated RMS.
- Inspect narrow spectral lines and residual noise, zoom between markers, and refresh readings correctly in enlarged probes.

## v2.0.58 changes

- Corrected the reported SSPRQ period. Expert mode reports missing, too-short or nonbinary custom pattern files to prevent measuring a different pattern.
- Fixed probe reports for partial FEC results and an unwanted eye generation when resetting floating equalizers via SCPI.

## v2.0.57 changes

- Corrected the SSPRQ generator. All 65,535 PAM4 symbols match the IEEE reference sequence. Repeat measurements that used the previous SSPRQ implementation.
- The eye view adds electrical and optical noise spectra, band integration and CSV export. Simulated optical transmitter RIN OMA uses P802.3dj D3.1 settings, without applied optical return loss or a compliance verdict.

## v2.0.56 changes

The TDECQ reference equalizer always uses Process Spectrum for equivalent-time noise, including when loading older configurations. Under Filter, select Process Spectrum (default) or Preserve RMS for the Gaussian SIRC channel noise model.

## v2.0.55 changes

The Clause 180 receiver now searches intermediate sampling phases before reporting that a narrow eye cannot meet target SER. Explicit phase selection is preserved.

## v2.0.54 changes

TDECQ supports spectrum processing of equivalent-time noise and a Preserve RMS comparison in Custom. The Clause 180 D3.3 reference receiver uses known PAM4 symbols for training and measurement. Updated COM import and Inner FEC metrics and noise budgets.

## v2.0.53 changes

- Ten more measurement modules ship as native extensions, covering the eye engine, optical chain, jitter and CDR, EECQ, channel metrics, eye masks and IBIS simulation.

- Expert eye height, width and active-eye readings now match the GUI after a decision-point edit. Fully closed electrical eyes report zero openings for each eye. A flat received waveform reports zero eyes. The pairing hint now identifies ties and shows the default selection. Clearing the channel clears its port choices so empty channel configurations round-trip in both Normal and Expert. The open license dialog refreshes its status and remaining runs after SCPI activation or deactivation.

Checked decision edits, closed and flat electrical eyes, and tied and finite-gap port pairing in the Windows GUI and TCP SCPI. Verified empty-channel configuration round trips, reversed S2P and legacy configuration inheritance. Also checked cleanup and reporting after a file-load failure. Checked that the open license dialog updates when SCPI adds or clears trial runs.

## v2.0.52 changes

- Corrected jitter injection and TDECQ sampling in Expert optical links. Sinusoidal and Gaussian random jitter move the transmitted edges before electro-optical conversion. The eye and reference receiver use the same impaired optical-power waveform. TDECQ searches the valid timing range for the two sampling windows.

Verified the input waveform, eye and TDECQ for clean, sinusoidal, Gaussian random and mixed jitter with the packaged Windows GUI and TCP SCPI.

## v2.0.51 changes

- Corrected multilevel source mapping in Expert optical and IBIS paths, adjacent optical power readings and the modulation order used by floating equalizers. Decision markers can be dragged at their displayed positions after centering. Expert manual edits target the selected eye of each probe. Closed-eye counts and individual SCPI readings now agree with the summary.

Checked multilevel source mapping, adjacent optical power, floating equalization and centered decision editing on Windows. Verified open and closed measurements through the visible interface over TCP SCPI.

## v2.0.50 changes

- Corrected automatic PAM level estimation when distinct received levels have unequal sample counts. The previous estimate could count one level twice, report a closed eye in PAM5, PAM6 or PAM7, and change the eye mask verdict.

Checked automatic levels, per-eye results and waveforms for PAM3 through PAM8 on the recorded demo channel, with a high-loss channel as a closed-eye control.

## v2.0.49 changes

- PAM eye ratios retain their configured length and precision through save, load and GUI generation. Clearing the ratios over SCPI restores uniform level spacing for subsequent generation and reload.

Validation covers complete, short, empty and overlong PAM4 vectors, plus GUI and TCP SCPI measurements on the same demo channel.

## v2.0.48 changes

- When loading an optical reference receiver, REA checks its settings against the selected preset. Custom receivers retain their physical measurements. Named compliance results require a matching preset.

Validation covers archived and regenerated custom receivers, a matching named preset, and the control with optional DFE disabled.

## v2.0.47 changes

- After loading a saved four-port channel configuration in Normal mode, the first measurement uses its port pairing and signal-chain settings. For Expert optimizations started in the GUI, SCPI tracks the active job and returns its probe, node and applied taps on completion.

Verified four-port configuration loading and probe identity across two successive optimizations using the Windows release GUI and TCP SCPI.

## v2.0.46 changes

- Loading a configuration with an explicitly empty input list clears the previous channel and its eye results. Measurement then reports that no S-parameter file is loaded. Older configurations that omit the input file field retain the current channel.

Verified an explicitly empty input configuration through the native menu and TCP SCPI in the Windows release. Channel and differential state, eye queries, a fresh measurement and the complete saved configuration were checked. Older configurations without an input list retained the active channel. All 13 focused tests passed on source and on the packaged module.

## v2.0.45 changes

- Corrects false zero eye heights for ideal multilevel signals with unequal symbol populations. PAM5 and PAM7 decision measurements, eye annotations and probe tables use the same measured levels.

The visible Windows release was exercised over TCP SCPI using ideal PAM5 and PAM7 sources at 50 GBd, 16 samples/UI and PRBS9. Individual eye heights, widths and probe tables were checked. Both waveform exports matched their v2.0.44 counterparts byte for byte. All 16 focused tests passed on source and on the packaged estimator modules. Results cover the recorded inputs and settings.

## v2.0.44 changes

- FFE, DFE and CTLE optimization scores candidates with their configured receiver noise; GPU scoring includes Gaussian crosstalk.
- Improve consistent completion and export records; failed or cancelled exports preserve existing files and avoid publishing partial results.
- Fix sparse DFE configuration restoration, stale channels after failed input loading and canvas recovery after failed image export.
- Improve ambiguous split-result reporting, memory-menu and drag-state synchronization, and full-precision noise queries.
- Retain the previous optical-noise, TDECQ memory cleanup, canvas-fit and probe-description fixes. Existing licenses remain valid.

Windows release. Verification includes 323 focused source checks, 42 actual compiled-module checks, and visible release-EXE CPU/GPU optimization, sparse DFE configuration round trips, waveform export and optical replay. Four manuals are updated. Results cover the recorded inputs and settings and do not certify the Mac port. The historical failed 450-ohm profile and unrepeated exact Reset desktop sequence retain their existing waivers and are not counted as passes. GPU acceleration remains optional.

## v2.0.43 changes

- Fixed Expert Fit View so the complete chain is scaled into the canvas. Auto Layout now preserves valid measurement results.
- Corrected Ceq units and FFE main-tap descriptions in probe details: the unequalized eye shows Ceq 0 dB and FFE main=1, with the tap position listed separately.

Windows release. Validation covers long-chain views, Auto Layout, bilingual probe descriptions, and real GUI/TCP measurement replay on CPU and GPU. Numerical measurement modules are identical to v2.0.42. Existing release waivers remain unchanged.

## v2.0.42 changes

- Fixed delayed release of temporary memory during repeated optical TDECQ equalization that could cause calculation failures. Measurement formulas, sampling and equalization results are preserved.

Windows release. Validation covers repeated TDECQ evaluation, buffer release on success and error, and full-waveform parity for four intensity-noise cases; it does not certify every channel or noise condition. Existing release waivers remain unchanged.

## v2.0.41 changes

- The optical TDECQ probe supports single-tone, multitone and band-limited Gaussian intensity noise, with amplitude, frequency, phase and seed settings and measured injection readback.
- Corrected FFE+DFE equalization that could degrade under some high-frequency disturbances. Receiver constraints and measurement conventions are consistent across both modes.
- Remaining time is shown only after enough progressing samples are available. Stalled or changing stages show elapsed time instead of misleading long estimates.
- Corrected the formula shown in optical TDECQ reports and preserved the selected plot background in exported images.
- Improved Windows startup system queries to avoid stalls caused by an unresponsive external command environment, while preserving existing license identity.

Windows release. Verification covers the intensity-noise, joint-equalization and related display paths; it does not certify every channel, pattern or noise condition. Existing release waivers remain unchanged.

## v2.0.40 changes

- The splitter checks every segment destination before a batch export. If a directory occupies an output filename, REA reports that path and preserves the existing files in the batch. The GUI and SCPI use the same check.

Windows release. Verification covers the inputs, settings and paths in the release record. The historical failed 450-ohm profile and unrepeated exact Reset desktop sequence retain their previous waivers and are not counted as passes.

## v2.0.39 changes

- Normal mode saves the Force Levels setting and its full-precision values with the configuration. Loading the file restores these settings for the next eye calculation. Older files without these fields select automatic levels.

Windows release. Verification covers the inputs, settings and paths in the release record. The historical failed 450-ohm profile and unrepeated exact Reset desktop sequence retain their previous waivers and are not counted as passes.

## v2.0.38 changes

- In Normal mode, Generate Eye Diagram and SCPI INIT now use the configured decision levels when Force Levels is enabled. Turning it off restores automatic levels.

Windows release. Verification covers the inputs, settings and paths in the release record. The historical failed 450-ohm profile and unrepeated exact Reset desktop sequence retain their previous waivers and are not counted as passes.

## v2.0.37 changes

- COM import uses CSV and Excel paths typed into the dialog. Switching CSV files replaces automatically imported aggressors and preserves manually added channels.
- Streaming eye diagrams calibrate voltage bins from the first 4,096 folded windows in time order. The CPU histogram counts uniform voltage bins more efficiently.
- CUDA eye-width scoring now assigns crossings exactly on the sampling column consistently with the CPU decision search.
- The compute service releases request inputs and results after success or failure, reducing memory held while waiting for the next calculation.

Windows release. Verification covers the inputs, settings and paths in the release record. The historical failed 450-ohm profile and unrepeated exact Reset desktop sequence retain their previous waivers and are not counted as passes.

## v2.0.36 changes

- On Windows, a single resume continues a calculation after repeated pauses. Automatic FFE main-tap scans can use multiple CPU workers. Pause, cancellation and exit also apply to the scan workers.
- Streaming eye calculations preserve completed histogram counts, voltage bins and traces when a GPU batch is retried or falls back to the CPU after a memory allocation failure. This also preserves counts in intermediate snapshots.

Windows release. Verification covers the inputs, settings and paths in the release record. The historical failed 450-ohm profile and unrepeated exact Reset desktop sequence retain their previous waivers and are not counted as passes.

## v2.0.35 changes

- Reloading a Touchstone measurement picks up an atomically replaced file even when its size and modification time are preserved. A read already in progress can no longer repopulate a cleared cache.
- CPU streaming eye calculations retain only the waveform samples needed by the next block and release completed inverse FFT arrays before the next batch. This reduces the amount of data held in memory.

Windows release. Verification covers the inputs, settings and paths in the release record. The historical failed 450-ohm profile and unrepeated exact Reset desktop sequence retain their previous waivers and are not counted as passes.

## v2.0.34 changes

- Clearing or replacing eye inputs clears stale measurements, timing and optimization summaries. Restoring a configuration synchronizes the active file list with remote queries.
- Adding a two-port file after loading a four-port configuration honors the saved direction. Changing the direction of a single two-port input preserves its reported path.
- Report SCPI result-publication errors, retain completed FEC and MLSE captures and release resources owned by each CTLE or FFE optimization job.
- Keep cascade and de-embedding checkboxes in sync with plotted traces across language changes. Correct automatic IBIS model selection, node editor teardown and keyboard navigation in settings.

Windows release. Verification covers the inputs, settings and paths in the release record. The historical failed 450-ohm profile and unrepeated exact Reset desktop sequence retain their previous waivers and are not counted as passes.

## v2.0.33 changes

- Correct history across short streaming chunks and eye-width, centering and initialization handling for ideal edges and IBIS-AMI FIR models.
- Preserve full COM-import precision while honoring manual edits; correct As millivolt units and noise handling for folded eyes.
- Correct SCPI startup failures, completion and timeout status; prevent Normal/Expert task conflicts and require explicit calculation after loading a configuration.
- Avoid silently returning incomplete optimizer searches after memory exhaustion; improve dialog cleanup, translated plots, UTF-8 input and shared feedback history.

Version 2.0.33 updates eye calculations, COM import, IBIS-AMI, SCPI and interface stability. Validation covers only the inputs, settings and execution paths in the release record, not all models or platforms. The existing failed 450-ohm profile and its release waiver, and the previously unrepeated exact Reset desktop sequence, remain recorded without being counted as passes. New issues require their own validation. GPU acceleration is optional.

## v2.0.32 changes

- Add an explicit PLTS finite-interval response method and low-pass interval gating, with separate observation and gate bounds and validation of the input grid, DC and compatible settings.
- Correct the division and scaling order in finite-interval impedance conversion, removing a one-ULP difference in the original reflection cases.
- Correct the TDR/TDT Custom window coefficient conversion while retaining the measured frequency band and pulse amplitude definition.
- Correct the low-pass Kaiser window center and measured support so the original beta=13 impulse cases meet their original tolerance.
- Synchronize bilingual guidance and REA-Skill with the added validation scope and retained limitations; GPU remains optional.

Version 2.0.32 corrects Custom/Kaiser impulse calculations and adds an explicit PLTS finite-interval method. All 10010 original STEP samples across ten cases, 4004 complex S21 values across four gate cases and 4004 impedance values across four reflection cases agree bit for bit in source and packaged code, retaining every original node and acceptance condition. Real TCP exports from the visible interface of the released EXE also matched the four reflection curves, four gated time responses and eight Custom/Kaiser settings. These results cover only the recorded inputs, windows, DC, intervals and ports. Earlier evidence for actual manual DC, shared-fixture AFR deembedding and the specified source Reset desktop case remains valid; the exact desktop timing of that Reset case was not repeated on the released EXE, whose related code is unchanged since v2.0.31, and the existing user waiver continues to apply. The original failed 450-ohm profile and its user-authorized release waiver remain, without being counted as a pass. GPU installation is optional.

## v2.0.31 changes

- Correct S-parameter reference impedance, wave definitions and port direction while retaining original frequency nodes and physical references.
- Improve split phase continuity and numerical checks, and correct result display in the verified cases.
- Fix issues in failed file loads, Reset, trace selection, language switching and window layout.
- Correct summary selection for equal-height eyes on CPU and GPU while preserving waveforms and sampling.
- Synchronize bilingual guidance and REA-Skill, state the verified scope and existing waivers, and retain optional GPU installation.

Version 2.0.31 corrects S-parameter reference-impedance, wave-definition and port-direction handling, and improves splitting, loading, Reset, error feedback and trace display. Cross-tool consistency applies only to verified inputs, original frequency nodes and specified settings. The 450-ohm profile, actual common PLTS DC/STEP/Custom/window and gating settings, AFR fixture extraction, and the exact error-modal desktop sequence with other-slot requests queued before Reset remain incompletely accepted. These existing cases have user-authorized release waivers, not numerical passes. GPU installation remains optional.

## v2.0.30 changes

- Fix an artificial initial spike in some lowpass transmission impulse responses, including responses with edge smoothing.
- Clarify bilingual TDR/TDT guidance: distinguish step, impulse and reference amplitude, and match input grids, ports and display conditions for comparisons.

## v2.0.29 changes

- Fix errors when clicking Select all / Deselect all for trace groups in Cascade, Deembed and Splitter; each action affects its own group.
- Return SCPI errors immediately for a missing splitter input or invalid ratio sum, avoiding modal blocking; retain GUI validation prompts.
- Update S-parameter window titles, cached plot labels and trace groups when switching language; preserve selected traces and zoom.
- Preserve the selected conversion output and port order when switching language, preventing errors in existing previews.
- Clarify the complete splitter ratio list in bilingual documentation and REA-Skill; no SCPI commands are added.

## v2.0.28 changes

- Improve multi-group Floating FFE placement by comparing complete tap layouts and coefficients; confirm gains with a regenerated eye.
- Align noise budgets and floating-tap constraints across the GUI, SCPI and Normal-to-Expert copying.
- Preserve floating FFE/DFE coefficients, positions and decision timing in saved configurations, clear stale layouts, and align loaded channel paths for display and copying.
- Bundle Floating FFE S-parameter examples, reproducible configurations, reference images and a file guide.
- Apply the incoming channel rate limit when loading configurations, avoiding silent clipping by the previous channel limit.

## v2.0.27 changes

- Separate bathtub curves into rows by eye number, with phase and voltage panels for each eye and placeholders for missing eyes.
- Switch Expert bathtub probes with the picker or result table; show one probe at a time with all its eyes visible.
- Correct missing Chinese glyphs in bathtub titles, notes and legends across probe switches, language changes and detail windows.
- Adapt bathtub axes to valid data, distinguish measured and extrapolated curves, and restore adaptive limits with Home.
- Move Expert plot controls into a secondary window and simplify the main toolbar; retain appearance, annotation and decision settings after closing.
- Drag the BER line to adjust all eyes continuously and read their EH/EW at the shared target; release restores adaptive bounds.
- Refresh bathtub plots immediately after a target BER change, synchronizing Normal, Expert and open detail views.
- Synchronize GUI edits of floating equalizers, levels, RX rise time and CDR overrides with SCPI queries; improve frequency-offset precision and DFE tap-count readback.
- Fix overlapping PCB title controls and optical schematic labels; synchronize package, measurement-condition and DFE-step edits with queries.
- Use consistent compact input widths and alignment in signal ports, TX/RX FFE, DFE, package and CDR grids; show full preset names in the popup without widening the window.
- Translate open parameter, feedback, update, Marker, axis, AMI, crosstalk, COM-import and About windows while retaining drafts and task progress; cache diagrams by language and retain English Signal and Filter button names. Translate loaded file summaries, trace groups, timings and Smith toolbar controls while retaining data and recorded times.
- Synchronize rebuilt TX FFE, RX FFE and DFE tap edits with existing SCPI queries even for bypassed stages; wrap captions in narrow bathtub views.
- Update bilingual manuals, Quick Start guides and the REA SCPI skill while preserving existing commands and calculation results.
- Translate plot-layout and figure-options dialogs, axis-picker buttons and scale choices while preserving drafts, canonical scale types and plot data.
- Own the value-export window under its layout editor so it remains usable in modal eye details; release custom layout items when their parent is destroyed.

## v2.0.26 changes

- Improve large CPU/GPU eye-metric calculations while preserving measurement results in the validated scenarios.
- Correct frequency phase and finite-bandwidth handling in optical models. An unusable specified response file reports an error and stops the calculation.
- Keep usable bathtub curves while clearly reporting missing eye data and unavailable overall opening. Out-of-range eye queries return an empty response; double-click access to Expert bathtub details is fixed.
- Prevent stale results or stalled queued loads when files are rapidly cleared or switched.
- Improve DFE boundary checks and zero-tap handling, and fix optional GPU setup error reporting and runtime loading.
- Fix first-use feedback history locking when multiple processes open the same file, preserving concurrent entries.
- Update the bilingual manuals, Quick Start guides and companion REA SCPI skill.

## v2.0.25 changes

- Preserve frequency-dependent and per-port reference impedances during interpolation, cascade, de-embedding and Touchstone export.
- Any eye-mask hit fails the measurement. Missing eye data is reported explicitly and cannot produce an overall pass.
- Keep concurrent feedback-history updates. Storage errors retain pending replies, show a message and retry automatically.
- Update bilingual manuals and activation guidance to use the complete supplied key, and clarify that measured MLSE is not yet released.

## v2.0.24 changes

- Refine Normal and Expert parameter columns, typography and controls; expand EQ bounds on demand, group noise by injection point, and keep toolbar labels with their inputs when wrapping.
- Rework both Quick Start guides from the first eye through equalization, interference, saved configurations, Expert and FEC, with screenshots of reproduced results.
- Add ready-to-load optical TDECQ and IBIS-AMI demonstration configurations, explicit baseline restoration and executable SCPI examples.
- Fix CTLE preset reflection replacing saved TX FFE taps on SCPI configuration loads, stale DFE taps, missing automatic baseline eyes after COM import and portable demo paths.

## v2.0.23 changes

- Keep Generate, Pause and Stop at the bottom, with F5 support. Separate signal chain, measurements / FEC and results so long results do not displace parameters.
- Align labels and size inputs consistently, remove empty space after stage changes, and use explicit Enable switches for stage state.
- Review FEC against IEEE 802.3dj D3.1, correct extreme-error probability results and limit-boundary decisions, and identify the Inner FEC hard-decision estimate.
- Refresh existing FEC results, charts, progress, settings dialogs and dynamic menus on language changes while preserving parameters and run state.
- Synchronize Normal / Expert run and optimizer controls. Expert asynchronous RUN remains controllable from one connection, and GUI-generated results are queryable; FEC / MLSE, save / load and open parameter dialogs stay synchronized.

## v2.0.22 changes

- Normal keeps common signal settings on the main panel; TX waveform and channel processing have dedicated settings dialogs.
- Reorganize bilingual parameter layouts with explicit stage switches, aligned fields and consistent actions. High-precision package values stay readable, and long settings dialogs scroll.
- Fix clipped labels and values in the Expert eye toolbar; improve settings-button visibility and click targets.
- Normal and Expert share equalization optimization. Floating FFE/DFE taps optimize independently of fixed taps, improving tap selection for delayed reflections.
- Improve CPU/GPU consistency in CTLE optimization and reduce GPU memory use during batch optimization.
- Improve background computation and release-build efficiency; update the Chinese and English manuals and quick-start guides.

## 📮 Contact

WeChat official account: **高速通信杂谈**



