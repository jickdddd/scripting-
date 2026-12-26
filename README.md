# Scripting Widgets

两个由 Widgy 小组件改写的 Scripting 桌面小组件（中号，Transparent Background），遵循 Scripting 发布规范，可被 Script Library 发现收录。

## UsefullWidget v1.4.0
- 天气页：6 天预报、体感温度、当前温度与天气状况（简体中文）
- 日历页：月历 + 近期日程，长标题自动缩放
- 左侧图标点按切换页签；点内容区域跳转系统日历 / 天气
- 运行脚本打开设置页：默认页签、日程条数、背景、权限与刷新
- 原作：Widgy「Usefull Widget」by @bayy27

## AgendaWidget v1.1.0
- 左侧日期 + 迷你月历，右侧 Next: 日程 / 提醒事项列表
- 顶部按钮点按切换日程与提醒事项，带刷新按钮
- 点日历区域跳转系统日历，点提醒跳转提醒事项
- 运行脚本打开设置页：默认页签、显示条数、标题文字、背景、日期副标题、权限与刷新

## 安装
1. 在 Script Library 里搜索 UsefullWidget / AgendaWidget 直接导入，或下载对应的 `.scripting` 文件用 Scripting App 打开。
2. 在 Scripting 里运行一次脚本，按提示授予日历 / 提醒事项 / 定位权限（注意 Scripting 的单脚本权限：长按脚本 → Required Permissions）。
3. 桌面长按添加小组件，选 Scripting 的 **Transparent Background**（中号），再选对应脚本。

## 仓库结构
- `scripting-repo.json`：多脚本仓库清单（slug + path + tags）
- `UsefullWidget/`、`AgendaWidget/`：源码（script.json / index.tsx / widget.tsx / app_intents.tsx）
- `*.scripting`：打包好的导入文件

## License
MIT
