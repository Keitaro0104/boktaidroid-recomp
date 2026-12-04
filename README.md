# BoktaiDroid Recomp

A native Android port of **Boktai: The Sun Is in Your Hand** (Game Boy
Advance, Konami, 2003), built by static recompilation on the
[mstan/gbarecomp](https://github.com/mstan/gbarecomp) framework — with
quality-of-life upgrades the original cartridge could not offer, above
all a live light provider fed by the phone's own ambient light sensor:
the sun, in your hand, as intended.

**Bring your own game.** The port ships code only. Every player
supplies their own legally obtained Boktai ROM and GBA BIOS; the
runtime verifies them by hash before anything runs. No ROM, BIOS, or
game assets are in this repository or its releases.

## Status: Rung 1 — toolchain proof

The framework already models Boktai's cartridge solar sensor and its
S-3511A real-time clock at the GPIO pin level, and Android is a proven
framework path (WarioWare: Twisted! shipped an Android build). What
does not exist yet is the Boktai game integration itself. The ladder:

- **Rung 1 (this):** CI builds the framework's proven Android game
  (WarioWare: Twisted!, pinned) end to end and produces a signed APK —
  proving the toolchain before the Boktai variant exists.
- **Rung 2:** recompile Boktai from the owner's ROM; first boot
  through the real BIOS to the title screen.
- **Rung 3:** solar provider v1 (manual brightness); first dungeon.
- **Rung 4:** RTC events verified against the phone clock.
- **Rung 5:** solar provider v2 — the phone's ambient light sensor.
- **Rung 6+:** coverage healing, QoL pack (save states, fast-forward,
  touch controls), public release.

## License

The gbarecomp framework is under the **PolyForm Noncommercial License
1.0.0**: use, modification, and distribution are permitted for
noncommercial purposes, with the license and required notices
preserved. This project follows the same terms. Boktai, Game Boy
Advance, and all game content are trademarks and copyrights of their
respective owners; this is an unofficial fan project with no
affiliation.
