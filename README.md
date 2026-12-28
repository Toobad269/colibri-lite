# Colibri Lite

A small, text-only operating system for weak PCs and the Raspberry Pi 5.
Written from scratch in C. No Linux underneath. Open source (MIT).

![Colibri Lite: memory, network, the running programs and a ping](docs/pictures/console.png)

Goals:
- **Secure by design**: a small kernel, every command its own program, storage
  always encrypted, a guard that watches the system for unexpected changes.
- **NLS mode** ("Never Leave the System"): on an alarm (moved, case opened,
  tampering) the main system locks down at once and only a tiny guard stays
  awake; it opens again only with the owner's key (over the network or SIM).
- **Made to be adapted**: the building blocks are there (network, SSH,
  scanning, sensors, modems); each owner sets them up the way they need.

Start with [START.md](START.md): what you need, the first build, the guides.
See [docs/PLAN.md](docs/PLAN.md) for the roadmap.

**Looking for windows and apps?** [Colibri OS](https://github.com/Toobad269/colibri-os) is its bigger sister, a desktop
system for PCs. Both share their kernel.

## Build and try

    python3 build.py              # kernel + shell + commands -> output/USB-Stick
    python3 tools/run.py          # start it in QEMU

Copy the contents of `output/USB-Stick` onto a FAT32 USB stick and boot a PC from it (UEFI).

## The shell

`sh` understands pipes (`a | b`), files (`> >> <`), `;`, `&&`, `||`, quotes and
`$?`, `$HOME`, `$USER`, `$PWD`. Built in: `cd`, `exit`, `clear`, `history`, `help`.
`info` lists every command with one line on what it does; `info NAME` shows all of it
(the text is the comment at the top of `bin/NAME.c`, collected when Colibri is built).
Everything else is a program in `/system/bin`.

Versions and what changed: [CHANGELOG.md](CHANGELOG.md).

Security -- what it protects and what not: [SECURITY.md](SECURITY.md).
