# Agent Skills - Diagram & Presentation Tools

A collection of AI agent skills for diagram generation and presentation building.

## Skills

### drawio-to-png

Convert `.drawio` files to PNG/SVG images for embedding in PPTs, documents, or sharing.

**Features:**
- Batch conversion support
- High DPI output (3x scale for PPT)
- Transparent background
- Multiple format support (PNG, SVG, PDF)

```bash
npx skills add your-username/agent-skills --skill drawio-to-png
```

### batch-generate-flowcharts

Generate multiple flowcharts/diagrams at once from a directory of requirement files.

**Features:**
- Parse markdown requirement files
- Generate Draw.io XML
- Auto-convert to PNG images
- Support multiple diagram types (flowchart, swimlane, architecture, comparison)

```bash
npx skills add your-username/agent-skills --skill batch-generate-flowcharts
```

### pptx-presentation-builder

Build professional PPTX presentations with flowchart support.

**Features:**
- Auto-detect flowcharts in outline
- Convert flowcharts to PNG and embed
- Brand-aligned layouts
- Multiple slide types

```bash
npx skills add your-username/agent-skills --skill pptx-presentation-builder
```

## Installation

Install all skills:

```bash
npx skills add your-username/agent-skills
```

Install specific skill:

```bash
npx skills add your-username/agent-skills --skill drawio-to-png
```

## Requirements

- **drawio-to-png**: Requires draw.io desktop app for CLI conversion
- **batch-generate-flowcharts**: Node.js environment
- **pptx-presentation-builder**: Node.js with pptxgenjs package

## Workflow

```
Requirement Files → batch-generate-flowcharts → .drawio files
                                                     ↓
                                              drawio-to-png
                                                     ↓
                                              PNG images
                                                     ↓
                                        pptx-presentation-builder
                                                     ↓
                                            presentation.pptx
```

## License

MIT
