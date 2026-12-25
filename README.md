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

## 许可

字体文件供个人与自有内容创作使用。上游字形样张与 Noto Sans SC 分别遵循各自项目的条款，公开分发或商业授权前请自行确认。
