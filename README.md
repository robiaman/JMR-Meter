# JMR Meter — by VE9JM

Independent open-source antenna analyzer firmware for the **4.3-inch DeepVNA 101 HW3.2**. Maintained by Jean-Marc Robichaud (VE9JM), Canada.

> First hardware-tested release — v1.0. RC3 passed physical tests on the maintainer’s HW3.2 device; v1.0 changes the displayed version only and has passed the automated build and regression suite. Use at your own risk.

![Graphite dashboard](docs/assets/dashboard.png)

## Features
- Graphite dashboard and eight themes; functional touch colours; rotary navigation.
- Band-first selection and applicable target presets (HF/VHF/UHF/GMRS/other).
- Guided antenna trimming, with simple estimates, approximate guidance and measure-only classes.
- SCAN (one completed sweep), LIVE, STOP and held results.
- Consolidated analyzer, cable and chart menus.
- Ten saved measurements with replacement confirmation, global metric/imperial units, battery percentage/voltage diagnostic.

## v1.0 — reliability and consistency

- 6 kHz IF, bounded RF failure recovery, sticky I2C errors, corrected OPEN impedance and calibration validation.
- Two-grid cable phase/length checks, stale-frame rejection, 50/75-ohm reference handling and consistent NEXT/BACK workflow.
- Lossless font compression, retained eight themes, HW3.2 battery divider and interrupt safeguards.
- Physical RC3 tests: 50 Ω load close to 1.00 SWR on HF/VHF/UHF, correct capacitive reactance, exact 5.50 ft displayed cable length and correct short detection. Maintainer reports UI, live scan, saved results and calibration retention passed.
- **Fresh OPEN/SHORT/LOAD calibration required when moving from 5 kHz firmware.** Prior calibration slots are not automatically erased, but replaced slots need recalibration again on rollback.
- [Detailed v1.0 changes, test evidence and attribution](docs/v1.0-notes.md).
- [Historical v0.9 notes](docs/v0.9-notes.md) · [v0.8 notes](docs/v0.8-notes.md).

## ⚠ Use at your own risk

Experimental firmware is provided as-is, without warranty, to the extent permitted by applicable law. Installing or using it may result in device malfunction, loss of settings or calibration, inaccurate readings or an unusable device. Verify the exact hardware, keep original firmware and recovery instructions, and independently validate measurements before relying on them. Refer to sections 15–17 of the [GNU GPLv3 license](LICENSE) for the warranty and liability terms.

## Downloads

Latest hardware-tested release line: [v1.0 binary](docs/downloads/JMR-Meter-v1.0-HW32.bin) · [corresponding source](docs/downloads/JMR-Meter-v1.0-Source.zip).

Previous 5 kHz build: [v0.9 binary](docs/downloads/JMR-Meter-v0.9-HW32.bin) · [v0.9 source](docs/downloads/JMR-Meter-v0.9-Source.zip).

Previous build: [v0.8 binary](docs/downloads/JMR-Meter-v0.8-HW32.bin) · [v0.8 source](docs/downloads/JMR-Meter-v0.8-Source.zip).

Earlier fallback: [v0.7 binary](docs/downloads/JMR-Meter-v0.7-HW32.bin) · [v0.7 source](docs/downloads/JMR-Meter-v0.7-Source.zip).
Project website: https://robiaman.github.io/JMR-Meter/

## License and credits

GNU GPLv3; original source license and copyright notices must remain. Based on DipStick (Dude Tested & Friends), NanoVNA-D (DiSlord), original NanoVNA (edy555), published hardware drivers (BH5HNU), NanoAnalyzer presets (pcpackrat), and Atkinson Hyperlegible (Braille Institute, SIL OFL). Independent review by SP6VWN informed RF02/RF03 adaptations and battery diagnostics; inksmudge16 shared HW3.2 battery/startup and stock RF findings. Thanks to N7SIX, Mikahertz, KJ5HST, whelgeson and the DipStick testing community. This is not an official upstream release.

## Support

[Support VE9JM via Stripe](https://buy.stripe.com/00w7sN1uMeBIfsS5DM3VC00) — optional tips in appreciation of VE9JM’s open-source software and amateur radio projects. Payments are processed securely by Stripe.
