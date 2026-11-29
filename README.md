# The explanation of the code: how this ESP32 microcontroller blocks ads

![Description](https://raw.githubusercontent.com/Indranuj829/web-adblocker-using-esp32/main/img1)

## The core embedded C libraries used for this:
### Basically the project uses an esp32 devkit V1 + a oled screen to give an small tiny os interface.
### So FS.h is the core file system wrapper library built into the ESP32 ,Arduino core, providing a unified API to manage files and directories across different storage media.
### LittleFS.h is the smaller version of FS.h actually built for exp32,arduino uno etc...In code both are used for convenience.
### WiFi.h:The WiFi.h library in the ESP32 Arduino core provides built-in 802.11b/g/n Wi-Fi capabilities for ESP32 microcontrollers without needing an external Wi-Fi shield.
### WebServer.h:In this project the esp32 acts as a server or a middle men (filter) so this library is used to configure esp32 to a server.
### WiFiUdp.h:Is a built-in header file in the ESP32 Arduino Core that lets your ESP32 send and receive User Datagram Protocol (UDP) packets over Wi-Fi without needing to install any external libraries.More detailed info about this given in end of this readme file.

