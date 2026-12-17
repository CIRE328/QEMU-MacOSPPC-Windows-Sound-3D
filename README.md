# QEMU-MacOSPPC-Windows-Sound-3D

**Run PowerPC Mac OS X (Leopard / Tiger) on Windows 10/11 x64 — with a real 3D-accelerated Radeon and working sound.**

This repository is a Windows-focused port of the PowerPC Mac OS X emulation work in
[`ppc-osx-vgpu`](https://github.com/linuxkid473/ppc-osx-vgpu), based on the
[`PPC-OSX-vgpu_Windows-PORT`](https://github.com/riotvstrodesign/PPC-OSX-vgpu_Windows-PORT).
It emulates a Power Mac G4 (`mac99`) with QEMU's `qemu-system-ppc`, and gives the guest a real
**ATI Radeon 9700 PRO (R300)** whose 3D engine is translated to the host GPU through **Vulkan**.
Mac OS X uses Apple's stock Radeon driver, so **Quartz Extreme, Core Image and OpenGL** work,
while **DirectSound** provides audio.

![Mac OS X desktop running on the emulated Radeon 9700](docs/images/desktop.png)

## What works

| Feature | Status |
|---|---|
| Mac OS X 10.5 Leopard (10.5.x) | ✅ Boot, install, Quartz Extreme, Core Image, OpenGL |
| Mac OS X 10.4 Tiger (10.4.11) | ✅ Boot, install, Quartz Extreme, Core Image, OpenGL |
| 3D acceleration | ✅ Radeon 9700 PRO through Vulkan on the host GPU |
| Sound | ✅ DirectSound (`-audio dsound`) |
| Display | ✅ SDL window, scalable, up to 1680×1050 and beyond |
| Input | ✅ USB tablet (absolute mouse), keyboard |
| Networking | ✅ `sungem` + QEMU user networking |
| Safe mode | ✅ `--vga` (plain framebuffer, no 3D) |
| Jaguar 10.2 | ⚠️ Radeon 9000, software 3D only on Windows |
| Multiple CPUs | ❌ Not supported by this QEMU machine model |

Tested with the configuration in [Recommended configuration for Leopard](#recommended-configuration-for-leopard).

## Requirements

- Windows 10 or 11, 64-bit
- A GPU driver with **Vulkan 1.1+** (NVIDIA, AMD or Intel; a driver from the last several years is enough)
- About 10 GB free disk space for the build, plus space for your Mac OS X disk
- [Git for Windows](https://git-scm.com/download/win)
- A legally obtained **Mac OS X Leopard or Tiger PowerPC install image** (`.iso`, `.cdr`, `.dmg` or `.toast`) — you provide this yourself
- The repository in a short path **without spaces**, e.g. `C:\ppcosxkvm`

## Get QEMU

### Option A — prebuilt (fastest)

Download the latest release asset and extract it into the repository root, so that
`win-qemu\qemu-system-ppc.exe` sits next to `ppcosx.cmd`:

```text
https://github.com/CIRE328/QEMU-MacOSPPC-Windows-Sound-3D/releases/latest
```

The `win-qemu` folder is self-contained: it contains `qemu-system-ppc.exe`, `qemu-img.exe` and every
DLL they need (SDL2, Vulkan loader, shaderc, SPIRV-Cross, glib, ...).

### Option B — build from source

```powershell
git clone https://github.com/CIRE328/QEMU-MacOSPPC-Windows-Sound-3D.git C:\ppcosxkvm
cd C:\ppcosxkvm
git submodule update --init --depth 1 qemu

# Double-click build-windows.cmd, or:
powershell -ExecutionPolicy Bypass -File .\build-windows.ps1
```

The build script:

1. compiles `ppcosx-gui.exe` (the WinForms front-end),
2. installs MSYS2 (UCRT64) to `C:\msys64` if needed and refreshes it,
3. installs GCC, glib, pixman, SDL2, libslirp, shaderc, SPIRV-Cross and the Vulkan headers/loader,
4. fetches the `qemu` submodule and applies `windows\patches\0001-windows-build-fixes.patch`,
5. builds QEMU for `ppc-softmmu` and installs the result into `win-qemu\`.

The first build takes roughly 20–40 minutes; re-running is incremental. Everything it prints is also
written to `build-windows.log`. Options: `-Clean`, `-Jobs N`, `-SkipMsys2Update`, `-Msys2Dir`,
`-ResetMsys2`, `-GuiOnly`, `-NoGui`, `-NoPause`, `-DryRun`.

## Install Mac OS X Leopard

```powershell
.\ppcosx.cmd install D:\Images\MacOSX-Leopard.iso
```

In the installer, open **Utilities → Disk Utility**, erase the QEMU disk as
**Mac OS Extended (Journaled)**, quit Disk Utility and continue the installation.
When it finishes, boot the VM:

```powershell
.\ppcosx.cmd --disk .\vm\macosx.qcow2 --ram 2048 --vram 128 `
             --cpu-mhz 1420 --model PowerMac3,6 --res 1680x1050 --display sdl
```

You can also use the GUI (`ppcosx-gui.exe` or `.\ppcosx.cmd gui`) for the same settings, disk
snapshots and a live QEMU log. Release the mouse with **Ctrl+Alt+G**.

## Recommended configuration for Leopard

These values are the validated Leopard profile used by this port. They are the settings to start
from when you run QEMU directly; the launcher equivalent is below.

| QEMU setting | Value | Why |
|---|---|---|
| Machine | `mac99,via=pmu,cpu-mhz=1420` | Power Mac G4 with PMU; 1420 MHz is what Leopard sees |
| CPU | `7455` | PowerPC G4 7455 with AltiVec (used by QuickTime/Core Image) |
| Accelerator | `tcg,tb-size=2048` | Software CPU emulation with a large translation cache |
| SMP | `1` CPU | The `mac99` machine is single-CPU here |
| RAM | `2048` MB | Maximum practical for this machine; Leopard runs comfortably |
| Display | `sdl` | Fast, resizable window |
| Audio | `dsound` | DirectSound backend — sound works |
| Disk | qcow2, `cache=writeback,aio=threads` | Noticeably faster than the default cache mode |
| Disk extras | `discard=unmap,detect-zeroes=unmap` | Keeps the qcow2 file compact |
| Disk cache | `l2-cache-size=64M,cache-clean-interval=0` | Less metadata I/O during heavy installs |
| GPU | `ati-radeon-9700,vgamem_mb=128,renderer=vulkan` | Radeon 9700 PRO with 128 MB VRAM, 3D through Vulkan |
| AGP | `uni-north-pci.agp-capable=on` | The guest driver expects an AGP-capable bridge |
| GPU driver | NDRV loader + `qemu_vga_hwc.ndrv` | Hardware cursor and Radeon driver binding |
| USB | `usb-ehci` + `usb-tablet` | Absolute mouse position (no pointer grab needed) |
| Network | `sungem` + `user` netdev | Built-in Ethernet, NAT networking |
| RTC | `base=localtime` | Keeps the guest clock aligned with Windows |
| Resolution | `1680x1050x32` | Good default for modern monitors; change as needed |

### Direct QEMU command

`run.ps1` is intentionally **not** part of this repository (it contains machine-specific paths and
logging), so the exact validated command is reproduced here. Put the repository in a short path and
run this from its root:

```powershell
$env:QEMU_PPC_NDRV = (Join-Path $PWD "firmware\radeon\qemu_vga_hwc.ndrv")
$env:VK_LOADER_LAYERS_DISABLE = "~implicit~"

$bootCmd = '" /" find-device " PowerMac3,6" encode-string " MacRISC" encode-string encode+ " MacRISC2" encode-string encode+ " Power Macintosh" encode-string encode+ " compatible" property device-end " /pci@f2000000/QEMU,VGA@e" [''] find-device catch 0= if h# 8000000 encode-int " VRAM,totalsize" property " ATY,R300" encode-string " model" property " 113-A06500-124" encode-string " ATY,Rom#" property " 109-A06501-00" encode-string " ATY,Card#" property " 1.88" encode-string " ATY,Fcode" property device-end then init-program go'

.\win-qemu\qemu-system-ppc.exe `
  -L .\firmware\radeon `
  -L .\win-qemu\share `
  -nodefaults `
  -vga none `
  -machine mac99,via=pmu,cpu-mhz=1420 `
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

For normal use you can delete `-D .\vm\gpu-trace.log` and `-trace ppc_mac_gpu_realize`; they are
diagnostic options from the development profile and only add logging overhead.

If your disk has another name, change `file.filename=.\vm\leopard.qcow2` (for example to
`.\vm\macosx.qcow2` when you installed through `ppcosx.cmd`).

### Launcher equivalent

`ppcosx.ps1` produces the same setup through friendlier options:

```powershell
$env:PPCOSX_TB_SIZE = "2048"   # optional: larger TCG translation cache

.\ppcosx.cmd --disk .\vm\macosx.qcow2 `
             --ram 2048 --vram 128 --cpu-mhz 1420 `
             --model PowerMac3,6 --res 1680x1050 `
             --display sdl --gpu vulkan
```

Useful variants:

| Command | Purpose |
|---|---|
| `.\ppcosx.cmd` | Boot with the defaults (Tiger-oriented, 1024×768) |
| `.\ppcosx.cmd --vga` | Safe mode: plain framebuffer, no 3D |
| `.\ppcosx.cmd --attach-dvd D:\Images\App.iso` | Boot with a CD/DVD inserted |
| `.\ppcosx.cmd --snapshot` | Throw away all disk writes on exit |
| `.\ppcosx.cmd --no-audio` | Disable sound when diagnosing audio problems |
| `.\ppcosx.cmd --ssh-port 2222` | Forward `127.0.0.1:2222` to guest port 22 |
| `.\ppcosx.cmd doctor` | Check the build, firmware and Vulkan renderer |
| `.\ppcosx.cmd --dry-run` | Print the generated QEMU command line |

## Notes

- **Mouse stuck?** Press **Ctrl+Alt+G** inside the VM window.
- **Is 3D really on?** In Mac OS X open  Apple menu → About This Mac → More Info →
  Graphics/Displays. It should report **ATI Radeon 9700 Pro**, with Quartz Extreme and
  Core Image *Supported*.
- **Black screen or boot hangs on the Apple logo?** Try `--vga` first. If that boots, the problem is
  the Vulkan renderer or the GPU selection; see `docs/WINDOWS.md`.
- **Two GPUs (laptops)?** Use `--vk-device 0` or `--vk-device 1`; `ppcosx-gui.exe --list-gpus`
  prints the Vulkan devices by name. Avoid the "Microsoft Direct3D12" compatibility entries.
- **Shut down from inside Mac OS X** (Apple menu → Shut Down). Closing the window is like pulling
  the power plug.
- **Your data** lives in `vm\` (disks, logs, snapshots) and is never committed.
- **`.dmg` images** work for some compression formats only; convert to `.iso`/`.cdr` if the
  installer cannot read one.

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
vm/                        your disks, logs and snapshots (not in git)
iso/                       your installer images and keys (not in git)
```

## Windows changes in this port

The QEMU fork builds on Windows with `windows\patches\0001-windows-build-fixes.patch`:

| File | Change | Reason |
|---|---|---|
| `configs/meson/windows.txt` | drop the default `prefix = '/qemu'` | Python 3.13+ on Windows does not treat `/qemu` as absolute |
| `hw/display/ppc_mac_gpu.c` | `sched_yield()` → `g_thread_yield()` | MinGW has no `<sched.h>` |
| `hw/display/ppc_mac_gpu.c` | fix the x86 SSE2 byte-swap | The old routine kept only the green channel; the boot screen was solid green |
| `hw/display/ppc_mac_gpu.c` | disable the `/tmp` blit logger on Windows | Windows has no `/tmp` |
| `hw/display/ppc_mac_gpu.c` | create the software renderer only when no renderer exists | It used to replace the Vulkan renderer on non-macOS hosts, leaving a black screen |
| `python/scripts/mkvenv.py` | build the wheels URL with `Path.as_uri()` | `file://C:/...` is parsed as a host named `C:`; Windows needs `file:///C:/...` |
| `meson.build` | skip `symlink-install-tree.py` on Windows | Creating a symlink tree requires Developer Mode or admin rights |

The launcher is a native PowerShell port of the bash `ppcosx` (same commands, byte-identical
`apm-wrap` output), and `ppcosx-gui.exe` is compiled with the .NET Framework compiler that ships
with Windows. See [`docs/WINDOWS.md`](docs/WINDOWS.md) for the long version and troubleshooting.

## Upstream projects and credits

This project would not exist without the upstream work it builds on:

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
- The scripts and documentation in this repository are licensed under
  **GPL-2.0-or-later** (see [LICENSE](LICENSE)). The QEMU fork is GPL-2.0, like QEMU itself.
- The bundled [firmware](firmware/README.md) is free software (OpenBIOS, QemuMacDrivers and
  classicvirtio).

---

## 中文简介

本项目是 [ppc-osx-vgpu](https://github.com/linuxkid473/ppc-osx-vgpu) 以及
[PPC-OSX-vgpu_Windows-PORT](https://github.com/riotvstrodesign/PPC-OSX-vgpu_Windows-PORT) 的
Windows 移植与修复版本。基于 QEMU 的 `qemu-system-ppc` 模拟 Power Mac G4，通过 Vulkan 将
ATI Radeon 9700 PRO 的 3D 引擎交给宿主 GPU，因此在 Windows 上也能获得 Quartz Extreme、
Core Image 和 OpenGL 加速，同时使用 DirectSound 提供声音。

快速开始：

1. 从 [Releases](https://github.com/CIRE328/QEMU-MacOSPPC-Windows-Sound-3D/releases/latest)
   下载 `win-qemu` 压缩包，解压到仓库根目录。
2. 运行 `.\ppcosx.cmd install D:\Images\MacOSX-Leopard.iso` 安装 Leopard。
3. 启动时使用上文“Leopard 推荐配置”中的参数（2 GB 内存、Radeon 9700、Vulkan、DirectSound、
   1680×1050）。
4. 鼠标被锁定时按 **Ctrl+Alt+G** 释放；3D 是否生效可在“关于本机 → 更多信息 → 图形/显示器”
   中确认。

系统镜像、VM 磁盘、日志和密钥文件均不会提交到仓库，请自行准备。
