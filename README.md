# 🌸 玫瑰奶茶 · Rose Milk Tea

为 Visual Studio 2026 浅色编辑器设计的互动调色盘。用一段 C# 示例实时预览关键字、方法名、类型和注释的配色，还能将 27 项编辑器颜色合并到现有设置的副本里。

![玫瑰奶茶配色预览](RoseMilkTea.png)

## 离线使用

1. 在 GitHub 上选择 **Code → Download ZIP**，解压后用浏览器打开 `index.html`。无需安装依赖。
2. 点击色块调整颜色。展开「行号、断点与其他颜色」可调整更多细节。「还原配色」会撤销本次调色。
3. 只想保存色板时，选择「下载配色 JSON」。仓库里的 [RoseMilkTea.colors.json](RoseMilkTea.colors.json) 是默认色板。
4. 要应用到 VS，选择「选择原设置，生成合并副本」，选取 VS 的 `settings.json`。浏览器会下载 `settings.rose.json`，原文件保持不变。
5. 先备份原设置。在 VS 的「工具 → 选项」中打开「以 JSON 编辑用户设置」，核对合并副本，再用副本内容替换并保存。

**请勿用仅含颜色的 JSON 覆盖完整设置。** 文件在本地处理，合并副本包含个人设置，请勿提交或分享。

## 适用范围

- 适用于支持[字体和颜色 JSON 设置](https://learn.microsoft.com/visualstudio/ide/visual-studio-settings)的 Visual Studio 2026 18.11 及以上版本，目标为 `environment.fontsAndColors.textEditor.[light]`。不修改外壳主题或字体。
- 配色按 Silky Pink 外壳设计。示例为模拟预览，实际效果取决于 VS 主题和语言分类。
- 合并支持 VS 默认文件头注释和常规分行 JSON。若文件含额外注释、尾逗号或无法识别的配色格式，工具会停止合并。
