# freework-cm5-13

A motherboard that puts a Raspberry Pi Compute Module 5 in a Framework Laptop 13.

![The board in a Framework Laptop 13 chassis](docs/img/in-chassis.jpg)

This is an experiment, and the first prototype. AI agents drew the schematic, laid out the board and wrote the firmware. People gave direction, soldered, and held the meter.

It boots Debian from an NVMe drive inside the laptop, and you can SSH into it. The screen doesn't work yet.

**Please don't order this revision expecting a laptop.** It needs hand rework, and the battery is untested, so leave it unplugged.

## What works

| | |
|---|---|
| CM5 boot from NVMe | Works, PCIe Gen 2 x1 |
| SSH over the service USB-C port | Works |
| Main 5 V and 3.3 V rails | Work, on adapter power |
| Internal USB hub | Works once its EEPROM is programmed |
| Keyboard and touchpad | Linux sees both; no keypress or touch recorded yet |
| Display | CM5 video reaches the bridge. The builder reported a shorted backlight in the tested display module. Validation is on hold until a replacement 2.2K module arrives. |
| Battery, speakers, webcam, external USB port, suspend | Untested |

Measurements and reworks are in [docs/bringup.md](docs/bringup.md).

## The design

![Both sides of the mainboard](docs/img/board.jpg)

- [Mainboard schematic](hardware/mainboard/schematic.pdf) (PDF, 52 pages)
- [CM5 bridge schematic](hardware/bridge/schematic.pdf) (PDF, 4 pages). This small board holds the CM5 above the mainboard.
- [KiCad files, and how to open them](hardware/README.md)

Firmware and gerbers aren't here yet.

## Two controllers

![Block diagram](docs/img/block-diagram.svg)

The main EC runs the laptop: power sequencing, keyboard, touchpad and display setup.

The service EC is a debug bench built into the board, so an agent can bring the laptop up without probes clipped to it. It has its own USB-C port, power and firmware, and it keeps working when the main EC is blank, crashed or halted.

Already used on real boards:

- **Flash and debug the main EC.** Program it, read the flash back to verify, reset it, or run a test image from RAM.
- **Read the main EC's serial log.**
- **Measure power.** Voltage on the 5 V, 3.3 V, always-on and system rails, plus voltage and current for the adapter and SSD, and for the backlight, where it caught the overload.
- **Recover the CM5.** Put it into USB boot from the same cable, with no buttons or jumpers.
- **Reach Linux.** The cable also carries the CM5's own USB, so SSH runs over it.

In the hardware, not proven yet:

- **Logic capture.** Six startup signals sampled together, up to 128 ms at 1 MS/s: EC reset, EC ready, main rails good, SSD power good, panel hot-plug and backlight enable.
- **Battery current**, charging and discharging.
- **Serial transmit**, to send the main EC commands as well as listen.
- **A closed display loop.** Change display settings through the main EC, show a test pattern, look at the panel with a camera, try again. The camera isn't built.

That's the idea: the agent writes firmware, flashes it, sees what the hardware actually did, and tries again.

The service EC can't switch the laptop's power rails or drive its internal buses. It asks the main EC to, or loads new firmware onto it. Only one controller is ever in charge of power, so a bug on the debug side can't switch a rail on. The main EC needs the charger plugged in, since the service cable only powers the service side.

![The board on the bench](docs/img/bench.jpg)

It hasn't been hands-off so far. People still found and fixed the assembly faults.

## Licence

Hardware and docs are [CERN-OHL-P-2.0](LICENSES/CERN-OHL-P-2.0.txt). Code is [MIT](LICENSES/MIT.txt). Both are permissive: build it, change it, sell it. Just keep the notices. Some symbols, footprints and pinouts came from others and are listed in [THIRD_PARTY.md](THIRD_PARTY.md).

Not affiliated with Framework or Raspberry Pi.
