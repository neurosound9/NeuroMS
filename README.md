# NeuroMS

A Mid/Side equalizer (VST3): two Neuro8Q in one window, one for Mid and one for Side. Free, non-commercial, part of the Neuro plugin family.

![NeuroMS](NeuroMS-screenshot.png)

## Features

- Each of the two EQs has the full Neuro8Q feature set: 8 bands, Bell / Shelves / High and Low Pass (6 to 48 dB/oct) / Notch / Tilt, mouse control with a Freq / Gain / Q pop-up, and a spectrum analyzer of its own signal.
- Two small panels at the bottom, click one to open it on the large display.
- **BALANCE** between Mid and Side works like a pan: it only attenuates, never adds. Half way is -6 dB, the label under the knob tells exactly what is reduced.
- **Zero Latency** (minimum phase, oversampling 1x/2x/4x) and **Linear Phase** (FIR 4096 / 8192 / 16384) modes. In Linear Phase both channels get the same latency, so the phase between Mid and Side does not drift.
- With all bands off and the balance centered the output is bit-identical to the input.
- Stereo only. Resizable window. There is also a small hidden surprise.

## Download

Get the latest build from the [Releases](../../releases) page: `NeuroMS-VST3-win64-v0.1.0.zip`.
Unzip it and copy `NeuroMS.vst3` to `C:\Program Files\Common Files\VST3\` (administrator rights needed), then rescan plugins in your DAW.

## Status

- Windows 64-bit, VST3 only. Version 0.1.0 is an early release.
- Native AAX for Pro Tools is not available yet (it needs Avid developer signing).
- The source code is not published.

## License

Free to use for personal and professional audio work, with no warranty. See [LICENSE.txt](LICENSE.txt). Built with JUCE and the VST3 SDK.
