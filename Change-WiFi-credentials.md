If you wanto to change WiFi ssid and password without using the Yi app, you can do it with an SD card.

1. Remove power from the cam.
2. Download the following archive and decompress it to a FAT32 formatted SD card: [sdwifi.tar.gz](https://github.com/roleoroleo/yi-hack-Allwinner/files/5578182/sdwifi.tar.gz)
3. Edit the file configre_wifi.cfg according to your needs.
   Pay attention to the special chars:
   * Don't use backslash char \
   * Don't use double quote " around ssid and psk
   * Space chars are allowed
3. When you open the SD card you must have the yi-hack folder with 3 files inside.
```
/ --- yi-hack --- configure_wifi.cfg
              |-- configure_wifi.sh
              |-- startup.sh
```
4. Insert the SD into the cam and power on it.
5. The cam will reboot once.
6. Check the wifi connection.
7. Remove the SD card.
