# Changelog

## 2.0.4 - 2026-12-28

- Minor bug fix

## 2.0.3 - 2026-12-24

- New: ScanLabs Engineering splash screen at power-on on the boards with display (about 5 s, tap the screen to skip)
- New: ScanLabs Engineering references on the web pages (page titles and footer)
- Fix: Daly mode answers the requests the Android app sends to address 0x81 (it repeated them forever and never
  asked for the data)
- Fix: Daly mode answers the multiple write requests (0x10), such as the clock setting sent by the app

## 2.0.2 - 2026-12-24

- New: trace of the phone apps in the diagnostic log: every write and read with its characteristic, security
  events, and a summary for each connection (to compare iPhone and Android)
- New: serial commands `trace 0|1` and `mark <text>` (marker line in the log)

## 2.0.1 - 2026-12-23

- New: diagnostic log on the serial port (connections, disconnection reasons, Wi-Fi events, crash summary)
- New: serial commands `diag` (status line) and `hex 0|1` (packet dump on/off)
- New: captive portal: a phone connected to the simulator access point opens the Wi-Fi page by itself
- New: the screen saver box also shows the Bluetooth name seen by phone apps

## 2.0.0 - 2026-12-22

- New: connection to the home Wi-Fi network, together with the access point
- New: firmware update from the web page (/update) and automatic updates
