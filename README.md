# FC Remote firmware

Built firmware for the two units of the FC Remote system: the Bluetooth bridge on the aircraft (ESP32-S3) and the LoRa ground unit (T-Beam).

The FC Remote app reads `manifest.json` here and installs a release on a unit over Bluetooth. `releases/<version>/` holds the two images of a release. A release never changes once it is published.

The files are written by the release workflow of the source repository. Do not edit them by hand.
