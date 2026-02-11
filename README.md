# Markdown to PDF

Convert Markdown to beautiful PDF documents with custom themes, code highlighting, and table of contents.

## Features

- Custom themes (GitHub, Academic, Resume)
- Syntax highlighting for 100+ languages
- Auto-generated table of contents
- Page headers and footers
- Custom CSS support
- CLI and programmatic API
- Watch mode for live preview

## Installation

```bash
npm install -g markdown-to-pdf
# or
npx markdown-to-pdf
```

## CLI Usage

```bash
# Basic conversion
md2pdf document.md

# With options
md2pdf document.md \
  --output report.pdf \
  --theme github \
  --toc \
  --highlight-theme dracula

# Watch mode
md2pdf document.md --watch
```

## Programmatic API

```typescript
import { convertToPdf } from 'markdown-to-pdf';

await convertToPdf({
  input: 'document.md',
  output: 'document.pdf',
  theme: 'github',
  toc: true,
  tocDepth: 3,
  highlightTheme: 'github-dark',
  header: '<div style="text-align:center">My Document</div>',
  footer: '<div style="text-align:center">Page {{page}}</div>',
  margin: {
    top: '20mm',
    bottom: '20mm',
    left: '15mm',
    right: '15mm',
  },
});
```

## Themes

### GitHub Theme
Clean, familiar GitHub-style rendering.

### Academic Theme
Perfect for papers and reports with serif fonts.

### Resume Theme
Optimized for single-page resumes/CVs.

### Custom Theme

```typescript
await convertToPdf({
  input: 'document.md',
  css: `
    body {
      font-family: 'Inter', sans-serif;
      line-height: 1.6;
    }
    h1 {
      color: #2563eb;
      border-bottom: 2px solid #2563eb;
    }
    code {
      background: #f1f5f9;
      padding: 2px 6px;
      border-radius: 4px;
    }
  `,
});
```

## Frontmatter Support

```markdown
---
title: My Document
author: John Doe
date: 2026-01-15
toc: true
theme: academic
---

# Introduction

Your content here...
```

## License

MIT