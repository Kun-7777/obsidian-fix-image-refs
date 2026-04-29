# Obsidian 图片引用修复 Skill

一键修复 Obsidian vault 中图片不显示的问题。将所有 `![](path)` 格式的图片引用批量转换为 Obsidian 原生 wikilink 嵌入格式 `![[path]]`。

## 为什么需要这个 Skill？

Obsidian 中嵌入图片的正确格式是 wikilink 语法：

```
✅ ![[attachment/images/photo.jpg]]
❌ ![](images/photo.jpg)
```

`![](path)` 的问题：
- **路径相对于当前笔记**，笔记移动后图片全部失效
- **空格需要 `%20` 编码**，麻烦且不直观
- **非 Obsidian 原生格式**，跨笔记链接不稳定

`![[path]]` 的优势：
- **路径相对于 vault 根目录**，笔记随意移动不受影响
- **天然支持空格路径**，无需编码
- **Obsidian 原生支持**，性能更好

## 适用场景

- 从 Notion、Typora、Bear 等导入笔记后，图片全部不显示
- 批量修正笔记中的图片引用格式
- 整理 vault 时统一图片路径规范

## 安装

将此 skill 放入 Claude Code 的 skills 目录：

```
~/.claude/skills/fix-image-refs/SKILL.md
```

## 工作流程

### 第一步：简单查找
从笔记中挑一张图片的 hash 文件名，在 vault 中搜索实际位置。

### 第二步：按文档名匹配图片目录
如果图片按文档分目录存储，根据文档名与目录名的对应关系精确匹配，避免一刀切替换。

### 第三步：批量替换
确认路径后，用 `replace_all` 分两步完成：
1. 替换路径前缀 `![](images/...` → `![[attachment/images/...`
2. 替换尾部 `.jpg)` → `.jpg]]`（同时处理 `.png`、`.gif` 等）

### 验证
修复后自动检查格式正确性，确保 `![](` 残留为 0。

## 图片下载规范

- 统一存到 `attachment/` 目录
- 文件名使用英文（Windows 兼容性）
- `.canvas`、`.md`、`.drawio` 等工作文件不放 `attachment/`

## 许可证

MIT License
