# usb-lte-modem

USB-C LTE modem for data, SMS and calls, based on the Quectel EG25-G. Nano SIM slot, two antenna connectors and a snap-fit case.

![Board](docs/images/board-top.png)

## Board

- 90 x 55 mm, 4 layers
- Quectel EG25-G (LTE Cat 4), nano SIM, two U.FL connectors
- USB2514B hub with two devices behind one USB-C port: the EG25-G and an RP2040
- RP2040: modem power and reset, and a bridge from the module's PCM audio to USB audio
- Powered from USB-C: TPS2553 current limit, TPS62130 buck for the module, AP2112K 3.3 V LDO

Schematic: [docs/schematic.pdf](docs/schematic.pdf)

## Files

```
hardware/    KiCad 10 project
  lib/       symbols and footprints not in the KiCad library
enclosure/   case base and lid (STEP, STL)
docs/        schematic PDF, images
```

## Enclosure

![Enclosure](docs/images/enclosure-exploded.png)

Two printed parts for MJF PA12, 95 x 60 x 23 mm. The board sits on pins in the base, held down by posts in the lid, which snaps on without screws.
