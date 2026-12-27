# 隆德齐 Minecraft 演出模组

在 Minecraft Java 版的村庄和野外寻找舞厅。台下有村民观众，台上有话筒、混音台和舞台射灯。模组由 AI 辅助制作。

![村民围在混音台两侧，舞台射灯穿过雾气照向舞台](docs/hall-forge-1.20.1.png)

*1.0.0 实机截图 · Minecraft 1.20.1 Forge · SEUS Renewed 1.0.1 光影。不同光影设置下画面会有差异。*

## 下载与安装

三个版本独立更新。按启动器中的 **游戏版本和加载器** 选一行，下载对应的 1.0.0 版 JAR。

| Minecraft | 推荐加载器 | Java | Fabric API | 下载 |
| --- | --- | --- | --- | --- |
| 1.20.1 | Forge 47.4.0+（实测 47.4.26） | 17 | 无需安装 | [下载 JAR](https://github.com/abcdefg625911-max/longdeqi/releases/download/forge-1.20.1-v1.0.0/Longdeqi-Forge-1.20.1-1.0.0.jar) · [发布页](https://github.com/abcdefg625911-max/longdeqi/releases/tag/forge-1.20.1-v1.0.0) |
| 1.21.1 | Fabric Loader 0.16.14+ | 21 | 0.116.17+1.21.1 | [下载 JAR](https://github.com/abcdefg625911-max/longdeqi/releases/download/fabric-1.21.1-v1.0.0/Longdeqi-Fabric-1.21.1-1.0.0.jar) · [发布页](https://github.com/abcdefg625911-max/longdeqi/releases/tag/fabric-1.21.1-v1.0.0) |
| 26.2 | Fabric Loader 0.19.5 | 25 | 0.161.0+26.2 | [下载 JAR](https://github.com/abcdefg625911-max/longdeqi/releases/download/fabric-26.2-v1.0.0/Longdeqi-Fabric-26.2-1.0.0.jar) · [发布页](https://github.com/abcdefg625911-max/longdeqi/releases/tag/fabric-26.2-v1.0.0) |

1. 把下载的 JAR 放入对应实例的 `mods` 文件夹。同一实例只保留一份隆德齐模组。
2. 使用 Fabric 时，另行安装与游戏版本匹配的 [Fabric API](https://modrinth.com/mod/fabric-api/versions)。Forge 版无需安装 Fabric API。
3. 多人游戏时，客户端和服务器都需要安装匹配的模组和依赖。

[全部发布版本](https://github.com/abcdefg625911-max/longdeqi/releases) · [校验 JAR 的 SHA-256](docs/SHA256-RELEASE.txt) · [安装与更新说明](docs/安装与更新说明.md)

当前三个发布页的 **Assets** 各提供一个 JAR。GitHub 自动生成的 Source code 压缩包只含仓库文档，完整模组源码包未公开附在这些版本中。

## 怎么看演出？

- **找舞厅**　探索新生成的村庄和野外区块。开启作弊或拥有 OP 权限时，输入 `/longdeqi hall` 可查找并传送到舞厅，输入 `/longdeqi hall cancel` 可取消查找。
- **看握麦开场**　只有话筒时，角色开唱后会先握麦表演 10 至 30 秒。
- **看打碟开场**　有混音台时，角色以双手打碟开场，随后切换舞动和打碟动作。射灯和雾气随演出变化。

## 反馈与素材

遇到问题请在 [Issues](https://github.com/abcdefg625911-max/longdeqi/issues) 留下游戏版本、加载器、模组版本、光影设置和复现步骤。具体测试环境见[验证记录](docs/验证记录.md)。

本仓库不附带自定义许可证，素材来源与权利说明见[素材来源](docs/素材来源.md)。
