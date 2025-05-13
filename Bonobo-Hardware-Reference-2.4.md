## Bonobo Intentions

The Bonobo card is designed to do three things:

1. Be a general purpose I/O board, with the purpose
defined in software.  To this end, it has a control
port and a data port, each occupying two addresses,
and each can be read or written to.

2. Be a programmable timer, that can interrupt the 
Coco with either /CART or /NMI on a periodic basis.
This would allow a Coco1 or Coco2 (which have no
suitable timer) to output audio samples
at a fixed, useful rate.

3. Use "Spoon Feeding" as a custom booting mechanism.
This is a technique using /HALT and /SLENB to
carefully place 6809 instructions on the coco's
data bus at just the right time, to have it load
an initial program into RAM and then jump to it.

The hardware design is open source, and has almost all
of its signals surfaced so that it is easy to add
header pins for them (just solder them on yourself).
Then you can extend the hardware to add other devices.

The firmware that runs on the Pi Pico on the card
is open source and easily modified.  So is the
"tether" program that runs on your PC.

For instance, you could re-purpose the Bonobo card
to manage an SD Card.  SD Cards use SPI protocol
to communicate, and the GPIO pins 0, 1, 2, and 3
on the Pico, which are available for you to use,
can be configured to speak SPI in hardware.

## Bonobo Connections

The Bonobo card fits into the expansion port
of a Radio Shack / Tandy Color Computer,
model 1, 2, or 3.  (It probably also works
in a Dragon computer, which has the same expansion port.)

The card has a Raspberry Pi Pico soldered to it,
with a USB Micro connector to power the card
and to connect it to a PC.  The PC may be on the
internet, to give the Coco internet access, or the
PC may hold resources locally (i.e. disk files)
to serve to the Coco.

The PC runs a program
called `tether` to communicate with the Pi Pico
on the Bonobo card.  The Pi Pico runs firmware
called `bonobo.uf2`.  Compiled versions of that
software are currently released here:

http://pizga.net/releases/nekot-bonobo-quick-release/

The README in those releases tell you how to use
the software.  Reflashing the firmware is very easy
and does not require any special hardware,
besides the USB cable that is already required.

By "PC" we mean a modern (2010's or 2020's) machine, and may be
running Windows, MacOS, Linux for Intel or AMD,
or Linux for Raspberry Pi.  The `tether` program
is currently released for these 8 PC operating systems:

* For a 32-bit Linux on Intel / AMD:
  `tether.linux-386.exe`

* For a 64-bit Linux on Intel / AMD:
  `tether.linux-amd64.exe`

* For a 64-bit Raspberry Pi OS:
  `tether.linux-arm64.exe`

* For a 32-bit Raspberry Pi OS:
  `tether.linux-arm-7.exe`

* For older MacOS on Intel:
  `tether.mac-amd64.exe`

* For newer MacOS on Apple Silicon (M1, M2, M3, M4...):
  `tether.mac-arm64.exe`

* For 32-bit Windows:
  `tether.win-386.exe`

* For 64-bit Windows:
  `tether.win-amd64.exe `

The `tether` programs are also available here:

http://pizga.net/releases/nekot-bonobo-quick-release/

## Bonobo Hardware Versions

The publically distributed version is 2.4.

The only difference from version 2.3 is that
on version 2.4, GPIO pins 6 and 7 can be used for controlling
the /CART and /NMI signals to the Coco.
On version 2.3, those GPIO pins are available
for other uses, and /CART and /NMI are not connected
to anything.

Version 2.2 had a mistake that required a couple
of bodge wires and limited its functionality.
It also had a silkscreen error, that it still said it was
version 2.1.

## GITHUB Repository

https://github.com/strickyak/copico-bonobo

Schematic Diagram:
https://github.com/strickyak/copico-bonobo/blob/main/v2.4/spoon24b/spoon24b.schematic.png

Pico Firmware:
https://github.com/strickyak/copico-bonobo/blob/main/v2.4/firmware/c/bonobo.cpp

Tether program:
https://github.com/strickyak/copico-bonobo/blob/main/v2.4/tether/tether.go

Everything uses the MIT Open Source license:
https://github.com/strickyak/copico-bonobo/blob/main/LICENSE
This allows anyone to create and sell boards,
even with changes.  And the same for the software.

## GPIO Pin usage

See the 
[Pi Pico pinout diagram](https://www.raspberrypi.com/documentation/microcontrollers/images/pico-pinout.svg)
and
[read more about it](https://www.raspberrypi.com/documentation/microcontrollers/pico-series.html).

Here is how the Bonobo card allocates the GPIO pins:

| Header Pin | GPIO Number | Connection |
|------------|-------------|------------|
| J1 P1      | 0           | Available  |
| J1 P2      | 1           | Available  |
| J1 P3      | 2           | Available  |
| J1 P4      | 3           | Available  |
| J1 P5      | 4           | Available  |
| J1 P6      | 5           | Available  |
| J1 P7      | 6           | `g_cart`  [1] |
| J1 P8      | 7           | `g_nmi`   [2] |
| J6 P1      | 8           | gd0        |
| J6 P2      | 9           | gd1        |
| J6 P3      | 10          | gd2        |
| J6 P4      | 11          | gd3        |
| J6 P5      | 12          | gd4        |
| J6 P6      | 13          | gd5        |
| J6 P7      | 14          | gd6        |
| J6 P8      | 15          | gd7        |
| J2 P4      | 16          | `g_dir`     |
| J2 P3      | 17          | `g_halt`    |
| J2 P2      | 18          | `g_slenb`   |
| J2 P1      | 19          | `g_spoon`   |
| J5 P8      | 20          | `g_reset`   |
| J5 P7      | 21          | `g_eclk`    |
| J2 P8      | 22          | `g_wc`      |
| J2 P7      | 26          | `g_rc`      |
| J2 P6      | 27          | `g_wd`      |
| J2 P5      | 28          | `g_rd`      |

`Available` means unused; available for other experimental uses.

[1] Unless you cut JP2, making GPIO 6 available.

[2] Unless you cut JP3, making GPIO 7 available.

Signals gd0-gd7 from the Pico are connected to Coco's data bus D0-D7
via a bidirectional level-shifting tristate buffer.  

Pico output `g_dir` determines the direction of that buffer.
If `g_dir` is HIGH, the buffer inputs the Coco data bus and outputs
to the Pico.  If `g_dir` is low, the buffer inputs from the Pico
and outputs to the Coco data bus (only do this on a Coco Read cycle,
and only when either no other device is outputting to the bus
or you are asserting /SLENB).

Pico output `g_spoon` is the active-low Output Enable for
another buffer, whose inputs are `g_halt`, `g_slenb`,
`g_cart`, and `g_nmi`.  When `g_spoon` is LOW, those signals
will be copied to Coco's /HALT, /SLENB, /CART, and /NMI signals.
When `g_spoon` is HIGH, the buffer is turned off, and those
four Coco signals are unaffected.

`g_reset` and `g_eclk` are buffered, level-shifted versions
of the /RESET and E signals from the Coco.  This /RESET is
for watching to see if the Coco resets; it is not a signal
that the Bonobo can assert.

## Software-Defined I/O Port

By default, the Bonobo I/O port uses address $FF68-$FF6B.

It is possible to alter the hardware to use three
other address ranges:

| Control Port Addrs | Data Port Addrs | How to Config |
|--------------------|-----------------|---------------|
| FF68 & FF69        | FF6A & FF6B     | default [3]   |
| FF60 & FF61        | FF62 & FF63     | [4] ... Pin 1       |
| FF68 & FF69        | FF6A & FF6B     | [4] ... Pin 2       |
| FF70 & FF71        | FF72 & F763     | [4] ... Pin 3       |
| FF78 & FF79        | FF7A & F76B     | [4] ... Pin 4       |

[3] The default address, if you do not cut JP1.

[4] Cut JP1 and connect J5 Pin 5 to the specified pin on J5.

Four signals are decoded by chips on the card
and presented to the Pi Pico
as active-Low, fully decoded strobes on these four pins:

| GPIO Pin | Name | Active LOW strobe when |
|----------|------|----------------|
| 22 | `g_wc` | Write Control: the 6809 writes to the Control Port |
| 26 | `g_rc` | Read Control: the 6809 reads the Control Port |
| 27 | `g_wd` | Write Data: the 6809 writes to the Data Port |
| 28 | `g_rd` | Read Data: the 6809 reads the Data Port |

The purpose of having two address for each port is to allow
16-bit reads and writes to the Data Port, for faster
transfers.  Eight-bit reads and writes can be done
to either address for Data or Control; the Pico
can not distinguish which of the two addresses was used.

Notice that no Address Bus lines reach the Pi Pico,
only the fully decoded strobes.  That makes it easy to
have one state machine using a WAIT instruction to wait
on a 0 or a 1 on the GPIO pin.  The strobes will go HIGH
when the E clock drops, marking the end of the cycle,
and marking when results on the Data Bus are latched.
