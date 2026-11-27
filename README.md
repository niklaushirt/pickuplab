# ИH Custom Winds V3.0

A single-file browser lab for **comparative** guitar and bass pickup measurement through an audio interface and a repeatable magnetic driver (exciter) fixture. It measures a Bode magnitude response, relative phase, and a white-noise spectrum with 16 metrics. It also keeps a full winding record, imports Tonefinder measurement files, and compares up to six stored pickups side by side.

Everything runs locally in `index.html`: no framework, no network requests, no uploads, no analytics.

```
index.html               the complete application (HTML, CSS, JavaScript)
logo.png                 header logo
favicon.svg, favicon-32x32.png, favicon.ico, apple-touch-icon.png
scripts/generate-icons.py   rebuilds the raster icons (Pillow); not needed at runtime
README.md, PROMPT.md
```

---

## 1. Starting the app and privacy

Just open the App on the web [https://niklaushirt.github.io/pickuplab/index.html?footprint=true](https://niklaushirt.github.io/pickuplab/index.html?footprint=true)

## 2. Audio routing

**Input** group (green):

- **Input device** and **Input channel**. The channel list comes from the real channel count of the captured stream. Two channels are requested where possible, with echo cancellation, noise suppression and AGC disabled.
- **Input trim** (−48 to +18 dB), a digital gain before the meter and the capture buffer.
- **Recalibrate** (dark pole-red) repeats the quiet-input calibration for the current route.
- **INPUT meter** in dBFS. After calibration its left edge sits just above the learned quiet-input floor, so background noise leaves the bar empty and the readout shows *quiet*. Only a real signal moves it. A green line marks −70 dBFS (the calibration target) when it is inside the range, and a red line marks −12 dBFS (headroom warning).

**Output** group (blue):

- **Output device** lists *System default output* plus every distinct `audiooutput` the browser exposes.
  - A non-default device is activated with `AudioContext.setSinkId()`.
  - If only `HTMLMediaElement.setSinkId()` exists, a hidden audio element fed by a `MediaStreamAudioDestinationNode` acts as a bridge.
  - If the browser requires permission and supports `selectAudioOutput()`, the device change asks for it.
  - If no selectable-sink route exists, the app keeps the system default and says that another device needs localhost/HTTPS in a current Chrome or Edge.
- **Output channel** (Channel 1 / Left, Channel 2 / Right, Channel N…). The channel count comes from the active destination. The mono test signal passes through a discrete `ChannelMergerNode` and reaches **only** the selected hardware channel.
- **Output level** (−48 to −6 dBFS, default −30 dBFS) sets the test level used by every measurement.
- Active output is always stopped before a route change. Route selectors are locked during calibration and measurements.

### Route calibration

This runs after connecting, after every input-device or input-channel change, and when you press Recalibrate. A blocking overlay shows **Calibrating, please wait.**

1. Input trim is reset to 0 dB, Output level to −30 dBFS, and the previous profile is removed. The output stays silent.
2. After a short settle, exactly one quiet window (32768 samples, about 0.7 s at 48 kHz, never more than 3 s) is read from the same `AnalyserNode` that drives the INPUT meter.
3. The window's raw RMS (including DC), peak, band-limited noise power and persistent 50/60 Hz harmonics are learned.
4. If the baseline is louder than −70 dBFS, Input trim is reduced once by whole dB. Output level is raised by the same amount within its safe range, and any amount it could not compensate is reported. There are no verification passes.
5. The status pill shows the resulting input-noise level.

Measurements reuse this profile. They never recalibrate or move the level controls.

## 3. 440 Hz test tone

**Play 440 Hz test tone** is the only manual generator: a fixed sine with short ramps at the selected output level. Use it to confirm the exciter is wired, the right channel is selected and the input meter responds. The button toggles to **Stop 440 Hz test tone**. **Stop output** works at any time. The tone needs a connected input and is disabled while measurements run.

## 4. Safety

- **Electrical:** never connect an exciter coil directly across a line output that is not designed to drive low impedance. Drive it from a small power amplifier or a headphone amplifier rated for the coil's impedance, and keep levels low. Disconnect the coil before switching amplifiers on or off.
- **Thermal:** a small coil driven continuously can get hot. Check its temperature by touch after long sessions, and never leave it driven unattended.
- **Feedback:** keep the measured pickup's output away from the amplifier that drives the exciter. Never monitor the pickup through speakers while it is on the fixture. The app never routes input to output.
- **Hearing:** test signals can be loud on headphones or monitors. Start at −30 dBFS or lower, with the playback system turned down.
- **Instrument finish:** the fixture, magnets and tape can mark lacquer and nitro finishes. Protect the finish with a soft, non-reactive layer, and do not leave heated parts in contact with an instrument.

## 5. Building an air-core driver (exciter)

- Wind on a **nonmagnetic support**, roughly the footprint of the pickup's pole-piece row.
- Use standard pickup copper wire (41-44 AWG) and **100-200 turns**.
- Use **twisted, strain-relieved leads**, with the twist running right up to the coil and a clamp at the former.
- An optional **gapped shield** (a copper foil wrap that does not close into a shorted turn) reduces capacitive coupling. Ground it at one point only.
- **Amplifier load caveats:** many amplifiers are not stable into an almost purely resistive load with long leads, and some headphone outputs current-limit. Use a buffer on the return. I use the [TC Electronic Bona Fide Buffer](https://www.tcelectronic.com/en/products/0709-AHC)

	[Here](https://www.youtube.com/watch?v=SCeFtqdcS1Y) is a super cool video on how to make one yourself.
	
	It's pretty easy to build.
	
	My everyday coil driver
	
	![Coil1](pics/Coil1.png)
	
	With a pickup hooked up
	
	![Coil2](pics/Coil2.png)
	
	The inside
	
	![Coil3](pics/Coil3.png)



## 6. Input preparation and repeatable geometry

- Connect the pickup to a **high-impedance** instrument input (Hi-Z, ≥ 1 MΩ). Use the same short cable for every pickup: input and cable capacitance shift the measured resonance.
- Keep the fixture geometry identical: the same distance and position between exciter and pole pieces (a spacer or jig helps), the same orientation and the same output level. Every result is comparative to that setup.
- Keep the room quiet electrically: dim fluorescent lights, keep phones and switch-mode supplies away, and calibrate with the pickup in place.

## 7. Measurements

Tabs: **Summary · Bode response · Phase · Spectrum · Settings**. Each measurement tab has its own description, setup, run button, Stop, progress bar, graphs and result cards. Every result and every graph heading has a `?` button. It opens a large explanation tooltip on hover, keyboard focus or tap, covering what is calculated, what it indicates and the main caveat. An outside press or Escape closes it.

**Measure All** runs Bode → Phase → Spectrum in sequence, opens each tab as its test starts, and stamps today's Wind Date. It shows one *All three measurements complete.* message at the end and then returns to Summary. Stop cancels the remaining stages. A failure stops the sequence and names the stage. Individual run buttons never change Wind Date.

All output-producing tests need a connected, calibrated input. The output bus is muted whenever no tone or measurement is running. After every measurement, whether it completes, fails or is cancelled, the app also shuts the output down hard. It cancels all gain automation, mutes the bus, stops and disconnects every generator, and rebuilds the output route, including re-applying the output device the way a manual device change does. A capture that stops receiving audio fails with an error instead of hanging. If the browser pauses audio, the status pill asks for one click to resume it. No result is ever invented when the signal is missing. A measurement that fails or is cancelled leaves the previous results untouched.

### Bode response (magnitude only)

The Bode engine is a phase-continuous stepped sine between the **Start frequency** and **End frequency** (default 500 Hz and 7 kHz), set on the same line as Points per decade and Curve smoothing.

- **Grid:** whole-hertz frequencies `round(40 · 10^(k/N))`, keeping those from the start to the end frequency. **Points per decade** N is 25, 50 or 100 (default 100). With the default range that gives 115 steps at 100 (504 Hz … 6,951 Hz). Start can be 40 Hz–20 kHz; end must be at least 1.25 × start and at most 24 kHz.
- **Generator:** one continuous-phase sine at the Output level. It fades in over 0.2 s, jumps to each grid frequency in turn, and fades out over 0.2 s at the end.
- **Drive compensation** (both on by default; set in the Settings tab, which shows these controls only with `?footprint=true`):
  - **6 dB/oct reduction** scales the drive by `f_first / f`, cancelling the coil driver's rising induced voltage for magnetic pickups.
  - **Coil driver load** scales the drive by `|Z(f)| / |Z(f_first)|`, with `|Z| = √(R² + (2πfL)²)`, to keep the driver current constant. **Coil driver DCR** defaults to 126 Ω and **Coil driver inductance** to 1.1 mH.
  - The total drive is clamped at full scale.
  - The settings are stored with the project and apply whether or not the controls are visible.
- **Latency:** at the start of every run, the steady first tone sets a threshold. The tone is then switched off and on in 0.4 s bursts (7 toggles), and each switch-on is timed to the first 256-sample block whose peak exceeds the threshold. The average becomes the settle time; if no onset is found, 0.25 s is used.
- **Reading:** after each step, and before every repeated reading, the app discards the settle time plus two blocks. It then integrates the **broadband RMS** of the raw input (no filtering, no hum or noise subtraction) over 60 signal periods up to 800 Hz, 120 up to 2 kHz and 240 above.
- **Level check:** the first point must be at least 20 dB above the learned input noise floor, and never needs more than 0.01 RMS (−40 dBFS). Otherwise the run stops with *Signal level is too low*, naming the required level and the noise floor.
- **Validation:** each reading is converted to dB relative to the first point and compared with the local trend. For the second point that is the level step; after that it is the change in slope (second difference).
  - A deviation of 0.4 dB or more is discarded and measured again, up to 3 times before it is accepted anyway.
  - Accepted readings are averaged (up to 3). Averaging stops early once the averaged value lies within 0.015 dB of the trend below 300 Hz, or within 0.033 dB above.
- **Spike filter:** two steps behind the newest point, a point whose curvature is at least 0.8 of its local span is replaced by the mean of its neighbours. Beyond the first two points this also needs a matching wider (±2-point) curvature test, and the check then repeats on the previous point. Despiked points show amber in the graph.
- **Run time:** at 100 points per decade a run typically takes about 40–60 s. Steep parts of the curve, such as around a sharp resonance or at coarse grid spacing, trigger more repeated readings. The curve is published only after the whole run succeeds.
- The **fit** is a quadratic in log-frequency through the strongest local 7 (or 5) points and reports the fitted resonance. When no concave in-range fit exists, the strongest-bin fallback is stored explicitly.
- **Q factor:** loaded Q = f₀ / (f₂ − f₁), where f₁ and f₂ are the frequencies at which the curve falls 3 dB below its peak (interpolated in log-frequency). If only one side crosses −3 dB inside the sweep, Q = f₀ / (2·|f₀ − f₁,₂|) and the card says *left side only* or *right side only*. Tonefinder imports use the exported `Q_natural_loaded`.
- **Display:** the curve is referenced to its level at the start frequency (the lowest grid point), so the y axis reads 0 dB there and lower levels are negative. The plot is maximised: the lowest value sits on the bottom edge and only a small headroom is left above the peak. The x axis spans the measured range, rounded to e.g. 500–7000 Hz. The smoothed curve is a thick accent-colour line drawn over small, muted measured points; the fitted resonance is a dashed accent-colour line. **Curve smoothing** (0–100%, default 45%) is a display-only Gaussian in log-frequency with a strongly progressive mapping. It never changes the fit, the cards or the raw CSV values.
- Cards: Fitted resonance, Q factor (with the −3 dB frequencies and method), Peak above <start> (fitted peak minus the level at the first grid frequency, e.g. *Peak above 504 Hz*), Measured points (with rejected readings and despiked points).

### Phase

Five shaped low-level pulses are played. Each return is searched in a window wide enough for common interface latency. The strongest excursion is located and normalised into a 30 ms view, and its sign is voted. The result is **POSITIVE**, **NEGATIVE**, or **INDETERMINATE** when the response is below about −80 dBFS or fewer than four votes agree. Cards: Relative phase, Vote agreement, Pulse response level.

### Spectrum (white noise)

- Presets are Pickup focus 500–8,000 Hz, Guitar/bass 40–8,000 Hz, Full audio 20–20,000 Hz, and Custom. Editing Low/High switches to Custom, and High is clamped below Nyquist.
- **Duration** is 2.5, 5 or 10 s. Local white noise passes through a high-pass and a low-pass biquad (Q ≈ 0.707) and is played at the test level on the selected output channel.
- Between 4 and 16 Hann-windowed 8192-point FFT power frames are averaged, depending on duration. The plot is downsampled on a log grid to at most 1200 points and normalised to the strongest point (0 dB).
- **Spectral waterfall**: 12–28 evenly spaced 4096-point frames, each compacted to 96 log cells and normalised to the strongest cell. For contrast, a high-contrast colour scale runs from the quietest 5% of cells (never below −90 dB) to 0 dB, and its lower limit is printed on the colour bar. The measured spectrum and the waterfall sit side by side on wide screens. Frequency runs left to right and time top to bottom. The waterfall is saved with the project.

The 16 metrics:

1. Peak frequency
2. Fundamental (harmonic-sum estimate)
3. RMS level (DC removed, dBFS)
4. Sample peak
5. Spectral centroid
6. 85% roll-off
7. Spectral bandwidth
8. Spectral flatness
9. Spectral slope (dB/octave)
10. THD estimate (harmonics 2–8)
11. Even / odd
12. Peak asymmetry
13. Transient index (max/median 20 ms RMS)
14. Low band (< 250 Hz)
15. Mid band (250 Hz–2 kHz)
16. High band (> 2 kHz)

**Caveat:** with broadband excitation, *Fundamental*, *THD* and *Even / odd* are **comparative screening indicators**, not calibrated distortion measurements. The exciter, its amplifier and the input loading shape every spectrum.

## 8. Projects, comparison and exports

**Project panel:** Project Name (default `Demo`) and Project Notes, then three subsections:

- **Customer**: Name, Address, Phone, eMail, Notes, and a Wind Date in `DD.MM.YYYY` that formats itself as you type.
- **Pickup**, in five groups:
  - Info: Pickup ID, Guitar Type, and the Guitar/Bass, Single Coil/Humbucker and Clockwise/Counterclockwise checkboxes
  - Wire: Wire Type, Gauge, # Winds
  - Hardware: Pole Insulator, Protection, Magnet Type
  - Wires: Leads, Start Wire (Ground), End Wire (Hot)
  - Properties: Polarity, Phase, DCR, Inductance, Capacitance, Gauss (magnetic field in G)
- **Tonewinder**, shown when **Settings → Sections → Show Tonewinder section** is ticked (off by default; stored in this browser).

Every value is tracked for unsaved changes and saved automatically.

**Project comparison** has six persistent slots with stable colours: blue, lime, orange, white, purple and teal. Red is reserved for the selected project's trace, which is drawn thicker.

- Click a card (or use its radio button with the keyboard) to select it. Selecting a stored slot loads it into the workspace.
- **Show** toggles that slot's trace on the shared Bode comparison graph, which spans the visible projects' measured ranges. Each slot's fitted resonance appears next to the graph, and each readout also selects its slot.
- **Store** copies the complete current project into the active slot.
- **Create PDF** freezes the active slot as an immutable snapshot and blocks edits until the file is ready.
- **Load from file** imports a project into the active slot and loads it.
- **Save to file** downloads the active slot.
- **Import Tonefinder** loads a Tonefinder measurement file (`.txt`) into the active slot as a new project (see below).
- **Clear slot** and **Clear All** both ask for confirmation, then start a clean `Demo` project with today's Wind Date and default Pickup and Tonewinder values.

**Tonefinder import:** a Tonefinder file has a `# META` block of `key,value` lines and a `# DATA` block of `frequency, dB_unloaded, dB_loaded` rows. The import creates a new project that keeps the current sweep, routing and branding settings, asks before replacing a stored slot, and maps:

| Tonefinder | Pickup Lab |
|---|---|
| `fileName1` | Project Name and Pickup ID |
| `date` | Created/Updated date and Bode measured date |
| `comments` | Project Notes |
| `RfinalMetadata` (Ω) | DCR (kΩ) |
| `ParasiticCapacitanceFromScan_pF` | Capacitance (pF) |
| `InductancefromScan` | Inductance (H) |
| `loadGS` | Gauss (G) |
| `polarity` | Polarity (North/South) |
| `turns` | # Winds and Tonewinder Turns |
| `wireAWG` (e.g. `42 AWG / od=63.5`) | Gauge `AWG42` and Tonewinder Wire Gauge `42` |
| `insulation` | Wire Type (unknown names become Other) |
| `wireTension` | Tonewinder ATC Wire tension |
| `fillingFactor` | Tonewinder Max Filling factor |
| `LoadedResonantFreq` | Fitted resonance |
| `LoadedResonantPeak_dB` | Peak above <start> (minus the level of the first kept point) |
| `Q_natural_loaded` | Q factor |

Empty fields keep their defaults. The Bode curve uses the first column as frequency and the third (loaded) column as level; the second column and `nan` rows are ignored, and only points between the current Start and End frequency are kept. When `LoadedResonantFreq` is missing or outside the range, the resonance is fitted from the curve as for a normal sweep.

**Project file:** pretty-printed version-2 JSON named `<safe-name>.pickup-lab`. Version-1 projects and legacy `.custom-winds` and `.pickup-health` files load as well. Missing Spectrum data becomes empty, missing customer and pickup records get defaults, legacy impulse results and settings are dropped, and ISO dates are converted to `DD.MM.YYYY`.

**Export CSV** (Summary) contains:

- project, customer, pickup, tonewinder and routing/settings records
- the Summary overview and every displayed measurement
- full Bode rows: measured relative dB, raw magnitude (dBFS), output level, filtered (despiked) relative dB, raw relative, displayed and smoothed values, SNR against the learned broadband noise, stability (spread of averaged readings), readings averaged, readings rejected, trend deviation, drive gain and the direct/interpolated/refinement/despiked flags
- the fit metadata
- phase votes and all five pulse waveforms
- raw spectrum metrics, spectrum points and every waterfall cell

**Export PNG** is a 2× image in the current theme that mirrors the compact Summary only.

**Create PDF** is a real multi-page A4 document built locally from canvas-rendered pages. It uses a clean print palette, with the tool name at upper left, the logo at upper right and the lab name alone in the footer. Pages:

1. Project Information (two pages)
2. Overview
3. Bode response with Relative phase (data only)
4. Spectrum Data (measured spectrum, waterfall and the 16 metrics)
5. When the Tonewinder section is shown, a final Tonewinder page

The file is named `<safe-name>-complete-record.pdf`.

## 9. Tone Footprint (`?footprint=true`)

This mode is hidden by default. When enabled, Summary, PNG and the PDF Overview add three things:

- A **Character** gauge with five bands — Velvet, Warm, Balanced, Vivid and Bright — on a red-to-blue gradient.
- A four-axis **Tone Footprint** spider diagram:
  - Brightness, Clarity and Attack in blue hues
  - Body in orange
- **Tonal Characteristics** text.

It also shows the Bode **Drive compensation** controls in the Settings tab: 6 dB/oct reduction, Coil driver load, Coil driver DCR (Ω) and Coil driver inductance (mH). See §Bode response for what they do and their defaults.

Brightness, Clarity, Attack and Body come from a pickup model. Each input is placed on a log scale between a minimum and maximum (0…1); a score's value *t* is the weighted mean of its inputs, where a negative weight uses (1 − x) so a higher input lowers *t*. Missing inputs are left out and the other weights rescaled, so a pickup without Capacitance, Q or Gauss scores exactly as the original four-input model.

| Input | Range | Brightness | Clarity | Attack | Body (= 1 − t) |
|---|---|---|---|---|---|
| Fitted resonance (Hz) | 1,800–7,000 | +0.46 | +0.46 | +0.34 | +0.46 |
| Inductance (H) | 1.6–9 | −0.26 | −0.26 | −0.40 | −0.26 |
| DCR (kΩ) | 4.5–17 | −0.17 | −0.17 | −0.16 | −0.17 |
| # Winds | 4,500–12,000 | −0.11 | −0.11 | −0.10 | −0.11 |
| Capacitance (pF) | 60–250 | −0.12 | | −0.10 | |
| Q factor | 0.7–4 | | +0.12 | | +0.12 |
| Gauss (G) | 200–1,400 | | | +0.12 | −0.12 |

A type adjustment is added to *t*: bass −0.05 (−0.02 if also guitar), humbucker −0.06, single coil +0.03. The scores are Brightness = (12 + 84·t) × 0.94, Clarity = (18 + 78·t^0.85) × 0.94, Attack = (10 + 86·t) × 0.94 and Body = (10 + 80·(1 − t)) × 1.05, each capped at 0–100. Because Body uses 1 − t, a higher Q lowers Body and a higher Gauss raises it. Character = 1.2162 × (mean of Brightness, Clarity, Attack − Body) + 23.38, in bands of 20. The tooltips of Character, Tone Footprint and the four scores show this formula (with the live weights and ranges) in place of the caveat. Every score is a **comparative normalized descriptor, not a calibrated physical unit**. The Tonewinder subsection and its PDF page are not tied to this mode: they follow the **Show Tonewinder section** setting. Tonewinder values are always saved and exported to CSV.

## 10. Themes and accessibility

- Themes: **Light**, **Dark orange**, **Dark green**, **Dark blue** and **Dark purple** (first-run default). The theme button cycles through them in that order. The choice is remembered and redraws every graph.
- Semantic headings, labels and fieldsets; native controls; `role="tab"` tabs with arrow-key navigation; live status regions; visible focus rings; and a single global `role="tooltip"`.
- Buttons are at least 38 px tall and single-line inputs and selects 40 px. Graphs keep a fixed height at every width, and the canvas resolution is capped at a device pixel ratio of 2. Hover or drag on any graph to inspect values.
- `prefers-reduced-motion` is respected. The layout stacks below about 1100 px, becomes a single column below about 760 px, and has no horizontal scrolling down to 300 px.

## 11. Quality checklist

1. Serve from localhost and allow audio. Check that the status pill shows the learned input noise.
2. Play the 440 Hz tone and confirm the exciter and the INPUT meter respond on the chosen channel.
3. Set the Output level so the Bode return peaks well below −12 dBFS while staying clearly above the input floor.
4. Run Measure All. Check *Direct / total points* (close to the total), and the phase vote (5/5).
5. Store the project in a slot, then measure the next pickup with an identical geometry.

## 12. Limitations

- Results are **comparative**. Input impedance, cable capacitance, exciter construction, amplifier response and geometry all shape them.
- Bode is magnitude only. Phase is a relative sign, not a phase response.
- Hum removal is conservative and only covers stationary 50/60 Hz harmonics learned during calibration.
- Browser latency estimates vary. The bounded onset search compensates within about ±0.3 s.
- Output-device selection depends on browser support (current Chrome or Edge).

## 13. Troubleshooting

| Symptom | Fix |
|---|---|
| "Only N of M points cleared the input noise floor" | Check the output device and channel (is the exciter actually driven?), raise the Output level, move the exciter closer, or check the input channel. |
| Permission denied | Allow microphone access for the page in the browser's site settings, then press the status pill and **Allow audio access**. |
| Output device change reverts to the system default | Use localhost/HTTPS in a current Chrome or Edge. Some browsers need the device-selection prompt to be accepted. |
| Calibration reports a loud baseline | Silence the room, check grounding and keep the exciter disconnected from noisy sources. Trim is reduced automatically. |
| Phase INDETERMINATE | Raise the Output level, improve coupling, reduce hum. |
| Local state lost | Private windows and cleared site data reset `localStorage`. Save projects to file. |
| Rebuild icons | `python3 scripts/generate-icons.py` (requires Pillow). |
