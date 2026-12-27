# T8L Wi-Fi Simulator

English | [Русский](README.ru.md)

An experimental [ExpressLRS](https://github.com/ExpressLRS/ExpressLRS) fork that lets a RadioMaster T8L connect to a simulator over Wi-Fi. Based on upstream commit `ae3e588bd24490777c651413b37b9572468883c5`.

## Changes

- Enables the Wi-Fi Joystick service and the `/udpcontrol` HTTP endpoint for ESP8266/ESP8285 transmitters.
- Enables `T8L_SIM_WIFI_AUTOSTART` in the `Unified_ESP8285_2400_TX_via_WIFI` build. Wi-Fi mode starts approximately five seconds after power-on. This flag applies to the whole unified build, not exclusively to T8L.
- Setting `wifi_auto_on_interval = -1` disables autostart in the code, but this route back to radio mode has not been tested on hardware.
- FeelFPV discovery was verified using UDP broadcast. The `_elrs._udp` mDNS service is not registered on ESP8266.

This is not an official ExpressLRS or RadioMaster release. **Normal radio communication with a receiver is unavailable while Wi-Fi mode is active.** The experimental firmware may affect receiver compatibility. Backup restoration and the route back to radio mode have not been tested. Establish and verify a recovery method before using it on another device.

## Build

PlatformIO Core and the ExpressLRS build dependencies are required. On Linux:

```bash
cd src
ELRS_UNIFIED_CONFIG=radiomaster.tx_2400.t8l pio run -e Unified_ESP8285_2400_TX_via_WIFI
```

A Linux build from this repository succeeded using 47,804 of 81,920 bytes of RAM and 485,468 of 991,216 bytes of flash. The resulting image contains the RadioMaster T8L configuration, but this particular rebuild has not been tested on the device.

Building does not flash the device. Use only with compatible hardware. Personal network settings and backups are not included in this repository; check your own images and configuration files for private data before publishing them.

## Simulator setup

Configure ELRS to connect to your home Wi-Fi, power on the radio normally, and connect your phone to the same network. In FeelFPV, select Controller and Mode 2. The tested device used these settings:

| Control | Axis | Inverted |
|---|---:|---|
| Roll | 1 | Yes |
| Pitch | 2 | Yes |
| Yaw | 4 | No |
| Throttle | 3 | Yes |

Assignments depend on the radio configuration and app. Check every axis and direction before use. Running two FeelFPV variants simultaneously may cause a conflict on UDP port 11000.

## Verification and limitations

On one T8L, after a full power cycle with USB disconnected, the module joined the home network and FeelFPV detected the radio. Each of the four axes was checked in one direction. A separate network test received 2,664 UDP frames over eight seconds. Latency, long-term stability, power consumption, all endpoints, and real receiver operation were not fully tested.

The tested radio's main controller was updated from v1.7 to the official v1.8 after communication problems with experimental ELRS firmware. This is an observation on one device, not an established minimum version requirement.

## License and upstream

ExpressLRS and the changes in this fork are distributed under the GNU GPL v3. See [LICENSE](LICENSE). Trademarks belong to their respective owners. The original upstream project description is preserved in [README.upstream.md](README.upstream.md).
