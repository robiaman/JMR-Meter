# JMR Meter — by VE9JM

Independent open-source antenna analyzer firmware for the **4.3-inch DeepVNA 101 HW3.2**. Maintained by Jean-Marc Robichaud (VE9JM), Canada.

> Development preview — v0.9. Automated builds and regression tests passed. Physical hardware validation of this build is pending. Use the exact supported hardware and retain a known-good recovery firmware.

![Graphite dashboard](docs/assets/dashboard.png)

## Features
- Graphite dashboard and eight themes; functional touch colours; rotary navigation.
- Band-first selection and applicable target presets (HF/VHF/UHF/GMRS/other).
- Guided antenna trimming, with simple estimates, approximate guidance and measure-only classes.
- SCAN (one completed sweep), LIVE, STOP and held results.
- Consolidated analyzer, cable and chart menus.
- Ten saved measurements with replacement confirmation, global metric/imperial units, battery percentage/voltage diagnostic.

## v0.9 — Stripe support QR

- Optional Stripe tip link replaces the former QR on the About page. All eight simulated theme displays decode to the same Stripe link.
- ARM compilation and host regression tests passed; 648 bytes of flash remain. Physical validation is pending. [Detailed v0.9 notes](docs/v0.9-notes.md).

## v0.8 reliability improvements

- Battery estimate revised using 4.128 V observed after disconnecting USB; the actual ADC voltage and charging controls are unchanged.
- Confirm calibration-slot replacement, reject matching OPEN/SHORT readings, restore calibration when cancelling, and clear stale Tune Mode calibration.
- Identify approximate or uncalibrated results, prevent invalid saves, and guard numeric display conversion.
- ARM compilation and host regression tests passed; 696 bytes of program flash remain. Hardware validation is pending.
- [Detailed release and test notes](docs/v0.8-notes.md). The website features a larger v0.8 simulator screenshot gallery.

## ⚠ Use at your own risk

Experimental firmware is provided as-is, without warranty, to the extent permitted by applicable law. Installing or using it may result in device malfunction, loss of settings or calibration, inaccurate readings or an unusable device. Verify the exact hardware, keep original firmware and recovery instructions, and independently validate measurements before relying on them. Refer to sections 15–17 of the [GNU GPLv3 license](LICENSE) for the warranty and liability terms.

## Downloads

Latest experimental test build: [v0.9 test binary](docs/downloads/JMR-Meter-v0.9-HW32.bin) · [corresponding source](docs/downloads/JMR-Meter-v0.9-Source.zip).

Previous build: [v0.8 binary](docs/downloads/JMR-Meter-v0.8-HW32.bin) · [v0.8 source](docs/downloads/JMR-Meter-v0.8-Source.zip).

Earlier fallback: [v0.7 binary](docs/downloads/JMR-Meter-v0.7-HW32.bin) · [v0.7 source](docs/downloads/JMR-Meter-v0.7-Source.zip).
Project website: https://robiaman.github.io/JMR-Meter/

## License and credits

GNU GPLv3; original source license and copyright notices must remain. Based on DipStick (Dude Tested & Friends), NanoVNA-D (DiSlord), original NanoVNA (edy555), published hardware drivers (BH5HNU), NanoAnalyzer presets (pcpackrat), and Atkinson Hyperlegible (Braille Institute, SIL OFL). This is not an official upstream release.

## Support

[Support VE9JM via Stripe](https://buy.stripe.com/00w7sN1uMeBIfsS5DM3VC00) — optional tips in appreciation of VE9JM’s open-source software and amateur radio projects. Payments are processed securely by Stripe.
