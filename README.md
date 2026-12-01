> ## 星穹旅驿出品 · Chaos Survival Project
> 
> 本插件/模组由 **星穹旅驿（Chaos Survival Project）** 团队开发维护。
> 遇到问题或有功能建议？请到 **GitHub** 提交 Issue 反馈，我们会尽快处理。
> This plugin/mod is developed by **星穹旅驿 (Chaos Survival Project)**. Found a bug or have a suggestion? Please report it on [GitHub Issues](https://github.com/ChaosSurvivalProject/mcMMO/issues).
> 
> 🔗 GitHub 仓库 / Repo: [https://github.com/ChaosSurvivalProject/mcMMO](https://github.com/ChaosSurvivalProject/mcMMO) ｜ 反馈 / Issues: [https://github.com/ChaosSurvivalProject/mcMMO/issues](https://github.com/ChaosSurvivalProject/mcMMO/issues)

---

> # ⚠️ 已停更 / DEPRECATED
>
> **本仓库已停止更新，不再维护。** 这是一个从上游 fork 的庞大工程（682 个类、数十个 YAML、零自动化测试），
> 存在兼容性差、perk 靠权限节点堆砌、缺少反刷机制等残次问题，已不宜继续使用。
>
> ✅ **RPG 技能玩法已被重写合并进 [StarRealm](https://github.com/ChaosSurvivalProject/StarRealm)**：
> 纯 Java 领域层实现 14 项技能（线性/指数经验曲线、等级上限、perk 倍率、单次经验上限反刷），
> 并**全新设计了一套 70+ 项成就体系**（11 分类、稀有度、前置条件、成就点与 8 级称号），
> 与国家的阵营/领土/签到/聊天/地图等系统全联动，服务端权威、可测试、可持续维护。
>
> 请前往 👉 **https://github.com/ChaosSurvivalProject/StarRealm** 获取正式版本与可下载生成物（Releases）。
> 本仓库仅作历史存档，不再接受 Issue 与合并请求。

---

# mcMMO
The #1 RPG Mod for Minecraft

## Useful URLs
Website: http://www.mcmmo.org

Spigot Resource: https://spigot.mcmmo.org

Polymart Resource: https://polymart.org/product/727/mcmmo

Wiki: https://wiki.mcmmo.org/

## API
If you are using maven, you can add mcMMO API to your plugin by adding it to pom.xml like so...

```
<repository>
    <id>neetgames</id>
    <url>https://nexus.neetgames.com/repository/maven-releases/</url>
</repository>
```
```
<dependency>
    <groupId>com.gmail.nossr50.mcMMO</groupId>
    <artifactId>mcMMO</artifactId>
    <version>put-the-version-here</version>
</dependency>
```
### Builds
Currently, you can obtain our builds via Spigot or Polymart:

http://spigot.mcmmo.org

https://polymart.org/resource/mcmmo.727

### Brief Description
The goal of mcMMO is to take core Minecraft game mechanics and expand them into an extensive and quality RPG experience. Everything in mcMMO has been carefully thought out and is constantly being improved upon. Currently, mcMMO adds fourteen unique skills to train and level in. Each of these skills is highly customizable through our configuration files, allowing server admins to tweak mcMMO to best suit the needs of his or her server. Know that the mcMMO team is dedicated to providing an ever-evolving experience, and that we carefully read all feedback and bug reports in order to evaluate and balance the mechanics of mcMMO in every update.

## About the Team
In December 2018, the original author and creator of mcMMO (nossr50) returned and took over the role of project lead once again, to develop and improve mcMMO.

#### Current mcMMO Devs
[![nossr50](http://www.gravatar.com/avatar/f2ee41eedfd645fb4a3a2c8f6cb1b18c.png)](https://github.com/nossr50)

### Former team members
[![gmcferrin](http://www.gravatar.com/avatar/b64c52daf25d206b27650788b5813b7b.png)](https://github.com/gmcferrin)
[![kashike](https://secure.gravatar.com/avatar/b5e86d6d443b957fd5cdee55501f3799.png)](https://github.com/kashike)
[![electronicboy](https://secure.gravatar.com/avatar/44759c38d311ce09596de6a2d5b88036.png)](https://github.com/electronicboy)
[![t00thpick1](http://www.gravatar.com/avatar/ee23c7794a0c40120c3474287c7bce06.png)](https://github.com/t00thpick1)
[![bm01](http://www.gravatar.com/avatar/ec8146f5358177f12e9a252271bbc391.png)](https://github.com/bm01)
[![Glitchfinder](http://www.gravatar.com/avatar/5aa4cce22f72ae9c002ecec30f061d00.png)](https://github.com/Glitchfinder)
[![NuclearW](http://www.gravatar.com/avatar/90926bdcf1c8a75918df5ea5fa801ce6.png)](https://github.com/NuclearW)
[![shatteredbeam](http://www.gravatar.com/avatar/cad3b5d7d39cf5387afb87f494389610.png)](https://github.com/shatteredbeam)
[![TfT_02](http://www.gravatar.com/avatar/b8914f9970e1f6ffd5281ce4770e20a7.png)](https://github.com/TfT-02)
[![riking](https://1.gravatar.com/avatar/aca9f37e569ac3a63929920035a91ba4.png)](https://github.com/riking)
[![TheYeti](https://i.imgur.com/tzFrxdo.png)](https://github.com/TheYeti)

#### Folia Contributors
[<img src="https://github.com/HSGamer.png" width=80 alt="HSGamer">](https://github.com/HSGamer)
[<img src="https://github.com/TechnicallyCoded.png" width=80 alt="TechnicallyCoded">](https://github.com/TechnicallyCoded)
[<img src="https://github.com/Yomamaeatstoes.png" width=80 alt="Yomamaeatstoes">](https://github.com/Yomamaeatstoes)
[<img src="https://github.com/Rockyers.png" width=80 alt="Rockyers">](https://github.com/Rockyers)

## Compiling

mcMMO uses Maven to manage dependencies, packaging, and shading of necessary classes; Maven is required to compile mcMMO. It is recommended to always use the latest version of maven.

The typical command used to build mcMMO is: `mvn clean install`

https://spigot.mcmmo.org for more up to date information.

## Downloads

https://www.spigotmc.org/resources/official-mcmmo-original-author-returns.64348/

https://polymart.org/resource/mcmmo.727

---

## 🌌 星穹旅驿全家桶 / Chaos Survival Project

> 本插件/模组由 **星穹旅驿（Chaos Survival Project）** 出品。探索我们的全部开源项目：

- 🌐 **官方网站**：https://chaossurvivalproject.github.io/
- ⭐ **GitHub 组织 / 源码与反馈**：https://github.com/ChaosSurvivalProject
- 📦 **Modrinth 下载（24 项目）**：https://modrinth.com/organization/chaossurvivalproject
- 📖 **MC百科词条**：https://www.mcmod.cn/

遇到问题或有功能建议？请到本仓库的 [Issues](https://github.com/ChaosSurvivalProject/mcMMO/issues) 反馈 —— 星穹旅驿团队倾力维护。

*星穹旅驿出品 · 开源免费 · 欢迎 Star ⭐*
