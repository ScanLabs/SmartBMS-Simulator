# Firmware files – SmartBMS Sim

One folder per version. For each board type (`28`, `35-ST7796`, `node`):

| File | Use | Address |
|---|---|---|
| `SmartBMS-Sim-<type>-<version>-factory.bin` | complete installation: bootloader, partitions and firmware. **Erases the settings** | `0x0` |
| `SmartBMS-Sim-<type>-<version>-ota.bin` | firmware only, for the `/update` page of the board. Keeps the settings | – |

`SHA256SUMS.txt` lists the checksum of every file.

The easiest way is the browser installer: https://www.scanlabs.it/install/sim/

## esptool (advanced)

Classic ESP32, 4 MB flash. Complete installation on COM5, replace `<version>` with the one you downloaded:

```
esptool --chip esp32 --port COM5 --baud 921600 write_flash 0x0 SmartBMS-Sim-node-<version>-factory.bin
```

Use `--baud 460800` if writing fails. Use of these files is subject to [LICENSE.md](../LICENSE.md).
