# Adreno 730 for Windows ARM64

Redmi K60 · mondrian · Snapdragon 8+ Gen 1 (SM8475) · Adreno 730v3

Experimental driver development for BYDJ WinPE ARM64. Hardware acceleration
has not been demonstrated. The active phone firmware enumerates the GPU as
`ACPI\K60G0730`. Its resource set is incomplete. Do not use this code as a
production display driver.

## 驱动源码

- [KMDF 驱动及 ARM64 单文件安装器](drivers/k60-a730/install/)
- [GPU 固件解析、时钟、供电表、GMU、SMMU 和首次命令提交](drivers/k60-a730/kmd/)
- [内核与固件模拟测试](drivers/k60-a730/tests/)
- [图形组件、构建环境与依赖](drivers/k60-a730/README.md)
- [首次提交实验说明](drivers/k60-a730/FIRST-SUBMIT.md)
- [PE 安装器说明](drivers/k60-a730/PE-SETUP.md)

本仓库独立保存驱动源码，初版来自
[uefi-mondrian-winpe 的 8d949fe](https://github.com/lty2ytl31/uefi-mondrian-winpe/tree/8d949fed7980b5a6e92d66b2c1cd2a247206dffe/drivers/k60-a730)。
保留原目录布局。三个 ACPI 表供资源测试使用。完整 UEFI 构建、目标启动镜像检查及
历史固件归档脚本仍需要固件仓库。测试使用模拟外设，不能证明真机上电或图形渲染。

## Build scope

Start with [the build instructions](drivers/k60-a730/README.md). Place private
inputs and generated files outside the source tree or under `out/`. Supply your
own matching firmware, Windows kits and PE media. No device dumps, proprietary
microcode, signing keys, binaries or boot images are distributed here.

## Licensing

See the SPDX identifiers on individual files. The kernel command engine includes
GPL-2.0-only code. Other files carry MIT or BSD-2-Clause-Patent identifiers.
[License texts](LICENSES/) are included for reference. Dependencies keep their
own licenses. See the [source references](drivers/k60-a730/FIRST-SUBMIT.md#依据与许可).
