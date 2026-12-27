# Changelog

All notable changes to this project will be documented in this file.

## [Unreleased]
### Added
- Publish Home Assistant sensors for the position's `altitude` and `heading`
- Add `gps_accuracy` to the device_tracker attributes when the connector provides the accuracy of the position (`position.accuracy`, in meters)
- Publish the climatization `target_temperature` as a sensor when the vehicle has no climatization start-stop command, so no climate entity carries it
- Publish the climatization settings `window_heating`, `seat_heating`, `climatization_at_unlock` and `climatization_without_external_power` as binary_sensors, or as switches when the connector can change them

### Fixed
- Registers with Home Assistant when the MQTT client connects before plugin startup

## [0.6.6] - 2026-07-05
### Added
- Publish a Home Assistant binary_sensor for the vehicle's `parking_brake`
- Publish Home Assistant discovery for the combustion drive's `oil_level` (engine oil level)

### Changed
- Updated dependency `carconnectivity-plugin-mqtt` to `>=0.10.5`

## [0.6.5] - 2026-04-24
### Changed
- Updated dependencies (carconnectivity-plugin-mqtt, pylint, bandit, Flask)

## [0.6.4] - 2026-02-12
### Fixed
- Fixes battery temperature unit assignment

## [0.6.3] - 2026-01-23
### Added
- Adds a button to force update single connector data

## [0.6.2] - 2026-01-20
### Added
- Adds a button to force update all carconnectivity data

## [0.6.1] - 2026-01-11
### Changed
- Compatibility for Carconnectivity 11.5

## [0.6] - 2026-01-05
### Added
- Adds new attributes for supported vehicles for range at 100%, consumption, battery and tank capacity, wltp range

## [0.5.1] - 2026-01-04
### Fixed
- Updated version requirements for carconnectivity-plugin-mqtt

## [0.5] - 2026-01-04
### Added
- Support for initializing attributes on startup form static entries in the configuration

Note: This plugin is required for compatibility with CarConnectivity version 0.11 and higher.

## [0.4.1] - 2025-11-02
### Changed
- Updated some dependencies

## [0.4] - 2025-04-17
### Added
- state_class attribute added to all entities this value is relevant for

### Changed
- Updated dependencies

## [0.3] - 2025-04-02
### Fixed
- Allowes to have multiple instances of this plugin running
- Correct unit based on locale in mqtt plugin
- Setting retain flag on homeassistant specific topics

### Changed
- Updated dependencies

## [0.2] - 2025-03-20
### Added
- Set correct device class
- Added adblue_level
- Added adblue_range
- Added controls for window heating
- Added controls for charging settings

## [0.1.1] - 2025-03-10
### Fixed
- Fixed bug that lead to device tracker not being announced for non electric vehicles

## [0.1] - 2025-03-02
Initial release, let's go and give this to the public to try out...
Most attributes are provided as entities in Auto discovery mode.
Support for MQTT Lock ans MQTT HAVC is provided.

[unreleased]: https://github.com/tillsteinbach/CarConnectivity-plugin-mqtt_homeassistant/compare/v0.6.6...HEAD
[0.6.6]: https://github.com/tillsteinbach/CarConnectivity-plugin-mqtt_homeassistant/releases/tag/v0.6.6
[0.6.5]: https://github.com/tillsteinbach/CarConnectivity-plugin-mqtt_homeassistant/releases/tag/v0.6.5
[0.6.4]: https://github.com/tillsteinbach/CarConnectivity-plugin-mqtt_homeassistant/releases/tag/v0.6.4
[0.6.3]: https://github.com/tillsteinbach/CarConnectivity-plugin-mqtt_homeassistant/releases/tag/v0.6.3
[0.6.2]: https://github.com/tillsteinbach/CarConnectivity-plugin-mqtt_homeassistant/releases/tag/v0.6.2
[0.6.1]: https://github.com/tillsteinbach/CarConnectivity-plugin-mqtt_homeassistant/releases/tag/v0.6.1
[0.6]: https://github.com/tillsteinbach/CarConnectivity-plugin-mqtt_homeassistant/releases/tag/v0.6
[0.5.1]: https://github.com/tillsteinbach/CarConnectivity-plugin-mqtt_homeassistant/releases/tag/v0.5.1
[0.5]: https://github.com/tillsteinbach/CarConnectivity-plugin-mqtt_homeassistant/releases/tag/v0.5
[0.4.1]: https://github.com/tillsteinbach/CarConnectivity-plugin-mqtt_homeassistant/releases/tag/v0.4.1
[0.4]: https://github.com/tillsteinbach/CarConnectivity-plugin-mqtt_homeassistant/releases/tag/v0.4
[0.3]: https://github.com/tillsteinbach/CarConnectivity-plugin-mqtt_homeassistant/releases/tag/v0.3
[0.2]: https://github.com/tillsteinbach/CarConnectivity-plugin-mqtt_homeassistant/releases/tag/v0.2
[0.1.1]: https://github.com/tillsteinbach/CarConnectivity-plugin-mqtt_homeassistant/releases/tag/v0.1.1
[0.1]: https://github.com/tillsteinbach/CarConnectivity-plugin-mqtt_homeassistant/releases/tag/v0.1
