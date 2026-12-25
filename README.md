# ZTE ZXSLC SR1010 (星云 MAX) ZWRT 自定义构建

基于 [fxfall/ZWRT](https://github.com/fxfall/ZWRT)（`next` 分支），参考 [issue #269](https://github.com/fxfall/ZWRT/issues/269) 与 [Nattsu39/ZWRT-builder](https://github.com/Nattsu39/ZWRT-builder) 搭建，集成 **ZMesh 主控**。

## 包含内容

- 机型：`zte_zxslc-sr1010`（原厂双槽标准版，非 Max 单槽版）
- Mesh 主控（`=y` 内置，开箱即用）：`zmeshd`、`zmeshd-ir`、`zmesh-ctl`、`luci-app-zmesh`
  - 7 类协议全量内置：WFA EasyMesh R1–R3+、TP-Link/水星易展 TPDS、华硕 AiMesh / QWRT QMesh、ZTE OEM EasyMesh、标准 OpenWrt ubus、ZMesh-Ext v1、802.11s 回程（可选）
  - SR1010 无 Wi-Fi，仅作有线 Mesh 主控；**不安装 `zmesh-agent`**（子节点代理，与主控互斥）
- 基础插件：`luci-app-zte-sqm`、`luci-app-zte-fwslot`、`luci-app-fwupdate`、`upnp`、`wol`、`ksmbd`、`cifs-mount`

## 编译

Actions → **Build ZWRT SR1010 Firmware** → Run workflow（仅手动触发，保持默认参数即可；首次约 45–90 分钟）。
产物以 GitHub Release 发布，含 `sha256sums.txt` 与 `fwupdate` 可识别的 `sr1010-zwrt-r<REV>-<SHA>.bin`。

## 刷机与双槽

- 原厂后台登录 `http://192.168.5.1` 后，访问隐藏入口 `http://192.168.5.1/supgrade.html` 上传 `*-squashfs-sysupgrade.bin`（`.html` 不可省，须先登录）。
- 切回原厂：`zte-fwslot switch && reboot`；不要用原厂 `fw_flashing -v switch`（会写坏版本头）。
- 在 ImmortalWrt/ZWRT 内直接升级会覆盖原厂槽；保留原厂需先 `zte-fwslot switch` 进原厂，再在原厂页面刷新版镜像。
- 刷机前请备份 `mtd0`–`mtd3`（`bootloader`/`tags`/`usercfg`/`defcfg`）及当前原厂升级包。
