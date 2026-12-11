# Endgame Trackball

Features:
1. Wireless (BLE) or wired (Type-C)
2. Twist-to-scroll as well as drag scroll (both high resolution)
3. Low profile and compact travel-friendly design
4. Guaranteed 250 Hz polling rate, up to 500 Hz when the sensors feel like it 
5. 8 buttons with magnetically attachable keycaps, 2 rotary encoders
6. Supported ball size: from 50 mm to 55 mm
7. Ball Transfer Units (BTU) or static bearings (hot swap with an adapter)
8. Up to 1500 mAh (102550 size) battery with fast charging
9. RGB and vibration motor for feedback 

## Demo (more on [the website](https://efog.tech/docs/colors) and in [Discord](https://efog.tech/discord))

<img width="640" height="547" alt="image" src="https://github.com/user-attachments/assets/147be7bc-b948-4945-970d-bcb31cd73742" />

## Default keymap
Available on the website: https://efog.tech/docs/keymap (or in the PDF directory of the firmware repo).

#### Rotary encoders
- Default layer: left encoder — volume, right encoder — Ctrl+Tab / Ctrl+Shift+Tab
- Scroll layer: left — pointer sensitivity, right — twist scroll sensitivity
- Snipe layer: both — arrows (left/right)

## BOM

| Name                             | Qty | Note                                                                 |
|----------------------------------|-----|----------------------------------------------------------------------|
| Endgame Trackball PCB            | 1   |                                                                      |
| 3.7V battery*                    | 1   | up to 102550, 3 pin 1.0 mm pitch, 1st pin negative                   |
| Trackball                        | 1   | 50.8 mm to 55 mm                                                     |
| PMW3610 and lens                 | 2   |                                                                      |
| Vibration motor                  | 1   | coin type, 3V                                                        |
| Rotary encoder knob (wheel)      | 2   | SLA printed, Siraya Tech Blu biocompatible resin                     |
| FPC, 120 mm                      | 4   | 0.5 mm pitch, 8 pin                                                  |
| MR63ZZ bearing                   | 2   |                                                                      |
| BTU (optional)                   | 3   | BOSCH Rexroth (R0530108), Veichu VCN310 (with adapter)               |
| Static bearing (optional)        | 3   | 3 mm, Si3N4                                                          |
| Heat-set insert, M2\*3.5*2.5     | 9   |                                                                      |
| Magnet 4x2                       | 36  |                                                                      |
| M2 screw, 4 mm                   | 22  | ISO7380                                                              |
| Rubber foot                      | 4   | 0.5 mm thickness                                                     |

*Any Li-ion or LiPo battery with 3 pins and ≥500 mAh. Example plug: [Amazon listing](https://www.amazon.com/Connectors-UL1571-Female-Compatible-Adapter/dp/B0F2391BJN). 
Stock battery on Aliexpress: https://discord.com/channels/1406886533063118848/1577538190493876326/1581063820271558820

## Roadmap

| Feature                       |       | Note |
|-------------------------------|-------|------|
| Wireless connectivity         | ✅    |      |
| Wired connectivity            | ✅    |      |
| High polling rate (USB/BLE)   | ✅    |      |
| Runtime rate limiting         | ✅    |      |
| Buttons configuration         | ✅    | with ZMK Studio |
| Wheels configuration          | ✅    | with ZMK Studio |
| Twist scroll                  | ✅    |      |
| Drag scroll                   | ✅    |      |
| Fast charging                 | ✅    |      |
| RGB                           | ✅    |      |
| Vibration                     | ✅    |      |
| Sleep                         | ✅    |      |
| 2.4 GHz dongle (≤1000 Hz)     | ✅    |      |
| 2.4 GHz dongle (8000 Hz)      | ⏳    | planned for 2027     |

## FAQ
Please see [FAQ.md](./FAQ.md).

## Troubleshooting
Please see [firmware thoubleshooting](https://github.com/efogtech/endgame-trackball-firmware/?tab=readme-ov-file#troubleshooting) and [TROUBLESHOOTING.md](https://github.com/efogtech/endgame-trackball/blob/main/TROUBLESHOOTING.md).

## Support

You can support me and the project here: [Ko-fi](https://ko-fi.com/efogdev).
