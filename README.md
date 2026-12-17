# QEMU-MacOSPPC-Windows-Sound-3D

**[English](README.md) | [简体中文](README.zh-CN.md)**

Run **PowerPC Mac OS X Leopard / Tiger** on **Windows 10/11 x64**, with a 3D-accelerated
**ATI Radeon 9700 PRO** and working **DirectSound** audio.

This is a Windows-focused port of the PowerPC Mac OS X emulation work in
[`ppc-osx-vgpu`](https://github.com/linuxkid473/ppc-osx-vgpu), based on the
[`PPC-OSX-vgpu_Windows-PORT`](https://github.com/riotvstrodesign/PPC-OSX-vgpu_Windows-PORT).
It emulates a Power Mac G4 (`mac99`) with QEMU's `qemu-system-ppc` and gives the guest a real
**ATI Radeon 9700 PRO (R300)**: Apple's stock driver talks to the emulated card, and the card's 3D
engine is translated to the host GPU through **Vulkan**. That enables **Quartz Extreme, Core Image
and OpenGL**, while DirectSound provides audio.

## Screenshots

| | |
|---|---|
| ![About This Mac: Mac OS X 10.5.8, 1.42 GHz PowerPC G4, 2 GB RAM](screenshots/1.png) | ![System Profiler: Power Mac G4 hardware overview](screenshots/2.png) |
| ![System Profiler: ATI Radeon 9700 Pro, 128 MB VRAM, Quartz Extreme supported](screenshots/3.png) | ![System Profiler: Apple Screamer audio](screenshots/4.png) |

> **3D rendering is not yet perfect.** The Radeon 9700 emulation is a work in progress. Depending on
> the application and scene, you may see incorrect colors, garbled or misplaced text, missing or
> distorted polygons, flicker, and other artifacts. "Quartz Extreme: Supported" and
> "Core Image: Software" in System Profiler describe the driver interface, not pixel-perfect output.
> If an application renders badly, try `--vga` to confirm the rest of the emulator is healthy, and
> include a screenshot when reporting the issue.

## What works

| Feature | Status |
|---|---|
| Mac OS X 10.5 Leopard (10.5.8) | ✅ Install, boot, Quartz Extreme, Core Image, OpenGL |
| Mac OS X 10.4 Tiger (10.4.11) | ✅ Install, boot, Quartz Extreme, Core Image, OpenGL |
| 3D acceleration | ✅ Radeon 9700 PRO through Vulkan on the host GPU |
| Sound | ✅ DirectSound (`-audio dsound`) |
| Display | ✅ SDL window, resizable, 1680×1050 and above |
| Input | ✅ USB tablet (absolute mouse) and keyboard |
| Networking | ✅ `sungem` with QEMU user-mode NAT |
| CD/DVD | ✅ Empty IDE CD placeholder for attaching images later |
| Safe mode | ✅ `--vga` (plain framebuffer, no 3D) |
| Jaguar 10.2 | ⚠️ Radeon 9000, software 3D only on Windows |
| Multiple CPUs | ❌ Not supported by this `mac99` setup |

Tested on Windows 11 with QEMU 10.0.2 (NVIDIA, Intel and virtual display adapters), Leopard 10.5.x
and Tiger 10.4.11.

## Why Leopard works now

Some older QEMU versions could not install Leopard reliably: they usually hung on the boot screen or panicked during
the installer. The current `mac99` model and firmware close the gaps that Leopard depends on. The
important pieces are:

1. **PMU instead of CUDA.** Tiger tolerates the old CUDA chip, but Leopard expects the newer Power
   Management Unit on a Power Mac G4. `-machine mac99,via=pmu` emulates the PMU registers, the ADB
   keyboard/mouse bridge and the power-management interrupts Leopard uses during boot.
2. **A more complete OpenBIOS device tree.** Leopard's BootX is much stricter than Tiger about the
   Open Firmware device tree: memory map, PCI topology, FCode, IDE/ATA properties and NVRAM. The
   rewritten OpenBIOS Mac device-tree code declares these correctly, including `sungem` and USB.
3. **CPU, MMU and AltiVec fixes.** Leopard and its graphics stack rely heavily on G4 AltiVec (VMX)
   instructions and on precise MMU/TLB behaviour. The TCG fixes made since QEMU 3.x removed the
   floating-point, vector and TLB bugs that caused Tiger-only crashes and Leopard kernel panics.
4. **A working install/reboot path.** Older QEMU did not persist NVRAM and mishandled the
   installer's final reboot, which produced "Install Failed" loops. The current boot flow, PMU
   model, correct 2 GB memory ceiling and a bootable OpenBIOS CD path make the installation finish.
5. **The Radeon 9700 + Vulkan branch.** The upstream project extends QEMU's Radeon emulation from
   the 9200 to the 9700 (R300) and translates its command stream to Vulkan (or Metal on macOS).
   Leopard then gets Quartz Extreme, Core Image and OpenGL instead of software rasterisation.

## Requirements

- Windows 10 or 11, 64-bit
- A GPU driver with **Vulkan 1.1+** (NVIDIA, AMD or Intel; a driver from the last several years)
- About 10 GB free disk for a source build, plus space for the Mac OS X disk
- [Git for Windows](https://git-scm.com/download/win) (only needed to clone; the prebuilt QEMU does
  not need MSYS2)
- A legally obtained **Mac OS X Leopard or Tiger PowerPC install image** (`.iso`, `.cdr`, `.dmg` or
  `.toast`) — you provide this yourself
- The repository in a short path **without spaces**, e.g. `C:\ppcosxkvm`

## What is in the release zip

The release asset is a binary drop, **not a complete application**. It contains:

```text
qemu-ppc-windows-v1.0.1.zip
├─ win-qemu\
│  ├─ qemu-system-ppc.exe          QEMU 10.0.2, ppc-softmmu
│  ├─ qemu-system-ppcw.exe         same binary, console subsystem variant
│  ├─ qemu-img.exe                 disk image tool (create/convert/snapshot)
│  ├─ qemu-io.exe                  block I/O test tool
│  ├─ qemu-nbd.exe                 Network Block Device server
│  ├─ qemu-storage-daemon.exe      storage daemon
│  ├─ qemu-edid.exe                EDID generator
│  ├─ SDL2.dll                     display backend
│  ├─ vulkan-1.dll                 Vulkan loader
│  ├─ libshaderc_shared.dll        GLSL → SPIR-V compiler
│  ├─ libspirv-cross-c-shared.dll  shader translation
│  ├─ glib / pixman / slirp / zlib / png / jpeg / ... DLLs
│  ├─ share\                       OpenBIOS and QEMU data files
│  ├─ include\  lib\               development files (not needed at runtime)
│  └─ COPYING                      QEMU's GPL-2.0 licence
└─ ppcosx-gui.exe                  Windows GUI front-end
```

**Not included in the zip:** `firmware\radeon\` (OpenBIOS and the NDRV driver files),
`ppcosx.ps1` / `ppcosx.cmd` (the launcher), Mac OS X installer images, and VM disks. Those live in
the repository and in your own `vm\` / `iso\` folders. The zip must therefore be extracted **into a
repository checkout**; it cannot run on its own.

**Do both front-ends work?** Yes, after the repository and the zip are in the same folder:

- **Command line:** `ppcosx.cmd` runs `ppcosx.ps1`, which uses `win-qemu\qemu-system-ppc.exe`,
  `win-qemu\share`, and `firmware\radeon`.
- **GUI:** `ppcosx-gui.exe` is included in the zip. It is a thin front-end that also runs
  `ppcosx.ps1`, stores profiles in `vm\profiles.json`, and shows the live QEMU log. It is not a
  second emulator; if the command line works, the GUI uses exactly the same settings and files.

## Quick start with the prebuilt QEMU

### 1. Clone the repository

```powershell
git clone https://github.com/CIRE328/QEMU-MacOSPPC-Windows-Sound-3D.git C:\ppcosxkvm
cd C:\ppcosxkvm
```

### 2. Add the release files

Download `qemu-ppc-windows-v1.0.1.zip` from
[Releases](https://github.com/CIRE328/QEMU-MacOSPPC-Windows-Sound-3D/releases/latest) and extract it
into `C:\ppcosxkvm`. You should end up with:

```text
C:\ppcosxkvm\win-qemu\qemu-system-ppc.exe
C:\ppcosxkvm\ppcosx-gui.exe
C:\ppcosxkvm\ppcosx.cmd
C:\ppcosxkvm\firmware\radeon\...
```

### 3. Check the setup

```powershell
.\ppcosx.cmd doctor
.\ppcosx-gui.exe
```

`doctor` checks the QEMU version, the Radeon device, SDL, DirectSound, Vulkan and the firmware
checksums. The GUI's **Check setup** button runs the same test.

### 4. Install Mac OS X Leopard

```powershell
.\ppcosx.cmd install D:\Images\MacOSX-Leopard.iso
```

In the installer open **Utilities → Disk Utility**, erase the QEMU disk as
**Mac OS Extended (Journaled)**, quit Disk Utility and continue. The installer runs with a plain
OpenBIOS/VGA path and exits when it wants to reboot; boot the installed system with the Radeon
profile below.

### 5. Boot Leopard

```powershell
.\ppcosx.cmd --disk .\vm\macosx.qcow2 --ram 2048 --vram 128 `
             --cpu-mhz 4000 --model PowerMac3,6 --res 1680x1050 `
             --display sdl --gpu vulkan
```

Release the mouse with **Ctrl+Alt+G**. For a custom disk name, change `--disk`.

## Build QEMU from source

Use this instead of step 2 if you do not want the prebuilt binary:

```powershell
git clone https://github.com/CIRE328/QEMU-MacOSPPC-Windows-Sound-3D.git C:\ppcosxkvm
cd C:\ppcosxkvm
git submodule update --init --depth 1 qemu

# Double-click build-windows.cmd, or:
powershell -ExecutionPolicy Bypass -File .\build-windows.ps1
```

The script compiles the GUI, installs MSYS2 (UCRT64) if needed, installs GCC/glib/pixman/SDL2/
libslirp/shaderc/SPIRV-Cross/Vulkan, fetches the `qemu` submodule, applies
`windows\patches\0001-windows-build-fixes.patch`, builds `ppc-softmmu` and collects the result in
`win-qemu\`. The first build takes roughly 20–40 minutes; later runs are incremental. Everything is
also written to `build-windows.log`.

- Rebuild only the GUI (a few seconds): `build-windows.ps1 -GuiOnly`
- Other options: `-Clean`, `-Jobs N`, `-SkipMsys2Update`, `-Msys2Dir`, `-ResetMsys2`, `-NoGui`,
  `-NoPause`, `-DryRun`

## Recommended configuration for Leopard

This is the tuned profile used for Leopard. The `cpu-mhz` value only changes the clock speed Mac OS
X reports; it does not make the emulator faster. `4000` is the value from the tuned session, while
`1420` also works and reports a more realistic Power Mac G4.

| QEMU setting | Value | Why |
|---|---|---|
| Machine | `mac99,via=pmu,cpu-mhz=4000` | PMU model is required by Leopard; `cpu-mhz` is reported to the guest |
| CPU | `7455` | PowerPC G4 7455 with AltiVec |
| Accelerator | `tcg,tb-size=2048` | 2 GB translation-block cache for the software CPU |
| SMP | `1` CPU | This `mac99` setup is single-CPU |
| RAM | `2048` MB | Practical maximum for this machine |
| Display | `sdl` | Fast, resizable window |
| Audio | `dsound` | DirectSound backend |
| Disk cache | `cache=writeback,aio=threads` | Much faster than the default cache mode |
| Disk extras | `discard=unmap,detect-zeroes=unmap` | Keeps the qcow2 file compact |
| Disk L2 cache | `l2-cache-size=64M,cache-clean-interval=0` | Fewer metadata writes during installs |
| GPU | `ati-radeon-9700,vgamem_mb=128,renderer=vulkan` | Radeon 9700 PRO, 128 MB VRAM, Vulkan 3D |
| AGP | `uni-north-pci.agp-capable=on` | The guest driver expects an AGP-capable bridge |
| GPU driver | NDRV loader + `qemu_vga_hwc.ndrv` | Binds Apple's Radeon driver and enables the hardware cursor |
| USB | `usb-ehci` + `usb-tablet` | Absolute mouse position |
| Network | `sungem` + `user` netdev | Built-in Ethernet with NAT |
| RTC | `base=localtime` | Keeps the guest clock aligned with Windows |
| Resolution | `1680x1050x32` | Good default for modern monitors |
| CD/DVD | empty `ide-cd,id=cdrom0` | Ready for hot-attaching an image later |

### Direct QEMU command (daily profile)

Save this as a `.ps1` next to `ppcosx.cmd` if you prefer not to use the launcher. It deliberately
omits the `-D` and `-trace` diagnostics, which the launcher keeps enabled and which add disk I/O.

```powershell
Set-Location $PSScriptRoot

$env:QEMU_PPC_NDRV = (Join-Path $PWD "firmware\radeon\qemu_vga_hwc.ndrv")
$env:VK_LOADER_LAYERS_DISABLE = "~implicit~"

$bootCmd = '" /" find-device " PowerMac3,6" encode-string " MacRISC" encode-string encode+ " MacRISC2" encode-string encode+ " Power Macintosh" encode-string encode+ " compatible" property device-end " /pci@f2000000/QEMU,VGA@e" [''] find-device catch 0= if h# 8000000 encode-int " VRAM,totalsize" property " ATY,R300" encode-string " model" property " 113-A06500-124" encode-string " ATY,Rom#" property " 109-A06501-00" encode-string " ATY,Card#" property " 1.88" encode-string " ATY,Fcode" property device-end then init-program go'

.\win-qemu\qemu-system-ppc.exe `
  -L .\firmware\radeon `
  -L .\win-qemu\share `
  -nodefaults `
  -vga none `
  -machine mac99,via=pmu,cpu-mhz=4000 `
  -cpu 7455 `
  -accel tcg,tb-size=2048 `
  -smp cpus=1,sockets=1,cores=1,threads=1 `
  -m 2048 `
  -display sdl `
  -audio dsound `
  -drive if=none,media=disk,id=hd,file.filename=.\vm\leopard.qcow2,cache=writeback,aio=threads,discard=unmap,detect-zeroes=unmap,l2-cache-size=64M,cache-clean-interval=0 `
  -device ide-hd,bus=ide.0,unit=0,drive=hd,bootindex=0 `
  -device ide-cd,bus=ide.1,unit=0,id=cdrom0 `
  -device loader,addr=0x4000000,file=.\firmware\radeon\ppc-ndrvloader `
  -prom-env "boot-command=$bootCmd" `
  -global uni-north-pci.agp-capable=on `
  -device ati-radeon-9700,addr=e.0,vgamem_mb=128,renderer=vulkan,romfile= `
  -usb `
  -device usb-ehci,id=ehci `
  -device usb-tablet `
  -netdev user,id=net0 `
  -device sungem,netdev=net0 `
  -k en-us `
  -rtc base=localtime `
  -g 1680x1050x32
```

For a debugging session, add the two diagnostic options back:

```powershell
  -D .\vm\gpu-trace.log `
  -trace ppc_mac_gpu_realize `
```

The empty `-device ide-cd,...,id=cdrom0` is intentional: after boot you can attach an image without
restarting. From the QEMU monitor, use `change cdrom0 D:\Images\App.iso`; `eject cdrom0` removes it.

### Launcher equivalent

```powershell
$env:PPCOSX_TB_SIZE = "2048"   # larger TCG translation cache

.\ppcosx.cmd --disk .\vm\leopard.qcow2 `
             --ram 2048 --vram 128 --cpu-mhz 4000 `
             --model PowerMac3,6 --res 1680x1050 `
             --display sdl --gpu vulkan
```

The launcher always writes `vm\gpu-trace.log` and enables a light `ppc_mac_gpu_realize` trace. If
you want zero trace logging, use the direct command above. The GUI's **Hardware** and **Network &
advanced** tabs expose the same settings.

Useful options:

| Command | Purpose |
|---|---|
| `.\ppcosx.cmd` | Boot with the defaults (Tiger-oriented, 1024×768) |
| `.\ppcosx.cmd --vga` | Safe mode: plain framebuffer, no 3D |
| `.\ppcosx.cmd --attach-dvd D:\Images\App.iso` | Boot with a CD/DVD inserted |
| `.\ppcosx.cmd --snapshot` | Throw away all disk writes on exit |
| `.\ppcosx.cmd --no-audio` | Disable sound when diagnosing audio problems |
| `.\ppcosx.cmd --ssh-port 2222` | Forward `127.0.0.1:2222` to guest port 22 |
| `.\ppcosx.cmd --monitor` | QEMU monitor on `127.0.0.1:4444` (HMP) and `:4445` (QMP) |
| `.\ppcosx.cmd doctor` | Check the build, firmware and Vulkan renderer |
| `.\ppcosx.cmd --dry-run` | Print the generated QEMU command line |

## Notes and troubleshooting

- **Mouse stuck?** Press **Ctrl+Alt+G** inside the VM window.
- **Is 3D really on?** In Mac OS X open Apple menu → About This Mac → More Info →
  Graphics/Displays. It should report **ATI Radeon 9700 Pro**, with Quartz Extreme and Core Image
  *Supported*.
- **Black screen / boot hangs on the Apple logo?** Try `--vga`. If that boots, the issue is the
  Vulkan renderer or GPU selection. Run `ppcosx.cmd doctor`; if it still fails, update the GPU
  driver and make sure `C:\Windows\System32\vulkan-1.dll` exists.
- **Two GPUs (laptops)?** Use `--vk-device 0` or `--vk-device 1`.
  `ppcosx-gui.exe --list-gpus` prints the Vulkan devices by name; avoid the "Microsoft Direct3D12"
  compatibility entries.
- **AMD or NVIDIA discrete GPU?** On Windows 11, open **Settings → System → Display → Graphics**.
  Under **Custom settings for applications**, click **Add desktop app** and add both the prebuilt or
  self-built `win-qemu\qemu-system-ppc.exe` and `win-qemu\qemu-system-ppcw.exe`. Then find the two
  entries named **QEMU machine emulators and tools** in the list, open each one's **GPU preference**
  and select **High performance** (your AMD or NVIDIA GPU) instead of **Power saving** or
  **Let Windows decide**. This gives QEMU the discrete GPU and usually improves 3D performance.
- **Vulkan layers cause a black screen or flicker?** The profile sets
  `VK_LOADER_LAYERS_DISABLE=~implicit~`, which disables implicit overlay/capture layers.
- **First boot is slow.** A few minutes on the grey Apple screen is normal under TCG; the Setup
  Assistant can take longer.
- **Shut down from inside Mac OS X** (Apple menu → Shut Down). Closing the window is like pulling
  the power plug.
- **Your data** lives in `vm\` (disks, profiles, logs, snapshots). Nothing there is committed.
- **`.dmg` images** work for some compression formats only; convert to `.iso`/`.cdr` if the
  installer cannot read one.
- **PowerShell module warning / `Get-FileHash` missing:** this port computes firmware SHA1 values
  with .NET instead, so `doctor` also works when a PowerShell 7 module path is inherited by Windows
  PowerShell.

## Repository layout

```text
build-windows.ps1 / .cmd   one-command Windows build (MSYS2 + QEMU + GUI)
ppcosx.ps1 / ppcosx.cmd    Windows launcher (install, import, run, snapshots, doctor)
ppcosx                     original bash launcher for macOS/Linux
gui/PpcOsxGui.cs           WinForms front-end, compiled to ppcosx-gui.exe
windows/patches/           Windows build fixes applied to the qemu submodule
firmware/                  OpenBIOS, NDRV loader and the hardware-cursor driver
docs/                      Windows guide, usage, architecture and troubleshooting
tools/                     helper scripts (disk conversion, diagnostics)
qemu/                      QEMU fork (git submodule)
win-qemu/                  built QEMU + DLLs (release asset, not in git)
vm/                        your disks, profiles, logs and snapshots (not in git)
iso/                       your installer images and keys (not in git)
```

> **Note:** `docs\` and `README-Base.md` were carried over from the upstream repositories. They are
> kept for reference only and may describe the original macOS/Linux workflow or an older state of
> the Windows port. The bilingual `README.md` and `README.zh-CN.md` are the authoritative
> documentation for this repository.

## Windows changes in this port

The QEMU fork builds on Windows with `windows\patches\0001-windows-build-fixes.patch`:

| File | Change | Reason |
|---|---|---|
| `configs/meson/windows.txt` | drop the default `prefix = '/qemu'` | Python 3.13+ on Windows does not treat `/qemu` as an absolute path |
| `hw/display/ppc_mac_gpu.c` | `sched_yield()` → `g_thread_yield()` | MinGW has no `<sched.h>` |
| `hw/display/ppc_mac_gpu.c` | fix the x86 SSE2 byte-swap | The old routine kept only the green channel; the boot screen was solid green |
| `hw/display/ppc_mac_gpu.c` | disable the `/tmp` blit logger on Windows | Windows has no `/tmp` |
| `hw/display/ppc_mac_gpu.c` | create the software renderer only when no renderer exists | It used to replace the Vulkan renderer on non-macOS hosts, leaving a black screen |
| `python/scripts/mkvenv.py` | build the wheels URL with `Path.as_uri()` | `file://C:/...` is parsed as a host named `C:`; Windows needs `file:///C:/...` |
| `meson.build` | skip `symlink-install-tree.py` on Windows | Creating a symlink tree requires Developer Mode or admin rights |

The launcher is a native PowerShell port of the bash `ppcosx` (same commands, byte-identical
`apm-wrap` output), and `ppcosx-gui.exe` is compiled with the .NET Framework compiler that ships
with Windows. The launcher also computes firmware checksums with .NET SHA1 so it is not affected by
a polluted `PSModulePath`.

## Upstream projects and credits

- **[linuxkid473/ppc-osx-vgpu](https://github.com/linuxkid473/ppc-osx-vgpu)** — the original
  PowerPC Mac OS X + Radeon 9700 emulation project (macOS/Linux). The launcher, firmware,
  documentation and the Radeon model originate here.
- **[riotvstrodesign/PPC-OSX-vgpu_Windows-PORT](https://github.com/riotvstrodesign/PPC-OSX-vgpu_Windows-PORT)**
  — the Windows port this repository continues and fixes. The MSYS2 build script, WinForms GUI and
  the Windows patch series started there.
- **[G-Nug85/poweremu-qemu](https://github.com/G-Nug85/poweremu-qemu)** — the QEMU fork used as the
  `qemu` submodule (`fix/linux-radeon-display` branch).
- **[QEMU](https://www.qemu.org)** — the emulator everything is built on.
- **[Spartan0285/poweremu-qemu](https://github.com/Spartan0285/poweremu-qemu)** and
  **[PowerEmu](https://github.com/Spartan0285/PowerEmu)** — the Radeon 9200 emulation and hardware
  cursor driver this work extends to the Radeon 9700.
- **[OpenBIOS](https://github.com/openbios/openbios)** (via [UTM](https://github.com/utmapp/UTM)),
  **[QemuMacDrivers](https://github.com/ozbenh/QemuMacDrivers)**,
  **[classicvirtio](https://github.com/elliotnunn/classicvirtio)** and Mesa's R300 documentation.

## Legal

- **No Apple or ATI software or ROMs are included.** You provide Mac OS X and any Apple/ATI
  binaries yourself.
- The scripts and documentation in this repository are licensed under **GPL-2.0-or-later**
  (see [LICENSE](LICENSE)). The QEMU fork is GPL-2.0, like QEMU itself.
- The bundled [firmware](firmware/README.md) is free software (OpenBIOS, QemuMacDrivers and
  classicvirtio).
