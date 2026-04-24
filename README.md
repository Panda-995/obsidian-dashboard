# 🏠 Obsidian Knowledge Base Dashboard

> A zero-configuration dashboard for Obsidian that auto-scans your vault and displays comprehensive writing statistics & visualizations.

Automatically scans all Markdown files in your Obsidian Vault and renders a full statistics dashboard in a single document:

- **📊 Stats Cards** — Total word count, total notes, today's word count, 7-day average
- **📅 Annual Heatmap** — GitHub-style contribution heatmap, last 365 days
- **🔥 Writing Streak** — Current streak, longest streak, total active days, avg reading time
- **📊 Monthly Trend** — Bar chart of monthly word counts, last 12 months
- **📅 30-Day Calendar** — Month-view calendar showing daily writing volume
- **🔄 Weekly Rhythm Donut** — Writing distribution by day of week (Monday-based)
- **📅 Yearly Overview** — Table: notes per year, total words, avg words per note
- **🏷️ Tag Cloud** — Visual word cloud of tag usage frequency
- **📂 Category Stats** — Bar chart of article categories
- **💊 Article Health** — Completion rate of description/tags/word count/reading time
- **📏 Word Count Distribution** — 5-tier word count bucket distribution
- **🔗 Link Stats** — Internal links, external links, avg words, avg reading time
- **📚 Top 10 Longest** — The 10 longest articles in your vault
- **🔄 Recently Updated** — 10 most recently updated articles
- **🕐 Recently Created** — 10 most recently created articles

## 📸 Preview

> Open the dashboard document — data loads automatically in ~10-30 seconds depending on vault size.

## 🚀 Quick Start

### Prerequisites

1. Install the following Obsidian community plugins:
   - [Dataview](https://github.com/blacksmithgu/obsidian-dataview) (required)
   - [Obsidian Style Settings](https://github.com/mgmeyers/obsidian-style-settings) (optional)
   - [Datacore](https://github.com/moelkaufman/obsidian-datacore) (optional)

2. Enable DataviewJS in Obsidian settings: **Settings → Dataview → Enable JavaScript Queries**.

### Installation

#### Step 1: Add CSS Snippet

Copy `snippets/dashboard-stats.css` into your vault's `.obsidian/snippets/` folder:

```
your-vault/
└── .obsidian/
    └── snippets/
        └── dashboard-stats.css
```

Then go to **Settings → Appearance → CSS Code Snippets** and enable `dashboard-stats`.

#### Step 2: Create Dashboard Document

Copy the content of `templates/dashboard-template.md` into a new note in your vault (e.g., `00-Dashboard`).

#### Step 3: Refresh

Open the note — the DataviewJS code block will auto-execute, scanning your vault and rendering all statistics. First load takes 10-30 seconds depending on note count.

## 📝 Frontmatter Properties

The dashboard reads these properties from your notes' YAML frontmatter:

| Property | Field Name | Required | Example |
|----------|------------|----------|---------|
| Created | `创建时间` / `创建日期` | No* | `2025-03-26` |
| Updated | `更新时间` / `更新日期` | No | `2026-04-24` |
| Author | `作者` | No | `Your Name` |
| Description | `简介` | No | `A brief description...` |
| Tags | `标签` / `tags` | No | `[tech, tutorial]` |
| Category | `分类` | No | `Technology` |
| Word Count | `字数统计` | No | `"1248"` |
| Reading Time | `阅读时间` | No | `"4分钟"` |

> \* If `创建时间` is not set, falls back to file modification time (`mtime`).

### Example Frontmatter

```yaml
---
tags:
  - tech
  - tutorial
简介: A comprehensive guide to Docker deployment
更新时间: 2026-04-24
创建时间: 2025-03-26
作者: Your Name
标签:
  - tech
  - docker
分类: Technology
字数统计: "1248"
阅读时间: "4分钟"
---
```

## 🎨 Customization

### Change Heatmap Colors

Edit `snippets/dashboard-stats.css` and the color array in `dashboard-template.md`:

```css
.heatmap-cell.level-1 { background: rgba(167, 131, 1, 0.2); }
.heatmap-cell.level-2 { background: rgba(167, 131, 1, 0.45); }
.heatmap-cell.level-3 { background: rgba(167, 131, 1, 0.7); }
.heatmap-cell.level-4 { background: rgba(167, 131, 1, 0.95); }
```

Replace `rgba(167, 131, 1, ...)` with your preferred color (e.g., `rgba(0, 122, 255, ...)` for blue).

### Add/Remove Stat Cards

In `dashboard-template.md`, find the `Stats Cards` section and modify the array:

```javascript
[['🆕', 'New Metric', 'value']].forEach(...)
```

## ⚙️ How It Works

1. **Batch Scanning** — Reads all Markdown files in batches of 30 to avoid UI blocking
2. **Frontmatter Parsing** — Uses Obsidian `metadataCache` with regex fallback for Chinese field names
3. **Word Counting** — Strips frontmatter, counts raw characters
4. **Time Handling** — `创建时间` > `创建日期` > file `mtime` (fallback)
5. **Rendering** — Uses `this.container` API and SVG for Electron compatibility

## 📁 Project Structure

```
obsidian-dashboard/
├── README.md                         # This file
├── LICENSE                           # MIT License
├── snippets/
│   └── dashboard-stats.css           # CSS styles (copy to .obsidian/snippets/)
└── templates/
    └── dashboard-template.md         # Dashboard template (copy into your vault)
```

## 🤝 Contributing

Issues and pull requests are welcome!

## 📄 License

MIT License — Copyright (c) 2025 [Panda-995](https://github.com/Panda-995)
