Welcome to the WiFiPcap Wiki!

The Arduino Sketch streams WiFi packets encapsulated with PCAP to Wireshark. Uses the WiFi Promiscuous feature of the ESP32-S3 to capture and stream PCAP encapsulated packets to Wireshark through the USB CDC interface.

While connected or not connected to Wireshark, the Arduino Sketch continuously caches connection details that Wireshark needs to decrypt data frames. These packets are presented as a prologue to Wireshark when later connected. They will all share the same timestamp. For this feature, PSRAM must be enabled.


