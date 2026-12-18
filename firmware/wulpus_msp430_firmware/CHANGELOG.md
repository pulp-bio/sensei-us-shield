# Changelog

All notable MSP430 firmware changes are documented here. The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and version numbers follow [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Fixed

- Acquisitions that stall no longer hang the firmware: the sequencer wait uses the event bitmask (`|` instead of `||`), an unfinished acquisition is abandoned at the period tick (USS reset, frame skipped), and the SPI DMA wait times out, re-initialising SPI/DMA before every frame.
- One frame that the host reads late or not at all no longer stops the acquisitions for good: an abandoned acquisition powers the USS down before resetting it (the configuration that follows was skipped while the USS was still busy) and switches the pulser and front end off, and every acquisition starts at a fresh period tick.

### Added

- Optional staggered front-end power-up (`WULPUS_PWRUP_STAGGER`, default off): +HV first, then -HV, VGA rail, preamplifier rail and amplifier enables (`WULPUS_PWRUP_*_US`), so their inrush currents reach the battery one after another. Needs `dcdc_turnon <= meas_period - 500 us`.
- Optional `WULPUS_HV_SUPPLY_KEEP_ON` (default off): the HV DC-DC input switch stays on between frames during a session and is switched off between sessions.

### Changed

- Staggered front-end power-up and HV DC-DC input switch kept on during a session are now the default (`WULPUS_PWRUP_STAGGER=1`, `WULPUS_HV_SUPPLY_KEEP_ON=1`).

## [1.0.0] - 2026-09-04

### Added

- Initial WULPUS PRO shield firmware, derived from the WULPUS-pro MSP430 firmware.
- BioGAP host configuration and 804-byte SPI frame transfer with a 4-byte header and 400 16-bit samples.
- GPIO control for the preamplifier, VGA, low-pass filter, envelope detector, high-voltage converters, high-voltage multiplexer, and pulser.
- VGA RC precharge timing and gain-slope wiper configuration for fixed-gain and time-gain-compensation modes.
- Dedicated timer support for precise VGA precharge control.

### Changed
