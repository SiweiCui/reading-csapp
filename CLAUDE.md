# CSAPP 阅读项目

## 项目概述

基于 **CSAPP 可编辑文字版.pdf**（775 页，文字版）逐章阅读学习《深入理解计算机系统》，按章节生成 Markdown 笔记。

## 环境

| 工具 | 路径/版本 |
|------|-----------|
| Python | `C:\Program Files\Python313\python.exe` (3.13) |
| uv | `C:\Users\cuisiwei\AppData\Roaming\Python\Python313\Scripts\uv.exe` |
| 虚拟环境 | `../.venv/`（uv 管理，父目录共享，所有阅读项目复用） |
| PDF 库 | `pypdf`（非 PyPDF2，后者中文字体支持差） |
| PDF 工具 | `../tools/`（父目录共享，从 `~/.claude/tools/pdf-tools/` 复制） |

### 环境初始化命令

> 虚拟环境和工具位于父目录 `../`（`C:\Users\cuisiwei\Desktop\阅读\`），所有阅读项目共享。只需初始化一次。

```bash
# 设置 PATH 以使用 uv
export PATH="$PATH:/c/Users/cuisiwei/AppData/Roaming/Python/Python313/Scripts"

# 安装依赖（仅首次，在父目录下执行）
cd "C:/Users/cuisiwei/Desktop/阅读/"
uv venv --python 3       # 如 ../.venv 不存在
uv pip install pypdf     # 基础依赖（必装）
uv pip install pytesseract pdf2image Pillow  # OCR 依赖（按需，本书不需要）

# 工具脚本不存在时
cp -r ~/.claude/tools/pdf-tools/ ../tools/
```

### 解决编码问题

Git Bash 终端默认 GBK 编码，运行工具时需设置：
```bash
PYTHONIOENCODING=utf-8 ../.venv/Scripts/python ../tools/xxx.py ...
```

## PDF 信息

- **文件**：`CSAPP可编辑文字版.pdf`
- **总页数**：775 页
- **类型**：文字版（PyPDF2/pypdf 可直接提取文本，无需 OCR）
- **Offset**：0（PDF 页码 = 印刷页码，一一对应）
- **大纲条目数**：175 条（完整书签目录）

## 全书目录

### 第一部分：程序结构和执行（p.57）

| 章节 | 标题 | PDF 页码 |
|------|------|----------|
| 第 1 章 | 计算机系统漫游 | p.37 |
| 第 2 章 | 信息的表示和处理 | p.58 |
| 第 3 章 | 程序的机器级表示 | p.145 |
| 第 4 章 | 处理器体系结构 | p.279 |
| 第 5 章 | 优化程序性能 | p.377 |
| 第 6 章 | 存储器层次结构 | p.435 |

### 第二部分：在系统上运行程序（p.499）

| 章节 | 标题 | PDF 页码 |
|------|------|----------|
| 第 7 章 | 链接 | p.500 |
| 第 8 章 | 异常控制流 | p.537 |
| 第 9 章 | 虚拟内存 | p.595 |

### 第三部分：程序间的交互和通信（p.656）

| 章节 | 标题 | PDF 页码 |
|------|------|----------|
| 第 10 章 | 系统级 I/O | p.657 |
| 第 11 章 | 网络编程 | p.677 |
| 第 12 章 | 并发编程 | p.716 |

### 附录

| 内容 | PDF 页码 |
|------|----------|
| 附录 A：错误处理 | p.764 |
| 参考文献 | p.768 |

## 工具速查

所有工具运行前缀：`PYTHONIOENCODING=utf-8 ../.venv/Scripts/python ../tools/`

| 工具 | 用途 | 示例 |
|------|------|------|
| `list_outline.py` | 查看大纲/搜索章节 | `--pdf "CSAPP可编辑文字版.pdf" "链接"` |
| `read_page.py` | 按页码读取 | `--pdf "CSAPP可编辑文字版.pdf" 37` (印刷页37) |
| `read_page.py --pdf-page` | 按 PDF 页号读取 | `--pdf "CSAPP可编辑文字版.pdf" --pdf-page 37` |
| `read_section.py` | 按章节号提取整节 | `--pdf "CSAPP可编辑文字版.pdf" 2.1` |
| `read_section.py --list` | 列出所有章节 | `--pdf "CSAPP可编辑文字版.pdf" --list` |
| `ocr_page.py` | OCR 影印版页面 | 本书不需要 |

## 阅读工作流

1. **用户指定章节**（如"读第 1 章"、"读 2.1 节"）
2. **运行对应工具提取内容**：
   - 整章 → `read_section.py`（用章节号匹配）
   - 单页/页码范围 → `read_page.py`
3. **用中文总结内容**：核心概念、关键公式（LaTeX `$...$`）、重要结论用 `>` 引用块. 注意，对于阅读过程中理解起来可能有困难的概念、技术，以及重要的知识点，需要讲的更详细一些，举一些具体的例子（如代入具体运行情境的数值）或者列出一些类比，来帮助用户理解。如果有技术发展历史相关的内容，也需要记录，用户对此感兴趣。
4. **写入笔记**：命名为 `ChapterXX.md`，格式见下方
5. **询问记录**：总结完毕后询问用户是否需要记录到笔记中

## 笔记格式

```markdown
# CSAPP 阅读笔记 — 第 X 章 <章节标题>

## <章节标题>

### <小节标题>（pp.<起止页码>）

<内容总结：中文为主，关键术语保留英文原文，公式用 LaTeX>

> 重要结论或公式

- 要点列表
- …

#### Q&A

在整理 Q&A 时，需要将 Q&A 整理到问题所对应的内容的附近。

> **Q:** <问题>
>
> **A:** <回答>
```

## 注意事项

- 笔记用中文撰写，关键术语首次出现时标注英文原文
- 公式统一用 LaTeX 语法：`$...$` 行内，`$$...$$` 独立行
- Offset 固定为 0，整个会话中保持不变
- 问答默认记录到对应小节的 `#### Q&A` 块中，除非用户明确说不用记
- 不要使用 `PyPDF2`，必须使用 `pypdf`
