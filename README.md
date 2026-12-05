# sd90

**English** | [日本語](README.ja.md)

<p>
<img src="assets/trademarks/asio-compatible.png" alt="ASIO Compatible" width="120">
<img src="assets/trademarks/vst-compatible.png" alt="VST Compatible" width="120">
</p>

Use the EDIROL SD-90 (Roland Studio Canvas) on modern Windows x64 again, over WinUSB.

Roland's original driver (2007) is SHA-1 signed and no longer loads on current Windows
(`STATUS_INVALID_IMAGE_HASH`), and the class-compliant fallback (`usbaudio.sys`) fails to start
because of a descriptor quirk. This project writes no kernel driver at all: Microsoft's signed
`winusb.sys` is bound to the device, and everything else runs in user mode. No kernel signing,
no EV certificate, no test mode.

| Crate | What it is |
| --- | --- |
| [`sd90-rs`](sd90-rs) | Device layer. An ASIO® driver (`sd90_asio.dll`, 2 in / 2 out) and a probe tool for inspection |
| [`sd90-seq`](sd90-seq) | Plays a Standard MIDI File on the SD-90 and records the result over the same USB cable |
| [`sd90-vst`](sd90-vst) | A VST® 3 instrument plugin that turns the SD-90 into an ordinary soft synth in your DAW, plus a standalone editor (`sd90-editor.exe`) |

## Features

* **ASIO driver** — 48 kHz / 24-bit, stereo in and out, clocked by the SD-90 itself.
* **VST 3 instrument** — MIDI in and audio out in one plugin. The plugin reports its latency,
  so the host's plugin delay compensation lines everything up: no virtual MIDI ports, no
  manual track-offset tweaking.
* **Editor** — 32 parts (A01–B16), tone selection by name, part parameters, reverb / chorus /
  MFX / EQ, master settings, an on-screen keyboard. Laid out after the hardware panel and the
  Owner's Manual. State is saved with the project and re-sent to the unit.
* **Standalone editor** — tweak tones and effects without a DAW; audio goes to the default
  Windows output device (and to the SD-90's own outputs as always).

## Download

Prebuilt binaries are on the [Releases](https://github.com/NazEtner/sd90/releases) page.
They are not code-signed, so SmartScreen may warn on first run.

## Setup

1. **Switch the SD-90 to Vendor mode.** On the front panel, press [SYSTEM], go to page 5 with
   [PAGE], set **USB Driver** to **Vender** (spelled that way on the unit) with V1, and press [ENTER].
   On page 2 of the same screen, set **MIDI Start Up** to **USB** — otherwise MIDI from the
   computer never reaches the sound engine. Power-cycle the unit; the new mode takes effect
   on the next power-on (USB ID `0582:0016`). See Owner's Manual p.69–70, p.74.
2. **Assign WinUSB with [Zadig](https://zadig.akeo.ie/).**
   * Options → List All Devices
   * Pick **EDIROL SD-90** with USB ID `0582 0016` (not `0017`, which is the Generic mode)
   * Replace Driver

   The original driver does not work anyway, so nothing is lost. You can roll back from
   Device Manager ("Roll Back Driver") at any time.

### ASIO driver

Register it from an elevated console:

```
regsvr32 sd90_asio.dll
```

It then shows up as **SD-90 (WinUSB)** in your DAW's ASIO device list. The DLL path is recorded
at registration, so register again if you move the file. Unregister with `regsvr32 /u sd90_asio.dll`.
64-bit hosts only.

### VST 3 plugin

Copy the `SD-90.vst3` folder to `C:\Program Files\Common Files\VST3` and rescan plugins in
your DAW. When building from source, `sd90-vst\install.ps1 -Install` (as administrator) does
the same.

### Notes

* The ASIO driver, the VST 3 plugin and the standalone editor cannot run at the same time:
  they all need the single recording stream of the device. Only one plugin instance can
  produce sound.
* If the sound engine stops responding, send GM System On / Native On or power-cycle the unit.

## Building

Requires a Rust toolchain targeting `x86_64-pc-windows-msvc`.

```
cargo build --release
```

Output goes to `target\release` at the repository root.

## Documentation

The in-depth documentation is currently in Japanese:
[`sd90-rs`](sd90-rs/README.md) (USB descriptors, isochronous transfer details, MIDI, the ASIO
driver), [`sd90-vst`](sd90-vst/README.md) (latency design, resampling, the editor) and
[`sd90-seq`](sd90-seq/README.md). Issues and questions in English are welcome.

## License

GPL-3.0 ([LICENSE](LICENSE)). Copyright (C) 2026 Nananami (NazEtner)

The ASIO part follows the GPLv3 option of the ASIO SDK. The VST 3 ABI declarations were
written from the VST 3 SDK 3.8 (MIT); Steinberg's copyright notice is at the top of
[`sd90-vst/src/vst3/mod.rs`](sd90-vst/src/vst3/mod.rs).

## Trademarks

ASIO is a registered trademark of Steinberg Media Technologies GmbH.
VST is a registered trademark of Steinberg Media Technologies GmbH.
Roland and EDIROL are trademarks of Roland Corporation.

This is an unofficial project and is not affiliated with Steinberg or Roland.

The logos in `assets/trademarks/` are included unmodified from Steinberg's distributions
(ASIO SDK 2.3.4 / VST 3 SDK artwork) and are **not covered by the GPL**. Their use follows
Steinberg's Usage Guidelines.
