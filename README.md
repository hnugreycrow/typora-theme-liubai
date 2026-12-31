# Liubai（留白）— Typora 主题

一套干净、耐看的 Typora 极简主题，注重排版留白与舒适阅读，提供浅色（Liubai）与深色（Liubai Dark）两套配色：

- `liubai.css`：浅色
- `liubai-dark.css`：深色

## 预览

### 浅色（Liubai）

![Liubai 浅色主题 — 正文与日常组件](assets/light-1.png)

![Liubai 浅色主题 — 代码块、表格与公式](assets/light-2.png)

### 深色（Liubai Dark）

![Liubai 深色主题 — 正文与日常组件](assets/dark-1.png)

![Liubai 深色主题 — 代码块、表格与公式](assets/dark-2.png)

## 安装

1. 下载 `liubai.css`、`liubai-dark.css`（可按需只选其一）；如需随附字体，一并下载 `liubai/` 目录（可选）
2. 打开 Typora：**文件 → 偏好设置 → 外观 → 打开主题文件夹**
3. 将 CSS 文件放入该目录；若使用随附字体，把整个 `liubai/` 目录放在与 CSS 同层的位置
4. 重启 Typora，在主题菜单中选择 **Liubai** 或 **Liubai Dark**

完整目录结构：

```text
Typora/themes/
├── liubai.css
├── liubai-dark.css
└── liubai/                          # 可选：随附字体（不放也可正常使用）
    ├── JetBrainsMonoVariable.woff2
    ├── JetBrainsMonoItalicVariable.woff2
    ├── LiterataVariable.woff2
    ├── LiterataItalicVariable.woff2
    └── OFL.txt
```

> 随附字体为**可选项**。不放置 `liubai/` 不会影响主题使用，正文西文与代码会自动回退到系统字体（如 Segoe UI、Cascadia Code / Consolas 等）；放置 `liubai/` 可获得与预览图一致的排版效果（需保持与 CSS 同层，因为 `@font-face` 使用 `./liubai/...` 相对路径）。

## 字体（可选）

主题内置了两套可选的本地字体包，开箱即用、不依赖系统安装；如果不希望额外复制字体文件，直接省略整个 `liubai/` 目录即可（也可按需只保留其中一套）。

| 文件 | 用途 | 来源 |
| --- | --- | --- |
| `JetBrainsMonoVariable.woff2` / `...ItalicVariable.woff2` | 代码块与行内代码（JetBrains Mono） | <https://github.com/JetBrains/JetBrainsMono> |
| `LiterataVariable.woff2` / `...ItalicVariable.woff2` | 正文与标题西文首选（Literata，拉丁基础子集） | <https://github.com/googlefonts/literata> |

两套字体（共 4 个文件）均以 [SIL Open Font License 1.1](liubai/OFL.txt) 授权，可自由使用、修改与再分发（含商用），要求随附版权声明与本许可、不得单独售卖字体本身。中文不随包，仍由系统字体（思源黑体 / 苹方 / 雅黑）提供。

## 许可

CSS 代码以 [MIT](LICENSE) 授权；字体以 SIL OFL 1.1 授权。
