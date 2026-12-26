# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [1.5.2] - 2026-12-26

### Bug fixes

- Charts: improve charts auto-pinning
- Fix potential deadlock when several add-ons use X-Plane CEF

## [1.5.1] - 2026-12-23

### Bug fixes

- Fix support for ToLiss A339 v1.3 and above

## [1.5.0] - 2026-12-22

### Features

- Add support for the Aerobask Falcon 8X
- Simbrief app:
  - Add initial diversion and alternate support
  - Improved OFP briefing (NOTAMs, easier access to maps)
  - Weather tab with en-route winds from the OFP
- Charts app:
  - Airport information and frequencies auto-tuning
  - Small performance improvements
- Notpad app: add ATIS and CRAFT templates

## [1.4.0] - 2026-12-15

### Features

- Add Estimated/Actual Time of Arrival fields to the navlog; ETA is automatically updated upon takeoff (can be switched off in the Settings)
- Add experimental CPDLC/PDC support

## [1.3.0] - 2026-12-11

### Features

- Add Zibo 737 support
- Add Felis 742F support
- Add Thranda Pilatus PC12 support
- Enable the EFB for all AviTab-compatible aircrafts
- Add brightness control for aircrafts that need it
- Move update package format to Skunkcrafts v4.2+

### Bug fixes

- Fix tablet brightness in the Laminar A330

## [1.2.1] - 2026-12-08

### Bug Fixes

- Fix the EFB window not being rendered for aircrafts not declaring PANEL_2D or PANEL_3D elements (Laminar C172 for instance)
- Fix ground services for "generic" aircrafts ; only show default X-Plane chocks and GPU management for unsupported aircrafts
- Use X-Plane display name for the aircraft name in the top bar instead of the aircraft description from its acf file

## [1.2.0] - 2026-12-06

### Features

- Add plane icon overlay on geo-referenced charts
- Automatic map zoom update depending on the phase of flight (can be disabled in Settings)
- Flip pages by clicking the edges of a document in the Documents app

### Bug fixes

- Rework the Charts app top bar to make it less cluttered
- The automatic paste button may not work properly on some TrustedHTML-enabled websites

## [1.1.1] - 2026-12-04

### Bug fixes

- Increase max zoom level to 17 in the moving map view
- Allow choosing simulator or real-world time in the EFB

## [1.1.0] - 2026-12-01

### Features

- New Notepad application: allows taking notes in-flight
- Support mouse scrolling on all apps
- Better Settings app layout

## [1.0.0] - 2026-11-18

Initial release.

### Features

- In-cockpit EFB for the Laminar A330-600, ToLiss aircrafts, Aerobask Diamond DA42NG and Airfoillabs Cessna 172 Digital.
- Popup window EFB available for other aircrafts.
- Remote EFB available to display it on an external tablet or browser.
- Up to 8 applications available depending on the aircraft:
  - Simbrief OFP: download and consult all OFP details directly in the EFB
  - Weather: show weather map along the planned route
  - Takeoff and Landing performance calculators for Airbus aircrafts
  - Weight & Balance: manually configure load and fuel, with a seatmap view for Airbus aircrafts
  - Charts: display Navigraph charts in the EFB
  - Checklists: in-cockpit dynamic checklists
  - Browser: integrated EFB browser

