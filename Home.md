欢迎来到 **bilibili-comment-filter** wiki！

一个用于屏蔽 B 站评论区关键词的油猴脚本，支持可视化设置、分词作用域、自定义主题。

## 📑 目录

- [快速开始](#快速开始)
- [功能一览](#功能一览)
- [使用指南](#使用指南)
- [工作原理](#工作原理)
- [版本历史](#版本历史)
- [常见问题](#常见问题)
- [反馈与贡献](#反馈与贡献)

---

## 快速开始

1. 浏览器安装 [Tampermonkey](https://www.tampermonkey.net/)（油猴）扩展
2. 点击安装最新版脚本：[v5.1](https://github.com/subvol/bilibili-comment-filter/releases/latest)
3. 打开任意 B 站视频页，左侧会出现粉色圆形悬浮按钮，点击即可打开设置面板

> 支持页面：视频页（`/video/`）、番剧页（`/bangumi/`）、动态页（`t.bilibili.com`）

## 功能一览

| 功能 | 说明 |
|---|---|
| 关键词屏蔽 | 评论中含屏蔽词即隐藏，支持多条词 |
| 分词作用域 | 每条词可单独设置「全部 / 仅评论内容 / 仅用户名」 |
| 屏蔽方式 | 直接隐藏 或 模糊显示（点击可查看原文） |
| 可视化面板 | 无需改代码，全部操作在面板完成 |
| 自定义主题 | 主色 / 背景 / 文字颜色自由搭配 |
| 自定义图标 | 悬浮按钮支持 base64 图片或任意 emoji |
| TXT 导入导出 | 屏蔽词一键备份、迁移 |

## 使用指南

### 添加屏蔽词

1. 点击左侧悬浮按钮打开面板
2. 在输入框输入关键词，右侧选择作用域，回车或点「添加」
3. 对应评论立即消失，无需刷新

### 作用域说明

- **全部**：评论任何位置（正文、用户名等）出现该词即屏蔽，最稳妥
- **仅内容 / 仅用户名**：依赖 B 站用户名组件结构区分，若不生效请改为「全部」兜底

### 导入导出

- 导出的 TXT 每行一条，格式为 `关键词|scope`（如 `大肥鱼|both`）
- 导入时自动去重；不带 `|` 的行默认作用域为「全部」

## 工作原理

脚本采用 **v4.3 内核**：深度遍历页面所有文本节点（穿透 Shadow DOM），
命中关键词后向上查找评论容器（`bili-comment-thread-renderer` / `bili-comment-reply-renderer`）并隐藏。

这种「从文本向上找容器」的方式不依赖 B 站评论组件的内部结构，站点改版也不容易失效。

## 版本历史

| 版本 | 状态 | 说明 |
|---|---|---|
| [v5.1](https://github.com/subvol/bilibili-comment-filter/blob/main/release-notes/v5.1.md) | ✅ 当前版本 | v4.3 内核 + 全部新功能，修复 v5.0 失效问题 |
| v5.0 | ⚠️ 已废弃 | 存在无法屏蔽的 bug，请勿使用 |
| v4.3 | 旧版稳定 | 功能较少但扫描可靠，v5.1 的内核来源 |

详见 [release-notes](https://github.com/subvol/bilibili-comment-filter/tree/main/release-notes) 目录。

## 常见问题

**Q：屏蔽词加了但评论没消失？**

先滚动到评论区让评论加载出来；仍不生效则按 F12 打开控制台，运行：

bwDebug()

把输出连同出问题的视频链接一起发到 [Issues](https://github.com/subvol/bilibili-comment-filter/issues)。

**Q：悬浮按钮找不到？**

确认油猴扩展已启用、脚本已开启，且当前页面是视频/番剧/动态页。

**Q：屏蔽词会同步到其他浏览器吗？**

不会。词表存储在本地油猴存储中，换设备请用「导出 TXT / 导入 TXT」迁移。

## 反馈与贡献

- 🐛 发现问题 → [提 Issue](https://github.com/subvol/bilibili-comment-filter/issues)（附 `bwDebug()` 输出和视频链接）
- 💡 功能建议 / 交流 → [Discussions](https://github.com/subvol/bilibili-comment-filter/discussions)
- 🔧 欢迎提 PR，修复、新功能、文档改进都接受

> ⏰ 作者是初三学生，临近中考，基本只有周末有时间，回复可能延迟几天；
> 本脚本代码主要由 GLM 开发，作者负责需求、测试和迭代方向。


