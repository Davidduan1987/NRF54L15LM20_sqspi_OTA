# nRF54L15/LM20B SQSPI OTA DFU 示例

这是一个基于 nRF Connect SDK 的 Bluetooth MCUmgr OTA DFU 示例工程，支持使用 nRF54L 系列的 SQSPI 外部 flash 作为 MCUboot secondary slot。

## 已测试环境

- nRF Connect SDK: v3.3.0
- Zephyr: NCS v3.3.0 随附版本
- Toolchain: nRF Connect SDK v3.3.0 对应 toolchain

其他 NCS 版本未验证。

## 当前支持的 DK

- nRF54L15 DK
- nRF54LM20B DK

目前只验证并支持以上两个 DK。

## 关键配置

`CONFIG_FLASH_MSPI_NOR_LAYOUT_PAGE_SIZE=4096` 是本工程使用 SQSPI 外部 flash OTA 的关键配置，必须同时在应用和 MCUboot 侧保持一致：

- 应用侧：`prj.conf`
- MCUboot 侧：
  - `sysbuild/mcuboot/boards/nrf54l15dk_nrf54l15_cpuapp.conf`
  - `sysbuild/mcuboot/boards/nrf54lm20dk_nrf54lm20b_cpuapp.conf`

如果没有打开这个宏，MSPI NOR flash layout 会使用默认的 64 KB page layout，和 MX25R64 实际用于 DFU 写入/擦除的 4 KB sector 粒度不匹配。测试中遇到的两个问题都和这个配置缺失或不一致有关：

- MCUboot 启动阶段进入 `abort()`，随后出现 Zephyr fatal error。
- OTA 上传过程中出现 `Irrecoverable error: flash write failed: 12`，有时伴随 `Ignoring data for unknown channel ID 0x003a`。

因此，这个宏不是优化项，而是当前 SQSPI 外部 flash DFU 能稳定工作的必要条件。

## 构建

在 NCS v3.3.0 环境中构建。

### nRF54L15 DK

```powershell
nrfutil toolchain-manager launch --ncs-version v3.3.0 -- west build --build-dir build_nrf54l15 . --pristine --board nrf54l15dk/nrf54l15/cpuapp
```

### nRF54LM20B DK

```powershell
nrfutil toolchain-manager launch --ncs-version v3.3.0 -- west build --build-dir build_nrf54lm20b . --pristine --board nrf54lm20dk/nrf54lm20b/cpuapp
```

## 烧录

```powershell
nrfutil toolchain-manager launch --ncs-version v3.3.0 -- west flash -d build_nrf54l15
```

或：

```powershell
nrfutil toolchain-manager launch --ncs-version v3.3.0 -- west flash -d build_nrf54lm20b
```

## OTA 包

构建完成后使用对应 build 目录下生成的 `dfu_application.zip` 作为 Bluetooth MCUmgr OTA 升级包。

## 外部 flash 配置位置

- nRF54L15 DK:
  - `boards/nrf54l15dk_nrf54l15_cpuapp.overlay`
  - `sysbuild/mcuboot/boards/nrf54l15dk_nrf54l15_cpuapp.overlay`
- nRF54LM20B DK:
  - `boards/nrf54lm20dk_nrf54lm20b_cpuapp.overlay`
  - `sysbuild/mcuboot/boards/nrf54lm20dk_nrf54lm20b_cpuapp.overlay`

这些 overlay 会配置 SQSPI soft peripheral、MX25R64 外部 flash，并通过 `nordic,pm-ext-flash` 把 MCUboot secondary slot 放到外部 flash。
