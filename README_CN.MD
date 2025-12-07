[English](README.md) / [日本語](README.ja.md) / [中文](README_CN.MD)

---

# Cubism Web 示例

这是显示由 Live2D Cubism Editor 输出的模型的应用程序示例实现。

它与 Cubism Web Framework 和 Live2D Cubism Core 结合使用。


## 许可证

在使用此 SDK 前，请查看[许可证](LICENSE.md)。


## 注意事项

在使用此 SDK 前，请查看[注意事项](NOTICE.md)。


## 与 Cubism 5 新功能和以前版本的 Cubism SDK 的兼容性

此 SDK 与 Cubism 5 兼容。
关于 SDK 与 Cubism 5 编辑器新功能的兼容性，请参阅[此处](https://docs.live2d.com/en/cubism-sdk-manual/cubism-5-new-functions/)。
关于与以前版本的 Cubism SDK 的兼容性，请参阅[此处](https://docs.live2d.com/en/cubism-sdk-manual/compatibility-with-cubism-5/)。



## 目录结构

```
.
├─ .vscode          # Visual Studio Code 的项目设置目录
├─ Core             # 包含 Live2D Cubism Core 的目录
├─ Framework        # 包含渲染和动画功能等源代码的目录
└─ Samples
   ├─ Resources     # 包含模型文件和图像等资源的目录
   └─ TypeScript    # 包含 TypeScript 示例项目的目录
```


## 用于 Web 的 Live2D Cubism Core

用于加载模型的库。

此仓库不管理 Cubism Core。
请从[这里](https://www.live2d.com/download/cubism-sdk/download-web/)下载 Web 版 Cubism SDK，并复制 Core 目录中的文件。


## 开发环境搭建

1. 安装 [Node.js] 和 [Visual Studio Code]
1. 在 Visual Studio Code 中打开**此 SDK 的顶级目录**并安装推荐的扩展
    * 除了弹出通知外，您还可以从 Extensions 选项卡输入 `@recommended` 来查看其他推荐项

### 示例演示的操作检查

在命令面板（*View > Command Palette...*）中输入 `>Tasks: Run Task` 来显示任务列表。

1. 从任务列表中选择 `npm: install - Samples/TypeScript/Demo` 来下载依赖包
1. 从任务列表中选择 `npm: build - Samples/TypeScript/Demo` 来构建示例演示
1. 从任务列表中选择 `npm: serve - Samples/TypeScript/Demo` 来启动用于操作检查的简单服务器
1. 在浏览器的 URL 栏中输入 `http://localhost:5000` 进行访问
1. 从命令面板输入 `>Tasks: Terminate Task` 并选择 `npm: serve` 来终止简单服务器

有关其他任务，请参见示例项目的 [README.md](Samples/TypeScript/README.md)。

注意：调试设置在 `.vscode/tasks.json` 中描述。

### 项目调试

在 Visual Studio Code 中打开**此 SDK 的顶级目录**并按 *F5* 键启动 Chrome 调试器。

您可以在 Visual Studio Code 中放置断点，与 Chrome 浏览器结合进行调试。

注意：调试设置在 `.vscode/launch.json` 中描述。


## SDK 手册

[Cubism SDK 手册](https://docs.live2d.com/cubism-sdk-manual/top/)


## 更新日志

示例 : [CHANGELOG.md](CHANGELOG.md)

框架 : [CHANGELOG.md](Framework/CHANGELOG.md)

核心 : [CHANGELOG.md](Core/CHANGELOG.md)


## 开发环境

### Node.js

* 24.0.1
* 22.15.0


## 运行环境

| 平台 | 浏览器 | 版本 |
| --- | --- | --- |
| Android | Google Chrome | 136.0.7103.87 |
| Android | Microsoft Edge | 136.0.3240.50 |
| Android | Mozilla Firefox | 138.0.2 |
| iOS / iPadOS | Google Chrome | 136.0.7103.91 |
| iOS / iPadOS | Microsoft Edge | 136.0.3240.61 |
| iOS / iPadOS | Mozilla Firefox | 138.1 |
| iOS / iPadOS | Safari | 18.4 |
| macOS | Google Chrome | 136.0.7103.93 |
| macOS | Microsoft Edge | 136.0.3240.64 |
| macOS | Mozilla Firefox | 138.0.1 |
| macOS | Safari | 18.4 |
| Windows | Google Chrome | 136.0.7103.93 |
| Windows | Microsoft Edge | 136.0.3240.64 |
| Windows | Mozilla Firefox | 138.0.1 |

注意：您可以通过运行 `./Samples/TypeScript/Demo/package.json` 的 `serve` 脚本来启动用于操作检查的服务器。


## 贡献

有许多方式可以为项目做出贡献：记录错误、在此 GitHub 上提交拉取请求，以及在 Live2D 社区报告问题和提出建议。

### 分叉和拉取请求

我们非常感谢您的拉取请求，无论是修复、改进还是新功能。但是请注意，包装器被设计得尽可能轻量级和浅层，因此应该只进行错误修复和内存/性能改进。为了保持主仓库尽可能干净，请根据需要创建个人分叉和功能分支。

### 错误

我们定期在 Live2D 社区检查问题报告和功能请求。在提交错误报告之前，请在 Live2D 社区搜索看是否已经发布了该问题报告或功能请求。如果您发现您的问题已存在，请发表相关评论并添加您的反应。

### 建议

我们也对您对 SDK 未来的反馈感兴趣。您可以在 Live2D 社区提交建议或功能请求。为了使这个过程更有效，我们要求您包含更多信息来帮助更清楚地定义它们。


## 论坛

如果您想在用户之间就如何使用 Cubism SDK 提出建议或询问问题，请使用论坛。

- [Live2D Creator's Forum](https://community.live2d.com/)
- [Live2D 官方创作者论坛](https://creatorsforum.live2d.com/)

## 示例模型说明

当前示例包含了多个预设的 Live2D 模型，包括 Haru、Hiyori、Mark、Natori、Rice、Mao 和 Wanko。

### 默认模型

示例默认加载的第一个模型是 Haru。这是因为 [ModelDir](file:///d:/develop/Live2D/CubismSdkForWeb-5-r.4/Samples/TypeScript/Demo/src/lappdefine.ts#L46-L54) 数组中的第一个元素是 'Haru'。可以通过修改 [Samples/TypeScript/Demo/src/lappdefine.ts](file:///d:/develop/Live2D/CubismSdkForWeb-5-r.4/Samples/TypeScript/Demo/src/lappdefine.ts) 文件中的 [ModelDir](file:///d:/develop/Live2D/CubismSdkForWeb-5-r.4/Samples/TypeScript/Demo/src/lappdefine.ts#L46-L54) 数组顺序来更改默认模型。

> 注意：直接修改 [_sceneIndex](file:///d:/develop/Live2D/CubismSdkForWeb-5-r.4/Samples/TypeScript/Demo/src/lapplive2dmanager.ts#L188-L188) 的初始值无法永久改变默认模型，因为该值在 [LAppLive2DManager](file:///d:/develop/Live2D/CubismSdkForWeb-5-r.4/Samples/TypeScript/Demo/src/lapplive2dmanager.ts#L23-L196) 实例化时会被重置为 0。

### 模型切换

有两种方式可以切换模型：

1. **修改默认模型**：
   - 修改 [ModelDir](file:///d:/develop/Live2D/CubismSdkForWeb-5-r.4/Samples/TypeScript/Demo/src/lappdefine.ts#L46-L54) 数组中的模型顺序，将想要作为默认的模型放在数组首位

2. **运行时切换**：
   - 在示例运行时，点击右上角的齿轮图标可以循环切换模型
   - 也可通过编程方式调用 `nextScene()` 或 `changeScene(index)` 方法切换到指定模型

### 添加新模型

要添加自己的模型：

1. 将模型文件夹放入 [Samples/Resources](file:///d:/develop/Live2D/CubismSdkForWeb-5-r.4/Samples/Resources) 目录
2. 在 [ModelDir](file:///d:/develop/Live2D/CubismSdkForWeb-5-r.4/Samples/TypeScript/Demo/src/lappdefine.ts#L46-L54) 数组中添加对应模型文件夹的名称
3. 确保模型文件夹内包含正确命名的 `.model3.json` 文件（应与文件夹同名）
