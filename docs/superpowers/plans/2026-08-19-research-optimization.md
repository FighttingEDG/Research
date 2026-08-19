# Research 资料库优化计划

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** 优化学术研究资料库的内容质量、结构一致性和 Quartz 部署能力，使其可发布为可搜索的静态网站。

**Architecture:** 基于现有 20 个专题 Markdown 文件，统一格式、补充缺失内容、配置 Quartz 静态站点生成。Zotero 集成作为可选增强。

**Tech Stack:** Markdown, Quartz v5, Git, Python (Zotero helper)

---

## 文件结构映射

现有文件（不修改核心结论）：
- `金融/00_总览.md` - 金融导航
- `金融/01-06_*/主题说明.md` - 6 个金融专题
- `金融/来源库/来源登记表.md` - 金融来源
- `金融/证据速查表.md` - 金融速查
- `健康/00_总览.md` - 健康导航
- `健康/01-08_*/主题说明.md` - 8 个健康专题
- `健康/来源库/来源登记表.md` - 健康来源
- `健康/证据速查表.md` - 健康速查
- `政治/00_总览.md` - 政治导航
- `政治/01-06_*/主题说明.md` - 6 个政治专题
- `政治/来源库/来源登记表.md` - 政治来源
- `政治/证据速查表.md` - 政治速查
- `总目录.md` - 全局入口
- `研究方法与证据规则.md` - 证据规则
- `检索日志.md` - 检索历史
- `HANDOFF.md` - 交接文档

新增/修改文件：
- `quartz/quartz.config.ts` - Quartz 配置（修改）
- `quartz/content` -> `/Users/jevonsmac/Desktop/Research` - 符号链接（新增）
- `金融/危机案例库/主题说明.md` - 新增专题（可选）

---

### Task 1: Quartz 配置与部署准备

**Files:**
- Modify: `quartz/quartz.config.ts`
- Create: `quartz/content` (symlink to Research)

- [ ] **Step 1: 检查 Quartz 配置文件**

```bash
cat quartz/quartz.config.ts
```

- [ ] **Step 2: 修改 baseUrl**

在 `quartz/quartz.config.ts` 中找到 `baseUrl`，改为：

```typescript
baseUrl: "quartz.mywill.fit",
```

- [ ] **Step 3: 创建符号链接**

```bash
cd /Users/jevonsmac/Desktop/Research/quartz
rm -rf content
ln -s /Users/jevonsmac/Desktop/Research content
ls -la content
```

- [ ] **Step 4: 本地预览测试**

```bash
cd /Users/jevonsmac/Desktop/Research/quartz
npx quartz build --serve
```

在浏览器打开 `http://localhost:8080` 确认内容正确显示。

- [ ] **Step 5: 提交配置**

```bash
cd /Users/jevonsmac/Desktop/Research
git add quartz/quartz.config.ts
git commit -m "chore: configure Quartz for quartz.mywill.fit deployment"
```

---

### Task 2: 内容格式一致性检查

**Files:**
- All `主题说明.md` files
- All `来源登记表.md` files
- All `证据速查表.md` files

- [ ] **Step 1: 检查标题结构**

确认每个专题文件包含：
- `## 一页纸结论`
- `## 关键证据`
- `## 未解决与争议`
- `## 可落地结论`
- `## 历史事件与时间线`

```bash
rg -l "## 一页纸结论" 金融 健康 政治 -g '主题说明.md' | wc -l
# 期望 20
```

- [ ] **Step 2: 检查术语解释**

确认每个专题首次出现的专业术语都有"一句话 + 例子"格式的解释。

```bash
rg -n "例如：" 金融/01_资产配置与长期收益/主题说明.md | head -5
```

- [ ] **Step 3: 检查来源编号引用**

确认所有 `[FIN-xxx]`、`[H-xxx]`、`[P-xxx]` 引用在来源登记表中存在。

```bash
rg -oh '\[FIN-[0-9]+\]' 金融 -g '*.md' | sort -u | wc -l
# 期望接近 47
```

- [ ] **Step 4: 修复发现的问题**

如有缺失的标题、术语解释或引用，补充完整。

---

### Task 3: 补充健康专题细则页（可选）

**Files:**
- Create: `健康/01_饮食与营养/地中海饮食细则.md`
- Create: `健康/02_运动与身体活动/步数与久坐细则.md`
- Create: `健康/03_睡眠与昼夜节律/睡眠细则.md`

- [ ] **Step 1: 创建地中海饮食细则**

从 `健康/01_饮食与营养/主题说明.md` 中提取 H-101 相关内容，扩展为独立文件：

```markdown
# 地中海饮食细则

> 本文档扩展自 [饮食与营养](主题说明.md) 的 H-101 结论。

## PREDIMED 试验详情

[从 H-001 来源提取详细信息]

## 效应量汇总

[HR、CI 等数据]

## 中国适用性

[如何在中国实施地中海饮食]

## 来源

- [H-001]
- [H-002]
```

- [ ] **Step 2: 创建步数与久坐细则**

类似结构，扩展 H-115 相关内容。

- [ ] **Step 3: 创建睡眠细则**

类似结构，扩展 H-120 相关内容。

- [ ] **Step 4: 更新导航**

在 `健康/00_总览.md` 的文件夹导航表中添加新细则文件的链接。

---

### Task 4: Zotero 集成准备（需 Zotero 运行）

**Files:**
- N/A (Zotero 插件操作)

- [ ] **Step 1: 启动 Zotero**

手动启动 Zotero 桌面应用。

- [ ] **Step 2: 验证连接**

```bash
python3 /Users/jevonsmac/.codex/plugins/cache/openai-api-curated/zotero/11c74d6b/skills/zotero/scripts/zotero.py status --json
```

- [ ] **Step 3: 启用本地 API**

```bash
python3 /Users/jevonsmac/.codex/plugins/cache/openai-api-curated/zotero/11c74d6b/skills/zotero/scripts/zotero.py enable --restart
```

- [ ] **Step 4: 搜索相关论文**

```bash
python3 /Users/jevonsmac/.codex/plugins/cache/openai-api-curated/zotero/11c74d6b/skills/zotero/scripts/zotero.py search "equity premium" --json
```

- [ ] **Step 5: 导出 BibTeX**

```bash
python3 /Users/jevonsmac/.codex/plugins/cache/openai-api-curated/zotero/11c74d6b/skills/zotero/scripts/zotero.py export-bibtex --out references.bib
```

---

### Task 5: Git 提交与部署

**Files:**
- All modified files

- [ ] **Step 1: 检查 Git 状态**

```bash
cd /Users/jevonsmac/Desktop/Research
git status
```

- [ ] **Step 2: 提交所有变更**

```bash
git add .
git commit -m "feat: optimize research content and configure Quartz"
```

- [ ] **Step 3: 推送到 GitHub**

```bash
git push origin main
```

- [ ] **Step 4: 验证 Webhook 触发服务器重建**

检查服务器是否自动拉取并重建 Quartz。

---

## 注意事项

- 不修改现有研究结论、来源编号和证据等级，除非用户明确要求。
- 保持中文文件名和 Markdown 链接风格。
- Quartz 部署后，`content/` 目录通过符号链接指向 Research，不移动原文件。
- Zotero 集成需要 Zotero 桌面应用运行并启用本地 API。

---

## 执行选项

**Plan complete and saved to `docs/superpowers/plans/2026-08-19-research-optimization.md`. Two execution options:**

**1. Subagent-Driven (recommended)** - 每个 Task 分派一个独立 subagent，任务间审查

**2. Inline Execution** - 在当前会话中顺序执行，批量执行带检查点

**选择哪种方式？**
