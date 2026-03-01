---
name: pptx-presentation-builder
description: Use when user needs to create PPTX presentations with flowcharts/diagrams. Triggers when user mentions "生成PPT", "create presentation", "制作幻灯片", or wants to build a pitch deck with diagrams.
---

# PPTX Presentation Builder

## Overview

基于大纲生成专业 PPTX 演示文稿，支持自动识别并转换流程图为 PNG 图片。

## When to Use

- 用户需要生成 PPT 演示文稿
- 大纲中包含流程图/图表描述
- 用户说 "生成PPT"、"制作幻灯片"、"create presentation"

## Workflow

```dot
digraph ppt_workflow {
    rankdir=TB;

    "Start" [shape=ellipse];
    "Parse outline" [shape=box];
    "Find flowchart blocks" [shape=box];
    "Flowcharts found?" [shape=diamond];
    "For each flowchart" [shape=box];
    "Generate drawio XML" [shape=box];
    "Convert to PNG" [shape=box];
    "Generate PPTX slides" [shape=box];
    "Embed images" [shape=box];
    "Save PPTX" [shape=box];
    "Done" [shape=ellipse];

    "Start" -> "Parse outline";
    "Parse outline" -> "Find flowchart blocks";
    "Find flowchart blocks" -> "Flowcharts found?";
    "Flowcharts found?" -> "For each flowchart" [label="yes"];
    "Flowcharts found?" -> "Generate PPTX slides" [label="no"];
    "For each flowchart" -> "Generate drawio XML";
    "Generate drawio XML" -> "Convert to PNG";
    "Convert to PNG" -> "For each flowchart" [label="more"];
    "Convert to PNG" -> "Generate PPTX slides" [label="done"];
    "Generate PPTX slides" -> "Embed images";
    "Embed images" -> "Save PPTX";
    "Save PPTX" -> "Done";
}
```

## Flowchart Detection

### 识别规则

大纲中的流程图使用以下格式标记：

```markdown
## 幻灯片 X: 标题

### 流程图
```flowchart
[流程图描述或 drawio XML]
```

或使用代码块：

````
```
[流程图内容 - 会被识别为需要转换的内容]
```
````

### 判断逻辑

1. **明确标记**: `flowchart`, `diagram`, `流程图`, `图表`
2. **代码块内容**: 包含节点描述、箭头连接、XML 格式
3. **上下文提示**: "对比图"、"架构图"、"流程"等关键词

## Step 1: Generate Flowchart Images

**REQUIRED:** 发现流程图后，必须按以下顺序处理：

### 1.1 生成 Drawio 文件

使用 `drawio-diagrams-enhanced` skill 生成 `.drawio` 文件：

```bash
# 流程图保存目录
OUTPUT_DIR=docs/ppt-assets

# 为每个流程图生成 drawio 文件
# 文件命名: slide-{N}-{name}.drawio
```

### 1.2 转换为 PNG

使用 `drawio-to-png` skill 转换：

```bash
# 批量转换
for f in docs/ppt-assets/*.drawio; do
    drawio -x -f png -o "${f%.drawio}.png" -s 3 --transparent "$f"
done

# 输出: docs/ppt-assets/slide-{N}-{name}.png
```

### 1.3 记录图片路径

```javascript
// 图片映射表
const images = {
  'slide-3-flowchart': 'docs/ppt-assets/output/slide-3-flowchart.png',
  'slide-5-architecture': 'docs/ppt-assets/output/slide-5-architecture.png'
};
```

## Step 2: Generate PPTX

### 2.1 品牌配置

```javascript
const brandKit = {
  colors: {
    primary: '2563EB',
    secondary: '6366F1',
    accent: 'F59E0B',
    background: 'FFFFFF',
    text: '1F2937'
  },
  fonts: {
    title: 'Microsoft YaHei',
    body: 'Microsoft YaHei',
    code: 'Consolas'
  }
};
```

### 2.2 幻灯片类型

| Type | 说明 | 图片支持 |
|------|------|----------|
| title | 封面页 | Logo |
| content | 内容页 | 可选图片 |
| comparison | 对比页 | 对比图 |
| flowchart | 流程图页 | **流程图 PNG** |
| image | 图片页 | 全屏图片 |

### 2.3 嵌入流程图图片

```javascript
const PptxGenJS = require('pptxgenjs');
const pptx = new PptxGenJS();

// 添加带流程图的幻灯片
const slide = pptx.addSlide();

// 标题
slide.addText('流程图标题', {
  x: 0.5, y: 0.3, w: 12, h: 0.6,
  fontSize: 28, bold: true
});

// 嵌入流程图 PNG
slide.addImage({
  path: 'docs/ppt-assets/output/slide-3-flowchart.png',
  x: 0.5, y: 1.0, w: 12, h: 5.5
});
```

## Step 3: Output

### 文件结构

```
docs/
├── ppt-assets/
│   ├── slide-3-flowchart.drawio
│   ├── slide-5-architecture.drawio
│   └── output/
│       ├── slide-3-flowchart.png
│       └── slide-5-architecture.png
└── presentation.pptx
```

### 输出报告

```
✅ PPT 生成完成！

文件: docs/presentation.pptx
幻灯片: 10 页

流程图处理:
├── slide-3-flowchart.png (已嵌入)
└── slide-5-architecture.png (已嵌入)

资源目录: docs/ppt-assets/
```

## Usage Examples

### 示例 1: 从大纲生成 PPT

```
用户: 根据以下大纲生成 PPT：

# 大纲

## 幻灯片 1: 封面
标题：Vibe Coding 介绍

## 幻灯片 2: 流程图
```flowchart
需求 → AI生成 → 验证 → 交付
```
```

执行步骤：
1. 解析大纲，发现幻灯片 2 有流程图
2. 生成 `slide-2-flowchart.drawio`
3. 转换为 `slide-2-flowchart.png`
4. 生成 PPT，嵌入流程图图片

### 示例 2: 批量处理流程图

```
用户: 帮我把 docs/outline.md 中的流程图都转成 PPT
```

执行步骤：
1. 读取大纲文件
2. 提取所有流程图块
3. 批量生成 drawio + PNG
4. 组装 PPT

## Integration with Other Skills

| Skill | 用途 |
|-------|------|
| `drawio-diagrams-enhanced` | 生成 drawio XML |
| `drawio-to-png` | 转换为 PNG 图片 |
| `batch-generate-flowcharts` | 批量处理多个流程图 |

## Common Issues

| 问题 | 解决方案 |
|------|----------|
| 流程图未识别 | 确保使用 ` ```flowchart ` 标记 |
| 图片模糊 | 使用 `-s 3` 高分辨率导出 |
| 图片位置不对 | 调整 `x, y, w, h` 参数 |
| 中文乱码 | 确保系统有中文字体 |

## Script Reference

项目提供了 PPT 生成脚本：

```bash
# 生成 Vibe Coding 演示文稿
node scripts/generate-vibe-coding-ppt.js

# 输出: docs/VibeCoding-Presentation-v7.pptx
```

如需自定义，修改脚本中的：
- `brandKit` - 品牌配置
- `createXxxSlide()` - 各幻灯片内容
- `slide.addImage()` - 图片嵌入位置
