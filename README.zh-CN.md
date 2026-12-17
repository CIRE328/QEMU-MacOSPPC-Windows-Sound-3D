# QEMU-MacOSPPC-Windows-Sound-3D

**[English](README.md) | [简体中文](README.zh-CN.md)**

在 **Windows 10/11 x64** 上运行 **PowerPC 版 Mac OS X Leopard / Tiger**，提供 3D 硬件加速的
**ATI Radeon 9700 PRO** 和可用的 **DirectSound** 声音。

本项目是 PowerPC Mac OS X 模拟项目
[`ppc-osx-vgpu`](https://github.com/linuxkid473/ppc-osx-vgpu) 的 Windows 移植版本，基于
[`PPC-OSX-vgpu_Windows-PORT`](https://github.com/riotvstrodesign/PPC-OSX-vgpu_Windows-PORT)。
它使用 QEMU 的 `qemu-system-ppc` 模拟 Power Mac G4（`mac99`），并为客户机提供一块真正的
**ATI Radeon 9700 PRO（R300）**：Mac OS X 使用 Apple 自带的 Radeon 驱动与这块模拟显卡通信，
显卡的 3D 引擎则通过 **Vulkan** 交给宿主 GPU 执行。因此 **Quartz Extreme、Core Image 和
OpenGL** 都能工作，声音由 DirectSound 提供。

## 截图

| | |
|---|---|
| ![关于本机：Mac OS X 10.5.8，1.42 GHz PowerPC G4，2 GB 内存](screenshots/1.png) | ![系统概述：Power Mac G4 硬件概览](screenshots/2.png) |
| ![系统概述：ATI Radeon 9700 Pro，128 MB 显存，Quartz Extreme 支持](screenshots/3.png) | ![系统概述：Apple Screamer 音频](screenshots/4.png) |

> **3D 渲染仍不完美。** Radeon 9700 模拟仍在开发中。不同应用和场景下可能出现颜色不正确、
> 文字变花或错位、多边形缺失或变形、闪烁等画面异常。“系统概述”中显示“Quartz Extreme：支持”
> “Core Image：软件”只代表驱动接口可用，并不代表画面与真机完全一致。如果某个应用渲染异常，
> 可先用 `--vga` 确认模拟器其他部分正常，并在反馈时附上截图。

## 功能状态

| 功能 | 状态 |
|---|---|
| Mac OS X 10.5 Leopard（10.5.8） | ✅ 安装、启动、Quartz Extreme、Core Image、OpenGL |
| Mac OS X 10.4 Tiger（10.4.11） | ✅ 安装、启动、Quartz Extreme、Core Image、OpenGL |
| 3D 加速 | ✅ Radeon 9700 PRO，通过宿主 GPU 的 Vulkan |
| 声音 | ✅ DirectSound（`-audio dsound`） |
| 显示 | ✅ SDL 窗口，可缩放，支持 1680×1050 及以上 |
| 输入 | ✅ USB tablet（绝对坐标鼠标）和键盘 |
| 网络 | ✅ `sungem` 网卡 + QEMU 用户模式 NAT |
| CD/DVD | ✅ 保留空的 IDE 光驱，可在启动后挂载镜像 |
| 安全模式 | ✅ `--vga`（普通帧缓冲，无 3D） |
| Jaguar 10.2 | ⚠️ Radeon 9000，Windows 上仅软件 3D |
| 多 CPU | ❌ 当前 `mac99` 配置不支持 |

已在 Windows 11、QEMU 10.0.2（NVIDIA、Intel 和虚拟显示适配器）、Leopard 10.5.x 与
Tiger 10.4.11 上测试。

## 为什么现在可以安装 Leopard

一些旧版本的 QEMU 无法可靠地安装 Leopard：通常会卡在启动画面，或者在安装过程中内核崩溃。现在的
`mac99` 机型和固件补齐了 Leopard 依赖的底层能力，关键包括：

1. **用 PMU 取代 CUDA。** Tiger 还能勉强使用旧的 CUDA 芯片，但 Leopard 需要 Power Mac G4 上
   较新的电源管理单元（PMU）。`-machine mac99,via=pmu` 模拟了 PMU 寄存器、ADB 键鼠桥接以及
   Leopard 启动时使用的电源管理中断。
2. **更完整的 OpenBIOS 设备树。** Leopard 的 BootX 对 Open Firmware 设备树的要求比 Tiger 严格
   得多：内存映射、PCI 拓扑、FCode、IDE/ATA 属性和 NVRAM 都必须正确。重写后的 OpenBIOS Mac
   设备树代码能正确声明这些内容，包括 `sungem` 和 USB。
3. **CPU、MMU 和 AltiVec 修复。** Leopard 及其图形栈大量使用 G4 的 AltiVec（VMX）指令，并依赖
   精确的 MMU/TLB 行为。QEMU 3.x 之后的大量 TCG 修复消除了浮点、向量和 TLB 相关的错误，这些
   错误在 Tiger 上可能只是偶发崩溃，在 Leopard 上却会直接导致内核崩溃。
4. **可用的安装与重启流程。** 旧版 QEMU 不持久化 NVRAM，也没有正确处理安装器最后的重启，容易
   出现 “Install Failed” 循环。当前的启动流程、PMU 模型、正确的 2 GB 内存上限以及可引导的
   OpenBIOS CD 路径让安装可以顺利完成。
5. **Radeon 9700 + Vulkan 分支。** 上游项目把 QEMU 的 Radeon 模拟从 9200 扩展到 9700（R300），
   并把它的命令流翻译为 Vulkan（macOS 上是 Metal）。因此 Leopard 可以获得 Quartz Extreme、
   Core Image 和 OpenGL，而不是软件光栅化。

## 环境要求

- Windows 10 或 11，64 位
- 支持 **Vulkan 1.1+** 的显卡驱动（NVIDIA、AMD 或 Intel，最近几年的驱动即可）
- 源码构建约需 10 GB 空闲磁盘，另外还要为 Mac OS X 磁盘留出空间
- [Git for Windows](https://git-scm.com/download/win)（仅克隆仓库时需要；预编译 QEMU 不需要
  MSYS2）
- 合法获得的 **Mac OS X Leopard 或 Tiger PowerPC 安装镜像**（`.iso`、`.cdr`、`.dmg` 或
  `.toast`），需自行准备
- 仓库放在**不含空格**的短路径下，例如 `C:\ppcosxkvm`

## Release 压缩包里有什么

Release 资产是二进制文件包，**不是完整应用**。它包含：

```text
qemu-ppc-windows-v1.0.1.zip
├─ win-qemu\
│  ├─ qemu-system-ppc.exe          QEMU 10.0.2，ppc-softmmu
│  ├─ qemu-system-ppcw.exe         同一二进制的控制台子系统版本
│  ├─ qemu-img.exe                 磁盘镜像工具（创建/转换/快照）
│  ├─ qemu-io.exe                  块设备 I/O 测试工具
│  ├─ qemu-nbd.exe                 Network Block Device 服务端
│  ├─ qemu-storage-daemon.exe      存储守护进程
│  ├─ qemu-edid.exe                EDID 生成工具
│  ├─ SDL2.dll                     显示后端
│  ├─ vulkan-1.dll                 Vulkan 加载器
│  ├─ libshaderc_shared.dll        GLSL → SPIR-V 编译器
│  ├─ libspirv-cross-c-shared.dll  着色器翻译
│  ├─ glib / pixman / slirp / zlib / png / jpeg / ... 等 DLL
│  ├─ share\                       OpenBIOS 和 QEMU 数据文件
│  ├─ include\  lib\               开发文件（运行时不需要）
│  └─ COPYING                      QEMU 的 GPL-2.0 许可证
└─ ppcosx-gui.exe                  Windows 图形界面
```

**压缩包中不包含：** `firmware\radeon\`（OpenBIOS 和 NDRV 驱动文件）、`ppcosx.ps1` /
`ppcosx.cmd`（启动器）、Mac OS X 安装镜像以及 VM 磁盘。这些内容在仓库和你的 `vm\` / `iso\`
目录中。因此压缩包必须解压**到仓库根目录**，不能单独运行。

**命令行和 GUI 都能用吗？** 可以，只要仓库和压缩包在同一个目录：

- **命令行：** `ppcosx.cmd` 调用 `ppcosx.ps1`，后者使用 `win-qemu\qemu-system-ppc.exe`、
  `win-qemu\share` 和 `firmware\radeon`。
- **GUI：** `ppcosx-gui.exe` 已包含在压缩包中。它只是一个前端，同样调用 `ppcosx.ps1`，把配置
  保存在 `vm\profiles.json`，并实时显示 QEMU 日志。它不是第二个模拟器；只要命令行可用，GUI
  使用的就是完全相同的配置和文件。

## 使用预编译 QEMU 快速开始

### 1. 克隆仓库

```powershell
git clone https://github.com/CIRE328/QEMU-MacOSPPC-Windows-Sound-3D.git C:\ppcosxkvm
cd C:\ppcosxkvm
```

### 2. 放入 Release 文件

从 [Releases](https://github.com/CIRE328/QEMU-MacOSPPC-Windows-Sound-3D/releases/latest) 下载
`qemu-ppc-windows-v1.0.1.zip`，解压到 `C:\ppcosxkvm`。最终应得到：

```text
C:\ppcosxkvm\win-qemu\qemu-system-ppc.exe
C:\ppcosxkvm\ppcosx-gui.exe
C:\ppcosxkvm\ppcosx.cmd
C:\ppcosxkvm\firmware\radeon\...
```

### 3. 检查环境

```powershell
.\ppcosx.cmd doctor
.\ppcosx-gui.exe
```

`doctor` 会检查 QEMU 版本、Radeon 设备、SDL、DirectSound、Vulkan 和固件校验和。GUI 中的
**Check setup** 按钮执行同样的检查。

### 4. 安装 Mac OS X Leopard

```powershell
.\ppcosx.cmd install D:\Images\MacOSX-Leopard.iso
```

进入安装器后打开 **Utilities → Disk Utility**，把 QEMU 磁盘抹成
**Mac OS Extended (Journaled)**，退出 Disk Utility 并继续安装。安装过程使用普通的
OpenBIOS/VGA 路径，安装器要求重启时会退出；之后用下面的 Radeon 配置启动已安装的系统。

### 5. 启动 Leopard

```powershell
.\ppcosx.cmd --disk .\vm\macosx.qcow2 --ram 2048 --vram 128 `
             --cpu-mhz 4000 --model PowerMac3,6 --res 1680x1050 `
             --display sdl --gpu vulkan
```

在虚拟机窗口中按 **Ctrl+Alt+G** 释放鼠标。如果磁盘文件名不同，请修改 `--disk`。

## 从源码构建 QEMU

如果不想使用预编译二进制，用下面的步骤代替第 2 步：

```powershell
git clone https://github.com/CIRE328/QEMU-MacOSPPC-Windows-Sound-3D.git C:\ppcosxkvm
cd C:\ppcosxkvm
git submodule update --init --depth 1 qemu

# 双击 build-windows.cmd，或执行：
powershell -ExecutionPolicy Bypass -File .\build-windows.ps1
```

脚本会编译 GUI、按需安装 MSYS2（UCRT64）、安装 GCC/glib/pixman/SDL2/libslirp/shaderc/
SPIRV-Cross/Vulkan、拉取 `qemu` 子模块、应用
`windows\patches\0001-windows-build-fixes.patch`、构建 `ppc-softmmu`，并把结果收集到
`win-qemu\`。首次构建约需 20–40 分钟，之后是增量构建。所有输出也会写入
`build-windows.log`。

- 只重新编译 GUI（几秒钟）：`build-windows.ps1 -GuiOnly`
- 其他选项：`-Clean`、`-Jobs N`、`-SkipMsys2Update`、`-Msys2Dir`、`-ResetMsys2`、`-NoGui`、
  `-NoPause`、`-DryRun`

## Leopard 推荐配置

下面是经过调校的 Leopard 配置。`cpu-mhz` 只改变 Mac OS X 报告的 CPU 主频，不会让模拟器变快。
`4000` 是调参时使用的值；`1420` 也可以工作，并且会报告更接近真实 Power Mac G4 的主频。

| QEMU 设置 | 值 | 原因 |
|---|---|---|
| 机型 | `mac99,via=pmu,cpu-mhz=4000` | Leopard 需要 PMU 模型；`cpu-mhz` 只是报告给客户机 |
| CPU | `7455` | PowerPC G4 7455，带 AltiVec |
| 加速器 | `tcg,tb-size=2048` | 为软件 CPU 提供 2 GB 翻译块缓存 |
| SMP | `1` 个 CPU | 当前 `mac99` 配置为单 CPU |
| 内存 | `2048` MB | 该机型的实际上限 |
| 显示 | `sdl` | 快速、可缩放的窗口 |
| 音频 | `dsound` | DirectSound 后端 |
| 磁盘缓存 | `cache=writeback,aio=threads` | 比默认缓存模式快很多 |
| 磁盘选项 | `discard=unmap,detect-zeroes=unmap` | 保持 qcow2 文件紧凑 |
| 磁盘 L2 缓存 | `l2-cache-size=64M,cache-clean-interval=0` | 减少安装时的元数据写入 |
| 显卡 | `ati-radeon-9700,vgamem_mb=128,renderer=vulkan` | Radeon 9700 PRO，128 MB 显存，Vulkan 3D |
| AGP | `uni-north-pci.agp-capable=on` | 客户机驱动需要支持 AGP 的桥 |
| 显卡驱动 | NDRV loader + `qemu_vga_hwc.ndrv` | 绑定 Apple Radeon 驱动并启用硬件光标 |
| USB | `usb-ehci` + `usb-tablet` | 绝对坐标鼠标 |
| 网络 | `sungem` + `user` netdev | 内置以太网，NAT 联网 |
| RTC | `base=localtime` | 让客户机时钟与 Windows 一致 |
| 分辨率 | `1680x1050x32` | 适合现代显示器的默认值 |
| CD/DVD | 空的 `ide-cd,id=cdrom0` | 便于启动后热挂载镜像 |

### 直接使用 QEMU 命令（日常配置）

如果不想经过启动器，可以把下面的内容保存为 `ppcosx.cmd` 旁边的 `.ps1`。它刻意去掉了 `-D` 和
`-trace` 诊断选项；启动器默认保留这两个选项，会产生额外的磁盘 I/O。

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

调试时把下面两个诊断选项加回去：

```powershell
  -D .\vm\gpu-trace.log `
  -trace ppc_mac_gpu_realize `
```

空的 `-device ide-cd,...,id=cdrom0` 是有意保留的：启动后可以不重启就挂载镜像。在 QEMU monitor
中执行 `change cdrom0 D:\Images\App.iso`；`eject cdrom0` 可以弹出。

### 启动器等价命令

```powershell
$env:PPCOSX_TB_SIZE = "2048"   # 更大的 TCG 翻译缓存

.\ppcosx.cmd --disk .\vm\leopard.qcow2 `
             --ram 2048 --vram 128 --cpu-mhz 4000 `
             --model PowerMac3,6 --res 1680x1050 `
             --display sdl --gpu vulkan
```

启动器始终会写入 `vm\gpu-trace.log` 并开启轻量的 `ppc_mac_gpu_realize` trace。如果希望完全
不记录 trace，请使用上面的直接命令。GUI 的 **Hardware** 和 **Network & advanced** 标签页提供
同样的设置。

常用选项：

| 命令 | 用途 |
|---|---|
| `.\ppcosx.cmd` | 使用默认配置启动（面向 Tiger，1024×768） |
| `.\ppcosx.cmd --vga` | 安全模式：普通帧缓冲，无 3D |
| `.\ppcosx.cmd --attach-dvd D:\Images\App.iso` | 启动时插入 CD/DVD |
| `.\ppcosx.cmd --snapshot` | 退出时丢弃所有磁盘写入 |
| `.\ppcosx.cmd --no-audio` | 排查声音问题时关闭声音 |
| `.\ppcosx.cmd --ssh-port 2222` | 把 `127.0.0.1:2222` 转发到客户机 22 端口 |
| `.\ppcosx.cmd --monitor` | 在 `127.0.0.1:4444`（HMP）和 `:4445`（QMP）开启 QEMU monitor |
| `.\ppcosx.cmd doctor` | 检查构建、固件和 Vulkan 渲染器 |
| `.\ppcosx.cmd --dry-run` | 只打印生成的 QEMU 命令行 |

## 注意事项与故障排查

- **鼠标被锁住？** 在虚拟机窗口中按 **Ctrl+Alt+G**。
- **3D 真的生效了吗？** 在 Mac OS X 中打开 Apple 菜单 → 关于本机 → 更多信息 → 图形/显示器，
  应显示 **ATI Radeon 9700 Pro**，并且 Quartz Extreme 和 Core Image 为 *Supported*。
- **黑屏 / 卡在 Apple logo？** 先试 `--vga`。如果能启动，问题在 Vulkan 渲染器或 GPU 选择。
  运行 `ppcosx.cmd doctor`；如果仍失败，更新显卡驱动并确认
  `C:\Windows\System32\vulkan-1.dll` 存在。
- **双显卡笔记本？** 使用 `--vk-device 0` 或 `--vk-device 1`。
  `ppcosx-gui.exe --list-gpus` 会按名称列出 Vulkan 设备；避免选择 “Microsoft Direct3D12” 之类
  的兼容层条目。
- **设备搭载 AMD 或 NVIDIA 独立显卡？** 以 Windows 11 宿主机为例，打开
  **设置 → 系统 → 屏幕 → 显示卡**，在下方“应用程序的自定义设置”中点击 **添加桌面应用**，
  分别添加预编译或自行编译的 `win-qemu\qemu-system-ppc.exe` 和
  `win-qemu\qemu-system-ppcw.exe`。添加成功后，在列表中找到两个名称为
  **QEMU machine emulators and tools** 的条目，逐个点击并在 **GPU 首选项** 中选择
  **高性能**（你的 AMD 或 NVIDIA 独立显卡），而不是“节能”或“让 Windows 决定”，以获得更好的
  3D 显示性能。
- **Vulkan 图层导致黑屏或闪烁？** 配置中设置了 `VK_LOADER_LAYERS_DISABLE=~implicit~`，会禁用
  隐式的覆盖/录屏图层。
- **首次启动很慢。** TCG 下在灰色 Apple 画面停留几分钟是正常的，设置助理可能更久。
- **关机请从 Mac OS X 内部执行**（Apple 菜单 → 关机）。直接关闭窗口相当于拔电源。
- **你的数据**保存在 `vm\`（磁盘、配置、日志、快照），不会提交到仓库。
- **`.dmg` 镜像**只支持部分压缩格式；安装器读不了时请转换为 `.iso`/`.cdr`。
- **PowerShell 模块警告 / 找不到 `Get-FileHash`：** 本项目改用 .NET 计算固件 SHA1，因此当
  Windows PowerShell 继承了 PowerShell 7 的模块路径时，`doctor` 仍能正常工作。

## 仓库结构

```text
build-windows.ps1 / .cmd   Windows 一键构建（MSYS2 + QEMU + GUI）
ppcosx.ps1 / ppcosx.cmd    Windows 启动器（安装、导入、运行、快照、doctor）
ppcosx                     macOS/Linux 的原始 bash 启动器
gui/PpcOsxGui.cs           WinForms 前端，编译为 ppcosx-gui.exe
windows/patches/           应用到 qemu 子模块的 Windows 构建修复
firmware/                  OpenBIOS、NDRV loader 和硬件光标驱动
docs/                      Windows 指南、用法、架构和故障排查
tools/                     辅助脚本（磁盘转换、诊断）
qemu/                      QEMU 分支（git 子模块）
win-qemu/                  构建好的 QEMU + DLL（Release 资产，不进入 git）
vm/                        你的磁盘、配置、日志和快照（不进入 git）
iso/                       你的安装镜像和密钥（不进入 git）
```

> **说明：** `docs\` 文件夹中的文档以及主目录下的 `README-Base.md` 均来自上游仓库，仅作参考。
> 它们可能描述原始的 macOS/Linux 流程或 Windows 移植的旧状态；本仓库的权威文档是中英双语的
> `README.md` 和 `README.zh-CN.md`。

## 本移植版的 Windows 改动

QEMU 分支通过 `windows\patches\0001-windows-build-fixes.patch` 在 Windows 上构建：

| 文件 | 改动 | 原因 |
|---|---|---|
| `configs/meson/windows.txt` | 去掉默认的 `prefix = '/qemu'` | Windows 上的 Python 3.13+ 不把 `/qemu` 当作绝对路径 |
| `hw/display/ppc_mac_gpu.c` | `sched_yield()` → `g_thread_yield()` | MinGW 没有 `<sched.h>` |
| `hw/display/ppc_mac_gpu.c` | 修复 x86 SSE2 字节交换 | 旧实现只保留了绿色通道，启动画面会整屏变绿 |
| `hw/display/ppc_mac_gpu.c` | 在 Windows 上禁用 `/tmp` blit 日志 | Windows 没有 `/tmp` |
| `hw/display/ppc_mac_gpu.c` | 只在没有其他渲染器时创建软件渲染器 | 旧逻辑会在非 macOS 主机上把 Vulkan 渲染器替换掉，导致黑屏 |
| `python/scripts/mkvenv.py` | 用 `Path.as_uri()` 构造 wheels URL | `file://C:/...` 会被解析为名为 `C:` 的主机；Windows 需要 `file:///C:/...` |
| `meson.build` | Windows 上跳过 `symlink-install-tree.py` | 创建符号链接树需要开发者模式或管理员权限 |

启动器是 bash `ppcosx` 的原生 PowerShell 移植（命令相同，`apm-wrap` 输出逐字节一致），
`ppcosx-gui.exe` 使用 Windows 自带的 .NET Framework 编译器构建。启动器还改用 .NET SHA1 计算
固件校验和，因此不会受到被污染的 `PSModulePath` 影响。

## 上游项目与致谢

- **[linuxkid473/ppc-osx-vgpu](https://github.com/linuxkid473/ppc-osx-vgpu)** — 原始的 PowerPC
  Mac OS X + Radeon 9700 模拟项目（macOS/Linux）。启动器、固件、文档和 Radeon 模型均源自这里。
- **[riotvstrodesign/PPC-OSX-vgpu_Windows-PORT](https://github.com/riotvstrodesign/PPC-OSX-vgpu_Windows-PORT)**
  — 本仓库继续并修复的 Windows 移植版本。MSYS2 构建脚本、WinForms GUI 和 Windows 补丁系列
  始于此项目。
- **[G-Nug85/poweremu-qemu](https://github.com/G-Nug85/poweremu-qemu)** — 作为 `qemu` 子模块
  使用的 QEMU 分支（`fix/linux-radeon-display` 分支）。
- **[QEMU](https://www.qemu.org)** — 一切所依赖的模拟器。
- **[Spartan0285/poweremu-qemu](https://github.com/Spartan0285/poweremu-qemu)** 和
  **[PowerEmu](https://github.com/Spartan0285/PowerEmu)** — Radeon 9200 模拟和硬件光标驱动，
  本项目将其扩展到 Radeon 9700。
- **[OpenBIOS](https://github.com/openbios/openbios)**（经 [UTM](https://github.com/utmapp/UTM)）、
  **[QemuMacDrivers](https://github.com/ozbenh/QemuMacDrivers)**、
  **[classicvirtio](https://github.com/elliotnunn/classicvirtio)** 以及 Mesa 的 R300 文档。

## 法律声明

- **本项目不包含任何 Apple 或 ATI 软件及 ROM。** Mac OS X 和相关 Apple/ATI 二进制文件需自行
  提供。
- 本仓库中的脚本和文档使用 **GPL-2.0-or-later**（见 [LICENSE](LICENSE)）。QEMU 分支与 QEMU
  本身一样使用 GPL-2.0。
- 随附的 [firmware](firmware/README.md) 是自由软件（OpenBIOS、QemuMacDrivers 和
  classicvirtio）。
