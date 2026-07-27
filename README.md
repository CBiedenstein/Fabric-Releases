# Apexia Fabric

**A visual design environment for RF, DSP and radar signal chains on AMD/Xilinx
RFSoC boards and USB SDRs.**

Build a signal chain as a node graph and watch sample rates, data types and
centre frequencies propagate through it. Probe any point with a virtual scope.
Check the design against a rule set that explains itself. Then export it to the
CASPER/Vivado toolflow, or synthesize runnable Python or C for an SDR.

Fabric runs **fully in simulation with no hardware attached** — you can design,
probe and validate a complete radar chain on a laptop.

> **Beta.** Apexia Fabric is prerelease software. Installers are unsigned, so
> Windows and macOS will warn on first launch (steps below). Expect rough edges
> and frequent updates.

This repository hosts **release binaries only**. The source is private.
Product page: [apexia-us.com](https://apexia-us.com) ·
Documentation: [docs.apexia-us.com](https://docs.apexia-us.com)

---

## What it does

**Node-graph signal chain editor** — 42 block types across RF, DSP, Radar, Clock
and I/O. Ports are colour-coded and type-checked (IQ, Real, Clock, Trigger,
Control), so a mismatched connection is refused at the point you draw it rather
than discovered downstream. Composite nodes encapsulate RX/TX sub-graphs.

**Virtual scope probes** — right-click any edge to probe it. Seven views:
spectrum, time domain, IQ constellation, waterfall, range–Doppler map, ambiguity
surface, and beamformer angle-vs-range. Heatmaps carry real physical units
(km, m/s, degrees). The spectrum analyser has dBFS display, averaging,
max/min hold, peak and delta markers, and 11 window functions.

**Radar DSP** — 20 radar blocks: waveform generator (LFM/NLFM/Barker), targets
with RCS/velocity/Swerling models, matched filter, MTI, Doppler and range FFT,
CFAR (CA/OS/GO/SO), pulse integrator, range–Doppler map, ambiguity function,
beamformer, STAP, Kalman tracker, clutter and noise. Eight waveform presets
from long-range search to C-UAS drone detection.

**A design-rule engine that explains itself** — timing, frequency plan, FPGA
utilisation, RF domain and chain topology all report into one Issues panel.
Every finding carries a stable rule ID, the location, the measured values behind
it, and a link to a page explaining why it fires and how to fix it.

**System architect** — lay out multi-node distributed systems, draw antenna
coverage cones and baselines on the canvas, group nodes, and read
server-computed FPGA resource estimates keyed to the actual part number.

**Code synthesis and export** — generate runnable Python or C17 for BladeRF,
PlutoSDR and LimeSDR, with calibration and run-config baked in. Export Vivado
TCL matching CASPER Jasper yellow-block naming, casperfpga configuration
scripts, PYNQ overlay config, and SigMF metadata for captured IQ.

**Capture playback** — record IQ to disk and replay it back through the scope as
a signal source. Captures carry a sidecar describing their sample rate and
centre frequency, so replaying one against a mismatched chain tells you instead
of silently rescaling every axis.

**Boards** — ZCU216, ZCU208, ZCU111, RFSoC 4x2, RFSoC 2x2 and HTG ZRF16, with
YAML-driven definitions. Clock-tree configuration, per-tile converter setup and
a multi-tile synchronisation (MTS) wizard.

---

## Download

Get the latest files from the
**[releases page](https://github.com/Apexia-Engineering/fabric-releases/releases/latest)**.

| Platform | File | Size |
|---|---|---|
| **Linux** — Debian / Ubuntu, x86_64 | `Apexia.Fabric_<version>_amd64.deb` | ~101 MB |
| **Linux** — any distribution, x86_64 | `Apexia.Fabric_<version>_amd64.AppImage` | ~151 MB |
| **Windows** 10 / 11, x86_64 | `Apexia.Fabric_<version>_x64-setup.exe` | ~41 MB |
| **macOS** — Apple Silicon | `Apexia.Fabric_<version>_aarch64.dmg` | ~43 MB |

On Debian and Ubuntu prefer the **`.deb`** — it is the only package that pulls in
the BladeRF stack as a dependency, so attached hardware is detected without any
further setup. Use the AppImage on Fedora, Arch, openSUSE or any non-Debian
system.

> **macOS is Apple Silicon (M-series) only** in this beta. There is no Intel
> build — the `aarch64` disk image will not run on an Intel Mac.

### Verify your download

Every release ships a `SHA256SUMS` file listing all four installers. Download it
alongside your installer and check it. `--ignore-missing` matters: without it,
the tool reports the three files you *didn't* download as failures.

**Linux**

```bash
sha256sum --ignore-missing -c SHA256SUMS
```

**macOS**

```bash
shasum -a 256 --ignore-missing -c SHA256SUMS
```

**Windows** (PowerShell) — compare the printed hash against the matching line in
`SHA256SUMS`:

```powershell
Get-FileHash .\Apexia.Fabric_0.4.5_x64-setup.exe -Algorithm SHA256
Select-String -Path .\SHA256SUMS -Pattern 'setup.exe'
```

A correct check prints `OK` for the file you downloaded. Anything else — stop and
download again.

---

## Install

### Linux — Debian / Ubuntu (`.deb`)

Ubuntu 24.04 (Noble) or newer, x86_64. Recommended on these systems.

```bash
sudo apt install ./Apexia.Fabric_0.4.5_amd64.deb
```

**Use `apt`, not `dpkg -i`.** `apt` resolves the dependencies; `dpkg` will leave
the package half-configured and the app will not start. Note the leading `./` —
without it `apt` looks for a package by that name in your repositories.

This pulls in the BladeRF stack (`libbladerf2`, `libbladerf-udev`,
`libbladerf-dev`, `python3-bladerf`) along with the WebKit and GTK runtime. The
udev rules are what let Fabric see an attached board without root.

Confirm the SDR stack landed:

```bash
dpkg -s libbladerf2 libbladerf-udev python3-bladerf | grep Status
```

Launch from your application menu ("Apexia Fabric"), or run
`apexia-fabric-shell` from a terminal.

### Linux — AppImage (any distribution)

No root, no package manager, no dependency resolution.

```bash
chmod +x Apexia.Fabric_0.4.5_amd64.AppImage
./Apexia.Fabric_0.4.5_amd64.AppImage
```

If it fails with `dlopen(): error loading libfuse.so.2`, your system has FUSE 3
but not FUSE 2 — the default on Ubuntu 24.04. Either install the compatibility
package:

```bash
sudo apt install libfuse2t64      # Ubuntu 24.04+;  older releases: libfuse2
```

…or skip FUSE entirely, which always works:

```bash
./Apexia.Fabric_0.4.5_amd64.AppImage --appimage-extract-and-run
```

**The AppImage does not install the BladeRF stack.** It is a self-contained
bundle with no dependency mechanism, so hardware auto-detection will not work
until you install the stack and udev rules yourself:

```bash
sudo apt install libbladerf2 libbladerf-udev python3-bladerf
```

Simulation — the whole application minus live hardware — works regardless.

### Windows 10 / 11 (`.exe`)

Run `Apexia.Fabric_0.4.5_x64-setup.exe`.

The installer is **unsigned**, so SmartScreen will show
*"Windows protected your PC"*. This is expected for an unsigned beta:

1. Click **More info**
2. Click **Run anyway**

Then follow the installer. Fabric appears in the Start menu as **Apexia Fabric**.

For BladeRF hardware on Windows you also need Nuand's own driver package —
the installer does not bundle it. Simulation needs nothing extra.

### macOS — Apple Silicon (`.dmg`)

1. Open `Apexia.Fabric_0.4.5_aarch64.dmg`
2. Drag **Apexia Fabric** into **Applications**
3. **Right-click** the app in Applications and choose **Open**, then **Open**
   again in the dialog

Step 3 matters. The app is unsigned and un-notarised, so double-clicking it the
first time gets you a refusal with no way forward; right-click → Open is what
offers the override. You only need to do this once.

If macOS insists the app *"is damaged and can't be opened"*, that is the
quarantine attribute rather than a real corruption. Clear it:

```bash
xattr -d com.apple.quarantine "/Applications/Apexia Fabric.app"
```

---

## First launch

Fabric is a desktop shell around a local backend process. On first launch the
shell starts that backend and waits for it — **this can take up to two minutes
on a cold disk**. Subsequent launches take seconds. The app opens to the
Architecture view.

In a packaged build the backend binds to **loopback only**, with API docs and
cross-origin requests disabled — it is not reachable from your network.

When you quit, the backend shuts down with the app — you should not find an
orphaned `fabric-backend` process.

## Hardware

Fabric runs entirely in simulation out of the box; hardware is optional.

With a **BladeRF** attached and the SDR stack installed, the board is detected
automatically. The status bar shows a DEVICE segment naming the board, and the
Scope's Hardware panel reports serial number, FPGA and firmware versions,
temperature, VCTCXO trim and USB link speed. When something is wrong — missing
udev rules, an unloaded FPGA, the board held open by another program, a driver
that isn't installed — Fabric names that specific fault and its fix rather than
reporting a generic connection failure.

**RFSoC boards** are reached through the CASPER toolflow. Fabric generates the
Vivado TCL and casperfpga scripts; see the
[documentation](https://docs.apexia-us.com) for the workflow.

## Uninstall

| Platform | Command |
|---|---|
| Debian / Ubuntu | `sudo apt remove apexia-fabric` |
| AppImage | Delete the `.AppImage` file |
| Windows | Settings → Apps → **Apexia Fabric** → Uninstall |
| macOS | Drag **Apexia Fabric** from Applications to the Trash |

Removing the `.deb` leaves the BladeRF packages installed, since other software
may be using them. Remove them explicitly if you want them gone.

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| *"Backend startup failed … timed out"* | First cold launch slower than the 120 s budget, on a slow disk | Retry once — the second launch reads from a warm cache. If it persists, see below. |
| AppImage: `dlopen(): error loading libfuse.so.2` | System has FUSE 3 only | `sudo apt install libfuse2t64`, or run with `--appimage-extract-and-run` |
| macOS: *"damaged and can't be opened"* | Quarantine attribute on an unsigned app | `xattr -d com.apple.quarantine "/Applications/Apexia Fabric.app"` |
| Windows: *"Windows protected your PC"* | Unsigned installer | **More info** → **Run anyway** |
| `.deb` installs but the app won't start | Installed with `dpkg -i`, so dependencies were never resolved | `sudo apt -f install`, then relaunch |
| BladeRF attached but not detected | udev rules missing, or the board was plugged in before they were installed | Confirm with `dpkg -s libbladerf-udev`, then unplug and replug the board |

If the app still will not start, run the bundled backend directly and read its
output — it reports the real error, which the shell can only summarise:

```bash
# .deb install
"/usr/lib/Apexia Fabric/fabric-backend/fabric-backend" --port 0 --no-browser
```

A healthy backend prints `Apexia Fabric backend listening on 127.0.0.1:<port>`.

---

## Licence and support

Binary use is governed by the `LICENSE.txt` included in every install, next to
the executable. Third-party component licences ship alongside it as
`THIRD_PARTY_LICENSES.txt`.

This repository contains release binaries only — the Apexia Fabric source is
private. For questions, licensing or commercial enquiries, contact
**Conner@Apexia-us.com**.

<sub>Apexia LLC — *Clarity Beyond the Noise*</sub>
