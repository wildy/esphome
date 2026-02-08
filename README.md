# ESPHome configurations

Link to the official ESPHome site: https://esphome.io/

# Using ESPHome Device Builder in Docker:

[Here's](https://esphome.io/guides/getting_started_command_line/#esphome-device-builder-docker) the official guide.

TL;DR:

```
docker run --rm --net=host -v "${PWD}":/config --privileged -v /dev/serial/by-id/usb-Silicon_Labs_CP2102_USB_to_UART_Bridge_Controller_0001-if00-port0:/dev/ttyUSB0 -it ghcr.io/esphome/esphome
```
(`--privileged -v [serial stuff]` is needed if you want to pass through your serial to not deal with flashing your device via the browser the first time).
