## `esp32shark.py --help`
```
usage: esp32shark.py [-h] [--channel {1,2,3,4,5,6,7,8,9,10,11}]
                     [--no_time_sync] [--port PORT]
                     [--unicast UNICAST | --oui OUI | --no_addr]
                     [--multicast [MULTICAST] | --broadcast]
                     [--filter_mask FILTER_MASK | --filter_all | --filter_session]

Pipes WiFiPcap into Wireshark

options:
  -h, --help            show this help message and exit
  --channel {1,2,3,4,5,6,7,8,9,10,11}, -c {1,2,3,4,5,6,7,8,9,10,11}, --ch {1,2,3,4,5,6,7,8,9,10,11}
                        Select/Change WiFi Channel
  --no_time_sync, -n    No time sync between Host and WiFiPcap.
  --port PORT, -p PORT  Full device path for USB CDC device connected to
                        WiFiPcap.
  --unicast UNICAST, -u UNICAST, --mac UNICAST
                        unicast/MAC, 6 bytes of Source or Destination Address
                        of interest expressed in hex and quoted, with "-" or
                        ":" for byte separator
  --oui OUI, -o OUI     OUI, first 3 bytes of Source or Destination Address of
                        interest in quotes with "-" or ":" separator
  --no_addr             Clear Unicast/OUI filter option
  --multicast [MULTICAST], -m [MULTICAST]
                        Use with --unicast or --oui to capture multicast
                        responses. First 3 or 6 bytes of a Multicast Address
                        in hex and quoted, with "-" or ":" for byte separator.
                        For a 3 byte value pad with zeros to 6 bytes.
  --broadcast, -b       Use with --unicast or --oui to capture broadcast
                        responses.
  --filter_mask FILTER_MASK, -f FILTER_MASK, --filter FILTER_MASK
                        Specify WiFi filter mask. See example and mnemonic
                        list below.
  --filter_all, -a      Capture all packets possible includes type control
  --filter_session      Capture AP connection and Data related packets

Defaults to starting capture with WiFiPcap using current WiFi Channel
and set to GMT based on Host System's time. The captured stream is piped
into Wireshark which begins capturing to a file.

Use '--filter_...' options to reduce traffic through the USB CDC interface.
Think of this as a stage 1 filter in front of Wireshark.
When the filter option is omitted, the previous filter uploaded is used.

Examples:

  esp32shark.py --filter_session --ch=11

  esp32shark.py -c6 --filter_mask "mgmt|data"

  esp32shark.py -c1 --filter_all

  esp32shark.py -c6 --filter "mgmt|data" --oui "00:DD:00" --multicast

These mnemonics represent filter options offered by the ESP32 SDK.
Join these mnemonics with '|' to construct a FILTER_MASK:

  all_mask    Keep all packets
  fcsfail     FCS failed packets, also includes bad packets

    Packets with type:
  mgmt          WIFI_PKT_MGMT
  ctrl          WIFI_PKT_CTRL
  data          WIFI_PKT_DATA
  misc          WIFI_PKT_MISC

  mpdu        MPDU a kind of WIFI_PKT_DATA
  ampdu       AMPDU a kind of WIFI_PKT_DATA

    WIFI_PKT_CTRL subtypes:
  wrapper       Control Wrapper
  bar           Block Ack Request
  ba            Block Ack
  pspoll        PS-Poll
  rts           RTS
  cts           CTS
  ack           ACK
  cfend         CF-END
  cfendack      CF-END+CF-ACK
  ctrl_mask     All WIFI_PKT_CTRL subtypes

    Custom - not in the ESP32 SDK
  session    Uses logic in callback function to select packets related
             to AP connections
  fcslen     Experimental, FCS Length include in packet length

  0x10000    Hex constant are also supported

more help at https://github.com/mhightower83/WiFiPcap
[+] Exiting ...
```