# Changelog

All notable changes to this module are documented here.
The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this module uses [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [2.0.0]

Requires Companion 5.1 or later. Existing buttons are converted, and their feedback colours are kept.

### Added

- Support for the LPU-1. The module finds out by itself which model it is.
- Playback names, states, cue counts and settings, and a summary of the active playbacks, as variables.
- Actions to start or release a playback, and to change its Go Mode, Repeat, Background and Exclusive settings.
- Feedbacks for the state, cue, settings and values of a playback, and for any playback being active.
- Playback numbers and values can come from variables.

### Changed

- Moved to the current Companion module API.
- Feedbacks use the normal button style settings.
- Intensity and speed variables are always percentages. They used to switch between percentages and fractions.
- Playback Go starts the playback right away, where it took half a second.
- The connection status shows whether the LPU is answering.

### Fixed

- Flash Playback did nothing on an LPU-2. It can now be turned on and off. Existing flash buttons have to be set to On or Off.
- The ready-made speed buttons did not send an amount. Existing ones are corrected.
- Several actions at once could get lost.

## [1.0.3]

- Last release for Companion 2.
