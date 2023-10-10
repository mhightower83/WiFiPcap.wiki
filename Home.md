Welcome to the WiFiPcap Wiki!

This Arduino Sketch streams WiFi packets encapsulated with PCAP to Wireshark. Uses the WiFi Promiscuous feature of the ESP32-S3 to capture and stream PCAP encapsulated packets to Wireshark through the USB CDC interface.

While connected or not connected to Wireshark, the Arduino Sketch continuously caches connection details that Wireshark needs to decrypt data frames. These packets are presented as a prologue to Wireshark when later connected. Prologue packets will all share the same timestamp. For this feature, PSRAM must be enabled. 
> Update: When PSRAM is not available, a small DRAM CACHE of 32K is used. Macro define USE_DRAM_CACHE offers more control over this. Defined in `WiFiPcap.ino.globals.h`.

In order to cache meaningful data, the Channel that the ESP32 monitors - must be preset in advance.

eg.
```
esp32shark.py -c11 -f"session" -t
```
This was intended for testing without running Wireshark; however, it works for presetting the channel.


