# 夏灵犀非官方更新模组

![夏灵犀非官方更新模组](site/readme-banner.zh-CN.jpg)

[한국어](README.md) | **简体中文** | [繁體中文](README.zh-TW.md) | [日本語](README.ja.md)

让夏灵犀的故事更加丰富的模组。
《活侠传》是 Obb Studio 的游戏，特此声明本模组并非官方作品，而是非官方同人模组。

**下载页面：https://haryeongseo-mod.github.io/HaRyeongSeoEnhanced/**

## 模组内容

- 与夏灵犀相识、加深缘分的约55万字专属剧情与结缘路线
- 新战斗、战斗背景与群战技能
- 新武学秘籍、道具与专属技能
- 新角色与新表情等

## 安装

1. 在[最新版本](https://github.com/haryeongseo-mod/HaRyeongSeoEnhanced/releases/latest)页面下载 `HRS-Installer.exe`。
2. 关闭《活侠传》后运行安装程序。
3. 确认游戏文件夹后点击「安装」。安装程序会自动下载并安装最新版本。
4. 启动游戏。

安装程序默认显示韩文。在窗口右上角的「언어 / Language」中选择「简体中文」或「繁體中文」即可切换。

如果安装程序无法下载，请在同一页面下载 `HaRyeongSeoEnhanced.zip`，**完整解压后**运行其中的「하령서 모드 설치기.exe」。

如果出现「Windows 已保护你的电脑」，请点击「更多信息」，再点击「仍要运行」。如果提示无法写入游戏文件夹，请右键点击安装程序，选择「以管理员身份运行」。

## 更新与卸载

- 更新：再次运行安装程序，点击「更新」。v1.3.0 之前的安装程序仍可使用，但新版安装程序只下载有变动的文件，建议重新下载。
- 卸载：在安装程序中点击「卸载」。存档不会被删除。

## 其他语言

目前韩语以外的语言仍在持续改进中。欢迎社区的各位踊跃参与。

填写翻译文件后，模组文字就会显示为该语言：

1. 打开游戏文件夹中的 `mods\HaRyeongSeoEnhanced\Locale\`，进入对应语言的文件夹：`zh-CN` 简体中文，`zh-TW` 繁体中文，`ja` 日语，`en` 英语。
2. 在 `Strings.csv` 的 `translation` 列填写译文，`korean` 列是韩语原文。`LuaText.csv` 里是人物名字等短文本。
3. 以 UTF-8 格式保存 CSV，然后启动游戏。留空的格子会显示韩语原文。游戏运行中修改也会从下一句开始生效。

模组会按游戏语言自动选择文件夹，装有日语或英语补丁时使用 `ja` 或 `en`。如需手动指定，请在 `BepInEx\config\hrs.modlocale.cfg` 中设置 `Language`，例如 `Language = zh-CN`。详细说明见 [Locale/README.md](Locale/README.md)。

译文文件的原件位于本仓库的 [Locale](Locale) 文件夹。更新模组时 `Locale` 文件夹会被替换，请另行保存译文。欢迎通过 [Pull Request](https://github.com/haryeongseo-mod/HaRyeongSeoEnhanced/pulls) 提交译文，我们会收录到下一个版本。如果不方便提交 PR，也可以在 [Issues](https://github.com/haryeongseo-mod/HaRyeongSeoEnhanced/issues) 上传 CSV 文件。

## 注意事项

- 本模组规模较大，与其他模组同时使用可能出现问题。在安装程序中勾选的其他模组会在安装时移到回收站。
- 建议开始新游戏。

## 游戏提示

1. 第一年六月前往厨房
2. 之后在后山打工
3. 前往崆峒派游学

按这个顺序进行，就能体验夏灵犀路线！

## 关于 AI 的使用

- 本模组在代码编写及部分图片、视频制作中借助了 AI。
- 不会用 AI 生成的内容替换原版游戏的图片、音乐和台词。
- 原版的剧情内容全部完整保留在游戏中，本模组新增与夏灵犀相关的剧情。
- 如制作方提出要求，可能会修改内容或停止发布。

## 遇到问题

请在 [Issues](https://github.com/haryeongseo-mod/HaRyeongSeoEnhanced/issues) 留言，并附上游戏文件夹中的 `BepInEx\LogOutput.log` 文件，这对查找原因很有帮助。

## 第三方程序

安装文件包含 BepInEx、Binarizer 插件和 NAudio。各自的许可证位于安装文件的 `licenses` 文件夹中。

## 关于本仓库

本仓库只存放下载页面、译文文件和发布版本。下载页面位于 `site` 文件夹，译文文件位于 `Locale` 文件夹。模组本体的源代码不公开。
