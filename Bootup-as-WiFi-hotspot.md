### Bootup as WiFi hotspot
* `nmcli connection show`.  This will show `Hotspot`
* `nmcli connection modify Hotspot connection.autoconnect yes`
* To make sure it connects even if no user logs in: `nmcli connection modify Hotspot connection.autoconnect-priority 100`
* The ip address given automatically starts with `10.42.0.1/24`. if this conflicts with any ip cams/sensors connected, then
* `nmcli connection modify Hotspot ipv4.addresses 192.168.42.1/24`
* `nmcli connection modify "Hotspot" ipv4.method shared`
* Restart the hotspot `nmcli connection down Hotspot` and `nmcli connection up Hotspot`
