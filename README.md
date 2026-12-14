# AI-Canvas-Plugin

[AI Canvas](https://github.com/Tenney95/AI-Canvas-tauri) 的插件集合。仓库支持多个插件，每个插件放在独立目录中，包含安装清单、源码、使用说明和许可声明，可以分别安装、更新和准备依赖。

## 插件目录

| 插件 | 目录 | 功能 | 使用说明 |
| --- | --- | --- | --- |
| 视频复刻 | [video-replica](./video-replica/) | 自动分段或手动打点，按原片比例创建可编辑的视频节点，准备提示词、控制视频和音频，供用户手动生成 | [安装与操作](./video-replica/使用说明.md) |

视频复刻支持替换角色和场景的 `@` 引用，共用应用的引用选择器、下拉菜单与时间轴。重新生成的画面由模型决定，不保证逐帧一致。

## 安装

**视频复刻 v0.3.3 需要支持 `video.replicaPrepareOnly` 的 AI Canvas，正式版 v0.11.24 已支持。** 关闭视频复刻面板，在插件市场刷新并更新，再重新打开面板。

上次任务中断后，如果面板只显示进度，请按只读提示核对画布和服务商记录。恢复同一节点的编辑权限需要应用端支持。看到「重新开始」后，点击即可返回编辑，不会自动启动任务。

在支持原生深度模型的 AI Canvas v0.11.25 中，选择下载或取消准备时，插件会显示普通提示。请在主窗口查看下载进度，模型就绪后再次点击“创建分段节点”。

手动安装步骤如下。

1. 从 [v0.3.3 发布页](https://github.com/Tenney95/AI-Canvas-Plugin/releases/tag/video-replica-v0.3.3) 下载并解压 `video-replica-0.3.3.zip`，保留插件目录内的文件结构。
2. 在 AI Canvas 的插件设置中导入插件目录中的 `manifest.json`。视频复刻的入口是 `video-replica/manifest.json`。
3. 按宿主提示完成启用确认，并根据插件使用说明准备所需环境。

安装包已包含构建后的 `ui.js`。在参考视频上选择“视频复刻”，点击“创建分段节点”。默认跟随原片比例，手选比例优先。若模型不支持原片比例，插件会在视觉分析前提示手动选择。进度达到 100% 表示各段节点和提示词已就绪。请在画布检查后逐段手动生成，插件不会自动提交视频或合成成片。

视频复刻使用可信 Python，以当前用户权限运行。使用 ReShot 提取深度和骨架前，需另行准备 Python 依赖和模型权重。开启视觉分析和手动生成视频都可能产生费用。详见插件的[使用说明](./video-replica/使用说明.md)。

## 开发与验证

新增插件在仓库根目录下建立同级目录，并使用独立的插件 ID 和版本号。根目录维护插件索引，插件之间不嵌套，也不共用安装清单。当前目录结构如下：

```text
AI-Canvas-Plugin/
├── README.md
├── LICENSE
└── video-replica/
    ├── manifest.json
    ├── main.py
    ├── src/ui.js
    ├── ui.js
    ├── tools/
    ├── tests/
    ├── LICENSE
    ├── NOTICE.md
    └── 使用说明.md
```

宿主提供[插件 SDK](https://github.com/Tenney95/AI-Canvas-tauri/tree/master/sdk)和[插件开发规范](https://github.com/Tenney95/AI-Canvas-tauri/blob/master/doc/插件开发规范.md)。视频复刻的构建直接复用宿主共享组件与 UI Kit，需要对应的宿主源码及其 npm 依赖。请将两份仓库放在同级目录，或通过 `--host` 指定宿主目录。

v0.3.3 沿用 v0.3.1 的共享组件与样式，重建该发行包时使用宿主提交 `a7f24898` 的源码。在本仓库根目录运行：

```powershell
node video-replica/tools/build-ui.mjs --host ../AI-Canvas-tauri
node --test video-replica/tests/ui.test.mjs video-replica/tests/referenceEditor.test.mjs
python -B -m unittest discover -s video-replica/tests -v
node video-replica/tools/check-plugin.mjs --host ../AI-Canvas-tauri
```

构建会更新 `ui.js` 和清单中的 SHA-256 摘要。运行 Python 测试前需准备对应测试依赖。自动化测试不代表付费模型、真实 ComfyUI 工作流或桌面原生窗口已完成验收。

## 许可与来源

仓库自身代码采用 [Apache License 2.0](./LICENSE)，插件目录中的许可和来源声明随插件保留。视频复刻的上游参考及依赖见 [NOTICE.md](./video-replica/NOTICE.md)。

打包 UI 包含 AI Canvas 的共享组件与样式，沿用宿主的 Source-Available 许可证；React、React DOM、Iconify 和 Lucide 分别保留原许可证。Apache-2.0 不对这些组件、模型权重或第三方依赖重新许可，不能据此认定所有打包内容都可自由商业再分发。
