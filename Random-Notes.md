### Make your test environment deterministic
If you have a Network Mesh Network with multiple APs, that your test devices and host may connect to. You will need to change configurations to make the connections more deterministic. You need to pick an AP in the mesh that all of your test devices and host are near. Change their configurations to pick the BSSID of that AP. Otherwise, you may only capture part of the Network conversation. Just because they are connected to the same AP now does not mean they will reconnect to the same later.

### WEP and WPA/WPA2 in pre-shared
* You need to set the password to your test AP in Wireshark. For Wireshark setup, see Wireshark's WiKi [How To Decrypt 802.11](https://wiki.wireshark.org/HowToDecrypt802.11).
* You will need to reconnect the devices you are tracing to your test AP, while Wireshark is logging.
* With these considerations, you should be able to see the content of the captured data packets.
* If you experience dropped packets, experiment with different filter options. eg `esp32shark.py -c6 -o "b4:e6:2d" -b -f "session"`
* To see any part of a ping request (ICMP echo), displayed by Wireshark. I had to have the AP authentication captured for both parties involved in the ping. Even if large packets were used, there was no indication of ping activity.

### Ubuntu misc
To find the channel to which Ubuntu WiFi is connected.
```
sudo iw dev wlp170s0 info
```
To edit WiFi configuration
```
 nm-connection-editor
```
