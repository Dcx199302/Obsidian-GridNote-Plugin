# Grid Note

**A focused tree-card view for Markdown — built for reading, learning, and structured thinking.**

![Grid Note](images/gridnote-view.png)

## Why Grid Note

Long documents are hard to scan. Grid Note turns every heading into a card arranged as an interactive tree — keep the big picture while diving into details.

- **Tree-card reading** — H1–H6 become foldable cards you can navigate and search
- **Inline editing** — click a card to edit with CodeMirror, always in sync with the source
- **Fast navigation** — arrow keys move between parents, siblings, and children
- **Full-text search** — live highlights and match counters across the document
- **Copy & share** — export any card or subtree as Markdown, rich text, or PNG
- **File tree browser** — browse and jump between vault files

## Installation

**Community plugins** — search "Grid Note" in Obsidian's community plugin directory (once listed).

**BRAT**

1. Install [BRAT](https://github.com/TfTHacker/obsidian42-brat)
2. Add `Dcx199302/Obsidian-GridNote-Plugin` as a Beta plugin
3. Enable Grid Note

**Manual**

1. Download `obsidian-gridnote-<version>.zip` from [Releases](https://github.com/Dcx199302/Obsidian-GridNote-Plugin/releases)
2. Extract to `.obsidian/plugins/grid-note/`
3. Enable the plugin in Obsidian settings

## 中文简介

Grid Note 将 Markdown 转换为树状卡片视图，支持内联编辑、全文搜索与图片导出，适合长文档阅读与结构化学习。

## Development

```bash
npm install
npm run test
npm run build
```

## 发布流程

- 发布产物固定为 `main.js`、`manifest.json`、`styles.css`
- 推送 tag 后由 [release.yml](.github/workflows/release.yml) 自动构建并在当前仓库创建 Release

### 1. 准备版本

1. 修改 `package.json` 中的 `version`
2. 执行 `npm run version` 同步 `manifest.json` 与 `versions.json`
3. 运行 `npm run test && npm run build` 验证
4. 提交并推送版本变更

### 2. 打 tag 并推送

```bash
git tag "1.1.0"
git push origin "1.1.0"
```


Requires Node.js 20+ and Obsidian 0.15.0+ (desktop only).

## License

[MIT](./LICENSE) © ChengDong Xu
