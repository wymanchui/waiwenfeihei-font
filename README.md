# 歪文肥黑体（Waiwen Fei Hei）

粗黑、右倾、斜切笔锋的中文标题字体，为口播视频打字卡 / 字幕卡点设计。

## 文件

| 文件 | 用途 |
|---|---|
| `WaiwenFeiHei-Regular.ttf` | Windows / macOS 安装、剪映 / PR / 达芬奇字幕 |
| `WaiwenFeiHei-Regular.woff` | 网页兼容格式 |
| `WaiwenFeiHei-Regular.woff2` | 网页压缩格式（推荐） |
| `preview.png` | 实际 TTF 渲染样张 |

## 安装

- **Windows**：双击 `WaiwenFeiHei-Regular.ttf` → 安装；重启剪辑软件后在字体列表搜索「歪文肥黑体」。
- **macOS**：双击 TTF，用「字体册」安装。
- **网页**：`@font-face` 引用 `woff2`。

```css
@font-face {
  font-family: "Waiwen Fei Hei";
  src: url("WaiwenFeiHei-Regular.woff2") format("woff2");
}
```

## 字符覆盖

- **2203 个 Unicode 映射 / 2204 个字形**
- 覆盖 90 篇口播稿（12.88 万字）中出现的全部汉字、数字 0-9、英文字母与常用标点，覆盖率 100%
- 未收录的罕见字会回退到系统默认字体

## 字形来源与做法

- 其中 51 个汉字来自「拍片哥疾速黑」公开字形样张（`paipiange2/skills/paipiange-font`），保留原手绘轮廓；作者已明确允许使用。
- 其余 2150 个字符由 Noto Sans SC Black（wght 900）经右倾 + 斜切仿射变换（shear 0.18、x 0.96、y 0.88）生成轮廓，保证与原有字形视觉一致、无错字。
- 编译工具：Pillow / ContourPy / FontTools；原版编译流程参考 `paipiange2/skills/paipiange-font` 与 `l2yao/amtb-font-generator`。
- 新增字符为变形黑体轮廓，斜切笔锋锐利度略低于原版 51 字；如需特定文案逐字精修，可基于本仓库继续替换字形。

## 许可与商用说明

本字体由两部分轮廓组成，按各自来源判断：

1. **2150 个字符** 衍生自 Noto Sans SC（SIL Open Font License 1.1，Copyright 2014-2021 Adobe，Reserved Font Name `Source`）。OFL 1.1 允许商用、修改和再分发，条件是衍生字体须以 OFL 1.1 发布、附带 `OFL.txt`、且不得使用保留字体名。本字体已更名为「歪文肥黑体 / Waiwen Fei Hei」，不含 `Source`，符合该条件。
2. **51 个汉字** 来自「拍片哥疾速黑」公开字形样张（`paipiange2/skills/paipiange-font`）。作者已明确允许使用，但该仓库 README 注明「本目录暂未另行指定授权协议」「公开分发或商用前，请确认图像输入输出与字体所适用的使用条款」。

**结论**：用于自己的口播视频、字幕、打字卡等创作内容商用，风险很低；不要把这套字体本身当作独立商品售卖或对外做商业字体授权，除非先拿到上游 51 字的书面许可。
