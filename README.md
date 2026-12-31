# 工具工厂

十款纯前端本地工具，打开即用，文件不上传。入口：`index.html`。

## 六座工坊

| 地址 | 名称 | 能做什么 |
| --- | --- | --- |
| `image.html` | 图片工厂 | PNG / JPG / ICO 格式互转、圆形与圆角裁切（弧度可调、实时预览），保留透明通道 |
| `pdf.html` | PDF 工厂 | 图片装订成 PDF（含多图合并），PDF 逐页导出 PNG / JPG（200 DPI） |
| `compress.html` | 压缩工厂 | 图片、视频、音频与文件压缩，不劣化保障、批量队列与 ZIP 打包 |
| `model.html` | 模型工厂 | FBX ↔ GLB 双向转换，支持贴图与动画、三维缩略图及实时预览 |
| `diff.html` | 对比工厂 | 左右两半实时编辑比对，逐字标出增删，长行自动换行，相同段落默认折叠 |
| `mute.html` | 静音工厂 | 无损剥离 MP4 / MOV / M4V 音轨，画面流零重编码，支持批量与 ZIP 打包 |

## 另设四室

| 地址 | 名称 | 能做什么 |
| --- | --- | --- |
| `write.html` | 写作台 | 本地 Markdown 写作，实时预览、大纲导航、多文档自动保存，导出 HTML / 打印 PDF |
| `password.html` | 密码锻造局 | CSPRNG 生成随机串与中文密码短语，本地鉴查熵值与风险 |
| `qr.html` | 墨码解析 | 水墨风二维码生成器，支持自定义钤印，离线生成且可扫 |
| `sound.html` | 闻声系统 | 环境分贝声景计，实时麦克风与演示双模式 |

## 说明

全部计算在浏览器内完成，依赖已内嵌，离线可用；桌面与手机均可使用，模型工厂建议在电脑端打开。

内嵌依赖：pdf.js（Apache-2.0）；Three.js、@comfyorg/fbx-exporter-three、fflate、qrcode-generator（MIT）。

本地预览：`python -m http.server 8000`，访问 `http://localhost:8000`。

## 许可

MIT，详见 `LICENSE`。

---

[未登录 · 亲署](https://weidenglu.com)
