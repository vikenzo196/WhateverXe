# WhateverXe

[日本語](README_ja.md)

> **About this fork (vikenzo196/WhateverXe, branch `fb-norefresh`).** It is upstream 0.8.3 plus the changes needed to
> run a **Raptor Lake-H Iris Xe (A7A0) laptop with a 2880x1800 @ 120 Hz OLED driven over eDP with DSC** (Samsung
> Galaxy Book3 Ultra). With the official build this board stops at the Type-C hook gate and never starts the native
> framebuffer ([#43](https://github.com/b00t0x/WhateverXe/issues/43)). Fork-only boot arguments:
>
> | Boot argument | Purpose |
> |---|---|
> | `-wex-edp-keep` | keep the firmware-trained eDP link instead of retraining it |
> | `-wex-edp-dsc` | keep the GOP's DSC / joiner configuration (needs `-wex-edp-keep`) |
> | `-wex-edp-auxbl` | VESA DPCD AUX brightness (11-bit), with `SSDT-PNLF` |
> | `wex-edp-auxbl-min=N` | panel level for the lowest brightness (e.g. `96` of 2047 on this OLED); the range then runs from N to the maximum, so the bottom of the slider is not near black. Adjustable at run time with `sysctl debug.wexpsr.blmin` |
> | `-wex-edp-blank` | blank the panel for display sleep |
> | `wex-psr-idle=N` | idle frames before PSR1 entry, 1-15 (default 15, 125 ms at 120 Hz; 6 before). Adjustable at run time with `sysctl debug.wexpsr.idle` |
> | `-wex-pm` | XE-PM: HWP rescale on hybrid P-cores, EPP 0, C-state tuning, D3 for unused PCI functions; also with an Ice Lake CPUID spoof, where XCPM uses HWP package control (`sysctl debug.xepm.pkg`) |
> | `-wex-mtl-poshfix` | fix the TGL Metal driver's command-buffer leak (WindowServer memory growth) |
> | `gfxrst=4` | skip the slow boot-image copy (about 10 s pause at the progress bar) |
> | `-wex-s0ixsleep` | follow [S0ixSleep](https://github.com/vikenzo196/S0ixSleep)'s sleep: GT reset and display state through its wait hook |
> | `-wex-dc5sleep` | deep display sleep with S0ixSleep: eDP chain off and display engine in DC5 during every sleep (see below) |
> | `-wexpsrdebug` | experiment and raw-access sysctls (development only; awake DC states hang the machine) |
>
> **USB-C display output (DP alt mode)** works on this laptop since this fork: a Dell WD19 dock (USB-C, with an MST
> hub) drives one external monitor, extended or mirrored, plugged at boot or hot-plugged, with the dock's USB and
> Ethernet. Three changes make it work:
> - DPCD `MSTM_CAP` is hidden on the Type-C ports, so an MST branch runs in SST mode (one monitor). The backend has no
>   MST support. `-wex-tc-mst` keeps MST visible.
> - When an output is added with the kept eDP pipe running, CDCLK is not stopped (`-wex-cdclk-stop` restores the
>   refusal) and is not raised to the top table entry without a watermark certificate: the running frequency is kept
>   if it is higher than the request floor (`-wex-cdclk-raise` restores the refusal).
> - Type-C diagnostics: `WEXAUXTrace`, `WEXTCHooks`, `WEXTCRegs`, `WEXDisplay13TCLightUpWhy` in the registry and
>   `wex-tcboot` / `wex-tcboot-prev` in NVRAM (boot progress of the framebuffer start). `-wex-notcdiag` disables them.
>
> **Deep sleep with S0ixSleep (`-wex-s0ixsleep -wex-dc5sleep`).** One minute after start the kext loads the full ADL-P
> DMC firmware the way Linux does (main and pipe A-D programs, Wa_16015201720). In every S0ixSleep wait it then switches
> the eDP chain off in Linux order (panel, link, pipe, DSC, CMTG, DDI clock, DPLL0), releases the display power wells and
> lets the display engine enter DC5. On the way out the wells come back, the pipe A state that DC5 loses (pipe,
> transcoder, DSC, DIP, scaler, CSC, gamma and degamma LUTs, interrupt masks, the DPT chicken bit) is written back and
> the chain is brought up again. With S0ixSleep 0.1.4 and `SLEEP_L12` the package sleeps in **PC10 at about 0.3 W**
> (PC3 and about 1.8 W before). The sleep is skipped while an external output (pipe B-D) is on. Status:
> `sysctl debug.wexpsr.a5stat` (`onFailed` should stay 0). Awake DC5 is not supported: Apple's framebuffer touches the
> display registers at any time.
>
> The fork also has:
> - a WindowServer YUV patch, so full-screen video no longer crashes WindowServer. `-wex-ws-gva` disables it, but don't:
>   on this machine the GVA path hangs the GPU;
> - guards against white bands during the boot/shutdown handoff ([#189](https://github.com/b00t0x/WhateverXe/issues/189);
>   opt out with `-wex-noplaneguard`, `-wex-noshutguard`, `-wex-noplanetrace`);
> - GPU-reset recovery work;
> - on-demand diagnostics (`WEXGTPower`, `sysctl debug.wexflip.arm`);
> - an experimental eDP PSR1 switch (`sysctl debug.wexpsr.enable`, off by default; switch it off before display or
>   system sleep). While the panel is in self refresh, the framebuffer's frame-change poll waits in 1 ms steps instead of
>   timer-blocking 25 µs delays (`sysctl debug.wexpsr.pollstat`). PSR waits 15 idle frames before entry, so typing
>   drops the panel out of self refresh about 5 times less often than with 6.
>
> The kext embeds Intel's ADL-P DMC firmware from linux-firmware (`adlp_dmc.bin`), redistributed unmodified under
> [LICENSE.i915](LICENSE.i915).
>
> It has been tested only on that laptop. Binary releases: [Releases](https://github.com/vikenzo196/WhateverXe/releases).
> Full EFI: [GalaxyBook3Ultra-Hackintosh](https://github.com/vikenzo196/GalaxyBook3Ultra-Hackintosh).

WhateverXe is a Lilu plugin, derived from WhateverGreen, that adapts Apple graphics drivers for selected Intel Xe-LP integrated GPUs.
Use the latest releases of [WhateverXe](https://github.com/b00t0x/WhateverXe/releases) and [WhateverXe Graphics](https://github.com/b00t0x/WhateverXe-Graphics/releases) together. See [CHANGELOG](CHANGELOG.md) for release notes.

## Compatibility

| macOS | Required version |
| --- | --- |
| Big Sur | 11.7.11 |
| Monterey | 12.7.6 |
| Ventura | 13.7.8 |
| Sonoma | 14.8.9 |
| Sequoia | 15.8.x |
| Tahoe | 26.7 or newer |

Sequoia and Tahoe accept compatible updates within their OS family. Future Apple changes may require an update to WEX or Graphics.

### Tested on hardware

- Tiger Lake-U: 48- and 80-EU configurations.
- Alder Lake-N: 16- and 24-EU configurations.
- Twin Lake: 32-EU configurations.
- Alder Lake-H: 48- and 96-EU configurations, including single-channel operation.
- Alder Lake-S: UHD Graphics 770.
- Raptor Lake-U: 48-EU configurations.

See [tested features and known issues](#tested-features-and-known-issues) for OS coverage and display configurations. PCI IDs are listed in [device selection](docs/device-selection.md).

### Expected to work, not yet tested on hardware

- Other supported Tiger Lake-U/H35 configurations, including 96 EU, and Tiger Lake-H45.
- Other supported Alder Lake-N / Twin Lake configurations.
- Other supported Alder Lake-H/P/U and Raptor Lake-H/P/U configurations.
- Other supported Alder Lake-S/HX and Raptor Lake-S/HX configurations.
- Internal eDP on Alder Lake-N / Twin Lake and Alder Lake-H/P/U / Raptor Lake-H/P/U is implemented; on hardware it has been tested only with the firmware's panel link kept (`-wex-edp-keep`, see [other settings](#other-settings)). Brightness supports PCH PWM and standard VESA AUX; panel-specific OLED/Intel HDR brightness remains unqualified.

### Further implementation required

- Rocket Lake-S: display control requires additional support.

### No support planned

- Xe-LPG, including Meteor Lake integrated graphics.
- Xe2 and later graphics architectures.

## Installation

1. Add Lilu 1.7.2 or later and `WhateverXe.kext` from the **RELEASE** ZIP to OpenCore, with WEX after Lilu. Install [AMFIAnchor](https://github.com/b00t0x/AMFIAnchor/releases/latest) and [`AMFIAnchorInjector.kext`](https://github.com/b00t0x/AMFIAnchor/tree/main/Injectors) as described in the [OpenCore instructions](https://github.com/b00t0x/AMFIAnchor/blob/main/README.md#install-with-opencore).
2. Set `csr-active-config=03080000` (`0x803`) and apply the [configuration](#configuration).
3. Boot the target macOS, install the latest [WhateverXe Graphics pkg](https://github.com/b00t0x/WhateverXe-Graphics/releases), then restart. [Package installation and removal](https://github.com/b00t0x/WhateverXe-Graphics#install).

If upgrading from AMFIPass 1.4.1 Mod, remove its OpenCore entry. Keep AMFI enabled. WhateverGreen and WhateverXe must not be enabled together. `amfi=0x80` and `ipc_control_port_options=0` are unnecessary.

Graphics installs under `/Library` and rebuilds AuxKC without patching System files or snapshots. Restore an old Xe System patch before installing. If you use [OCLP](https://github.com/dortania/OpenCore-Legacy-Patcher) for other root patches, load OCLP's AMFIPass after AMFIAnchor and its injector.

## Configuration

### Required boot arguments

Add to OpenCore's `boot-args`:

```text
-allow3d -disablegfxfirmware
```

### DVMT

Set **DVMT Pre-Allocated to 96MB** in BIOS/UEFI where possible.
If it is fixed at **60MB**, also add `-igfxdvmt` and set these iGPU properties under `DeviceProperties > Add` (usually `PciRoot(0x0)/Pci(0x2,0x0)`):

| Property | Type | Value (hex) |
| --- | --- | --- |
| `framebuffer-patch-enable` | Data | `01000000` |
| `framebuffer-stolenmem` | Data | `0000C003` |

These settings are unnecessary at 96MB and do not increase firmware-allocated memory.

### Other settings

- Add `SSDT-PNLF` for internal-display brightness control.
- GPU selection is automatic; a `device-id` override is normally unnecessary.
- Alder Lake-N / Twin Lake and Alder Lake-H/P/U / Raptor Lake-H/P/U select tiling automatically. Do not use `-yTileDisable`; `AAPL,GfxYTile` is unnecessary.
- If an Alder Lake-H/P/U / Raptor Lake-H/P internal panel goes dark when macOS takes over the boot screen, add `-wex-edp-keep` and set OpenCore `UEFI > Output > Resolution` to `Max`. WEX then keeps the panel link the firmware trained instead of training it again. Display off/on is not supported in this mode, so disable display sleep.

## Tested features and known issues

The common regression checks cover Metal, OpenGL, OpenCL, hardware H.264 encode/decode and HEVC decode. The table summarizes OS coverage and configuration-specific display features.

| Configuration | Verified coverage |
| --- | --- |
| Tiger Lake mini PCs | Big Sur–Tahoe: 80 EU, two 1080p60 displays, display off/on, Safari video and Widevine |
| Tiger Lake laptops | Big Sur–Tahoe: 48 EU, internal eDP and brightness, HDMI/USB-C, up to three displays and display off/on |
| Alder Lake-N mini PCs | Big Sur–Tahoe: 16/24 EU, two 1080p60 HDMI displays and display off/on |
| Alder Lake-N / Twin Lake laptops | MicroPC 2 and MiniBook X N100 on Big Sur/Tahoe: MIPI DSI, brightness, rotation, display off/on and HDMI/USB-C coexistence. MicroPC 2: HiDPI and up to three displays; MiniBook X N100: optional 60 Hz |
| Raptor Lake-U laptop | MiniBook X U300 on Big Sur/Tahoe: internal MIPI DSI, brightness, rotation, HiDPI and up to two USB-C displays. Internal panel: 50 Hz; optional 60 Hz also tested on Big Sur |
| Alder Lake-H | Big Sur–Tahoe: 96 EU, three displays using HDMI and a DP-to-HDMI adapter. Single-channel `4626` graphics acceleration checked on Big Sur |
| Alder Lake-H laptops | Tahoe: 48 EU, internal 1920x1200 OLED eDP with `-wex-edp-keep`. Display off/on and OLED brightness are unsupported |
| Alder Lake-S | Big Sur–Tahoe: UHD 770, HDMI/DP/USB-C and up to three displays; Safari video, with Widevine checked on Big Sur/Tahoe |

MIPI DSI support is **experimental**, limited to the tested GPD MicroPC 2 and CHUWI MiniBook X N100/U300 panels. Do not expect it to work on other devices.

System sleep/wake support is **experimental**. Tested configurations are MiniBook X N100/U300 (MIPI DSI) on Big Sur and Tahoe with model-specific ACPI settings, using the internal display alone or up to two external displays. Other models, OS versions and prolonged DarkWake cycles remain unverified.

### Known issues and limits

- DisplayPort reconnection can cause black screens or freezes. Tiger Lake USB-C reconnection is also unreliable; Alder Lake-S DP output/reconnection can be slow.
- Some image-conversion operations can crash applications.
- Safari video may occasionally drop frames. FairPlay-protected playback is unsupported.
- Up to three displays are supported. Resolutions beyond the tested configurations remain unverified.
- With `-wex-edp-keep`, display sleep, a resolution change or system sleep leaves the internal panel dark until restart.
- Some connector layouts and backlight methods, MST and Thunderbolt-managed outputs are unsupported.

### Roadmap

- Complete DisplayPort, USB-C and internal-display support on Alder Lake-N / Twin Lake and Alder Lake-H/P/U / Raptor Lake-H/P/U.
- Improve display reconnection reliability and extend system sleep/wake coverage.

## Build and test

Requires macOS, Xcode command-line tools, Python 3.9+, MacKernelSDK and Lilu 1.7.2 development headers/library. Place `MacKernelSDK/` and `Lilu.kext/` in the repository root, or pass `--sdk` and `--lilu`.

```sh
python3 tools/build.py --release
python3 tools/test.py
```

Output is under `build/`. AppleIntelTGLCompat is built here and distributed through Graphics. Optional exact-donor tests accept `--donor` and `--accelerator` paths.

## License and credits

WhateverXe retains WhateverGreen's copyright notices and BSD-3-Clause license.
See [LICENSE.txt](LICENSE.txt). Lilu and MacKernelSDK are separate dependencies.

Thanks to [JulioNectar/XPS13Plus](https://github.com/JulioNectar/Hackintosh-XPS13Plus-IrisXe-Tahoe) for sharing its Xe graphics work. Its compiler adapter and LLVM bridge informed the OS-native AIR conversion used in WhateverXe Graphics.

Internal-panel work also draws on [WhateverXe-RaptorLakeP](https://github.com/samranahmad09/WhateverXe-RaptorLakeP), [X1Carbon-G11](https://github.com/dssoftx/Hackintosh-X1Carbon-G11-IrisXe-Tahoe), XPS13Plus and the [Linux i915 display sources](https://github.com/torvalds/linux/tree/v6.12/drivers/gpu/drm/i915/display) for hardware behavior and implementation comparisons. Keeping the firmware's panel link follows [NootedGreen](https://github.com/sgiammori/NootedGreen)'s firmware-link mode and Linux i915 fastboot.

eDP boot-handoff and startup corrections also reference the reports and patches from [ann0see](https://github.com/ann0see/WhateverXe/tree/522c0a1bd60b9beac66e00dfd7414823680639dd), [belugaa-01](https://github.com/belugaa-01/WhateverXe-Patched), [Thatisjigen](https://github.com/Thatisjigen/WhateverXe), and [zsz-of](https://github.com/zsz-of/WhateverXe).

The optional MiniBook X 60 Hz panel timing also draws on the [minibookx-ctl display guide](https://github.com/ishad0w/minibookx-ctl/blob/main/docs/guide/display.md).

Display wake rearming and GGTT restoration were informed by [jkbuha/WhateverXe](https://github.com/jkbuha/WhateverXe). The AUX brightness investigation also referenced [JulioNectar](https://github.com/JulioNectar/Hackintosh-XPS13Plus-IrisXe-Tahoe); the VESA implementation uses protocol facts from Linux DRM, without copying NootedGreen code.
