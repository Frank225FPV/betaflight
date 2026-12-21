# Betaflight 2026.12.1 — SpeedyBee F405 V4 SD SPI Mode 0

This branch is based directly on the official Betaflight 2026.12.1 release commit:

- Upstream repository: https://github.com/betaflight/betaflight
- Release tag: `2026.12.1`
- Base commit: `f788303e009a5d3b5f151345db622bd756b0b7e0`

## Change

Only the SD-card driver is changed in the firmware source:

`src/main/drivers/sdcard_spi.c`

During SD-card SPI initialization, the driver now explicitly applies the already-declared `SDCARD_SPI_MODE` setting through `spiSetClkPhasePolarity()`. In this release the setting is `SPI_MODE0_POL_LOW_EDGE_1ST`.

The STM32 SPI HAL maps `leadingEdge = true` to clock polarity low and first-edge sampling, i.e. SPI Mode 0. This is a per-device setting; it does not change the global SPI configuration for other devices.

## Target

`SPEEDYBEEF405V4` (STM32F405).

## Build

The GitHub Actions workflow `.github/workflows/build-speedybee-spi0.yml` builds the `SPEEDYBEEF405V4` revision target and uploads the generated HEX file together with its SHA-256 checksum.

A successful workflow run is required before treating any HEX as ready to flash. This branch has not yet been validated by a completed build or on the flight controller.
