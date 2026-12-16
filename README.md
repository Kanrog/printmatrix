# PrintMatrix

A Wi-Fi LED dot matrix that shows the print progress of up to 32 Klipper
printers at a glance. A small Wemos D1 mini (ESP8266) asks each printer's
Moonraker for its status every few seconds and shows every active printer as a
progress bar on a MAX7219 LED matrix. Heating, printing, paused, finished and
errors each have their own pattern, so you can read it from across the room.
It's set up from a web page on the device and updates itself.

**Website, parts list and wiring: <https://kanrog.com/printmatrix/>**

**Install it from your browser: <https://kanrog.com/esp-flasher/?p=printmatrix>**

This repository holds the firmware releases and the project website.
