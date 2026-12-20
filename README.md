# EPOC Release 6 "Quartz" for the Psion netBook / Series 7

Two ROM images of Symbian's **Quartz DFRD 6.0** (the "Candidate 3" OEM Customisation Kit release, 2000),
rebuilt from that kit's source to run on the Psion netBook and Series 7 (StrongARM SA-1100).

Quartz was Symbian's pen-driven communicator design, the step after Psion's ER5. It was written for
Ericsson-style tablets and was never shipped for any Psion machine. This is a preservation build: a look at
where EPOC was going just as it left Psion behind.

| File | What it is | Size |
|---|---|---|
| `OS_QUARTZ_GUI.IMG` | The full pen GUI: Application Launcher and the application suite | 8,151,296 bytes |
| `OS_QUARTZ_ESHELL.IMG` | Kernel, file server and the text shell (ESHELL) only, no GUI | 925,952 bytes |

Both are built from the same kernel.

## Status

- The GUI image is the last of a long series of builds that ran on real hardware. This final build differs
  from the last one tested on the machine only in having its debug trace switched off, and **has not yet been
  run on a real machine** (the test machine is away for repair). Treat it as a release candidate.

## Running it

1. You need a netBook, or a Series 7 with the netBook personality module, with 32 MB of RAM.
2. Copy one image to the root of a CompactFlash card and name it `OS.IMG`.
3. Boot the machine from the card the usual way for a netBook OS image.

Nothing is written to the machine. To go back, put a stock `OS.IMG` on the card.
Every boot is a cold start: the internal drive C: starts empty each time.

## What is in the GUI image

Most, but not all, of the Quartz application suite:

Application Launcher, Contacts, Agenda, To Do, Jotter, Calculator, Time, Voice notes, Control Panel, Help,
Image Viewer, Word Viewer (Microsoft `.doc` files), vCard / vCalendar / vNote viewers, Infrared send and
receive, Bluetooth, and the Web browser.

Two things are worth a special mention:

- **Shell** - a file manager in the Psion tradition, with the drive and folder views Psion users will
  recognise. It is the clearest sign of the Psion heritage left in Quartz.
- **Sketch** - the ER5 Sketch application, ported to Quartz for this build as a test.

Not built: **Messaging** and **WAP** (their icons are placeholders), and **Connect to PC**. A messaging
client of 2000 has little left to talk to.

### Web

The browser is of its period. It speaks plain HTTP only: **no SSL / HTTPS**, so most of today's web will
not load. You are welcome to try it all the same; simple unencrypted pages work.

### Bluetooth

Bluetooth needs a **Socket Bluetooth CF card ("CF+ Personal Network Card"), hardware revision A to F**,
in the PC Card slot with a CF adapter. It was developed and tested with a Rev E card. Revision G and
later cards use a different chip and protocol and will not work.

With it you can pair with a phone (legacy PIN pairing), send and receive contacts and files, and reach the
internet through a phone's Bluetooth tethering.

The Bluetooth in the 2000 kit was early and unfinished: it did not work as supplied on this hardware. For
this build it gained a driver for the Socket card and a good many fixes, until pairing and the exchange of
contacts and files worked with present-day phones.

Bluetooth networking (PAN, the profile behind phone tethering) was **not** in the 2000 kit at all. It was
added here as a piece of fun, written for this build and guided by the Bluetooth code that the Symbian
Foundation published as open source in 2010, a direct descendant of this same stack. It also turns out to be
probably the only practical way left to get a machine like this onto the internet: there is no Wi-Fi driver,
and dial-up modems have had their day.

## Known limits

- With two paired devices, falling back to the second device for a web connection is untested.
- The backup battery reading has only been seen with no cell and with a flat cell.
- The Bluetooth stack still prints trace to the serial port. A file `C:\NoBtAuth` switches pairing security
  off; it is a leftover test switch.

## Provenance

EPOC, Quartz and the original software are the work of Symbian Ltd and Psion. The netBook kernel port, the
device drivers and the fixes are new work. This is shared for preservation and study.
