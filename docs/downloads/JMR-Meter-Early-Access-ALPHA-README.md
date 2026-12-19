# JMR Meter Early Access v1.1-alpha.1 — Experimental
**USE AT YOUR OWN RISK — physical hardware verification pending.**
Free, independent GPLv3 firmware. The five device-specific images were cross-compiled and their ARM code exercised in modeled flash/ADC and UI simulations, not flashed on the corresponding physical instruments. Do not treat simulation as physical validation. No assurance of successful install or stock recovery. Device corruption, inaccurate RF readings, lost settings or calibration and costs of repair/replacement are possible; a failed flash may render the instrument unusable. See the installation and recovery guide, including exact hardware exclusions, and GPLv3 sections 15–17. No warranty or liability is accepted to the extent allowed by applicable law; limitations do not apply where prohibited. Do not use this firmware for safety-critical measurement or as the sole basis for operating valuable equipment. Never connect a VNA to an energized transmitter. Optional donations do not purchase warranty, support or firmware.

## Required before flashing
- Match exact board, processor, flash density, screen and bootloader; do not rely on case label alone.
- Download and demonstrate recovery to known-good exact original manufacturer firmware BEFORE installing this experimental release. If the recovery procedure fails, stop.
- Verify SHA-256 of the specific binary against the supplied manifest, then use the normal documented updater. Never format or erase the bootloader or force-flash another revision.
- Read the detailed guide and report test results in GitHub Discussions. No support guarantee and no implication of manufacturer endorsement.

## Firmware targets
Original NanoVNA-F HW2.2 / HW2.3 / HW3.1 STM32F103 only (no bootloader v2.0.1, no update2.bin, no F205); F V2 Rev.C and Rev.D exact variants only. Keep F V2 files separate. For original-F models, 50 kHz–1.3 GHz nominal; F V2 50 kHz–3 GHz nominal, not physically established by JMR. No S21 accuracy/USB interoperability claim. Existing calibration from other firmware is not assumed valid. Calibration and settings writes are in-place; loss of power can lose data. If battery values are implausible or ADC fails, display unknown; percentage is approximate.

GPLv3 copyright and attribution kept. Matching full source and reproducible build scripts are supplied. JMR Meter v1.0 for DeepVNA 101 HW3.2 is not changed by this release.
