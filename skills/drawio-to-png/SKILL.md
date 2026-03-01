---
name: drawio-to-png
description: Use when user needs to convert .drawio files to PNG/SVG images for embedding in PPTs, documents, or sharing. Triggers when user mentions "drawio to png", "导出 drawio", "convert drawio", "流程图转图片", or wants to put diagrams into presentations.
---

# DrawIO to PNG Converter

## Overview

将 `.drawio` 文件转换为 PNG/SVG 图片，用于嵌入 PPT、文档或分享。

## When to Use

- 用户有 `.drawio` 文件需要转换为图片
- 用户想把流程图放入 PPT/Word/文档
- 用户说 "drawio 转图片"、"导出 png"、"convert to image"
- 批量转换多个 drawio 文件

## Workflow

```dot
digraph drawio_convert {
    rankdir=TB;

    "Start" [shape=ellipse];
    "Check draw.io installation" [shape=box];
    "Draw.io installed?" [shape=diamond];
    "Find drawio files" [shape=box];
    "Single or batch?" [shape=diamond];
    "Convert single file" [shape=box];
    "Batch convert" [shape=box];
    "Verify output" [shape=box];
    "Done" [shape=ellipse];

    "Start" -> "Check draw.io installation";
    "Check draw.io installation" -> "Draw.io installed?";
    "Draw.io installed?" -> "Find drawio files" [label="yes"];
    "Draw.io installed?" -> "Suggest alternatives" [label="no"];
    "Find drawio files" -> "Single or batch?";
    "Single or batch?" -> "Convert single file" [label="single"];
    "Single or batch?" -> "Batch convert" [label="batch"];
    "Convert single file" -> "Verify output";
    "Batch convert" -> "Verify output";
    "Verify output" -> "Done";
    "Suggest alternatives" -> "Done";
}
```

## Installation Check

首先检查 draw.io 桌面版是否安装：

```bash
# Windows
where drawio 2>/dev/null
ls "/c/Program Files/draw.io/draw.io.exe" 2>/dev/null

# macOS
which drawio || ls /Applications/draw.io.app

# Linux
which drawio
```

## Conversion Methods

### Method 1: Draw.io CLI (推荐)

```bash
# 单个文件转换
drawio -x -f png -o output.png input.drawio

# 高分辨率输出 (300 DPI，适合 PPT)
drawio -x -f png -o output.png -s 3 input.drawio

# 透明背景
drawio -x -f png -o output.png --transparent input.drawio

# 导出为 SVG (矢量图，无损缩放)
drawio -x -f svg -o output.svg input.drawio
```

### Method 2: VS Code Extension

如果用户在 VS Code 中：
1. 安装 "Draw.io Integration" 扩展
2. 打开 `.drawio` 文件
3. 右键 → "Export" → 选择 PNG/SVG

### Method 3: 在线工具

没有安装桌面版时：
1. 访问 https://app.diagrams.net/
2. File → Open from → Device
3. 选择 `.drawio` 文件
4. File → Export as → PNG/SVG

## Batch Conversion

### Bash Script (Linux/macOS/Git Bash)

```bash
#!/bin/bash
# 批量转换当前目录下所有 .drawio 文件

for f in *.drawio; do
    if [ -f "$f" ]; then
        filename=$(basename "$f" .drawio)
        echo "Converting: $f"
        drawio -x -f png -o "${filename}.png" -s 3 --transparent "$f"
    fi
done
```

### PowerShell Script (Windows)

```powershell
# 批量转换当前目录下所有 .drawio 文件
Get-ChildItem *.drawio | ForEach-Object {
    $output = $_.BaseName + ".png"
    Write-Host "Converting: $($_.Name)"
    & "drawio" -x -f png -o $output -s 3 --transparent $_.FullName
}
```

## Usage Examples

### 转换单个文件

```
用户: 把 docs/vibe-coding-flowchart.drawio 转成 png
```

执行：
```bash
drawio -x -f png -o docs/vibe-coding-flowchart.png -s 3 --transparent docs/vibe-coding-flowchart.drawio
```

### 批量转换目录

```
用户: 把 docs/ 下所有 drawio 都转成 png
```

执行：
```bash
for f in docs/*.drawio; do
    drawio -x -f png -o "${f%.drawio}.png" -s 3 --transparent "$f"
done
```

### 转换后放入 PPT

1. 转换为高分辨率 PNG：
```bash
drawio -x -f png -o diagram.png -s 3 --transparent diagram.drawio
```

2. 在 PPT 中：插入 → 图片 → 选择生成的 PNG

## CLI Parameters Reference

| 参数 | 说明 | 示例 |
|------|------|------|
| `-x` | 导出模式 | `drawio -x` |
| `-f` | 输出格式 | `png`, `svg`, `pdf`, `xml` |
| `-o` | 输出文件 | `-o output.png` |
| `-s` | 缩放比例 | `-s 3` (3倍，约 300 DPI) |
| `--transparent` | 透明背景 | `--transparent` |
| `-p` | 仅打印 | 不打开 GUI |
| `-k` | 临时文件 | 保持临时文件 |

## Common Issues

| 问题 | 解决方案 |
|------|----------|
| `drawio: command not found` | 安装 draw.io 桌面版或使用完整路径 |
| 中文乱码 | 确保系统安装了中文字体 |
| 图片模糊 | 使用 `-s 3` 或更高缩放 |
| 背景不透明 | 添加 `--transparent` 参数 |
| 无法批量 | 使用脚本或 for 循环 |

## Output Quality Recommendations

| 用途 | 格式 | 参数 |
|------|------|------|
| PPT 演示 | PNG | `-s 3 --transparent` |
| Word 文档 | PNG | `-s 2 --transparent` |
| 网页展示 | SVG | `-f svg` (矢量无损) |
| 打印输出 | PDF | `-f pdf` |
| 分享预览 | PNG | `-s 1` (默认) |

## Integration with PPT Workflow

结合 `pptx-presentation-builder` skill 使用：

1. 先用本技能将 drawio 转为 PNG
2. 使用 pptx-presentation-builder 构建 PPT
3. 图片会自动嵌入到幻灯片中
