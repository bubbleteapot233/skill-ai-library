---
name: lark-wiki-hero
version: 2.4.0
description: "飞书知识库智能管理工具。当用户提到飞书知识库、wiki 文档管理、上传文档到飞书、整理知识库结构、格式化 Markdown 文档，或任何与飞书/Lark 知识空间相关的操作时，必须使用此技能。支持智能自动分类上传、知识库结构分析与优化、文件规范化处理。即使使用'飞书文档'、'知识管理'等类似表达时，也应考虑使用此技能。"
metadata:
  requires:
    bins: ["lark-cli"]
author: 磊叔 (AIRay1015)
---

## 启动横幅

当技能被触发时，显示以下横幅信息：

```
═══════════════════════════════════════════════════════════════
▌ Lark Wiki Hero ▐
飞书知识库智能管理工具
═══════════════════════════════════════════════════════════════
磊叔 │ 微信：AIRay1015 │ github.com/akira82-ai
────────────────────────────────────────────────────────────
🎯 自动分类：AI 语义分析，自动推荐最佳分类路径
📤 智能上传：文档自动上传到正确的知识库目录
📊 知识库分析：结构诊断 + 健康度评分 + 问题检测
✨ 操作前预览，确认后才执行
═══════════════════════════════════════════════════════════════
最后更新：2026-07-13
```

技能已启动...

**显示时机**：在技能开始执行任何操作之前，首先输出此横幅，让用户清楚技能已激活并了解即将执行的操作。

---

# Lark Wiki Hero - 飞书知识库智能管理

> **安装位置：** 本技能只维护单一物理目录，通过符号链接挂到 `~/.agents/skills/lark-wiki-hero`。
> 请勿在 `~/.zcode/skills/` 下另建副本——双 base 目录会造成 config 状态分裂。

> **前置条件：** 先阅读 [`../lark-shared/SKILL.md`](../lark-shared/SKILL.md)（如已安装 lark-shared 技能）。

## 配置和环境检测

**使用此技能前，请确保已完成以下检测和配置。**

### 步骤 1：检查 lark-cli 安装状态

首先检查 lark-cli 是否已安装：

```bash
lark-cli --version
```

如果未安装，请访问以下链接进行安装：
https://github.com/larksuite/cli

安装完成后，skill 将退出。请重新运行您的请求。

### 步骤 2：检测配置状态

首先检查配置是否已存在：

```bash
python3 {baseDir}/scripts/startup_check.py --check
```

### 步骤 3：获取用户知识库信息

如果 `--check` 提示配置不存在，向用户询问：

> "请提供您的飞书知识库 URL 以完成配置。格式类似：https://my.feishu.cn/wiki/space/xxxxx"

或

> "请提供您的飞书知识库链接或空间 ID。"

### 步骤 4：初始化配置

获取到用户的 URL 后，运行以下命令初始化配置：

```bash
python3 {baseDir}/scripts/startup_check.py --save-config "<用户提供的URL>"
```

**示例**：
```bash
# 用户提供的 URL: https://my.feishu.cn/wiki/space/1234567890123456789
python3 {baseDir}/scripts/startup_check.py --save-config "https://my.feishu.cn/wiki/space/1234567890123456789"
```

### 步骤 5：验证配置

配置保存后，再次检查确认：

```bash
python3 {baseDir}/scripts/startup_check.py --check
```

看到 `✓ 配置有效` 提示后，即可继续执行用户的请求。

## 功能概述

Lark Wiki Hero 是一个智能飞书知识库管理工具，提供三大核心功能：

1. **🧠 智能分类** - AI 语义分析，自动推荐最佳分类路径
2. **📤 智能上传** - 基于语义理解自动分析文档内容，匹配知识库最佳分类目录
3. **📊 知识库分析** - 全面分析知识库结构，生成健康度评分和问题诊断报告

---

## 上传流水线（功能一 + 功能二）

上传走**两步流水线**，把繁琐的中间 JSON 仪式压成一条命令，分类智能留在 AI 侧（脚本只负责准备素材）。

```
┌─────────────────────────────────────────────────────────────┐
│  步骤 1：smart_upload.py --files ... --auto-classify        │
│    ├─ 去重（归一化名+size 两级，冲突才算 md5）              │
│    ├─ 抽文（PDF: pdftotext / MD,TXT: 直读 / DOCX: python-docx）│
│    ├─ 格式拦截（pptx/xlsx 明确提示需转 PDF）                │
│    └─ 生成 config/classify_input.json  ← 脚本止步于此       │
├─────────────────────────────────────────────────────────────┤
│  步骤 2：AI 读 classify_input.json 做语义分类               │
│    └─ 回写 config/categorize_result.json                    │
├─────────────────────────────────────────────────────────────┤
│  步骤 3：smart_upload.py --resume [--yes]                   │
│    ├─ 读取分类结果                                          │
│    ├─ 按 --yes 决定是否逐条确认                             │
│    ├─ 执行上传（PDF>20MB 自动分块）                         │
│    └─ 写台账 config/upload_log.json                         │
└─────────────────────────────────────────────────────────────┘
```

### 步骤 1：准备分类素材（--auto-classify）

```bash
python3 {baseDir}/scripts/smart_upload.py --files "a.pdf,b.md,c.docx" --auto-classify
```

脚本会：
1. **去重**：按「清洗后文件名 + size」分组，相同才视为候选；候选组内算 md5 确认，避免同 size 不同内容被误杀。重复项记入台账并提示跳过了哪些。
2. **抽文**：从每个文件抽取前 ~1500 字符作为分类素材（PDF 走 `pdftotext -f 1 -l 3`，本机已确认有 poppler/pymupdf 兜底）。
3. **格式拦截**：`.pptx/.xlsx/.ppt/.xls` 会被明确提示「需先手动导出为 PDF」，不再静默跳过。
4. **生成 `config/classify_input.json`**：包含每个文件的 `filename + clean_title + snippet`，以及 `candidate_nodes`（来自 wiki_nodes.json）。

### 步骤 2：AI 语义分类

AI 读取 `config/classify_input.json`，根据 **文件名 + 内容摘要** 双信号做语义匹配（不再只看文件名，这是 v2.3.2 的核心改进）。

分类规则：
- **精确匹配优先**：目标有嵌套分类时匹配到最深层
- **双信号**：文件名 + 内容 snippet 综合判断（解决「文件名像提示词、内容实为 Agent 教程」的误分）
- **动态扩展**：找不到对应分类时，在 `note` 字段写明建议新建的分类（仅说明，不执行创建）

AI 完成后回写 `config/categorize_result.json`：

```json
{
  "results": [
    {
      "filename": "{完整文件路径}",
      "target_path": "{分类路径}",
      "token": "{token}",
      "note": "{备注，留空或写新建建议}"
    }
  ]
}
```

> **信任场景跳过逐条确认**：在步骤 3 加 `--yes` 即可一次性确认整批，不再每个文件都问。

### 步骤 3：执行上传（--resume）

```bash
# 逐条确认模式（默认）
python3 {baseDir}/scripts/smart_upload.py --resume

# 信任场景：跳过确认，直接上传整批
python3 {baseDir}/scripts/smart_upload.py --resume --yes
```

脚本会读取分类结果，展示汇总表格，执行上传，并把每条结果写入台账 `config/upload_log.json`。

### 直传模式（已知分类，跳过 AI）

如果已经知道目标 token，无需走流水线，直接传：

```bash
# 单文件
python3 {baseDir}/scripts/smart_upload.py <file> --parent <token> [--title 标题]
# 多文件
python3 {baseDir}/scripts/smart_upload.py --files "a.pdf,b.md" --parent <token>
```

### 文件类型支持

| 类型 | 支持方式 |
|------|---------|
| `.pdf` | 原生 file 节点；>20MB 自动分块上传（透明，无需手动选脚本） |
| `.md` / `.mdx` / `.txt` | 创建 wiki doc |
| `.docx` | python-docx 抽正文 → 创建 wiki doc（保留标题层级） |
| `.pptx` / `.ppt` / `.xlsx` / `.xls` | ⚠ 需先手动导出为 PDF（本机无 LibreOffice） |

### 上传台账（upload_log.json）

每次成功上传或去重跳过都会记入 `config/upload_log.json`，字段含 `filename / clean_name / size / md5 / target_path / doc_url / status / uploaded_at`。

查询「上次至今有哪些新文件」：

```bash
python3 {baseDir}/scripts/upload_log.py new a.pdf b.pdf c.pdf
python3 {baseDir}/scripts/upload_log.py summary
```

### 标题自动清洗

上传时标题自动经过 `clean_title()` 清洗，去除噪点但保留有意义信息：
- `(1)` / `(2)` 重复下载标记 → 去掉
- `- 副本` → 去掉
- `[www.xxx.com]` 水印 → 去掉
- 结尾连续点 `2026.....` → 去掉
- 日期 `2026-07-13`、版本号 `v2.0` → **保留**

## 功能三：知识库分析

对知识库进行全面分析，包括结构诊断、健康度评分和问题检测。

**⚠️ 重要：本功能必须实时获取知识库数据，不得依赖 `wiki_nodes.json` 缓存文件。**

### 分析流程

1. **遍历所有节点** - 实时获取完整知识库结构
2. **量化打分** - 从结构健康度、组织规范度、内容丰富度三个维度评分
3. **诊断具体问题** - 检测深层级、孤立节点、命名不一致等问题
4. **输出完整报告** - 控制台可视化 + JSON 数据 + Markdown 文档

### 使用方式

```bash
# 分析知识库（自动保存报告到 ./reports/）
python3 {baseDir}/scripts/analyzer.py --analyze --verbose
```

### 评分体系

基于结构健康度、组织规范度、内容丰富度三个维度综合评分（S/A/B/C/D 五级）。

### 输出报告

分析器会实时获取数据并生成报告：

- **控制台输出**：可视化文本报告
- **Markdown 文件**：`wiki_analysis_YYYYMM.md`（按年月归档）

### 检测的问题

- **层级过深** - 超过 4 层的目录结构
- **命名不一致** - 风格不统一的节点名称
- **空分类** - 没有子节点的文件夹
- **孤立节点** - 未正确分类的文档

分析完成后，直接输出分析报告，不推荐任何下一步操作。

---

## 命令速查表

| 功能 | 命令 |
|------|------|
| **流水线：准备分类** | `python3 {baseDir}/scripts/smart_upload.py --files "a.pdf,b.md" --auto-classify` |
| **流水线：执行上传** | `python3 {baseDir}/scripts/smart_upload.py --resume [--yes]` |
| 单文件直传 | `python3 {baseDir}/scripts/smart_upload.py <file> [--parent TOKEN] [--title 标题]` |
| 多文件直传 | `python3 {baseDir}/scripts/smart_upload.py --files "a.pdf,b.md" [--parent TOKEN]` |
| 查新文件（对台账） | `python3 {baseDir}/scripts/upload_log.py new a.pdf b.pdf` |
| 台账摘要 | `python3 {baseDir}/scripts/upload_log.py summary` |
| 知识库分析 | `python3 {baseDir}/scripts/analyzer.py --analyze --verbose` |

> **流水线模式**（推荐）：`--auto-classify` 生成素材 → AI 分类 → `--resume` 上传。三步变一条龙，去重/抽文/台账全自动。
> **直传模式**：已知 token 时跳过 AI，直接传。`--parent` 为空则上到根目录。
> 文件 >20MB 自动走分块上传，对调用方透明。
> 标题自动清洗：去 `(1)`/副本/水印/连续点，保留日期与版本号。
