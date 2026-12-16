---
type: infrastructure
created: 2026-12-16
tags: [infrastructure, network, lan]
---

# Local Network

- Interface: `en0`, Mac IP `192.168.2.30`
- Subnet: `192.168.2.0/24`
- Gateway: `192.168.2.1`

## Live hosts (scan 2026-12-16)

Method: `fping -a -q -r 1 -t 300 -g 192.168.2.1/24` + `arp -a` + mDNS `dns-sd`.

| IP | MAC | Identification |
|---|---|---|
| `192.168.2.1` | `38:6e:e6:b9:b9:3c` | Router / gateway |
| `192.168.2.30` | `b2:49:8d:bb:1b:6c` | This MacBook Pro (`Aleksandrs-MacBook-Pro.local`) |
| `192.168.2.31` | `38:8c:ef:c4:7b:62` | Samsung TV — 65" OLED (`S85F`, AirPlay/Chromecast) |
| `192.168.2.33` | `c4:29:96:b9:42:dc` | Philips Hue Bridge (`Hue Bridge - C942DC`) |
| `192.168.2.40` | `84:47:09:1e:66:3f` | Unidentified |
| `192.168.2.78` | `2c:cf:67:ab:b7:c8` | `berberrypi5` (Raspberry Pi) |
| `192.168.2.83` | `b0:4a:39:6c:bd:a2` | Unidentified |
| `192.168.2.97` | `42:d9:62:32:8f:51` | Unidentified (randomized MAC — likely phone/tablet) |
| `192.168.2.98` | `72:43:fb:ae:28:18` | Unidentified (randomized MAC — likely phone/tablet) |
| `192.168.2.108` | `98:4e:8a:92:cc:9a` | Samsung Q-Series Soundbar (`Q800H`, AirPlay/Chromecast) |

## Seen in ARP cache, no ICMP reply

- `192.168.2.81`, `192.168.2.87`, `192.168.2.102` — possibly sleeping, offline, or ICMP-blocked.

## Notes

- `berberrypi5` advertises `_workstation._tcp`.
- TV/soundbar advertise both `_airplay._tcp` and `_googlecast._tcp`.
- A repeated scan should be run if device inventory needs to be current.
