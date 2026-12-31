# jinc 插件市场

[下载 jinc 桌面](https://github.com/DXX-JINC/jinc-desktop/releases/latest) · [插件面板](https://github.com/DXX-JINC/jinc-plugin-panel/) · [申请接入开源项目](https://github.com/DXX-JINC/jinc-plugins/issues/new?template=plugin-request.md) · [社区上架审核](REVIEW.md)

## 下载与安装

| 组件 | 版本 | 如何使用 |
| --- | --- | --- |
| [jinc 插件面板](https://github.com/DXX-JINC/jinc-plugin-panel/releases/tag/v0.2.6) | 0.2.6 | 桌面 0.2.6 已内置，旧版用户请先升级桌面 |
| [Jinc Battery](https://github.com/DXX-JINC/jinc-plugins/releases/tag/v0.2.2) | 0.2.2 | 在插件市场安装，补充蓝牙设备电量 |
| [插件许愿墙](https://github.com/DXX-JINC/jinc-plugins/releases/tag/v0.2.2) | 0.2.2 | 在插件市场安装，提交接入建议 |

普通插件包无需解压。通过 **设置 → 插件 → 安装本地插件** 导入。电量插件包内含 Octans 2.1.31 对应源码及许可。许愿墙源码见同一发行页的 WishWall-0.2.2-source.zip。

## 本地二进制插件

桌面 0.2.6 已内置新版面板。在设置 → 插件 → 本地二进制插件中导入 `.jincbin`。本地作者签名不代表官方审核。开发者模式默认关闭，仅在开启后允许手动安装未签名包。二进制插件可用当前用户权限访问文件和网络，请只安装可信插件。

## 两种目录分别做什么

- **官方组件**　点击“检查插件市场”获取 `catalog.json`。该目录为旧桌面保留面板 0.2.3，已使用 0.2.6 的用户无需降级。
- **社区文字卡片**　点击“检查社区更新”读取 `catalog-v2.jincplugin`，或下载后选择“导入离线审核目录”。这个文件是目录，不是单个插件。首版目录为空，后续通过审核的卡片会在这里显示。

本地安装文字卡片无需上架。作者可以自行分发，用户决定展示位置。希望公开上架的开发者请先阅读[审核流程](REVIEW.md)。[桌面 0.2.6 完整源码](https://github.com/DXX-JINC/jinc-desktop/releases/download/v0.2.6/jinc-0.2.6-source.zip) 包含 SDK、示例和打包助手源码。

## 插件许愿墙

先[查找已有建议](https://github.com/DXX-JINC/jinc-plugins/issues?q=is%3Aissue)，相同需求可以点赞或补充使用场景。新建议请使用[插件申请模板](https://github.com/DXX-JINC/jinc-plugins/issues/new?template=plugin-request.md)，保留标题开头的「[插件]」。使用许愿墙插件时，仓库填写 DXX-JINC/jinc-plugins。

建议会公开显示。请勿提交密钥、设备标识、个人路径或包含隐私的截图。提交建议不会触发下载、安装或自动打包。

## 致谢与来源

感谢 [Vitro Desktop](https://github.com/shiyi-0x7f/vitro-desktop)、[Atrium Desktop](https://github.com/wynter-yaxley/atrium-desktop)、[Octans](https://github.com/s0ng1v/Octans) 和 [AirFlash](https://github.com/Ding-Kyoma/AirFlash) 的开发者及贡献者。Jinc Battery 基于 Octans 适配，AirFlash 仍在接入计划中。各项目保留原许可证与版权声明。面板源码及许可见 [jinc-plugin-panel](https://github.com/DXX-JINC/jinc-plugin-panel)。
