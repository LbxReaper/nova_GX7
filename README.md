# NOVA GX7

\<p align="center">
&#x20; \<img src="docs/images/logo-light.svg" alt="NOVA" width="300">
\</p>

\<h3 align="center">Research and porting project for the original Panasonic Lumix DMC-GX7 (2013)\</h3>

This repository is an experimental research fork of [NOVA](https://github.com/frxncyyy/nova). Its goal is to investigate the feasibility of adapting NOVA to the **original Panasonic Lumix DMC-GX7**.

This camera must not be confused with the **GX7 Mark II**, also known as the GX80 or GX85. These are different camera models with different hardware and firmware architectures.

## Project goals

The project focuses on understanding the original GX7 firmware and identifying the requirements for a possible NOVA port.

Current research areas include:

- Firmware extraction and static analysis.
- RAM acquisition through the camera's USB service interface.
- Analysis of the GX7 boot process and memory layout.
- Identification of executable components and processor architectures.
- Comparison of the GX7 firmware with the existing NOVA implementation.
- Investigation of possible extension points for a future RAM-based add-on.

## Current research status

The original GX7 firmware (version 1.3) has been extracted and analysed.

An 8 MiB RAM dump was obtained through the camera's USB service interface (`04DA:2370`). The dump enabled the recovery and verification of the encrypted firmware partitions.

Initial analysis indicates:

- The main firmware contains code from the MN103 processor family.
- A separate firmware component contains ARM code.
- The exact roles of all firmware components and their interaction are still under investigation.
- The existing NOVA loader and GX80-specific code cannot be assumed to work on the original GX7.

**There is currently no working NOVA port, installer or modified firmware for the original GX7.**

This repository documents research findings and compatibility investigations. It does not provide a firmware modification ready for installation.

## RAM acquisition

The GX7 RAM dump was obtained using the USB service-mode procedure and probe scripts from:

[buttonquails/lumix-tz100-zs100-usb-service](https://github.com/buttonquails/lumix-tz100-zs100-usb-service)

The same service-mode procedure and readout workflow were used successfully on the original GX7.

The upstream project provides the USB probe implementation. GX7-specific acquisition details and analysis are documented separately.

See: [**GX7 RAM Dump Procedure**](docs/GX7_RAM_DUMP.md)

The upstream scripts are not redistributed in this repository. Please refer to their original project for source code, dependencies and licensing.

## Relationship to the original NOVA project

NOVA was originally developed for the Panasonic Lumix GX80, GX85 and GX7 Mark II.

It provides features such as:

- Film simulations and colour profiles.
- Real-time LUT processing.
- Additional video modes and recording options.
- Extended camera menus and controls.
- A RAM-based add-on loaded from the SD card.

The existing implementation is designed around the hardware and firmware of those camera models. It is not directly compatible with the original GX7.

This fork preserves the original NOVA project as its starting point while investigating what would be required for a separate implementation targeting the 2013 GX7.

**Upstream project:** [frxncyyy/nova](https://github.com/frxncyyy/nova)

## Safety and limitations

This is a research project.

- No modified GX7 firmware is provided.
- No working installation procedure has been established.
- No firmware flashing or write operation is part of the RAM acquisition procedure.
- Original firmware files, RAM dumps, decrypted partitions and extracted key material are not distributed here.
- Findings that have not been independently verified are identified as preliminary.

Use the information only for research on hardware you own. Any future firmware modifications would require separate testing and validation.

## Credits and licences

- **NOVA:** Original project by [frxncyyy](https://github.com/frxncyyy/nova). Original source code and licensing terms are retained.
- **Lumix USB service research:** [buttonquails/lumix-tz100-zs100-usb-service](https://github.com/buttonquails/lumix-tz100-zs100-usb-service). The service-mode workflow and USB RAM probe used for the GX7 acquisition originate from this project.
- **Additional firmware research:** The work builds on publicly available research from the Lumix reverse-engineering community.

All original and third-party licence notices must remain intact. See the included licence files for details.

---

\<p align="center">
&#x20; \<sub>Independent research project. Not affiliated with or endorsed by Panasonic.\</sub>
\</p>
