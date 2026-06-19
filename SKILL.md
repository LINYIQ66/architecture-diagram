---
name: architecture-diagram
description: "Dark-themed SVG architecture/cloud/infra diagrams as HTML. No dependencies, works offline."
version: 1.0.0
author: "Based on Cocoon-AI/architecture-diagram-generator"
license: MIT
platforms: [linux, macos, windows]
---

# Architecture Diagram Skill

Generate professional, dark-themed technical architecture diagrams as standalone HTML files with inline SVG graphics. No external tools, no API keys, no rendering libraries.

## Scope

**Best suited for:**
- Software system architecture (frontend / backend / database layers)
- Cloud infrastructure (VPC, regions, subnets, managed services)
- Microservice / service-mesh topology
- Database + API map, deployment diagrams

**Look elsewhere for:**
- Physics, chemistry, biology diagrams
- Hand-drawn whiteboard sketches (use excalidraw)
- Animated explainers

## Workflow

1. User describes their system architecture
2. Generate the HTML file following the design system
3. Save to a `.html` file
4. User opens in any browser — works offline

## Design System

### Color Palette

| Component Type | Fill (rgba) | Stroke (Hex) |
| :--- | :--- | :--- |
| **Frontend** | `rgba(8, 51, 68, 0.4)` | `#22d3ee` (cyan-400) |
| **Backend** | `rgba(6, 78, 59, 0.4)` | `#34d399` (emerald-400) |
| **Database** | `rgba(76, 29, 149, 0.4)` | `#a78bfa` (violet-400) |
| **AWS/Cloud** | `rgba(120, 53, 15, 0.3)` | `#fbbf24` (amber-400) |
| **Security** | `rgba(136, 19, 55, 0.4)` | `#fb7185` (rose-400) |
| **Message Bus** | `rgba(251, 146, 60, 0.3)` | `#fb923c` (orange-400) |
| **External** | `rgba(30, 41, 59, 0.5)` | `#94a3b8` (slate-400) |

### Typography & Background
- **Font:** JetBrains Mono (Monospace), loaded from Google Fonts
- **Sizes:** 12px (Names), 9px (Sublabels), 8px (Annotations)
- **Background:** Slate-950 (#020617) with subtle 40px grid pattern

### SVG Background Grid
```svg
<pattern id="grid" width="40" height="40" patternUnits="userSpaceOnUse">
  <path d="M 40 0 L 0 0 0 40" fill="none" stroke="#1e293b" stroke-width="0.5"/>
</pattern>
```

## Technical Details

### Component Rendering
Components are rounded rectangles (rx="6") with 1.5px strokes. Use double-rect masking:
1. Draw opaque background rect (#0f172a)
2. Draw semi-transparent styled rect on top

### Connection Rules
- Z-Order: Draw arrows early (behind components)
- Security Flows: Dashed lines in rose (#fb7185)
- Security Groups: Dashed (4,4), rose color
- Regions: Large dashed (8,4), amber color, rx="12"

### Spacing
- Standard Height: 60px (Services), 80-120px (Large)
- Vertical Gap: Minimum 40px
- Legend: Outside all boundary boxes, 20px below lowest boundary

## Document Structure

1. **Header:** Title with pulsing dot indicator
2. **Main SVG:** Diagram in rounded border card
3. **Summary Cards:** Three info cards below diagram
4. **Footer:** Minimal metadata

## Output Requirements

- Single self-contained `.html` file
- No external dependencies (except Google Fonts)
- No JavaScript — pure CSS for animations
- Works in any modern browser
