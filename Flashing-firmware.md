
## Prepararation

* Upgrade to the latest Betaflight Configurator.
* Before upgrading always save a `diff` of the current configuration. Using `status` command you get some info about hardware being used.
* You can also save a `diff` using Presets tab using the `save backup` button.
* Except `master` and `profile` most settings should be able to migrate from a previous version.


_Note: Configurator only supports Betaflight version 4.0 and beyond. Older versions only have access to the firmware flasher tab or CLI._


## Flashing

| Type | Version |
| :--- | :--- |
| Release | Stable | None |
| Candidate | Preview | 
| Development | Test |

* After selecting a build type select the board using the list or use the `Auto-detect` button.
* Always use `Full Chip Erase` unless instructed otherwise.

_Note: Using `Show Release Candidates` with `Expert Mode` enabled gives access to development builds_


## Cloud Build

Betaflight 4.4 pushes the limits of flash size on 512K targets.

To extend support we introduce cloud builds where we define the options needed for our build to reduce flash size and even enable us to use features only available for 1M targets before.


### Target defines

We have defines for `GYRO`, `ACC`, `BARO`, `FLASH`, `SDCARD` or `MAX7456` in the target configuration.

_Note: If we are missing any information please reach out on Discord to help us add any missing defines to the configuration._


### Radio Protocols

Select the receiver wire protocol used. The most common are:

| Protocol | Description |
| :--- | :--- |
| CRSF | TBS Crossfire or ExpressLRS|
| GHST | Ghost |
| SBUS | FrSky or Futaba |

### Telemetry Protocols

Select the telemetry protocol used. For CRSF or GHST protocols this is included by default to ease configuraton.

Note that ExpressLRS uses CRSF protocol.
SPI configuration is done in the target.


### Other Options

| Option | Description |
| :--- | :--- |
| AKK (SA Fix) | SA patch for AKK hardware |
| Flash | Enable blackbox |
| GPS | Enable GPS |
| LED | Enable 32 LEDs |
| LED64 | Enable 64 LEDs |
| MAG | Enable magnetometer |
| OSD | Enable OSD using MAX7456 |
| OSD_HD | Enable HD OSD |
| PIN IO | Enable PINIO |
| VTX | Enable VTX |


### Motor Protocol

Select ESC protocol being used. DShot is default.


### Custom Defines

You can add a custom define to bake into the build:

| Define | Description |
| :--- | :--- |
| BATTERY_CONTINUE | See [#11084](https://github.com/betaflight/betaflight/pull/11084) |
| DASHBOARD | OSD Dashboard |
| EMFAT_AUTORUN | Adds FAT emulation for onboard flash or MSC |
| EMFAT_ICON | Adds (Windows) icon for FAT Emulation |
| ESCSERIAL_SIMONK | Adds support for SimonK ESC Firmware |
| GPS_PLUS_CODES | Use Open Location Code |
| SERIAL_4WAY_SK_BOOTLOADER | Allow flashing APD / BlHeli ESC using serial 4way |

_Note: See also [hardware defines](https://github.com/betaflight/betaflight/blob/master/docs/Manufacturer%20Design%20Guidelines.md#42-definitions-for-unified-targets)_


## Local flashing

To flash local development firmware with optional custom configuration:

1. Use the `Load Firmware local` button to load target configuration or click `Auto-detect` or when in `DFU` mode select a board manually.
2. Using the same button to load a local hex file.


## Troubleshooting

- Use a good quality data cable.
- Try disconnecting all cables from your PC first, try rebooting, other ports, upgrade drivers.
- Try DFU mode (use boot button on FC while plugging in, use `Activate Boot Loader / DFU` button in setup tab or use `bl` command in CLI.
- Linux needs configuration to allow flashing.
- MacOS or Windows does not need any drivers.
- Try IRC Driver Fix or Zadig.


