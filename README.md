# Claude Like Typora Theme

一个偏 Claude 阅读风格的 Typora 主题，包含中文衬线正文、增强的中文粗体、VS Code Default Dark+ 风格代码块、JetBrains Mono 代码字体支持，以及优化过的侧边栏/大纲样式。

## 文件结构

```text
claude-like-typora-theme/
├── claude-like.css
├── claude_fonts/
│   └── NotoSerifSC-VariableFont_wght.ttf
├── LICENSE
└── README.md
```

必须同时保留 `claude-like.css` 和 `claude_fonts/` 目录。主题 CSS 会通过相对路径加载 `claude_fonts/NotoSerifSC-VariableFont_wght.ttf`。

## 功能特点

- 中文正文使用本地 Noto Serif SC，中文加粗更明显。
- 代码块使用 VS Code Default Dark+ 风格配色。
- 代码块优先使用 JetBrains Mono。
- 侧边栏、文件树和大纲有圆角、阴影、hover 与 active 状态优化。
- 主题主要针对浅色正文阅读场景，代码块为深色。

## 安装前准备

建议先安装 JetBrains Mono 字体。未安装时，代码块会自动回退到系统等宽字体。

下载地址：

```text
https://www.jetbrains.com/lp/mono/
```

## macOS 安装

1. 打开 Typora。
2. 进入菜单：

```text
Typora > Settings... > Appearance > Open Theme Folder
```

旧版 Typora 可能是：

```text
Typora > Preferences... > Appearance > Open Theme Folder
```

3. 将以下内容复制到打开的主题目录中：

```text
claude-like.css
claude_fonts/
```

4. 重启 Typora，或切换一次主题。
5. 在 Typora 菜单中选择：

```text
Themes > Claude Like
```

如果菜单中没有出现，确认文件名是否为 `claude-like.css`，并重启 Typora。

## Windows 安装

1. 打开 Typora。
2. 进入菜单：

```text
File > Preferences > Appearance > Open Theme Folder
```

3. 将以下内容复制到打开的主题目录中：

```text
claude-like.css
claude_fonts/
```

4. 重启 Typora，或切换一次主题。
5. 在 Typora 菜单中选择：

```text
Themes > Claude Like
```

如果菜单中没有出现，确认文件名是否为 `claude-like.css`，并重启 Typora。

## 手动查找主题目录

如果无法通过 Typora 打开主题目录，可以尝试以下路径。

macOS：

```text
~/Library/Application Support/abnerworks.Typora/themes
```

Windows：

```text
%APPDATA%\Typora\themes
```

也可以在资源管理器地址栏输入：

```text
%APPDATA%\Typora\themes
```

不同 Typora 版本或安装渠道的路径可能略有差异，优先使用 Typora 设置里的 `Open Theme Folder`。

## 使用代码高亮

代码块建议显式写语言名，例如：

````markdown
```python
class Solution:
    def twoSum(self, nums, target):
        return []
```
````

Typora 使用 CodeMirror 进行代码高亮。主题已针对常见 token 做了配色，包括关键字、函数名、类型、字符串、数字、注释等。

## 来源与致谢

本主题主要基于以下项目修改：

```text
https://github.com/Tsumugii24/claude-typora-theme
```

该项目本身基于：

```text
https://github.com/blaxisomu/CLAUDE-Typora
```

在此基础上，本主题做了个人化调整，包括中文字体链、中文加粗效果、VS Code Default Dark+ 风格代码块、JetBrains Mono 代码字体、侧边栏样式和安装文档等。

## 许可证说明

主题 CSS 和文档使用 MIT License，见 `LICENSE`。

本主题主要基于 `Tsumugii24/claude-typora-theme` 修改，该项目 README 中说明主题修改、脚本和文档默认使用 MIT License 发布，另有说明的内容除外。

本仓库包含的 `NotoSerifSC-VariableFont_wght.ttf` 为 Noto Serif SC 字体文件，字体保留其原始授权和所有权。Noto 字体通常按照 SIL Open Font License 1.1 发布；重新分发或修改字体文件前，请确认你所使用字体文件的具体许可证条款。
