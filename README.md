> **镜像说明**
> 本仓库由自动化任务每 6 小时同步自上游 `cnb.cool/astral-weird-egg/astral-party-mod-manager-assets`。
> 仓库内只保存清单与说明文件，安装包 / 预览包 / 工坊资源包以附件形式存放在
> [Releases](https://github.com/qwqqvq123456/astral-party-mod-manager-assets/releases) 页面。需要完整历史镜像请查看 `upstream-full` 分支。
> 同步机制、手动操作与常见问题见 [MIRROR.md](https://github.com/qwqqvq123456/astral-party-mod-manager-assets/blob/main/MIRROR.md)。

# APMM 下载与资源

## 应用下载

| 适用场景 | 下载 |
| --- | --- |
| 便携版 | [APMM 0.4.29 便携版](https://github.com/qwqqvq123456/astral-party-mod-manager-assets/releases/download/v0.4.29/APMM-0.4.29-windows-x86_64-portable.zip)：解压后打开 `APMM-0.4.29` 文件夹运行 |
| 固定安装 | [APMM 0.4.29 安装版](https://github.com/qwqqvq123456/astral-party-mod-manager-assets/releases/download/v0.4.29/APMM-0.4.29-windows-x86_64.msi) |

旧版自动更新使用 [兼容包](https://github.com/qwqqvq123456/astral-party-mod-manager-assets/releases/tag/v0.4.29)，每个发行包附带 ".sha256" 校验文件。

## 原图预览

[完整 preview-v6 预览包](https://github.com/qwqqvq123456/astral-party-mod-manager-assets/releases/tag/preview-legacy)使用质量 50 的有损 WebP，保留原图尺寸和透明通道。当前客户端读取 "preview-manifest-v5.json"，旧客户端继续读取对应的固定资源集合清单 "preview-manifest-v4.json" 或 "preview-manifest.json"。

预览版本独立于应用版本。本轮核验并压缩 384 张游戏 3.3.0 的来源 PNG，复用 3710 张已发布预览及 0 张旧兼容预览。来源缓存只覆盖部分内容，未取得名称的资源按编号展示。

## 目录

- `releases/<版本>/windows-x86_64/`：标准应用发行。
- `releases/<版本>/compatibility/`：旧程序升级兼容包。
- `bundles/preview-v6/`：当前完整资源预览包。
- `screenshots/<版本>/`：界面展示图，与原图预览包分别维护。
- `workshop/`：签名工坊目录和作品资源。

根目录四份 JSON 是客户端固定读取入口。`releases/`、`bundles/` 中既有的平铺文件只保留旧直链兼容，不再作为新标准包的发布位置。旧文件保持原摘要，避免旧清单或下载中断恢复失效。

## 独立资源索引

在 APMM 0.4.29 及以后版本的“设置 → 资源索引”检查和更新资料。当前签名清单为 [resource-index/release.json](resource-index/release.json)，资料 ZIP 位于 [20261211](resource-index/20261211/)。资料与程序、预览图分别更新；索引包不包含插件或图片。
