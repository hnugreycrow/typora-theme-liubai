# Liubai（留白）— Typora 主题

干净、克制、舒适的 Typora 中英文写作主题，提供浅色与深色两套：

- `liubai.css`：浅色
- `liubai-dark.css`：深色

## 特点

- 白色画布 + 暖灰文字层级；陶土色 `#d97757` 只出现在操作态（聚焦、勾选、高亮），正文里几乎看不见
- 代码块是扁平浅色卡片：12px 圆角、34px 顶栏写语言名（小写等宽），不画分隔带；没写语言时顶栏显示「代码块」，形态保持统一
- 正文与标题同用 Noto Serif、中文回退系统黑体，标题靠字号与字重分层
- 侧栏：顶栏「文件 / 大纲」为左对齐纯图标切换；行高 28px，当前项是暖灰胶囊
- 代码字体与正文西文随包，不依赖本机是否安装

## 安装

1. 下载 `liubai.css`、`liubai-dark.css`，以及整个 `fonts/` 目录
2. 打开 Typora：**文件 → 偏好设置 → 外观 → 打开主题文件夹**
3. 把两个 CSS 与 `fonts/` 一起放进该目录（`fonts/` 必须与 CSS 同层）
4. 重启 Typora，在主题菜单中选择 **Liubai** 或 **Liubai Dark**

安装后的目录结构：

```text
Typora/themes/
├── liubai.css
├── liubai-dark.css
└── fonts/
    ├── JetBrainsMonoVariable.woff2
    ├── JetBrainsMonoItalicVariable.woff2
    ├── NotoSerifVariable.woff2
    └── OFL.txt
```

> `@font-face` 使用 `./fonts/...` 相对路径。只复制 CSS 而不带 `fonts/` 不会报错，但代码与正文西文会静默回退到系统字体。

## 自定义

配色与字体都在每个文件顶部的 `:root` 中，常用的几个：

| 变量 | 作用 |
| --- | --- |
| `--lb-brand` | 强调色（陶土），主操作与选中态 |
| `--lb-body-font` | 正文字体栈（西文衬线 + 中文黑体） |
| `--monospace` | 代码字体栈 |
| `--lb-code-label` | 没写语言的代码块顶栏显示的占位名 |

想换回全无衬线正文：把 `--lb-body-font` 改为 `var(--lb-font-sans)`。

## 字体

| 文件 | 字体 | 来源 |
| --- | --- | --- |
| `JetBrainsMonoVariable.woff2` / `...ItalicVariable.woff2` | JetBrains Mono | <https://github.com/JetBrains/JetBrainsMono> |
| `NotoSerifVariable.woff2` | Noto Serif（仅拉丁/希腊/西里尔） | <https://github.com/notofonts/latin-greek-cyrillic> |

三套字体均以 [SIL Open Font License 1.1](fonts/OFL.txt) 授权，可自由使用、修改与再分发（含商用），要求随附版权声明与本许可、不得单独售卖字体本身。中文不随包，仍由系统字体（思源黑体 / 苹方 / 雅黑）提供。

## 许可

CSS 代码以 [MIT](LICENSE) 授权；字体以 SIL OFL 1.1 授权。
