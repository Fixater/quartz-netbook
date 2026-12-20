# EPOC Release 6 "Quartz" for Psion hardware

ROM images of Symbian's **Quartz DFRD 6.0** (the "Candidate 3" OEM Customisation Kit release of 2000),
rebuilt from the original source to run on Psion machines it was never released for: the
**Series 7 / netBook** and, where this all began, the **Series 5mx Pro**.

Quartz was Symbian's pen-driven communicator design, the step after Psion's ER5. It was written for
tablet-style devices and never shipped on any Psion machine. These images are a look at where EPOC was going
just as it left Psion behind.

## The images

| File | Machine | What it is | Size |
|---|---|---|---|
| `OS_QUARTZ_GUI.IMG` | Series 7 / netBook | The full pen GUI: Application Launcher and the application suite | 8,151,296 bytes |
| `OS_QUARTZ_ESHELL.IMG` | Series 7 / netBook | Kernel, file server and the text shell (ESHELL) only | 925,952 bytes |
| `5MXPRO_QUARTZ_GUI.BIN` | Series 5mx Pro | Quartz GUI, as far as the 5mx Pro could take it | 3,764,224 bytes |
| `5MXPRO_ER6_ESHELL.BIN` | Series 5mx Pro | ER6 kernel and the text shell (ESHELL) only | 851,968 bytes |

Checksums are in `SHA256SUMS`.

### Status

- **netBook GUI image:** the last of a long series of builds that ran on real hardware. This final build
  differs from the last one tested on the machine only in having its debug trace switched off, and **has not
  yet been run on a real machine**: I dropped my Series 7 a day before release and it is away for repair.
  Treat it as a release candidate.
- **netBook eShell image:** built from exactly the same kernel and drivers. Booted on an emulator; not yet on
  the real machine, for the same reason.
- **5mx Pro images:** an early stage of the project, kept for interest. Both were built in the summer and
  booted again on a real 5mx Pro before being added here (the eShell to its prompt, the GUI to the Launcher).
  They have not had the time or care of the netBook images, and no more work is planned on them.

### Running the netBook images

1. You need a netBook, or a Series 7 with the netBook personality module, with 32 MB of RAM.
2. Copy one image to the root of a CompactFlash card and name it `OS.IMG`.
3. Boot the machine from the card the usual way for a netBook OS image.

Nothing is written to the machine. To go back, put a stock `OS.IMG` on the card.
Every boot is a cold start: the internal drive C: starts empty each time.

![The ER6 text shell on the netBook](images/netbook-eshell.png)

*The eShell image on the netBook, captured in Joe Haines's emulator.*

### Running the 5mx Pro images

The file name is different on this machine. Only the Series 5mx **Pro** can do this: it is the model that
loads its operating system from a card.

1. Copy one image to the root of a CompactFlash card and name it `SYS$ROM.BIN` (the netBook wants `OS.IMG`).
2. Start the machine from cold with the card fitted.

The 5mx Pro's loader is fussy about cards. If it says "Problem mit der CompactFlash-Card", the card itself is
being refused, whatever is on it: use the card your stock image came on, and keep a copy of that stock
`SYS$ROM.BIN` so you can put it back.

The GUI image has the Application Launcher, Calculator, the Control Panel with the on-screen keyboard, and a
small test application. It works, slowly.

![The ER6 text shell on the Series 5mx Pro](images/5mxpro-eshell.png)

![Quartz splash screen on the Series 5mx Pro](images/5mxpro-quartz-splash.png)

![The Quartz Application Launcher on the Series 5mx Pro](images/5mxpro-quartz-launcher.png)

*The eShell and Quartz GUI images on the Series 5mx Pro, captured in Joe Haines's emulator.*

## What is in the netBook GUI image

Most, but not all, of the Quartz application suite:

Application Launcher, Contacts, Agenda, To Do, Jotter, Calculator, Time, Voice notes, Control Panel, Help,
Image Viewer, Word Viewer (Microsoft `.doc` files), vCard / vCalendar / vNote viewers, Infrared send and
receive, Bluetooth, and the Web browser.

Two things are worth a special mention:

- **Shell** - a file manager in the Psion tradition, with the drive and folder views Psion users will
  recognise. It is the clearest sign of the Psion heritage left in Quartz.
- **Sketch** - the ER5 Sketch application, ported to Quartz for this build as a test.

Not built: **Messaging** and **WAP** (their icons are placeholders), and **Connect to PC**. A messaging
client of 2000 has little left to talk to, and the WAP portals are long gone.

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

### Known limits

- With two paired devices, falling back to the second device for a web connection is untested.
- The backup battery reading has only been seen with no cell and with a flat cell.
- The Bluetooth stack still prints trace to the serial port. A file `C:\NoBtAuth` switches pairing security
  off; it is a leftover test switch.

---

## Why this exists

### How it started: the 5mx Pro

The Series 5mx Pro was where this began. It loads its operating system from a CompactFlash card, which makes
it the one Series 5 you can safely try a new ROM on. I got the ER6 kernel and text shell running on it, then
the Quartz window server, then the Launcher, the Control Panel and the on-screen keyboard.

That was far enough to see the problem. The 5mx Pro's Windermere processor is simply not strong enough for
the demands of the Quartz GUI. That may also explain why Psion stayed with EIKON for their own "Conan"
project.

Then we realised that Symbian themselves had developed Quartz on a StrongARM board called Brutus, and that
made the Series 7 / netBook interesting: it has the same processor. As it turned out, the processor was about
all the two had in common. Everything else about the netBook (its screen, keyboard, touch panel, power, card
slots and sound) had to be worked out and written for.

### How it was made, and the AI question

I want to be upfront about this, because it would be wrong not to be.

This was built with an AI assistant: Claude Code, first with the Opus models and later Fable. I could not
have done it alone, and I am not going to pretend otherwise.

But it is not something that was generated in a few hours. It was done over a period of months, much of it
while I was between jobs and wanted to road test these tools on a project large enough to show what they
were really capable of. I honestly do not remember how many build-and-test iterations it took to get here;
it must be well over 150.

Every one of those was done the hard way: the original tool chains of 2000 running on Windows XP, each ROM
loaded on the original hardware, and the debug log from the serial port fed back into the next iteration.
Nothing went into an image without being reviewed first, and nothing was called working until it had been
seen working on the machine. I ran it the same way as any project I have worked on for an employer. I see no
distinction: you either do something right or not at all.

Symbian and Psion in 2000 had very large teams of talented people on projects like this, and the ER5 and
Quartz code bases are on the scale of millions of lines. Make no mistake, this is not a trivial project.
Claude Code has been like a friend to me through all of it, with endless patience for my endless questions
about how to read this code, what was intended and what was not. Quartz was not a finished product in 2000,
and even with everything we had, a lot of information about the Series 7 / netBook was missing: that machine
was developed by what was then Psion Industrial, a different part of the company from the consumer division.

### Where the source came from

The ER5 OEM kit and the Quartz release discs were never made publicly available, and as far as I know that is
still the case. (The Symbian Foundation did later publish the final 2010 code for everyone.) I hope the
original teams, many of whom I knew personally, can forgive me for using that material to do this today.

I was just a service engineer working for Psion in Greenford while all this was going on. So how did I end up
with the original material? By 2004 I was working in Psion Technical Support at Frampton Street, where we
were also testing the ill-fated netBook LX (the netBook Pro running Linux). These discs were going to be
thrown away, and the guys upstairs at Visto asked whether I would like them for educational purposes. Without
that we would not be here now, and I am most grateful to them. They knew I loved this stuff, and I still do.

It is amazing that CD-ROMs more than 26 years old can still be read at all, let alone yield new ROMs for
people to load.

## Thanks

- **[explit28/Psion-ROM](https://github.com/explit28/Psion-ROM)** - their archive of original ROMs and their
  notes on the boot loaders were used throughout. We need resources like this now that the original ones are
  long gone.
- **[Joe Haines](https://joehaines.com/psion/)** and his incredible work on the emulators. Without them there
  would be no sharp screenshots, and I could not have sanity-checked dozens of builds against something other
  than one single machine.
- **The [Psion Users group on Facebook](https://www.facebook.com/groups/2111753558965708)** - the only place I
  have shared this work so far. It is a community still using and talking about machines that are all more
  than 26 years old: sharing memories and knowledge, selling machines, and even writing new apps to this day.
  That is remarkable in itself.
- **[Christoph Pulster](https://pulster.de/)** - a supplier, but also an enthusiastic archivist of these
  machines who always shares his findings with the community, and a valuable person to talk to about what is
  possible.
- **[Psionex](https://psionex.co.uk/)** - I did not own a 5mx Pro back in 2000 (they were rare even then), and
  the one Nick had in stock is what started all this. When I needed a memory expansion card for the Series 7 /
  netBook, they had one. And right as I was about to release these images, I dropped my beloved Series 7. I
  never worked on those units myself, so it is going back to them for repair. Cheers!
- **The people I worked with at Psion.** I came to London aged 19 in July 1995 to work as a service engineer
  at the workshop on Bristol Road, Greenford, and later around the corner at Derby Road. Back then the current
  Series 3a 2Mb was around £400 and my monthly wage was about £520, give or take for tax and NI, to give you
  an idea.

  When Derby Road closed at the end of 2001 I was out of work for about a month, and got taken on as a temp
  in early 2002 to work in a newly formed Technical Support department operating out of Park Crescent,
  Regent's Park, as the company was continuing to scale down its operations. I was re-employed as a perm, and
  then what remained of Technical Support, Customer Services and Psion Software shifted back to Frampton
  Street. I remained with Technical Support until December 2004, having also worked on testing the ill-fated
  netBook LX product. Some of my colleagues carried on a few months more, but that project and any others in
  flight were scrapped and they all had to find other work.

  You could go to the Warrington Hotel pub in Maida Vale and perhaps meet the senior team at the bar. They
  were all approachable people, or maybe I was just off my nut on lager and insisted on talking to them
  anyway! Things are not like that any more, and I still miss it even today. I think that is why I needed to
  get this project out of my system and make some sort of contribution. So here it is...

## What next?

That really depends on whether anyone still cares, doesn't it?

The Quartz Web browser has no SSL. That could be added, but it still would not meet anyone's expectations in
2026: modern browsers are so much larger, more complex and more demanding of hardware that I do not think
there is much more to be done there. The same goes for the Messaging application.

The netBook Pro only ever ran Windows CE and, all too briefly, Linux. It never ran EPOC, and I think it is
high time it did. The newer hardware offers some interesting possibilities. Maybe that is next.

## Provenance

EPOC, Quartz and the original software are the work of Symbian Ltd and Psion. The kernel ports, the device
drivers and the fixes are new work. This is shared for preservation and study.
