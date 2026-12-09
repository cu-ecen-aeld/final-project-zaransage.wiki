# Final Project Schedule

This page is for the final project related scheduling tasks.

## Helpful Markdown Links

[Organizing information with tables](https://help.github.com/en/articles/organizing-information-with-tables)

## Status Icons

- :x: Not started (Issue should include DoD)
- :heavy_check_mark: Complete (Issue should contain implementation detail and an up-to-date DoD)
- :heavy_plus_sign: In Progress (Issue should have an up-to-date DoD and status)
- :red_circle: Blocked (Issue should include DoD and a link to the blocker)

## Project Backlog

| Target Milestone | Status | Owner | Issue Link |
|---|---|---|---|
| Sprint 1 | :heavy_check_mark: | Dana | [Set up Repository](https://github.com/zaransage/StackWarden/issues/6) |
| Sprint 1 | :heavy_check_mark: | Dana | [Moisture Probe Data Input Prototype 2](https://github.com/zaransage/StackWarden/issues/13) |
| Sprint 1 | :heavy_check_mark: | Dana | [Complete Materials for Week 1](https://github.com/zaransage/StackWarden/issues/8) |
| Sprint 1 | :heavy_check_mark: | Dana | [Moisture Probe Data Input Prototype 1](https://github.com/zaransage/StackWarden/issues/9) |
| Sprint 1 | :heavy_check_mark: | Dana | [Select chassis and protective case](https://github.com/zaransage/StackWarden/issues/1) |
| Sprint 1 | :heavy_check_mark: | Dana | [Acquire Wood Moisture Probe](https://github.com/zaransage/StackWarden/issues/3) |
| Sprint 1 | :heavy_check_mark: | Dana | [Acquire Raspberry Pi](https://github.com/zaransage/StackWarden/issues/4) |
| Sprint 1 | :heavy_check_mark: | Dana | [Acquire power station](https://github.com/zaransage/StackWarden/issues/5) |
| Sprint 1 | :heavy_check_mark: | Dana | [Deploy Yocto image onto Raspberry Pi](https://github.com/zaransage/StackWarden/issues/2) |
| Sprint 1 | :heavy_check_mark: | Dana | [Test solar and battery discharge](https://github.com/zaransage/StackWarden/issues/7) |
| Sprint 2 | :x: | Dana | [Test analog-to-digital adapters](https://github.com/zaransage/StackWarden/issues/11) |
| Sprint 2 | :x: | Dana | [Build ADC and Photo Transistor Assembly](https://github.com/zaransage/StackWarden/issues/19) |
| Sprint 2 (Fallback) | :x: | Dana | [OpenCV camera-reading experiment](https://github.com/zaransage/StackWarden/issues/14) |
| Sprint 3 | :x: | Dana | [Figure out assembly for probe and pickups](https://github.com/zaransage/StackWarden/issues/17) |
| Backlog | :x: | Dana | [Build out containers for power and RPI](https://github.com/zaransage/StackWarden/issues/16) |
| Backlog | :x: | Dana | [Container for RPI and probe and power lead assembly](https://github.com/zaransage/StackWarden/issues/18) |

## Sprint Objectives

**Sprint 2: Sensor Interface**

Demonstrate phototransistor measurements through the ADC and I2C interface on the Raspberry Pi. Expand to multiple channels if the initial interface works. OpenCV remains an alternative if optical sensing through discrete components proves impractical.

**Sprint 3: Assembly and Integration**

Fit the sensor interface to the moisture probe, integrate the readings with the embedded software, and demonstrate network reporting. Additional software issues will be defined following Sprint 2 results.

**Future Work**

Finalize outdoor enclosures, power connections, weather protection, and longer-duration unattended operation if time permits.

## References

1. [StackWarden Project Board](https://github.com/users/zaransage/projects/2/views/1?layout=board)