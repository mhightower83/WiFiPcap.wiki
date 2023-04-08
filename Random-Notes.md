### Make your test environment deterministic
If you have a Network Mesh Network with multiple APs, that your test devices and host may connect to. You will need to change configurations to make the connections more deterministic. You need to pick an AP in the mesh that all of your test devices and host are near. Change their configurations to pick the BSSID of that AP. Otherwise, you may only capture part of the Network conversation. Just because they are connected to the same AP now does not mean they will reconnect to the same later.

### Ubuntu misc
To find the channel to which Ubuntu WiFi is connected.
```
sudo iw dev wlp170s0 info
```
To edit WiFi configuration
```
 nm-connection-editor
```
# Ubuntu - Issue
WiFiPcap fails to capture ping packets when Ubuntu is configured for 2.4 Gh band.
