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
| `luci-theme-7dollar` | [itsmaiGe/luci-theme-7dollar](https://github.com/itsmaiGe/luci-theme-7dollar) | 7Dollar 主题（卡片式、五套配色、明暗模式） |

> 两款主题都会装进镜像并注册到 LuCI，可在 **系统 → 语言和界面 → 主题** 里切换。
> 首次启动时默认主题是 7Dollar（它自己的 uci-defaults 会把自己设为当前主题），MaoFan 只注册不抢占。

## 与上游的关系

- **固件源码零改动**：克隆 `fxfall/ZWRT` 后用 `git diff --quiet` + `git status --untracked-files=no`
  双重校验工作树，只用 `.config` 选机型。
- 三方包在构建时从各自仓库 `git clone --depth 1` 拉取，落到 `ZWRT/package/zthird/` 这个**新建的未跟踪目录**，
  因此上面的“零改动”校验依然成立（校验只针对已跟踪文件）。
- **唯一的上游适配**：`feeds.conf.default` 里 pin 的 `fxfall/luci@960e733f` 在远端已被 force-push 抹掉
  （`feeds update` 会报 `upload-pack: not our ref`），工作流会把它动态改写成 `fxfall/luci` 当前 `master` HEAD。
  这一步只改构建配置里的版本指向，不动任何源码；改写后还会回读校验，失败即中止。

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

工作流会在打包后校验 `manifest` 里 4 个包全部进镜像（`luci-app-oxidns`、`luci-i18n-oxidns-zh-cn`、
`luci-theme-maofan`、`luci-theme-7dollar`），缺一个就判构建失败。

## 已验证

| run | 上游 | 结果 | 耗时 |
|---|---|---|---|
| [#1](https://github.com/my-world-only-me/zwrt-f7005mv3-plus/actions/runs/48527962181) | `fxfall/ZWRT@45e64f2` | ✅ 全绿，已发 Release | 1h28m |
| [#3](https://github.com/my-world-only-me/zwrt-f7005mv3-plus/actions/runs/48548600519) | `fxfall/ZWRT@f85cb71` | ✅ 全绿，已发 Release | 50m |

产物 `immortalwrt-zte-zx279133-zte_f7005mv3-squashfs-sysupgrade.bin` 约 15.4 MB，
manifest 实测包含：

```
luci-app-oxidns - 0.1.0-r1
luci-i18n-oxidns-zh-cn - 0
luci-theme-maofan - 1.2.0-r1
luci-theme-7dollar - 1.0.21-r1
```

## 刷机红线

TTL 刷机教程与分区说明见上游 [`docs/README.md`](https://github.com/fxfall/ZWRT/blob/master/docs/README.md)。
本仓库只负责编译，**不保证**任何机型的刷机安全性。

## 注意

- 免费 runner（实测 4 核 / 15 GiB 内存 / 约 14 GB 可用磁盘）单次编译约 50 分钟–1.5 小时，`timeout-minutes: 355`。
- `dl/` 目录做了 actions/cache，第二次起编译明显变快（实测第二次 50 分钟）。
- 第三方包按上游 `main` 分支每次构建时实时拉取，上游更新会自动跟进；要固定版本就把工作流里
  `git clone --depth 1 --branch main` 换成具体 tag，或改用 `^<commit>` 写法。
- 本仓库不保存任何账号密码，只用 GitHub 自带的 `GITHUB_TOKEN`，属于纯公开构建配置。
