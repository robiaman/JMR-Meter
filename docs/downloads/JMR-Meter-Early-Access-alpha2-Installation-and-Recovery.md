# JMR Meter Early Access — Installation, Recovery and Volunteer Test Guide
**Experimental Alpha 2 — December 19, 2026. No physical JMR validation on these five devices.** This guide is for the five exact device-specific alpha files listed below, not the internal review ELFs or the stable HW3.2 firmware.

## Experimental firmware — use at your own risk

JMR Meter Early Access is a free, independent open-source project under the GNU General Public License v3. The five candidates have been compiled and exercised with synthetic ARM graphics, battery and flash-controller simulations. None has yet been validated on the corresponding physical hardware by the maintainer. These are not stable releases and there is no guarantee of compatibility, accuracy, successful installation or recovery.

To the maximum extent permitted by applicable law, the program is provided as-is, without express or implied warranty. Installing or using experimental firmware may result in incorrect measurements, loss of calibration or saved data, malfunction, or an unusable instrument. You are responsible for determining whether your exact device is supported, securing the original firmware and recovery instructions, and independently verifying measurements. Do not use these builds for safety-critical measurements or as the sole basis for operating valuable equipment. Never connect a VNA to an energized transmitter or amplifier. See the full GPLv3 license, particularly sections 15–17, for the applicable warranty disclaimer and liability terms. To the maximum extent permitted by applicable law, neither the maintainer nor contributors accept liability for damages arising from installation, use, inability to use, or reliance on the program, including device damage, data loss, inaccurate results, costs of repair/replacement, incidental, consequential or third-party loss, including claims in negligence where law allows that limitation. Nothing here excludes liability that cannot lawfully be excluded. No representation is made that these warnings are enforceable in every jurisdiction. The GPLv3 governs use and redistribution; this notice adds no restriction to its permissions. Voluntary donations are not payment for the firmware or a guarantee, warranty or support agreement.

## 1. Select the exact target
Each file below has a unique device-specific name. The public release page provides the binary, corresponding source, and checksums. Matching revision and loader are mandatory; similar case names, LCD sizes and core IDs are not sufficient.

| Target | File | Eligibility and exclusion | Stock source |
| --- | --- | --- | --- |
| Original NanoVNA-F HW2.2 | JMR-Meter-v1.1-alpha.2-F-HW22.bin | 4.3-inch, confirmed STM32F103 512 KiB, original updater that expects update.bin. Verify exact stock folder. No F V2/V3 or HW3.2. | Deepelec original-model firmware/support archive |
| Original NanoVNA-F HW2.3 | JMR-Meter-v1.1-alpha.2-F-HW23.bin | Same core/density; HW2.3 confirmed by stock About, original update.bin loader. Battery divider variant is provisional. | Deepelec appropriate HW2.3 firmware |
| Original NanoVNA-F HW3.1 | JMR-Meter-v1.1-alpha.2-F-HW31-F103.bin | STM32F103 only, original update.bin loader. **Exclude bootloader v2.0.1, devices requiring update2.bin, STM32F205 and unidentified MCU variants.** Switched battery divider provisional. | Deepelec appropriate HW3.1 F103 firmware |
| NanoVNA-F V2 Rev.D | JMR-Meter-v1.1-alpha.2-FV2-RevD.bin | SYSJOINT Rev.D, verified AT32F403A 1 MiB Cortex-M4; upstream tested LCD 004000. Other LCD variants require individual review. Never use Rev.C binary. | SYSJOINT exact Rev.D original firmware |
| NanoVNA-F V3 | JMR-Meter-v1.1-alpha.2-FV3-MAX-RevB.bin | SYSJOINT Rev.B, MAX synthesizers, LCD 008000; Cortex-M4 with verified 512/1024 KiB flash; original update.bin loader. Exclude LMX, other board revisions or panels. | SYSJOINT exact V3 stock package |

**Rev.C is paused: upstream reports an unresolved 135–137.5 MHz crossover measurement fault and phase issues. Do not install earlier alpha firmware on Rev.C pending review.**

The current DeepVNA 101 HW3.2 remains on its separate hardware-tested v1.0 release. No other devices are supported by this experimental batch. The project cannot identify all board variants automatically.

## 2. Required before any experimental installation
1. Take photos or write down the original About screen, model, hardware revision, stock firmware, bootloader text, LCD ID and MCU/flash size if shown. Do not share serial numbers.
2. Download the exact matching manufacturer firmware, including every accompanying file. Preserve the original untouched folder on the computer. Do not use another revision's stock file or assume the newest release fits your instrument.
3. Back up any manufacturer-supported calibration, configurations and saved files/data. Expect to lose settings and recalibrate. Keep a second copy of important data.
4. Verify the normal manufacturer update drive works with a reliable USB data cable and sufficient charge; ensure stable power. Never format the update drive or erase the bootloader. Do not proceed if you cannot obtain the exact original recovery file.
5. For volunteer testers, first demonstrate a successful restore to the same known-good supported stock firmware using the manufacturer's normal procedure. If you are not comfortable with that procedure, do not test.
6. If there is any uncertainty about the hardware, obtain confirmation from the maintainer before proceeding. Verify the published SHA-256 and exact filename. Do not use any package marked REVIEW-DO-NOT-FLASH.

## 3. Original NanoVNA-F family: installation
For all three approved original-F profiles (HW2.2, HW2.3, HW3.1 F103 only), the normal updater is based on the model's USB disk. Follow only the exact candidate listed above.

1. With instrument switched off, connect USB to a computer using a data-capable cable.
2. Hold the middle/select key while switching on. Check the bootloader shows a compatible update prompt for update.bin, not update2.bin.
3. In File Explorer/Finder confirm the virtual update drive appears. If not, stop, recheck original manufacturer instructions and cable; do not attempt another board's updater.
4. Make a working copy of the approved device-specific JMR .bin and rename that copy to update.bin. On Windows show file extensions so it is not accidentally named update.bin.bin. Do not copy unrelated firmware or update.all from another package.
5. Copy the single candidate update.bin to the root of the virtual drive. Wait for the file copy and safe eject to finish. Follow the original updater's power-cycle prompt. Never disconnect or switch off while programming is in progress.
6. After restart, check the JMR identification and hardware target. If no normal display, repeated resets, abnormal heat or other unexpected behavior occurs, stop using it. Do not try random versions.

### HW2.2 recovery
Use the exact verified HW2.2 stock folder acquired before the trial. Re-enter the update drive by holding the middle key at power-on and repeat the manufacturer-prescribed restore. Copy all files required by that exact vendor package, not a guessed newer HW2.3/HW3.1 archive. Recalibrate.

### HW2.3 recovery
Use the stock folder explicitly intended for your HW2.3 and loader. For vendor packages requiring update.bin, update.all and supporting files, copy the required set together to the drive root. Follow the original power-cycle instructions. Recalibrate and validate against a known 50 ohm load.

### HW3.1 F103 recovery
Use the original matching F103/compatible update.bin package. If bootloader v2.0.1 or update2.bin appears, this experimental file is not for your board. Do not rename the candidate to update2.bin. Stop and follow the manufacturer procedure for the actual hardware. Restore the approved stock folder and recalibrate.

## 4. SYSJOINT NanoVNA-F V2 Rev.D: installation and recovery
Use exact V2 revision, confirmed before flashing. The original V2 user manual documents the USB drive method and historical update prerequisites. If original firmware is older than v0.2.0, follow SYSJOINT's required intermediate upgrade separately before attempting any higher version. If unclear, contact the manufacturer before testing.

1. Save the original matching SYSJOINT firmware package and demonstrate the documented recovery procedure first.
2. Switch off, connect a data USB-C cable, hold the middle square/select button and turn on. Confirm a virtual disk and expected update.bin prompt.
3. Rename a copy of ONLY the approved revision-specific JMR .bin to update.bin. Copy it to the disk root, wait for completion, eject safely, then use the manufacturer-prescribed restart. Keep power stable during programming.
4. Verify JMR identification, correct display and controls. If display is white/black, image is inverted, boot stalls or other behavior is unexpected, stop and use known-good stock recovery.
5. **Rev.C is paused.** Restore the exact manufacturer file if already testing that revision. Never use Rev.D as a substitute.
6. **Rev.D:** use the exact Rev.D stock file set. Do not manually modify either internal flash bank or external update drive. Restore using the vendor's original procedure and all required package files.
7. After recovery, confirm original version, recheck/calibrate with the exact calibration standards, and confirm normal battery and controls. Do not assume settings from JMR will survive or remain compatible.

## 4A. SYSJOINT NanoVNA-F V3 Rev.B / MAX / LCD 008000
Follow the official V3 user guide, section 9: confirm the exact V3 stock package and demonstrate restore before attempting this trial. With the instrument off, attach a data USB-C cable and hold the middle button while powering on to enter its virtual update drive. Verify the prompt expects update.bin. Back up the virtual-drive files and calibration data. Copy a renamed working copy of ONLY the exact V3 alpha.2 file to the root as update.bin; safely eject after completion and follow the vendor power-cycle procedure. Keep power stable while programming. Verify the startup says EXPERIMENTAL FIRMWARE and FV3-MAX-RevB, then perform fresh OPEN/SHORT/LOAD calibration. The JMR limit is 50 kHz–3 GHz reflection only, not the manufacturer's full capability. MAX synthesizer tuning rounds to 10 kHz. No S21 or PC-link claim; no software bootloader entry guarantee. For restoration repeat the stock V3 procedure with the exact original update.bin. An upstream owner with this Rev.B/MAX/LCD reported successful stock recovery; this exact JMR firmware has not been physically tried. If the screen is blank or incompatible hardware is detected, stop and restore stock, do not force the image or format the drive. Exclude LMX, other revisions or LCD IDs and unidentified processors. Manufacturer: https://www.sysjoint.com/index.php?id=14&lang=en&list=2&pid=11&sno=1&tpl=product_detail&uid=17 ; official V3 guide: https://www.sysjoint.com/ueditor/php/upload/file/PDF/NanoVNA-F%20V3%20Portable%20Vector%20Network%20Analyzer%20User%20Guide%20V1.0.pdf .

## 5. If the normal stock restore does not work
Stop experimenting. Preserve the device, exact hardware details, photos of any bootloader prompt, and original firmware files. Check the manufacturer's official support procedure, do not force-flash, use mass erase, format the update drive, or substitute an image for another model. Hardware-level repair or a qualified service technician may be required. Recovery is not guaranteed. Do not promise that the normal loader can always recover the instrument.

## 6. First volunteer test checklist
After confirming correct build identification:
- Power on/off several times; report hangs and display anomalies.
- Check each physical control, touch, all eight themes and native screen layout.
- Verify battery voltage/percentage against stock while under similar load; percentage is an estimate.
- Calibrate OPEN/SHORT/LOAD with correct standards. Verify a known 50 ohm load, HF/VHF/UHF and an antenna against the original firmware before relying on readings. The underlying RF engine and range are unverified on actual JMR candidate hardware; S21/USB features are not promised.
- Save settings, calibration and a measurement; restart and verify retention. Do not intentionally interrupt a physical flash write. Current persistence is in-place; power loss can erase the previous record.
- Compare cable length against a known cable and correct velocity factor.
- Perform normal recovery to original stock firmware and report outcome.
- Do not connect to an energized transmitter, transmit line or amplifier. Keep the VNA isolated from live RF sources.

Report on https://github.com/robiaman/JMR-Meter/discussions with model/revision, processor, loader, LCD ID, firmware version and checksum identifier, exact steps, expected versus actual, comparisons with stock, and recovery status. Include non-identifying photographs if useful. No serial numbers or personal details. Please report successful tests too.

## 7. Release and testing policy
- Each candidate must have final hardware/loader eligibility, exact stock recovery link, release-specific filename + SHA-256, corresponding source and license, known limitations and acknowledged volunteer risk.
- Review the exact application link map, vector table, image length, bootloader and settings ranges. No bootloader image; no mass erase. Existing core/flash gate is not a unique board identifier.
- Start with one or two specifically identified volunteers per target, preferably experienced with stock recovery. Keep stable v1.0 separate. Stop distribution for credible boot failures or new risks.
- These are Experimental Alpha 2 builds, not beta-ready. Physical recovery has not been demonstrated by JMR testers. No assurance of repair, compatibility, accuracy or future updates is given.

## Reference sources
- Manufacturer Deepelec firmware page (select correct revision, not merely latest): https://www.deepelec.com/en/2022/10/31/deepvna_101_nanovna-f-1_0_5/
- Deepelec support and manuals: https://www.deepelec.com/en/support/
- Deepelec historic package instructions: https://deepelec.com/2021/04/27/nanovna-f-1_0_0/
- SYSJOINT original V2 firmware archive/manual: https://www.sysjoint.com/index.php?id=65&lang=en&list=2&pid=11&sno=1&tpl=product_detail&uid=17
- SYSJOINT V2 user guide, firmware upgrade chapter 8: https://midsussexars.org.uk/downloads/nanovna_f_v2_user_guide_v2.pdf
- DipStick original-F board research / tested upstream recovery: https://github.com/HamRadioDude/NanoVNA-DipStick/blob/main/NANOVNA_F/README.md
- DipStick original-F community testing: https://github.com/HamRadioDude/NanoVNA-DipStick/issues/52
- DipStick F V2 revision research: https://github.com/HamRadioDude/NanoVNA-DipStick/blob/main/NANOVNA_F_V2/README.md
- Rev.C white screen report: https://github.com/HamRadioDude/NanoVNA-DipStick/issues/238
- GPLv3 license: https://www.gnu.org/licenses/gpl-3.0.html
