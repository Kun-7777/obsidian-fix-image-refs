---
name: fix-image-refs
description: 修复 Obsidian vault 中笔记的图片引用格式。当用户提到图片不显示、图片引用格式有问题、图片路径错误、`![](...)` 格式的图片引用、或者需要将图片引用批量改为 wikilink 格式时，使用此 skill。也用于处理从外部导入笔记后的图片路径修正。
---

# 图片引用修复

## 唯一正确格式

Obsidian 中嵌入图片的**唯一正确格式**是 wikilink 嵌入语法：

```
![[path/from/vault/root/image.jpg]]
```

**禁止使用** markdown 语法 `![](path)`。原因：
- `![](path)` 路径相对当前笔记，笔记移动后全部失效
- `![[path]]` 路径相对 vault 根，笔记随便移动都不影响
- `![[...]]` 天然支持空格路径；`![]()` 遇到空格需要 `%20` 编码，麻烦且不直观

## 诊断与修复流程

当用户反馈"图片不显示"或你发现笔记中用了 `![](...)` 格式时，按以下流程操作：

### 第一步：简单查找

从笔记中挑一张图片的 hash 文件名，用 Glob 直接搜它在 vault 中的实际位置：

```
Glob: **/hash.jpg
```

如果顺利找到了——比如图片就在 `attachment/images/` 下，路径简单清晰——直接修正即可，别想复杂了。

### 第二步：按文档名匹配图片目录（简单查找找不到时）

如果第一步找不到，图片很可能按文档分了子目录。🔴 **最常见错误**：此时一刀切地把路径前缀全批量替换成 `attachment/images/`。

**正确做法**：

1. 用 Glob 列出 `attachment/images/` 下的子目录，注意目录名和文档名之间的对应规律。比如：

```
笔记: 小学数学教材中的大道理2.md
图片: attachment/images/Big Ideas Behind Elementary School Math Textbooks2/xxx.jpg
笔记: 小学数学教材中的大道理3.md
图片: attachment/images/Big Ideas Behind Elementary School Math Textbooks3/xxx.jpg
```

2. **文档名和目录名明显是对应关系**——编号相同、关键词重合、或者中英文对应。利用这个规律，为每个文档匹配它专属的图片目录。

3. 如果自己看不出来对应关系，**直接问用户**："这个文档对应的图片在哪个目录里？" 别硬猜。

4. 不同文档的图片分属不同目录时，**逐文档单独替换**，不要图省事把所有文档的图片全指向同一个目录。

### 第三步：批量替换

确认正确路径后，用 Edit 工具 `replace_all` 分两步完成：

1. **替换路径前缀**：
   - `old`: `![](images/`（或原错误路径）
   - `new`: `![[attachment/images/正确的子目录/`

2. **替换尾部括号**（注意处理所有常见后缀）：
   - `old`: `.jpg)` → `new`: `.jpg]]`
   - `old`: `.png)` → `new`: `.png]]`
   - `old`: `.gif)` → `new`: `.gif]]`
   - `.jpg)` `.png)` `.gif)` 几乎不会出现在正文中，replace_all 是安全的

### 验证

修复后用 Grep 随机抽查几行，确认格式正确：

```
grep: !\[\[.*\]\]    → 应有匹配
grep: !\[\]\(         → 应为 0 匹配
```

## 图片下载与保存

从网页等外部来源下载图片保存到 vault 时：

- **统一存 `attachment/` 目录**，嵌入时用 `![[attachment/文件名.png]]`
- **文件名用英文**：Windows 环境下 bash 处理中文路径会出错，文件名使用英文字母和数字
- **只放附件**：`attachment/` 只放图片、PDF、文档等嵌入型附件。`.canvas` `.md` `.drawio` 等 Obsidian 工作文件放到 vault 根目录或对应业务文件夹，严禁放进 `attachment/`
