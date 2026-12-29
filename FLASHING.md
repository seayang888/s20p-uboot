# CLX-S20P 刷机教程（U-Boot / FIP + GPT 篇）

本教程适用于 **CLX-S20P（MT7986A / 2GB DDR4 / 128GB eMMC / 2×2.5G + 5×1G / Wi-Fi 6）**，配套本仓库的 **S20P Firmware Lab 网页救援 U-Boot** 和 **4G rootfs GPT**，用于把原厂 OpenWrt 21.02 刷成自编译 OpenWrt 25.12。

> 适用范围：原厂系统还能通过 SSH 登录（可直接写 `fip` 分区）。
> 如果设备已经变砖、SSH 进不去、只能靠 TTL 救砖，请看文末「救砖与恢复」部分。

---

## 0. 先看风险与原则

1. **必须备份**：至少备份 p1–p5 分区、GPT、`mmcblk0boot0`（BL2）以及 `/permanent_config` 里的小文件。`/tmp` 是内存盘，**重启后全部丢失**，备份必须拷到电脑上再刷机。
2. **只写 p3 写 U-Boot**：在 SSH 里刷 U-Boot 只允许写 `PARTLABEL=fip`（本机为 `/dev/mmcblk0p3`），写入前核对设备路径和 SHA-256，写完立即回读校验。
3. **不要用 `dd` 写 GPT**：GPT 通过 U-Boot 网页上传；不要用官方 `mt798x-gpt emmc` 布局，那套布局会覆盖本机 p4(8.5MiB) 处的 kernel 分区导致无法启动。
4. **不要刷错固件**：FIP、GPT、sysupgrade 必须来自 `s20p-uboot` / `s20p-openwrt` 的 CLX-S20P 发布（或同一硬件同分区的自编译产物）。
5. **全程稳定供电**：刷 FIP / GPT / 固件期间不要断电、不要拔网线、不要关闭浏览器。
6. **不要动 BL2 / boot0**：本教程从不写 `mmcblk0boot0`，除非你明确在做 TTL 救砖并且有完整恢复方案。

---

## 1. 需要的文件

打开本仓库的 GitHub Releases（<https://github.com/seayang888/s20p-uboot/releases>），下载最新版本（当前为 v1.2）中的文件。

### 直接下载地址（v1.2）

| 文件 | 用途 | 下载地址 |
|---|---|---|
| U-Boot FIP（v1.2） | 新 U-Boot，写到 p3 | <https://github.com/seayang888/s20p-uboot/releases/download/v1.2/fip-mt7986_clx_s20_SP2-Yuzhii-dhcpd_md5-350363906ce94377f9af8791311ae901.bin> |
| 4G GPT 分区表（v1.2） | p5 扩到 4G，p6 后移 | <https://github.com/seayang888/s20p-uboot/releases/download/v1.2/GPT-clx-s20p-4096M-uboot-34s.bin> |
| 4G GPT（latest 固定链接） | 始终跳转到最新版同名附件 | <https://github.com/seayang888/s20p-uboot/releases/latest/download/GPT-clx-s20p-4096M-uboot-34s.bin> |
| sysupgrade 固件（v1.2 打包） | U-Boot 网页上传刷机 | <https://github.com/seayang888/s20p-uboot/releases/download/v1.2/openwrt-mediatek-filogic-clx_s20p-squashfs-sysupgrade.bin> |
| initramfs（v1.2 打包） | 内存验证/救砖（可选） | <https://github.com/seayang888/s20p-uboot/releases/download/v1.2/openwrt-mediatek-filogic-clx_s20p-initramfs-kernel.bin> |
| SHA256SUMS（v1.2） | 校验文件 | <https://github.com/seayang888/s20p-uboot/releases/download/v1.2/SHA256SUMS.txt> |

> 如果 v1.2 之后发布了新版本，FIP 文件名里的 md5 会随版本变化，请回到 <https://github.com/seayang888/s20p-uboot/releases/latest> 下载最新附件；GPT 文件名固定，可一直用上面的 latest 固定链接。最新固件也可以从 <https://github.com/seayang888/s20p-openwrt/releases> 单独下载。

> FIP 的 SHA-256 请以对应 Release 的 `SHA256SUMS.txt` 为准，不要使用其他来源的哈希或文件。

有时 Release 里还会附带 `.manifest`、`profiles.json` 等构建元数据，可忽略。

下载后先在电脑上校验：

```bash
sha256sum -c SHA256SUMS.txt
```

Windows 可用 PowerShell：

```powershell
Get-FileHash .\fip-mt7986_clx_s20_SP2-Yuzhii-dhcpd_*.bin -Algorithm SHA256
Get-FileHash .\GPT-clx-s20p-4096M-uboot-34s.bin -Algorithm SHA256
Get-FileHash .\openwrt-mediatek-filogic-clx_s20p-squashfs-sysupgrade.bin -Algorithm SHA256
```

与 `SHA256SUMS.txt` 一一核对。

---

## 2. 登录原厂系统并启用 SSH

原厂默认地址一般是 `http://192.168.8.1`，Telnet 23 端口通常是开着的，SSH 可能默认关闭。

如果 SSH 22 端口进不去，用 Telnet 登录原厂系统（密码填原厂设备密码）：

```sh
telnet 192.168.8.1
```

在 Telnet 里执行：

```sh
uci set dropbear.@dropbear[0].enable='1'
uci commit dropbear
/etc/init.d/dropbear restart
```

然后在电脑上测试 SSH：

```bash
ssh root@192.168.8.1
```

登录后确认设备信息：

```sh
cat /proc/device-tree/model
uname -a
blockdev --getsz /dev/mmcblk0
blkid
```

本机 eMMC 常见扇区数是 `241696768`（不同批次可能是 `244277248`），请记录你自己的实际值。**后面 GPT 文件必须与本机实际几何/分区布局匹配**；如果不确定，不要继续。

---

## 3. 备份原厂分区（必做）

在设备上执行（建议逐条检查退出码，确认没有 `No space left`）：

```sh
mkdir -p /tmp/s20p-backup
cd /tmp/s20p-backup

# p1–p5 原厂分区
dd if=/dev/mmcblk0p1 of=mmcblk0p1_uboot-env.bin bs=1M conv=fsync
dd if=/dev/mmcblk0p2 of=mmcblk0p2_factory.bin bs=1M conv=fsync
dd if=/dev/mmcblk0p3 of=mmcblk0p3_fip.bin bs=1M conv=fsync
dd if=/dev/mmcblk0p4 of=mmcblk0p4_kernel.bin bs=1M conv=fsync
dd if=/dev/mmcblk0p5 of=mmcblk0p5_rootfs.bin bs=1M conv=fsync

# 原厂 GPT（前 34 扇区：PMBR + 主 GPT + 分区表）
dd if=/dev/mmcblk0 of=mmcblk0_gpt.bin bs=512 count=34 conv=fsync

# BL2（只备份，任何时候都不要用 dd 重写它）
dd if=/dev/mmcblk0boot0 of=mmcblk0boot0_bl2.bin bs=1M conv=fsync

# permanent_config 里的关键配置/缓存（能压缩就全部打包，太大就只拷小文件）
if [ -d /permanent_config ]; then
  tar -czf permanent_config.tar.gz -C /permanent_config . 2>/dev/null || true
fi

sha256sum * > SHA256SUMS
sync
ls -lh
```

> `mmcblk0p5_rootfs.bin` 约 256MB，体积较大；`/tmp` 为 tmpfs，本机内存足够（2GB）但要确认 `df -h /tmp` 有空间。

### 把备份拷到电脑上

**必须在重启前完成。** 下面任选一种：

- Linux / macOS / WSL（推荐）：

```bash
mkdir -p s20p-backup
for f in mmcblk0p1_uboot-env.bin mmcblk0p2_factory.bin mmcblk0p3_fip.bin \
         mmcblk0p4_kernel.bin mmcblk0p5_rootfs.bin mmcblk0_gpt.bin \
         mmcblk0boot0_bl2.bin permanent_config.tar.gz SHA256SUMS; do
  ssh root@192.168.8.1 "cat /tmp/s20p-backup/$f" > "s20p-backup/$f"
done
```

- Windows PowerShell 请用二进制安全的传输方式（不要用文本重定向），例如 `scp -O` 或 Python/paramiko 拉取。拷完后在电脑上重新核对 SHA-256。

> 确认电脑端备份齐全且校验一致，再进行下一步。不要跳过备份。

---

## 4. 把新 U-Boot FIP 写入 p3

### 4.1 上传 FIP 到设备 `/tmp`

把 Release 里的 FIP 文件（例如 `fip-mt7986_clx_s20_SP2-Yuzhii-dhcpd_*.bin`）上传到设备并改名 `/tmp/uboot.bin`：

```bash
scp -O ./fip-mt7986_clx_s20_SP2-Yuzhii-dhcpd_*.bin root@192.168.8.1:/tmp/uboot.bin
```

或者：

```bash
ssh root@192.168.8.1 "cat > /tmp/uboot.bin" < ./fip-mt7986_clx_s20_SP2-Yuzhii-dhcpd_*.bin
```

### 4.2 核对哈希、目标分区，再写入

先把 Release 里的 FIP SHA-256 抄下来（或从 `SHA256SUMS.txt` 里取），然后 SSH 登录设备执行：

```sh
# 1) 核对 FIP 文件哈希与 Release 一致
sha256sum /tmp/uboot.bin

# 2) 核对目标设备确实是 fip 分区
dev=$(blkid -t PARTLABEL=fip -o device)
echo "fip device = $dev"
[ "$dev" = "/dev/mmcblk0p3" ] || { echo "意外目标，中止"; exit 1; }

# 3) 再比对一次哈希（把 <FIP_SHA256> 换成 Release 里的值）
[ "$(sha256sum /tmp/uboot.bin | cut -d' ' -f1)" = "<FIP_SHA256>" ] || { echo "FIP 哈希不符，中止"; exit 1; }

# 4) 只写 p3
dd if=/tmp/uboot.bin of="$dev" bs=1M conv=fsync

# 5) 立即回读校验（把 <FIP_SIZE> 换成 FIP 文件字节数，例如 725160）
sync
head -c <FIP_SIZE> /dev/mmcblk0p3 | sha256sum
```

回读得到的 SHA-256 必须与 `/tmp/uboot.bin` 的 SHA-256 完全一致。**不一致就停下，不要重启。**

---

## 5. 进入新 U-Boot 网页救援界面

FIP 回读校验通过后：

1. 给路由器**断电**。
2. 用网线把电脑接到路由器的 LAN 口（建议接原 LAN 口；电脑关闭 Wi-Fi、代理、VPN）。
3. 一只手按住机身 **Reset 键**，另一只手给路由器**上电**。
4. 保持按住 Reset 约 **6 秒** 后松开。
5. 电脑网卡设置为自动获取 DHCP（U-Boot 内置 DHCP 服务器），或手动设为 `192.168.1.2/24`。
6. 浏览器访问：`http://192.168.1.1`。

应能看到 **S20P Firmware Lab** 深色网页界面（主题、控制台、上传刷写页面）。

> 如果打不开：确认电脑 IP 是 `192.168.1.x`，不要走代理；拔插网线；确认按 Reset 的时机是「先按住再上电，保持约 6 秒」；换一个 LAN 口再试。

---

## 6. 在 U-Boot 网页里刷 GPT 和固件

顺序很重要：**先上传 4G GPT，再上传 sysupgrade 固件**。

### 6.1 上传 GPT

在网页的 GPT/分区表上传区域选择：

```
GPT-clx-s20p-4096M-uboot-34s.bin
```

点击上传/写入，等待提示成功。

这个 GPT 的作用：

- p1 `ubootenv` 512KiB：不动
- p2 `factory` 2MiB：不动（e2p 校准数据，绝不覆盖）
- p3 `fip` 2MiB：不动（刚刷入的新 U-Boot）
- p4 `kernel` 32MiB：不动
- p5 `rootfs`：256MiB → **4096MiB**（同起点向后扩）
- p6 `storage`：起点后移，剩余空间重建

**刷 GPT 后原 p6 里的 PCDN 缓存会丢失**（这是扩 p5 的代价），所以前面才要求先备份 `/permanent_config` 里的需要文件。

### 6.2 上传固件 sysupgrade

在固件上传区域选择：

```
openwrt-mediatek-filogic-clx_s20p-squashfs-sysupgrade.bin
```

上传并等待刷写完成提示。期间不要断电/关页面。

> `openwrt-mediatek-filogic-clx_s20p-initramfs-kernel.bin` 是内存验证包，用于 RAM 启动验证/救砖（不写 eMMC）；普通刷机使用 `sysupgrade.bin` 即可。

### 6.3 重启进入新 OpenWrt

刷完后设备自动重启或按网页提示重启。电脑网卡改回自动获取 DHCP（或手动设为 `192.168.8.2/24`），浏览器访问：

- 地址：`http://192.168.8.1`
- 用户名：`root`
- 默认密码：`password`

> 新固件首次启动会格式化/创建 f2fs overlay，第一次进入系统可能比平时慢，耐心等 1–2 分钟。

---

## 7. 新固件默认状态

以 `s20p-openwrt` 仓库最新固件为准（详见另一个仓库的 `FLASHING.md`）：

- 默认 LAN IP：`192.168.8.1/24`
- 默认 root / LuCI 密码：`password`
- 默认开启 2.4G + 5G 无线（SSID `OpenWrt`，默认无加密，进 LuCI 后请尽快加 WPA2 密码）
- 七口映射：`lan1`~`lan5` 为 5 个千兆 LAN，`lan6` 为 2.5G LAN，`eth1` 为 2.5G WAN
- 默认主题：Pulse（深色玻璃）
- 预装 86 个常用 kmod 的完整依赖（实际镜像包含约 195 个 kmod 包）+ LuCI 中文界面

配置建议：

1. 首次登录 LuCI 后先到 **系统 → 管理** 修改 root 密码（或保留 `password` 自行决定）。
2. 到 **网络 → 无线** 给两个 AP 设置 WPA2/WPA3 密码（默认开放无加密）。
3. WAN 口（`eth1`，2.5G）插网线后到 **网络 → 接口** 配置 DHCP/PPPoE 上网。
4. 如需恢复默认：LuCI `系统 → 备份/升级 → 恢复默认配置`，或重新在 U-Boot 网页上传 sysupgrade 并清除配置。

---

## 8. 后续升级固件（U-Boot 已是我们这版）

以后只升级 OpenWrt 固件时，**不需要再写 p3 FIP，也不需要重刷 GPT**（分区布局没变的前提下）：

### 方式 A：U-Boot 网页（推荐，最稳）

1. 断电，按住 Reset 上电保持 6 秒，进 `http://192.168.1.1`。
2. 直接上传新的 `sysupgrade.bin`（不要上传 GPT）。
3. 重启后回到 `192.168.8.1`。

### 方式 B：当前 OpenWrt 内升级

在 LuCI「系统 → 备份/升级」上传 sysupgrade，或 SSH 执行：

```sh
sysupgrade -n /tmp/sysupgrade.bin   # -n 不保留配置，使用固件默认 IP/密码/主题/无线
```

> 想保留现有配置就不要加 `-n`；注意保留配置时不会应用新固件的默认 IP/密码/主题/无线配置。

---

## 9. 常见问题

### U-Boot 网页打不开

- 电脑网卡设 `192.168.1.2/24`，关闭代理/VPN/无线。
- 确认是「按住 Reset → 上电 → 持续 6 秒 → 松开」。
- 换网线/换 LAN 口；浏览器强制刷新；用无痕窗口。
- 仍不行：说明 FIP 写入/启动可能有问题，需 TTL 115200 查看启动日志，或按救砖流程处理。

### 刷完 sysupgrade 后进不了 Web

- 确认默认地址已变为 `http://192.168.8.1`（不是原厂的 `192.168.8.1` 也可能是 `192.168.1.1` 当旧配置被保留时）。
- 确认电脑网卡在同网段，没走代理。
- 如果仍无法进入：重新进 U-Boot 网页，重传一次 sysupgrade 并清除配置；或接 TTL 看启动日志。

### SSH 登录被拒

- 新固件默认用户名 `root` / 密码 `password`；如果改过密码用新密码。
- 新固件 LAN IP 是 `192.168.8.1`。
- Dropbear 在 22 端口。

### 想恢复原厂固件

需要恢复你备份的 p1–p5 原厂镜像、原厂 GPT（`mmcblk0_gpt.bin`）和 BL2 备份。不要在没确认 GPT/分区几何匹配前直接写回；建议先用 TTL/U-Boot 控制台确认可以进入，再按分区逐项恢复。**不要用别人的备份或别人的 GPT。**

### 救砖（TTL / UART）

如果 U-Boot 或系统损坏无法进网页：

- TTL 接路由器 UART：速率 **115200 8N1**。
- 上电看启动日志，确认是 FIP 损坏、GPT 损坏还是 rootfs 损坏。
- GPT 损坏：可在 U-Boot 网页/控制台重新上传匹配本机几何的 GPT。
- FIP/BL2 损坏：需要 MT7986 的 TTL/UART 下载模式工具链恢复，风险较高，建议先保留现场再处理。

---

## 10. 相关仓库

- 本仓库（U-Boot / FIP / GPT）：<https://github.com/seayang888/s20p-uboot>
- OpenWrt 固件仓库（固件刷机教程、构建配置）：<https://github.com/seayang888/s20p-openwrt>