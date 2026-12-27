# 隆德齐 Minecraft 演出模组

在村庄或野外找到舞厅，看隆德齐在村民面前打碟。也可以自己搭台，从一支话筒开始演出。支持 Minecraft Java 版，模组由 AI 辅助制作。

![隆德齐在混音台前表演，村民围在舞台两侧](docs/live-dj.png)

*1.0.0 正式版实机截图 · Minecraft 26.2 Fabric · IterationT 3.2.0 光影 · 使用模组内置舞厅模板布景。光影可选，普通画面中的灯光和雾气会有差异。*

## 怎么开始演出？

- **直接看演出**　在主世界探索新生成的村庄和野外区块。开启作弊或拥有 OP 权限时，可用 `/longdeqi hall` 查找并传送到舞厅，用 `/longdeqi hall cancel` 取消查找。
- **创造模式试演**　在平地放好「话筒与支架」，留出站位和通道，在旁边用「隆德齐刷怪蛋」生成角色。空手右键话筒控制开演或暂停。如果他已经走向话筒，等他站定开唱即可。
- **想看打碟**　混音台下方需要两块并排的垫块，人物站在后方低一格的地面上。把话筒放在台前，附近的村民和舞台射灯就能参与完整演出。

**普通右键人物会打开交易。** 想控制表演，请潜行右键人物，或站直后空手右键设备。潜行右键设备会拆除它。

[查看摆放示意、合成配方和常见问题](docs/玩法指南.md)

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

当前三个发布页的 **Assets** 各提供一个 JAR。GitHub 自动生成的 Source code 压缩包只含仓库中的说明和图片，这三个版本均未附带完整模组源码。

## 反馈与素材

遇到问题请在 [Issues](https://github.com/abcdefg625911-max/longdeqi/issues) 留下游戏版本、加载器、模组版本、光影设置和复现步骤。具体测试环境见[验证记录](docs/验证记录.md)。

本仓库不附带自定义许可证，素材来源与权利说明见[素材来源](docs/素材来源.md)。
