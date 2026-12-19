# fmwrt-r1c-build

通过 GitHub Actions 为 **小米路由器 R1C / MiWiFi Mini**（Xiaomi MiWiFi Mini，MT7620A + MT7612EN，128MB 内存 / 16MB 闪存，`ramips/mt7620`）从 **FanchmWrt** 源码自动编译固件。

- 上游源码：`https://github.com/fanchmwrt/fanchmwrt` 分支 `fanchmwrt-25.12.6`
- 工作流：`.github/workflows/build-r1c.yml`
- 设备配置：`config/r1c.config`（`CONFIG_TARGET_ramips=y` / `CONFIG_TARGET_ramips_mt7620=y` / `CONFIG_TARGET_ramips_mt7620_DEVICE_xiaomi_miwifi-mini=y`）
- feeds 配置：`config/feeds.conf.default`（feeds 走 GitHub 镜像并锁定上游 commit）

## 触发方式

1. 修改并推送 `config/**` 或 `.github/workflows/build-r1c.yml` 到 `main` 分支 — 自动触发。
2. 在 Actions 页面选择 `Build Xiaomi R1C FanchmWrt` → `Run workflow` 手动触发。

## 构建流程

1. 清理 runner 磁盘
2. 安装 OpenWrt 编译依赖
3. 克隆 `fanchmwrt/fanchmwrt`（`fanchmwrt-25.12.6` 分支）
4. `./scripts/feeds update -a && ./scripts/feeds install -a`
5. 写入 `.config` 种子并 `make defconfig`
6. `make download` 下载源码 tarball
7. `make -j$(nproc) V=s` 编译内核、软件包与固件镜像
8. 上传 `dist/` 为 workflow artifact（保留 30 天）
9. 发布/更新 GitHub Release（tag `r1c-25.12.6`），附带镜像与 `sha256sums`

## 产物

Release：`https://github.com/free412946999-1/fmwrt-r1c-build/releases/tag/r1c-25.12.6`

- `openwrt-ramips-mt7620-xiaomi_miwifi-mini-squashfs-sysupgrade.bin`（12,124,451 字节，< 15872k 上限）
- `openwrt-ramips-mt7620-xiaomi_miwifi-mini-initramfs-kernel.bin`
- `openwrt-ramips-mt7620-xiaomi_miwifi-mini.manifest`、`sha256sums`

## 刷写提示（风险自负）

- **已刷 Breed**（`breed-mt7620-xiaomi-mini.bin`）：进入 Breed Web 恢复控制台刷写；或先刷 initramfs 镜像进入系统，再在 LuCI 里 sysupgrade。刷写前备份原厂固件/EEPROM。
- **已在 OpenWrt / FanchmWrt 系统**：LuCI → 系统 → 备份/升级 → 刷写 sysupgrade 镜像。
- **原厂固件未开 SSH**：先按 R1C 常规方法开启 SSH，再刷 Breed 或固件。
