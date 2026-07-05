# MOTHER-32 — Semi-Modular Web Synthesizer

A single-file, iPad-optimized synthesizer inspired by the Moog Mother-32, built entirely with the Web Audio API. No samples, no dependencies, no build step — one `index.html` that works offline, straight from the filesystem.

**Live:** https://arecibo-sys.github.io/moog-mother32/

## Features

### Sound engine (pure synthesis)
- **VCO** — sawtooth core with comparator-derived pulse wave, continuously variable wave blend, pulse-width modulation, 16 Hz – 8 kHz range
- **Moog ladder filter** — 24 dB/oct lowpass implemented as a 4-stage ladder with tanh saturation in an AudioWorklet (2× oversampled), resonance up to self-oscillation, with a cascaded-biquad fallback
- **ENV 1** — full ADSR (1 ms – 20 s ranges), normalled to filter cutoff with amount control
- **ENV 2** — gate-triggered AR, assignable to VCA or filter
- **LFO** — 0.1 Hz – 500 Hz, five waveforms (sine/tri/square/saw/ramp), assignable to pitch, PWM, or cutoff with depth control
- **Noise** — white / pink
- **VCA** — envelope or drone mode, soft-clip (tanh) output stage for warmth
- **FX** — tempo-synced delay (1/4 – 1/32, feedback, mix), generated-IR convolution reverb, Haas-style stereo width / headphone crossfeed
- All parameter changes use `setTargetAtTime` — no zipper noise, no linear ramps on audio-rate params

### Semi-modular patch bay
- 24 patch points (VCO saw/pulse, noise, mixer, VCF in/out, cutoff & resonance CV, VCA in/CV, EG outs & gate ins, LFO out/rate CV, SEQ CV/gate, KB CV/gate, delay & reverb ins)
- Drag from an output to an input to patch — cables render as sagging bezier curves in 6 colors
- Tap-and-hold a cable to remove it
- Default internal routing (VCO→VCF→VCA, EG1→cutoff, LFO→PWM, SEQ→pitch) shown as animated signal-flow paths, overridden when you patch into an input
- Mults supported: multiple cables per output, one per input

### 32-step sequencer
- Per-step note (scale-locked), gate, glide, and ratchet (×1–×4)
- 40–300 BPM, lookahead scheduler, sync LED, current-step glow
- 4 patterns with copy/paste

### Touch UI
- Vertical-drag knobs with value arcs, double-tap to reset, long-press for exact-value tooltip
- Exponential scaling on frequency/time params, linear on levels
- 2-octave velocity-sensitive keyboard (position on key = velocity) with legato portamento and octave shift
- 8 preset slots in localStorage with hold-to-compare A/B
- Power switch with warm startup knob sweep, iOS Safari audio unlock

## Usage

Open `index.html` (or the live URL), tap once to unlock audio, flip the **POWER** switch, then hit **RUN** or play the keyboard. Landscape orientation recommended on iPad.

## License

MIT
