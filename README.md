# 生物化学 Anki 卡片仓库

这是一个基于 Markdown 维护的**生物化学 Anki 卡片仓库**，用于整理生物化学各章节考点（名词解释、简答与论述题等），并附带本地工具将 Markdown 卡片一键打包为 `.apkg` 牌组或从 `.apkg` 反向导出以支持往返编辑。

## 仓库内容

| 路径 | 说明 |
| --- | --- |
| `Ch.01 ...` ~ `Ch.37 Others/` | 共 37 个章节目录，每章包含 `card.md`（当前合计 **426 张卡片**；`Ch.36 基因组学和蛋白质组学/card.md` 暂为空，待补充）。章节配套图片位于对应目录的 `media/` 下（当前共 3 张图片）。 |
| [index.md](index.md) | 按章节汇总的全部卡片正面（Front）索引，便于快速检索知识点。 |
| [生物化学.apkg](生物化学.apkg) | 已打包好的 Anki 牌组文件，可直接导入 Anki 使用。 |
| [生物化学知识汇总.pdf](生物化学知识汇总.pdf) | 生物化学知识汇总 PDF 参考资料。 |
| `Scripts/` | 打包与反向导出工具目录，包含 [markdown_to_anki.py](Scripts/markdown_to_anki.py)、[requirements.txt](Scripts/requirements.txt)、[run.bat](Scripts/run.bat) 以及技术文档 [manual.md](Scripts/manual.md)。 |

## 简要使用方法

### 1. 直接导入学习

如果你只想背卡片，直接下载本仓库根目录的 [生物化学.apkg](生物化学.apkg)，在 Anki 中点击「文件 → 导入」即可。

### 2. 修改卡片并重新生成 `.apkg`

需要 **Python 3.10+**。在仓库根目录执行：

```powershell
# 安装依赖（仅 genanki 与 Markdown）
python -m pip install -r Scripts/requirements.txt

# 启动图形界面（Windows 也可直接双击 Scripts/run.bat）
python Scripts/markdown_to_anki.py
```

在窗口中选择「选择牌组文件夹」并指向本仓库根目录，点击「生成 .apkg 文件」即可自动按章节生成 subdeck。脚本会自动忽略 `Scripts/`、`README.md`、`index.md` 等非卡片文件与目录。

也支持命令行调用：

```powershell
# 正向打包整个仓库
python Scripts/markdown_to_anki.py build . -o "生物化学.apkg"

# 反向导出 .apkg 为 Markdown 与媒体文件夹
python Scripts/markdown_to_anki.py export "生物化学.apkg" -o "导出目录"
```

### 3. 卡片基本格式

每张卡片依次包含 `### Front` 与 `### Back`，以独占一行的 `---` 分隔（支持 MathJax `\(...\)` / `\[...\]`、Mermaid 图表、表格、`<mark>` 高亮和 `media/` 图片）：

```markdown
### Front
问题或名词解释标题

### Back
答案正文（支持公式、表格、图片与 Mermaid）

---
```

## 详细文档

有关目录映射规则、忽略列表、稳定 GUID 与 `anki-id` 机制、往返导出编辑、媒体处理、代码结构及维护计划等详细内容，请查阅技术手册：

👉 **[Scripts/manual.md](Scripts/manual.md)**
