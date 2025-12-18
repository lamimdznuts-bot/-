🇨🇳 中文介绍
📌 项目简介

Recraft Vectorize Node 是一个为 ComfyUI 开发的自定义节点，
基于 Recraft 官方 Vectorize API，
可将 位图图像（PNG / JPG）一键转换为 SVG 矢量图。

该节点非常适合：

服装印花 / 面料图案

LOGO / ICON 设计

AI 绘画结果后处理

商业印刷、刺绣、激光切割等场景

功能特性

✅ ComfyUI 原生节点（IMAGE → SVG）

✅ 调用 Recraft 官方矢量化接口

✅ 全流程内存处理（无临时文件）

✅ 自动适配 ComfyUI SVG 对象

✅ 支持自定义 API Key

✅ 可直接接入后续 SVG 工作流
输入参数
参数名	类型	说明
image	IMAGE	ComfyUI 图像输入（Tensor Batch）
api_key	STRING	Recraft API Key
📤 输出结果
输出	类型	说明
svg	SVG	可直接使用的矢量图对象
🧩 节点位置
Recraft → Recraft图像矢量化

⚠️ 注意事项

请妥善保管你的 Recraft API Key

API 存在调用频率 / 配额限制

照片类复杂图像不适合直接矢量化

推荐用于 图案 / LOGO / 线稿

🚀 适合人群

ComfyUI 用户

服装 / 印花 / 设计行业

AI 绘画后处理

Web / 商业项目开发者
🇺🇸 English Introduction
📌 Project Overview

Recraft Vectorize Node is a custom ComfyUI node built on top of the
official Recraft Vectorize API, designed to convert raster images (PNG/JPG) into SVG vectors seamlessly.

This node is ideal for:

Apparel & textile patterns

Logo / icon design

AI-generated image post-processing

Commercial printing, embroidery, laser cutting

✨ Features

✅ Native ComfyUI node (IMAGE → SVG)

✅ Powered by Recraft official vectorization API

✅ Fully in-memory processing (no temp files)

✅ Outputs ComfyUI-compatible SVG objects

✅ Custom API Key support

✅ Easy integration into existing workflows

🧠 Workflow
ComfyUI IMAGE (Tensor)
        ↓
Tensor → NumPy → PIL
        ↓
PNG (BytesIO)
        ↓
Recraft Vectorize API
        ↓
SVG URL
        ↓
Download SVG Content
        ↓
ComfyUI SVG Object

📥 Inputs
Name	Type	Description
image	IMAGE	ComfyUI image input (Tensor batch)
api_key	STRING	Recraft API Key
📤 Outputs
Name	Type	Description
svg	SVG	Vectorized SVG output
🧩 Node Location
Recraft → Recraft Vectorize Image

⚠️ Notes

Keep your Recraft API Key secure

API usage is subject to rate limits and quotas

Not recommended for photo-realistic images

Best suited for flat graphics, logos, and patterns

🚀 Target Users

ComfyUI users

Designers & apparel industry

AI art workflows

Commercial & web developers

📄 License

MIT License
Feel free to use, modify, and integrate into commercial projects.
进入你的 ComfyUI 自定义节点目录：

cd ComfyUI/custom_nodes

请将 你的用户名 替换为实际仓库地址

安装依赖（如果尚未安装）：

pip install pillow requests numpy


重启 ComfyUI

方式二：直接拷贝文件

将本项目的 .py 文件复制到：

ComfyUI/custom_nodes/recraft_vectorize/


确保依赖已安装：

pip install pillow requests numpy


重启 ComfyUI

安装完成后

在 ComfyUI 节点面板中，你可以找到：

Recraft → Recraft图像矢量化

🇺🇸 Installation Guide (English)
Option 1: Manual Installation (Recommended)

Navigate to your ComfyUI custom nodes directory:

cd ComfyUI/custom_nodes

Replace your-username with the actual repository owner

Install required dependencies (if not already installed):

pip install pillow requests numpy


Restart ComfyUI

Option 2: Copy Files Directly

Copy the .py file(s) into:

ComfyUI/custom_nodes/recraft_vectorize/


Install dependencies:

pip install pillow requests numpy


Restart ComfyUI

After Installation

You will find the node in the ComfyUI node menu:

Recraft → Recraft Vectorize Image
