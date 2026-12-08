# Liubai（留白）— Typora 主题

干净、克制、舒适的 Typora 中英文写作主题，提供浅色与深色两套：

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

1. 下载 `liubai.css`、`liubai-dark.css`，以及整个 `liubai/` 字体目录
2. 打开 Typora：**文件 → 偏好设置 → 外观 → 打开主题文件夹**
3. 把两个 CSS 与 `liubai/` 一起放进该目录（`liubai/` 必须与 CSS 同层）
4. 重启 Typora，在主题菜单中选择 **Liubai** 或 **Liubai Dark**

安装后的目录结构：

```text
Typora/themes/
├── liubai.css
├── liubai-dark.css
└── liubai/
    ├── JetBrainsMonoVariable.woff2
    ├── JetBrainsMonoItalicVariable.woff2
    ├── NotoSerifVariable.woff2
    ├── NotoSerifItalicVariable.woff2
    └── OFL.txt
```

> `@font-face` 使用 `./liubai/...` 相对路径。只复制 CSS 而不带 `liubai/` 不会报错，但代码与正文西文会静默回退到系统字体。

## 字体

| 文件 | 字体 | 来源 |
| --- | --- | --- |
| `JetBrainsMonoVariable.woff2` / `...ItalicVariable.woff2` | JetBrains Mono | <https://github.com/JetBrains/JetBrainsMono> |
| `NotoSerifVariable.woff2` / `...ItalicVariable.woff2` | Noto Serif（仅拉丁/希腊/西里尔） | <https://github.com/notofonts/latin-greek-cyrillic> |

两套字体（共 4 个文件）均以 [SIL Open Font License 1.1](liubai/OFL.txt) 授权，可自由使用、修改与再分发（含商用），要求随附版权声明与本许可、不得单独售卖字体本身。中文不随包，仍由系统字体（思源黑体 / 苹方 / 雅黑）提供。

## 许可

CSS 代码以 [MIT](LICENSE) 授权；字体以 SIL OFL 1.1 授权。
