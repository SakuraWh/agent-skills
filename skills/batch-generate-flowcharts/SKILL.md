---
name: batch-generate-flowcharts
description: Use when user needs to generate multiple flowcharts/diagrams at once from a directory of requirement files. Triggers when user mentions "批量生成流程图", "generate all diagrams", or wants to process multiple flowchart descriptions from files.
---

# Batch Generate Flowcharts

## Overview

批量读取目录下的流程图需求文件，依次生成对应的 Draw.io 图表文件。

## When to Use

- 用户需要批量生成多个流程图
- 用户有一个目录包含多个流程图描述文件
- 用户说"批量生成"、"生成所有流程图"等

## Directory Structure

```
flowcharts/
├── requirement-1.md    # 流程图需求文件
├── requirement-2.md    # 每个文件生成一个 drawio
└── ...
```

## Requirement File Format

每个需求文件应包含：

```markdown
# 图表标题

## 类型
flowchart / swimlane / architecture / comparison / custom

## 描述
[用自然语言描述流程图的节点、连接关系、布局要求]

## 样式要求（可选）
- 颜色主题：蓝色 / 绿色 / 彩色
- 布局方向：从左到右 / 从上到下
- 特殊要求：高亮某个节点等
```

## Workflow

```dot
digraph batch_flowcharts {
    rankdir=TB;

    "Start" [shape=ellipse];
    "Scan directory for .md files" [shape=box];
    "Files found?" [shape=diamond];
    "For each file" [shape=box];
    "Parse requirement" [shape=box];
    "Generate drawio XML" [shape=box];
    "Save .drawio file" [shape=box];
    "More files?" [shape=diamond];
    "Convert all to PNG" [shape=box];
    "Report results" [shape=box];
    "Done" [shape=ellipse];

    "Start" -> "Scan directory for .md files";
    "Scan directory for .md files" -> "Files found?";
    "Files found?" -> "For each file" [label="yes"];
    "Files found?" -> "Report results" [label="no"];
    "For each file" -> "Parse requirement";
    "Parse requirement" -> "Generate drawio XML";
    "Generate drawio XML" -> "Save .drawio file";
    "Save .drawio file" -> "More files?";
    "More files?" -> "For each file" [label="yes"];
    "More files?" -> "Convert all to PNG" [label="no"];
    "Convert all to PNG" -> "Report results";
    "Report results" -> "Done";
}
```

## Usage

### 基本用法

```
请批量生成 docs/flowcharts 目录下所有流程图
```

### 指定输出目录

```
批量生成 docs/flowcharts 目录的需求，输出到 docs/diagrams
```

## Implementation

### Step 1: Scan Directory

```bash
# 扫描目录获取所有 .md 文件
ls -la <directory>/*.md
```

### Step 2: Read Each File

使用 Read 工具读取每个需求文件的内容。

### Step 3: Generate Drawio

根据需求内容生成 Draw.io XML 格式文件，遵循 drawio-diagrams-enhanced skill 的规范。

核心元素：
- `mxCell` - 节点和连接线
- `mxGeometry` - 位置和尺寸
- `style` - 样式（颜色、形状、字体）

### Step 4: Save Files

```xml
<mxfile host="app.diagrams.net" modified="[timestamp]" agent="Claude">
  <diagram id="[id]" name="[name]">
    <mxGraphModel>
      <root>
        <!-- 图形元素 -->
      </root>
    </mxGraphModel>
  </diagram>
</mxfile>
```

### Step 5: Convert to PNG

**REQUIRED:** 生成所有 drawio 文件后，使用 draw.io CLI 转换为 PNG 图片：

```bash
# 批量转换目录下所有 drawio 文件
for f in output/*.drawio; do
    drawio -x -f png -o "${f%.drawio}.png" -s 3 --transparent "$f"
done
```

PNG 文件特点：
- 3x 缩放（适合 PPT 使用）
- 透明背景
- 文件名与 drawio 对应

> 详见 `drawio-to-png` skill 了解更多转换选项。

## Diagram Types Reference

| 类型 | 说明 | 关键样式 |
|------|------|----------|
| flowchart | 流程图 | `rounded=1` 矩形, `rhombus` 菱形 |
| swimlane | 泳道图 | `swimlane;horizontal=1` |
| architecture | 架构图 | 分层布局，容器框 |
| comparison | 对比图 | 两列并排，VS 分隔 |
| wbs | 工作分解结构 | 层级树状，编号 |
| raci | 责任矩阵 | 表格形式，颜色编码 |

## Color Schemes

### 蓝色主题（默认）
```
fillColor=#dae8fc;strokeColor=#6c8ebf;
```

### 绿色主题
```
fillColor=#d5e8d4;strokeColor=#82b366;
```

### 警告/高亮
```
fillColor=#f8cecc;strokeColor=#b85450;
```

### 中性/说明
```
fillColor=#fff2cc;strokeColor=#d6b656;
```

## Common Patterns

### 流程步骤
```xml
<mxCell id="step1" value="步骤名称" style="rounded=1;whiteSpace=wrap;html=1;fillColor=#dae8fc;strokeColor=#6c8ebf;" vertex="1" parent="1">
  <mxGeometry x="100" y="100" width="120" height="60" as="geometry"/>
</mxCell>
```

### 决策节点
```xml
<mxCell id="decision" value="条件?" style="rhombus;whiteSpace=wrap;html=1;fillColor=#ffe6cc;strokeColor=#d79b00;" vertex="1" parent="1">
  <mxGeometry x="100" y="200" width="80" height="80" as="geometry"/>
</mxCell>
```

### 连接线
```xml
<mxCell id="arrow" style="edgeStyle=orthogonalEdgeStyle;rounded=0;html=1;endArrow=classic;endFill=1;" edge="1" parent="1" source="step1" target="step2">
  <mxGeometry relative="1" as="geometry"/>
</mxCell>
```

## Output Example

执行完成后输出：

```
✅ 批量生成完成！

输入目录: docs/flowcharts/
输出目录: docs/diagrams/

生成结果:
├── process-a.drawio     (来自 process-a.md)
├── process-a.png        (PNG 图片，3x 缩放)
├── process-b.drawio     (来自 process-b.md)
├── process-b.png
├── architecture.drawio  (来自 architecture.md)
└── architecture.png

共生成 3 个 drawio 文件 + 3 个 PNG 图片
```

## Error Handling

- **目录不存在**: 提示用户检查路径
- **无 .md 文件**: 提示目录中没有需求文件
- **解析失败**: 跳过该文件，记录错误，继续处理其他文件
- **生成失败**: 记录具体错误信息

## Tips

1. **命名规范**: 需求文件名会作为生成的 drawio 文件名
2. **编码统一**: 文件使用 UTF-8 编码
3. **预览方式**: 生成后用 app.diagrams.net 打开验证
4. **批量修改**: 生成后可在 Draw.io 中批量调整样式
5. **PNG 图片**: 自动生成的 PNG 为 3x 缩放、透明背景，可直接用于 PPT
6. **重新转换**: 如需重新生成 PNG，单独运行 `node scripts/drawio-to-png.js <目录>`
