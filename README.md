# Adreno 730 for Windows ARM64

[GNU GPL v2 only](LICENSE) · `GPL-2.0-only`

Redmi K60 · mondrian · Snapdragon 8+ Gen 1 (SM8475) · Adreno 730v3

Experimental driver development for BYDJ WinPE ARM64. Hardware acceleration
has not been demonstrated. The active phone firmware enumerates the GPU as
`ACPI\K60G0730`. Its resource set is incomplete. Do not use this code as a
production display driver.

## 当前进展

**2026-12-14，0.4.0.1**　[修复驱动加载并加入触控画布](drivers/k60-a730/SCREEN.md)。
BYDJ PE 在加载旧 KMDF 包时报告代码 39。新版清除了终端服务器标志。
测试程序核对二维回读和栅栏，缺少前置条件时显示具体原因。窗口使用 GDI 呈现。

**2026-12-14，0.4.0.0**　[按请求分配缓冲区和页表、Turnip R2D 提交与回读](drivers/k60-a730/BO-IB.md)。
ARM64 DLL 与签名 SYS 已通过电脑端联测。专用接口支持清屏与实色矩形，
二值等待使用内核事件。实机还需要板级服务、完整固件资源和应用级 Vulkan 提交。

**2026-12-14，0.3.0.0**　[上电、离屏首帧和 Vulkan 后端](drivers/k60-a730/RENDER.md)
已在电脑上验证。ARM64 驱动在模拟外设上完成上电、初始化、首帧提交和图像校验。
24×24 图像的 576 个像素与 lavapipe 软件渲染相同。Windows Turnip 的二值同步接口
已与内核静态库联测。Linux Turnip 编译了 730v3 着色器，并录制了 32 次绘制。
尚未启动手机验证。实机缺少完整固件资源与 Windows 板级服务，
仍需实现通用 WDDM 提交、调度和恢复，才能为应用提供硬件加速。

**2026-12-14**　[D7VK 2.5 的独立构建与使用](drivers/k60-a730/D7VK.md)
已支持生成 x86 和 ARM64 版 `ddraw.dll` 与对应的 Vulkan 加载器。
Direct3D 3、5、6、7 即时模式使用 D7VK，8–11 沿用 DXVK。
各架构分别核对了 346 项导入和 58 次纹理及采样器状态调用。
测试在电脑上模拟，K60 尚缺能用于渲染的 Vulkan 驱动。

| 电脑端测试 | 通过场景 |
| --- | ---: |
| ARM64 内核初始化库 | 50 |
| KMDF 即插即用与只读状态 | 14 |
| 测试签名 SYS 的供电、提交、回读和恢复 | 74 |
| ARM64 单文件安装器 | 30 |

按[独立构建步骤](drivers/k60-a730/PE-SETUP.md#构建和复查)准备自有的 PE 和微码。
在 Linux x86-64 运行以下命令即可构建并检查安装器，整个过程不连接手机。

```bash
bash drivers/k60-a730/install/verify.sh "$PWD/out/winpe-performance/k60-a730/render" "$PWD/out/bydj-pe-v4.0.3/media"
```

## 驱动源码

- [Vulkan 图形管线、ARM64 联测与着色器验证](drivers/k60-a730/RENDER.md#离线复查)
- [上电时序、板级服务接口和恢复条件](drivers/k60-a730/POWER.md)
- [KMDF 驱动及 ARM64 单文件安装器](drivers/k60-a730/install/)
- [GPU 固件解析、时钟、供电表、GMU、SMMU 和首次命令提交](drivers/k60-a730/kmd/)
- [内核与固件模拟测试](drivers/k60-a730/tests/)
- [图形组件、构建环境与依赖](drivers/k60-a730/README.md)
- [D7VK 兼容库、应用架构选择和离线验证](drivers/k60-a730/D7VK.md)
- [首次提交实验说明](drivers/k60-a730/FIRST-SUBMIT.md)
- [PE 安装器说明](drivers/k60-a730/PE-SETUP.md)

本仓库独立保存驱动源码，初版来自
[uefi-mondrian-winpe 的 8d949fe](https://github.com/lty2ytl31/uefi-mondrian-winpe/tree/8d949fed7980b5a6e92d66b2c1cd2a247206dffe/drivers/k60-a730)。
保留原目录布局。三个 ACPI 表供资源测试使用。完整 UEFI 构建、目标启动镜像检查及
历史固件归档脚本仍需要固件仓库。测试使用模拟外设，不能证明真机上电或图形渲染。

## Build scope

Start with the [standalone driver build](drivers/k60-a730/PE-SETUP.md#构建和复查)
or the [graphics stack](drivers/k60-a730/README.md). Place private
inputs and generated files outside the source tree or under `out/`. Supply your
own matching firmware, Windows kits and PE media. No device dumps, proprietary
microcode, signing keys, binaries or boot images are distributed here.

## Licensing

The K60 driver, installer, supporting scripts and tests are licensed under
the [GNU General Public License version 2 only](LICENSE).
ACPI firmware templates retain their BSD-2-Clause-Patent headers.
External components retain their own terms, including ArmSmmu4K (MIT),
the SM8475 clock and ZAP sources (BSD-2-Clause-Patent) and the CP register
profile (GPL-2.0-only). See [license texts](LICENSES/) and
[source references](drivers/k60-a730/FIRST-SUBMIT.md#依据与许可).
The optional D7VK package includes upstream notices for D7VK (zlib/libpng),
its dependencies and the Khronos Vulkan loader in `d7vk/NOTICE.txt`.
