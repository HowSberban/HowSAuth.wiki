# HSAuth : HowSAuth

更安全 · 更高级 · 更便捷 | wiki: [@Meversation](https://github.com/Meversatin) | Author: [@HowSberban](https://github.com/HowSberban)

---

> [!IMPORTANT]
> 该插件经过一段时间的测试，但无法完全保证稳定性和安全性，如遇到问题请创建一个 issue，开发者将尽力解决。(issue 格式详见：[Issue规范](https://github.com/HowSberban/HowSAuth/wiki/issue))
<!--TODO: 补全 Wiki-->

## 快速开始

该插件使用 PaperAPI，适配基于 Paper/Folia 的插件端，目前除列出的服务端外均未进行长期测试，后期跟进。
<!--关于珍珠的问题应当放到珍珠的 wiki 中-->

### 安装

如需使用本插件，您需要在 **Releases** 找到最新的发行版，展开 **Assets** 下载与您服务端版本匹配的jar文件。

![1.1-Releases界面](https://raw.githubusercontent.com/wiki/HowSberban/HowSAuth/images/releases.png) 
> 此图片中的版本已过期，仅作为示范

由于我们依赖 **PacketEvents** 完成部分功能，所以您需要安装 PacketEvents 作为前置。

- [PacketEvents](https://github.com/retrooper/packetevents) 必需依赖 提供正版验证与背包保护的数据包拦截 
- [PlaceholderAPI](https://www.spigotmc.org/resources/placeholderapi.6245) 可选依赖 提供登录状态变量

将下载的 jar 文件放入服务端根目录 `plugins` 文件夹下，启动服务端即可。

若遇到任何关于本插件的错误，请创建一个 issue 并附上日志/截图，完整的信息可以帮助我们快速解决问题。

### 配置

> [!WARNING]
> 如果您不清楚一些配置项的作用，请勿轻易修改！

首次运行该插件后，配置文件 `config.yml` 会生成在 `./plugins/HowSAuth` 目录下

![1.2-配置文件目录](https://raw.githubusercontent.com/wiki/HowSberban/HowSAuth/images/config.yml.png)

我们对配置文件作了详细中文注释，无需查阅对照表。

目前该插件内置了2种语言(`zh_cn`, `en_us`)，如果您需要让其支持更多语言，请自行制作对应语言的文件 `语言编号.properties` 放入 `./plugins/HowSAuth/lang` 目录中

