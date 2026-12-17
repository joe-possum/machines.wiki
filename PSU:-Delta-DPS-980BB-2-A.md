# Delta Electronics DPS-980BB-2 A
* Apple Part Number: 614-0454

# Pinout
Community reverse-engineering on the Delta DPS-980BB-2 (Mac Pro A1289 22-pin mainboard connector) maps the layout into 8 heavy-gauge power pins on the outer ends and 14 smaller control/standby pins in the center block.


Connector Layout & Pinout

According to hardware teardown threads on MacRumors Forums and Badcaps, the 22-pin plug breaks down as follows:
* Outer Heavy-Gauge Power Pins (8 total): Arranged as 4× Ground on one end and 4× +12.2V (79A combined) on the opposite end.
* Center Signal & Standby Block (14 pins, numbered 1–14 from the Pin 1 index mark on the plug):

Signal Pin | Function / PCB Label | Notes
-- | -- | --
Pin 1 | Index / Reference | Marked on the PSU plug housing
Pins 2, 3, 5, 7 | Ground (5VSB return) | Tied together on the internal standby harness (CN2)
Pin 4 | PS-ON (Power Enable) | Shorting Pin 4 to Ground (e.g., Pin 2, 3, 5, or 7) turns on the main +12.2V rail
Pins 8, 12, 13 | +5V Standby (+5VSB) | Always-on 5V rail (up to 5A); tied together at internal connector CN2
Pins 9, 10, 14 | SMBus / PMBus & PWROK | Routed to the PSU's internal daughterboard (CN601) for telemetry/power-good signaling to the Mac Pro backplane
Pins 6, 11 | Unassigned / NC | Not wired on standard Mac Pro harnesses

