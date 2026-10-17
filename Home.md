# 张翼（Spread the Pinions）Wiki

> [English version](Home-EN) ｜ 中文版（本页）

游戏设计陪练：九个游戏设计 skill ＋ 一个本地工作台。你给它方向，它反复告诉你「可以做什么、**不做什么**、先验证什么」。

> 本 Wiki 只做导航与常见问题，不复制正文。**功能说明以仓库内文档为准**；两边不一致时，以仓库内文档为准，并欢迎提 Issue 指出。

## 第一次来？按这个顺序看

1. **[产品说明书](https://github.com/aph199686/zhangyi-studio/blob/main/docs/产品说明书.md)**——第一次使用者说明的事实源，最完整。
2. **[中文 README](https://github.com/aph199686/zhangyi-studio/blob/main/README.md)** ｜ **[English README](https://github.com/aph199686/zhangyi-studio/blob/main/README_EN.md)**
3. **[最新发行版 V1.1（更新说明）](https://github.com/aph199686/zhangyi-studio/releases/tag/v1.1.0)**——裁决档案墙与分享卡、引擎核验清单、守护式启动器与一键安装器。

## 下载与安装

- **GitHub（MIT 开源）**：https://github.com/aph199686/zhangyi-studio ——打包下载用 Release 页自动生成的 **Source code (zip / tar.gz)**。
- **国内镜像 CNB（打开快）**：https://cnb.cool/AphroZhang/zhangyi-studio ——可浏览与 git 克隆。
- **Agensi（国际 skill 市场，免费上架中）**：https://www.agensi.io/skills/zhangyi-game-design-kickoff
- **一键安装（Windows）**：用仓库里的 [`tools/install.ps1`](https://github.com/aph199686/zhangyi-studio/blob/main/tools/install.ps1)。先下载看一眼再执行；有 git 走 CNB 克隆，无 git 走 GitHub zip；加 `-Shortcut` 可顺带建桌面快捷方式。

## 常见问题（FAQ）

**需要什么环境？**
Windows ＋ PowerShell 5.1+；工作台需要 Node.js（安装器会检测并打印提示，不替你安装系统级软件）。macOS／Linux 暂无一行安装。

**我的项目数据会被上传吗？**
不会。工作台是本地服务（127.0.0.1）；裁决书分享卡在本地生成 PNG，不上传、不联网。只有安装本体时才需要联网下载。

**CNB 镜像能直接下载 zip 吗？**
不能。CNB 只用于浏览与 git 克隆；打包下载请用 GitHub Release 页的 Source code。

**它是"一句话生成游戏"的工具吗？**
不是。它是陪练：每次评审给「过／缓／否」的裁决、输出末尾写诚实声明、按证据四级推进（构建通过 → 实际运行 → 从头玩通 → 真人试玩），不承诺生成完整游戏。

**Wiki 和仓库文档不一样时信谁？**
以仓库内 `docs/产品说明书.md` 与 README 为准。发现不一致，欢迎到 [Issues](https://github.com/aph199686/zhangyi-studio/issues) 指出。
