# `--oui '02:DD:00'`
The MAC address is a total 0f 6 bytes (standards will call them octets). The first three bytes of the MAC address are the OUI, Organizational Unique Identifier, part. The OUI is administered by the IEEE and uniquely identifies the Vendor.  The Vendor is responsible for ensuring that the last 3 bytes paired with OUI are globally unique.

In the OUI, the first two least significant bits of the first byte are special. Bit 0 when set, indicates a multicast address. Bit 1 when set, indicates that the MAC address is not unique. I will come back to this.

If a group of devices all have the same `OUI`, filtering on the OUI could greatly reduce traffic through the USB CDC interface. If all your ESPs have different OUIs, you could update your sketch to change the MAC address such that they all occupy the same OUI address space.
See [Get ESP32/ESP8266 MAC Address and Change It (Arduino IDE)](https://randomnerdtutorials.com/get-change-esp32-esp8266-mac-address-arduino/) for details.

Many Network Adapters have options for overriding the default unique MAC address.

When changing the MAC address it is a good idea to set the [not-unique bit](https://standards.ieee.org/wp-content/uploads/import/documents/tutorials/eui.pdf#page=6). Thus, if we are making up a MAC Address we could have something like `02:DD:00:12:34:56`. For conveyance, I would keep the last 3 bytes of the original MAC address and just change the OUI part. For a small test Network, they are not likely to collide.

A typical script command line might look like this:
```
esp32shark.py --oui "02:DD:00"
```

In the case where we want to see the DHCP negotiation we need to add `--multicast`. If we know our DHCP server always responds with broadcast we could use `--broadcast`.
```
esp32shark.py --oui "02:DD:00" --broadcast --filter "session"
```
<!--
> I going from memory here. So this might be wrong or off a bit. My recollection is most DHCP servers use broadcast because some of the early (I am talking museum early) Network Adapters didn't support multicast in the hardware. I think the RFC suggests it should be multicast.
-->