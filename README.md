# zwrt-f7005mv3

GitHub Actions 在线编译 [fxfall/ZWRT](https://github.com/fxfall/ZWRT) 的 **ZTE ZXHN F7005MV3**（`zte,f7005mv3` / `zte,zxhn-f7005mv3`，中国移动定制版）固件。

**纯上游编译**：直接克隆上游默认分支 `master`（v4.0 · NNP 架构），不打补丁、不注入 `files/`、不改任何源码，仅通过 `.config` 选择目标与软件包。

## 机型信息

| 项 | 值 |
|---|---|
| Target | `zte / zx279133` |
| Profile | `DEVICE_zte_f7005mv3` |
| SoC | ZX279133（双核 A53）/ 512 MiB |
| 网口 | 10G XG-PON / 10G-EPON 光口 + 1× 2.5G + 3× 1G + 双 USB |
| 架构 | `aarch64_cortex-a53` |

## 构建版本与工作流

只有一个工作流 `Build ZWRT F7005MV3`：用 **matrix 并行构建 plain、full、extra 三个变体**（同一上游提交、同一次 run），全部编译完成后由唯一的 publish job 统一发布。

| 变体 | 内容 | Release tag |
|---|---|---|
| plain | 上游默认配置 + 审计插件 + 频率调节（3 个包） | `zwrt-F7005MV3-<上游提交日期>-<sha>` |
| full | 额外编入 8 组插件（14 个包） | 同 plain（共用同一 tag / Release） |
| extra | 全家桶：43 个包（LuCI + iStore + MaoFan 主题 + 网络诊断 + ZTE 全套） | 同 plain（共用同一 tag / Release） |

三套固件**合并发布到同一个 Release**：plain 为原名，full / extra 版文件名分别带 `-full` / `-extra` 后缀，可按需选刷。三个变体互不影响：某个变体失败时，已成功的变体仍会正常发布。

**plain 版** = 上游默认配置 + 仅 `luci-app-zte-audit` + `zte-audit` + `luci-app-zte-oc` 这 3 个包（配置里除这三个包外与上游默认完全一致，仍生成 `initramfs.itb`；编译后校验 manifest 中包含这三个包，缺一即失败）。

**full 版额外编入的 8 组插件**（14 个包，都是上游树内置包，无 feed、无源码改动）：

- `luci-app-zte-iptv` + `zte-iptv-omcproxy` + `zte-iptv-msd` — ZTE IPTV（二层桥 / 组播代理 / MSD Hub）
- `luci-app-prism` — 轻量透明代理 + NPU TUN 直通
- `luci-app-flowproxy` — 流量分流
- `mcfast` — 组播入口 eBPF 快转
- `luci-app-lumen` — 轻量纯 C 边缘网关（DNS/DDNS/ACME/TLS 反代/中继）
- `luci-app-zmesh` + `zmeshd` + `zmeshd-ir` + `zmesh-ctl` — ZMesh 控制面（原厂/零注入 EasyMesh / AiMesh / QWRT 纳管 / FTTR 零配置）
- `luci-app-zte-oc` — ZX279133 NPU / CCI / NPPT 频率调节（运行时超频，带 20 秒确认/回滚与开机崩溃哨兵）
- `luci-app-zte-audit` + `zte-audit` — NPU 协调 L7 行为审计（QUICv2 数据面 / SQM mark / 流式快照）

full 版为支持 eBPF（mcfast）额外启用宿主 LLVM 工具链（不再启用内核 BTF）；
编译后会校验 manifest 中 14 个包全部进镜像，缺一即失败。

**extra 版（全家桶，43 个包）** —— 同样不改上游源码、不改 `feeds.conf.default`：

- 上游主树 / 四个 feed 自带：`luci` 元包 + `luci-theme-bootstrap` / `luci-theme-argon`、`luci-app-upnp`、`luci-app-package-manager`、`luci-app-filemanager`、`luci-app-ttyd`、`luci-app-nlbwmon` + `nlbwmon`、`ethtool`、`curl`、`ca-bundle`、`xz-utils`、`kmod-tun`、`kmod-nft-tproxy`、`tar`、`mount-utils`、`script-utils`、`luci-compat`、`luci-lua-runtime`、`tcpdump`、`iperf3`、`mtr-nojson`，以及 ZTE 全套 `luci-app-zte-pon` / `-sqm` / `-audit` / `-iptv` + `zte-iptv-omcproxy` / `zte-iptv-msd` / `zte-iptv-epg-shanghai`、`zte-pon-tools`、`dnsmasq-full`、`ip-full`
- 第三方包**只导入包目录**到 `package/extra/`（不追加 feed）：iStore 4 包（`luci-app-store` / `luci-lib-taskd` / `luci-lib-xterm` / `taskd`，来自 `linkease/istore` 的 `luci/`）、MaoFan 4 包（`luci-theme-maofan` / `luci-app-maofan` / `maofan-data` / `maofan-stun`，来自 `huladabang/luci-theme-maofan` 的 `packages/`）、`luci-app-device-gateway`（来自 `kenzok8/openwrt-packages`，sparse checkout 只取该目录）
- 旧包名映射：`kmod-zte-direct-ge` / `kmod-zte-npu-pon` 已被上游合并为单个 `kmod-nnp`，清单里统一写 `kmod-nnp`（`nnp-firmware`、`zte-audit` 由依赖自动带入）
- 配置阶段先查 `tmp/.config-package.in` 里符号是否存在（不存在即报错停下，避免白编一小时），再逐包校验 `.config` 里 `=y`，缺项补写一轮重试；编译后校验 manifest 里每个包都真的进了镜像

## 触发方式

- **Actions → 选工作流 `Build ZWRT F7005MV3` → Run workflow**，一次触发构建 plain + full + extra 三个变体
- 编译成功后**自动发布到 Releases**（tag 见上表），同名 tag 重复构建会覆盖资产
- `tag` 输入可选：留空自动生成（日期取上游 commit 的 UTC 日期；由 prepare job 统一解析一次，所有变体共用），填了则用你的 tag
- 修改 `.md` 或工作流文件本身不会触发构建
- 工作流内分三个 job：`prepare` 解析上游提交并预检 feed pin → `build`（matrix: plain / full / extra）并行编译 → `publish` 一次上传所有已成功变体的 zip、生成 notes；只保留最新 **3 份** Release（按 Release 实际发布时间清理，自定义 tag 的 Release 也计入）

## 产物

同时出现在 **Releases** 和 Actions artifact（保留 30 天）里，**每个变体一个压缩包（`*.zip`）**：

- `*squashfs-sysupgrade.zip` / `*squashfs-sysupgrade-full.zip` / `*squashfs-sysupgrade-extra.zip` — 网页升级（保留配置刷写）；full / extra 版分别带 `-full` / `-extra` 后缀
  - 压缩包内含：`*squashfs-sysupgrade*.bin`、`*initramfs.itb`（**仅 plain 版提供**，full / extra 版不含）、`*.manifest`、`profiles.json`、`sha256sums`
- 解压后在该目录执行 `sha256sum -c sha256sums` 即可校验固件、manifest 与 profiles.json（`sha256sums` 按最终文件名重新生成）

Release notes 含版本说明（ZWRT 版本 / ImmortalWrt 基线 / 内核）、插件信息（plain 含 3 个包（审计 2 包 + 频率调节）、full 含 8 组共 14 个包、extra 含 43 个包，按实际发布的变体动态生成）与压缩包 sha256 校验值。

Actions artifact 名为 `zwrt-F7005MV3-{plain,full,extra}-<上游短 SHA>`，Release tag 为 `zwrt-F7005MV3-<上游提交日期>-<上游短 SHA>`。

## 刷机红线

TTL 刷机教程与分区说明见上游 [`docs/README.md`](https://github.com/fxfall/ZWRT/blob/master/docs/README.md)。
本仓库只负责编译，**不保证**刷机安全性；F7005MV3 在上游文档中标注已实测，但首次刷机需按文档修改并保存 U-Boot 环境变量，刷机前务必通读上游文档。

## 注意

- 免费 runner（2 核 / 14 GB 可用）单次编译约 1–1.5 小时，`timeout-minutes: 355`。
- `dl/` 与 `.ccache` 均做了 actions/cache（ccache 上限 2G，`dl` 与 `ccache` 均按机型+变体分组，同变体复用缓存），第二次起编译明显变快；发布阶段会自动清理旧缓存，按分组各保留最新 1 份。
- 本仓库不保存任何账号密码，属于纯公开构建配置。

## 补发 Release

若某次构建成功但发布步骤失败/被跳过，用 `Backfill release from artifact` 工作流：
需填写 4 个必填项：该次 run 的 **run id**（不是 run number）、Release tag、机型展示名 `device_label`（如 `F7005MV3`）、机型代号 `device`（如 `zte_f7005mv3`），runner 会把那次 artifact 直接发成 Release。
上游 `sha` / 版本号优先取自产物里的 meta JSON；若目标 Release 已存在，会先拉取其现有资产再重写 notes，不会丢掉其它变体的记录（发布 job 仍持有 `publish-zte_f7005mv3` 锁，与补发流程共用，避免并发写）。
