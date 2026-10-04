# HSAuth : HowSAuth

更安全 · 更高级 · 更便捷 | wiki: [Meversation](https://github.com/Meversatin) | Author: [HowSberban](https://github.com/HowSberban)

------------------------------------------------------------------------------------------

> [!IMPORTANT]
> 该插件经过一段时间的测试，但无法完全保证稳定性和安全性，如遇到问题请创建一个 issue，开发者将在2~3个非工作日内解决。(issue 格式详见：[Issue规范](https://github.com/HowSberban/HowSAuth/wiki/issue))
<!--TODO: 补全 Wiki-->

## 快速开始

该插件基于 PaperAPI 打造，适配 Paper/Folia/Canvas 等多个插件端，除列出服务端外均未进行长期测试，后期跟进。

> [!WARNING]
>
> 我们为 Folia 进行了"珍珠保留"方面的特殊适配，目前仍处于实验阶段，由于 Folia 珍珠无法被完全监控，所以无法保证其能够正常工作，如果遇到问题请在 issue 附上 debug 日志及环境、复现过程，我们将优先处理此类 issue.

### 安装

如需使用本插件，您需要在 **Releases** 找到最新的发行版，展开 **Assets** 下载与您服务端版本匹配的jar文件，具体取决于 HowSberban 后续的更新方式。

![1.1-Releases界面](https://raw.githubusercontent.com/wiki/HowSberban/HowSAuth/images/releases.png)

由于我们依赖**PacketEvents**完成正版验证，所以您需要安装PacketEvents作为前置。

- `[PacketEvents](https://github.com/retrooper/packetevents)` 必选依赖 提供正版验证与背包保护的数据包拦截

- `[PlaceholderAPI](https://www.spigotmc.org/resources/placeholderapi.6245/)` 可选依赖 提供登录状态变量

随后关闭服务端将下载的 jar 文件放入服务端根目录 `plugins` 文件夹下，重启服务端即可。

若遇到任何关于本插件的控制台报错，请创建一个 issue 并附上日志或控制台截图，完整的信息可以帮助我们快速解决问题。

### 配置

> [!WARNING]
> 如果您不清楚此配置项的作用，请勿轻易修改配置项！

首次运行该插件后，配置文件会生成在 `~/plugins/HowSAuth` 下

![1.2-配置](https://raw.githubusercontent.com/wiki/HowSberban/HowSAuth/images/config.yml.png)

我们对配置文件作了详细中文注释，无需查阅对照表。

目前该插件内置了2种语言(`zh_cn`, `en_us`)，如果您需要让其支持更多语言，您需要自行制作一份 `语言编号.properties` 放入 `lang` 目录中

