# 工具工厂

四款纯前端本地工具，打开即用，文件不上传。

从 `index.html` 进入，选择一间工坊：

| 工坊 | 能做什么 |
| --- | --- |
| 图片工厂 | PNG / JPG / ICO 格式互转、圆形裁切、圆角裁切（弧度可调、实时预览），保留透明通道 |
| PDF 工厂 | 图片装订成 PDF（含多图合并），PDF 逐页导出 PNG / JPG（200 DPI） |
| 压缩工厂 | 图片、视频、音频与文件压缩，不劣化保障、批量队列与 ZIP 打包 |
| 模型工厂 | FBX ↔ GLB 双向转换，自动识别方向，支持贴图与动画、三维缩略图及实时预览 |

## 特性

- 全部计算在浏览器内完成，无需后端，也不上传任何文件
- 单文件 HTML，依赖已内嵌，离线可用
- 统一的纸本排版，桌面与手机均可使用；模型工厂的三维解析建议在电脑端打开

## 本地使用

直接用浏览器打开 `index.html` 即可；也可以用任意静态服务器运行：

```bash
python -m http.server 8000
```

然后访问 `http://localhost:8000`。

## 目录

```text
index.html       工坊入口
图片工厂.html
PDF工厂.html
压缩工厂.html
模型工厂.html
```

## 内嵌依赖

- pdf.js — Apache-2.0（PDF 工厂）
- Three.js、@comfyorg/fbx-exporter-three、fflate — MIT（模型工厂）

## 许可

MIT，详见 `LICENSE`。

---

[未登录 · 亲署](https://weidenglu.com)
