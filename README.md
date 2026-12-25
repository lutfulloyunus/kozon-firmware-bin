# Boiler sensor: firmware releases

Ready-made firmware files for an ESP32 device that measures boiler inlet and outlet water temperature. The source code is in a private repository.

- `firmware/version.json`: latest version, file path, size and MD5
- `firmware/kozon-<version>.bin`: firmware image

Devices check this repository every 6 hours and update themselves over the air when a new version appears.

C++ · ESP32 · DS18B20 · LCD 16×2 · Bluetooth setup · OTA

> `publish.sh` faylni avtomatik chiqaradi. `firmware/` ichini qo'lda o'zgartirmang.
