# zwrt-f7005mv3-plus

GitHub Actions 在线编译 [fxfall/ZWRT](https://github.com/fxfall/ZWRT) 的 **ZTE ZXHN F7005MV3** 固件，
并在纯上游代码的基础上额外内置一个插件和两款主题。

工作流骨架来自 [NARIO520/zwrt-f7005mv3](https://github.com/NARIO520/zwrt-f7005mv3)，
插件与主题以**源码包**形式从各自上游仓库动态拉取，编译进固件（不是刷完机再 opkg install）。

## 机型信息

| 项 | 值 |
|---|---|
| Target | `zte / zx279133` |
| Profile | `DEVICE_zte_f7005mv3` |
| SoC | ZX279133（双核 A53）/ 512 MiB |
| 网口 | 10G XG-PON / 10G-EPON 光口 + 1× 2.5G + 3× 1G |
| 闪存 | 256 MiB SPI-NAND：16 MiB kernel + 233 MiB 共享动态 UBI |
| 架构 | `aarch64_cortex-a53` |

## 内置内容

| 包 | 来源 | 说明 |
|---|---|---|
| `luci-app-oxidns` (+ `luci-i18n-oxidns-zh-cn`) | [svenshi/luci-app-oxidns](https://github.com/svenshi/luci-app-oxidns) | OxiDNS 的 LuCI 管理界面（DNS 分流/去广告等），核心二进制可在 LuCI 内安装 |
| `luci-theme-maofan` | [huladabang/luci-theme-maofan](https://github.com/huladabang/luci-theme-maofan) | 猫点饭主题（含登录页 / 移动端适配） |
| `luci-theme-7dollar` (+ `luci-i18n-7dollar-zh-cn`) | [itsmaiGe/luci-theme-7dollar](https://github.com/itsmaiGe/luci-theme-7dollar) | 7Dollar 主题（卡片式、五套配色、明暗模式） |

> 主题只负责“外观”，安装后**不会自动切换**当前主题：两个主题都只做注册，默认仍是上游的 bootstrap，
> 请到 **系统 → 语言和界面 → 主题** 里自行选择 MaoFan / 7Dollar。

## 与上游的关系

- **固件源码零改动**：克隆 `fxfall/ZWRT` 后工作树保持干净，只用 `.config` 选机型，
  第三方包通过 `feeds.conf` 追加的本地 feed（`src-link`）提供，不会写进上游目录之外的地方。
- **唯一的上游适配**：`feeds.conf.default` 里 pin 的 `fxfall/luci@960e733f` 在远端已被 force-push 抹掉
  （`feeds update` 会报 `upload-pack: not our ref`），工作流会把它动态改写成 `fxfall/luci` 当前 `master` HEAD。
  这一步只改构建配置里的版本指向，不动任何源码。
- 三方包放不进 `package/`（`feeds update -a` 会清空 `package/` 下没有被 feed 管理的目录），
  因此统一走 `src-link` feed，路径固定在 `package/zthird/`。

## 触发方式

- **Actions → Build ZWRT F7005MV3 plus → Run workflow**
- 编译成功后自动发布到 **Releases**，tag 形如 `zwrt-F7005MV3-plus-<日期>-<上游短 SHA>`；
  同名 tag 重复构建会覆盖资产。
- `tag` 输入可选：留空自动生成，填了就用你的 tag。
- 修改 `.md` 或工作流文件本身不会触发构建。

## 产物

同时出现在 **Releases** 和 Actions artifact（保留 30 天）里：

- `*squashfs-sysupgrade.bin` — 网页升级（保留配置刷写）
- `*initramfs.itb` — 内存引导（TTL / TFTP 救砖用）
- `sha256sums`、`*manifest`、`profiles.json`

工作流会在打包后校验 `manifest` 里 5 个包全部进镜像（`luci-app-oxidns`、`luci-theme-maofan`、
`luci-theme-7dollar`、两个 `zh-cn` 语言包），缺一个就判构建失败。

## 刷机红线

TTL 刷机教程与分区说明见上游 [`docs/README.md`](https://github.com/fxfall/ZWRT/blob/master/docs/README.md)。
本仓库只负责编译，**不保证**任何机型的刷机安全性。

## 注意

- 免费 runner（2 核 / 14 GB 可用）单次编译约 1–1.5 小时，`timeout-minutes: 355`。
- `dl/` 目录做了 actions/cache，第二次起编译明显变快。
- 第三方包按上游分支每次构建时实时拉取，上游更新会自动跟进；需要可复现可自行在
  `feeds.conf` 里改成分支名（已支持 `^commit` 语法，例如 `^<sha>`）。
- 本仓库不保存任何账号密码，属于纯公开构建配置。
