# HANDOFF / 资料库交接文档

> 最后更新：2026-08-14
> 最后更新：2026-08-18
> 下次接手时先读本文件、[总目录.md](总目录.md) 和 [研究方法与证据规则.md](研究方法与证据规则.md)。

## 1. 仓库定位

这是一个以“学术证据”为核心的金融、健康、政治中文研究资料库，不是新闻汇编或观点汇总。每条关键结论都必须回到可查证文献，并按 A/B/C/D 分级。

当前规模：

- Markdown 文件：33 个
- 总行数：约 3,106 行
- 金融：6 个专题
- 健康：8 个专题
- 政治：6 个专题

## 2. 用户硬性规则

- 只使用学术界已证实来源；非专业网页不作为关键结论来源。
- 关键结论必须记录来源编号、证据等级、效应量、限制。
- 文件名必须使用中文；内部 Markdown 链接必须保持有效。
- 专业术语在“每个专题文件内首次出现处”解释，格式为“一句话 + 贴近中国生活的例子”。
- 不新增全局术语词典；总览和速查表只做导航。
- 金融、政治历史时间线只记录已发生事实，不写“未来会怎样”“可能预示”等推导。
- 不修改现有研究结论、来源编号和证据等级，除非用户明确要求。

## 3. 当前目录结构

```text
Research/
├── HANDOFF.md                   # 本文件：交接说明
├── 总目录.md
├── 研究方法与证据规则.md
├── 检索日志.md
├── 金融/
│   ├── 00_总览.md
│   ├── 证据速查表.md
│   ├── 01_资产配置与长期收益/主题说明.md
│   ├── 02_市场效率与异常收益/主题说明.md
│   ├── 03_行为金融/主题说明.md
│   ├── 04_家庭金融与退休/主题说明.md
│   ├── 05_风险危机与周期/主题说明.md
│   ├── 06_公司金融与估值/主题说明.md
│   └── 来源库/来源登记表.md
├── 健康/
│   ├── 00_总览.md
│   ├── 证据速查表.md
│   ├── 01_饮食与营养/主题说明.md
│   ├── 02_运动与身体活动/主题说明.md
│   ├── 03_睡眠与昼夜节律/主题说明.md
│   ├── 04_心理健康与压力/主题说明.md
│   ├── 05_慢性病预防/主题说明.md
│   ├── 06_长寿与衰老/主题说明.md
│   ├── 07_食品添加剂与配料表/主题说明.md
│   ├── 08_健身后拉伸与恢复/主题说明.md
│   └── 来源库/来源登记表.md
└── 政治/
    ├── 00_总览.md
    ├── 证据速查表.md
    ├── 01_制度与国家治理/主题说明.md
    ├── 02_政治经济/主题说明.md
    ├── 03_民主与极化/主题说明.md
    ├── 04_政策有效性/主题说明.md
    ├── 05_地缘政治与安全/主题说明.md
    ├── 06_舆论与选举/主题说明.md
    └── 来源库/来源登记表.md
```

## 4. 已完成工作

### 资料库基础

- 建立总目录、证据规则、检索日志、各领域总览和证据速查表。
- 建立金融、健康、政治三套来源登记表，并维护“结论编号 → 来源编号”映射。
- 所有专题文档统一使用“一页纸结论、关键证据、未解决与争议、可落地结论”结构。

### 术语解释

- 18 个原始专题文件都完成了术语首次出现处解释。
- 解释覆盖统计量、方法、数据库、缩写和健康/金融/政治概念。
- 示例优先使用 A 股、微信、支付宝、米饭、炒菜、村委会等中国生活场景。

### 历史事件与时间线

- 12 个金融/政治专题都有“历史事件与时间线”小节。
- 全部时间线包含五列：时间、地点/市场、事件、与本文证据的关系、可查证线索。
- 金融 01–03 和 04–06 已补齐可查证线索；政治 01–06 已补齐。
- 时间线只记录公开可查证事件，不推导未来。

### 可查证渠道

- 6 个金融专题都新增“数据来源与可查证渠道”。
- 6 个政治专题都新增“关键数据库说明”。
- 证据规则新增“历史事件记录规则”和“可查证渠道规则”。

### 健康专题扩展

- 新增“07_食品添加剂与配料表”，包含添加剂分组证据和“常见食品添加剂快速表”。
- 新增“08_健身后拉伸与恢复”，以 Cochrane、系统综述和 Meta 分析为基准，回答“健身后要不要拉伸”。
- 健身后拉伸核心结论：拉伸不能临床显著减轻延迟性肌肉酸痛，不能显著加速力量/表现恢复；规律拉伸训练可提高关节活动度；防伤证据不一致。

## 5. 编号现状

- 金融来源：FIN-001 至 FIN-047，共 47 条。
- 健康来源：H-001 至 H-069，共 69 条。
- 政治来源：P-001 至 P-053，共 53 条。
- 金融结论：FIN-101 至 FIN-607，共 47 条。
- 健康结论：H-101 至 H-805，共 53 条。
- 政治结论：P-101 至 P-606，共 36 条。

新增来源时必须同时更新：

1. `来源库/来源登记表.md` 的来源表。
2. 来源表末尾的“结论编号 → 来源编号”映射。
3. `证据速查表.md` 对应行。
4. 专题文档中的引用编号。

## 6. 常用校验命令

内部链接检查：

```bash
rg -n -o '\]\([^)]+\)' -g '*.md' . | while IFS=: read -r file line rest; do
  target=$(printf '%s' "$rest" | sed -E 's/^\]\(//; s/\)$//' | sed -E 's/#.*//')
  case "$target" in http*|mailto:*|'') continue;; esac
  dir=$(dirname "$file")
  if [ ! -e "$dir/$target" ]; then echo "BROKEN: $file:$line -> $target"; fi
done
```

时间线数量检查：

```bash
rg -l "## 历史事件与时间线" 金融 政治 -g '主题说明.md' | wc -l
# 期望 12
```

引用编号检查示例：

```bash
rg -n "H-06[2-9]|H-80[1-5]" 健康/08_健身后拉伸与恢复/主题说明.md
```

## 7. 建议的下一步

- 金融：按历史事件建立“危机案例库”，例如大萧条、亚洲金融危机、2008、2015 A 股，只列事实和证据关系。
- 政治：按 GSDB、ACLED、V-Dem 建立“制裁案例库”和“制度变迁案例库”。
- 健康：为 01–06 补充更细的“证据细则页”，例如把地中海饮食、步数、睡眠、戒烟拆成独立文件。
- 健康 07：可继续补充“配料表实战示例”，但必须保留证据编号和来源登记。
- 所有后续专题都必须更新总目录、领域总览、证据速查表、来源登记表和本交接文档。

## 8. 注意事项

- 工作区可能包含用户自行产生的未提交改动；不要用 `git reset` 或 `git checkout` 回退。
- 不要为了“看起来完整”而把 C/D 级证据写成 A 级。
- 不要在时间线里加入预测语言。
- 添加新文件时保持中文文件名和 Markdown 链接风格。

## 9. 在线部署方案：Quartz + 服务器 + GitHub Webhook

### 架构

```
本地电脑 git push → GitHub 仓库 → Webhook 通知服务器 → 服务器自动 git pull + 重建 → 网站更新
```

### 域名

- 二级域名：`https://quartz.mywill.fit`
- 通过 Nginx 反向代理到 Quartz 生成的静态网站目录

### 服务器现状（截至 2026-08-18）

- Quartz 已 clone 到服务器：`/Users/yuhongyang/produc/quartz`
- 已切换到 `v5.0.0` 分支
- 已执行 `npm i`，依赖安装完成
- 还未执行 `npx quartz create`（步骤 3）
- 还未建符号链接指向 Research 文件夹
- 还未配置 Nginx 和 GitHub Webhook

### 待完成步骤

1. 在 GitHub 创建仓库，把本地 Research 推上去
2. 服务器上执行 `npx quartz create`，选 Blank 模板，填域名 `quartz.mywill.fit`
3. 建符号链接：`ln -s /服务器上Research的完整路径 /Users/yuhongyang/produc/quartz/content`
4. 改 `quartz.config.ts` 中 `baseUrl` 为 `"quartz.mywill.fit"`
5. `npx quartz build --serve` 本地预览确认效果
6. 配置 Nginx，把 `quartz.mywill.fit` 指向 Quartz 生成的 `public/` 目录
7. 在 GitHub 仓库设置 Webhook，POST 到服务器的一个接收脚本
8. 服务器上写一个 webhook 接收脚本：收到通知后自动 `git pull && npx quartz build`
9. 测试完整流程：本地 push → 网站自动更新

### Quartz 配置要点

- `quartz.config.ts` 中 `baseUrl` 必须改成 `quartz.mywill.fit`
- `content/` 目录通过符号链接指向 Research 文件夹，不移动原文件
- Quartz 默认支持 PWA，手机访问后可"添加到主屏幕"，体验接近原生 App
- 文件夹层级（金融/健康/政治 → 子主题 → 主题说明.md）会被完整保留为网站导航

### 注意

- Quartz 是只读展示，不在服务器上编辑内容；编辑在本地进行，push 后自动同步
- 如果 Research 文件夹路径变了，需要重建符号链接
- `npx quartz build` 会清空 `public/` 目录再重新生成，不影响源文件

## 9. 在线部署方案：Quartz + 服务器 + GitHub Webhook

### 架构

```
本地电脑 git push → GitHub 仓库 → Webhook 通知服务器 → 服务器自动 git pull + 重建 → 网站更新
```

### 域名

- 二级域名：`https://quartz.mywill.fit`
- 通过 Nginx 反向代理到 Quartz 生成的静态网站目录

### 服务器现状（截至 2026-08-18）

- Quartz 已 clone 到服务器：`/Users/yuhongyang/produc/quartz`
- 已切换到 `v5.0.0` 分支
- 已执行 `npm i`，依赖安装完成
- 还未执行 `npx quartz create`（步骤 3）
- 还未建符号链接指向 Research 文件夹
- 还未配置 Nginx 和 GitHub Webhook

### 待完成步骤

1. 在 GitHub 创建仓库，把本地 Research 推上去
2. 服务器上执行 `npx quartz create`，选 Blank 模板，填域名 `quartz.mywill.fit`
3. 建符号链接：`ln -s /服务器上Research的完整路径 /Users/yuhongyang/produc/quartz/content`
4. 改 `quartz.config.ts` 中 `baseUrl` 为 `"quartz.mywill.fit"`
5. `npx quartz build --serve` 本地预览确认效果
6. 配置 Nginx，把 `quartz.mywill.fit` 指向 Quartz 生成的 `public/` 目录
7. 在 GitHub 仓库设置 Webhook，POST 到服务器的一个接收脚本
8. 服务器上写一个 webhook 接收脚本：收到通知后自动 `git pull && npx quartz build`
9. 测试完整流程：本地 push → 网站自动更新

### Quartz 配置要点

- `quartz.config.ts` 中 `baseUrl` 必须改成 `quartz.mywill.fit`
- `content/` 目录通过符号链接指向 Research 文件夹，不移动原文件
- Quartz 默认支持 PWA，手机访问后可"添加到主屏幕"，体验接近原生 App
- 文件夹层级（金融/健康/政治 → 子主题 → 主题说明.md）会被完整保留为网站导航

### 注意

- Quartz 是只读展示，不在服务器上编辑内容；编辑在本地进行，push 后自动同步
- 如果 Research 文件夹路径变了，需要重建符号链接
- `npx quartz build` 会清空 `public/` 目录再重新生成，不影响源文件

## 9. 在线部署方案：Quartz + 服务器 + GitHub Webhook

### 架构

```
本地电脑 git push → GitHub 仓库 → Webhook 通知服务器 → 服务器自动 git pull + 重建 → 网站更新
```

### 域名

- 二级域名：`https://quartz.mywill.fit`
- 通过 Nginx 反向代理到 Quartz 生成的静态网站目录

### 服务器现状（截至 2026-08-18）

- Quartz 已 clone 到服务器：`/Users/yuhongyang/produc/quartz`
- 已切换到 `v5.0.0` 分支
- 已执行 `npm i`，依赖安装完成
- 还未执行 `npx quartz create`（步骤 3）
- 还未建符号链接指向 Research 文件夹
- 还未配置 Nginx 和 GitHub Webhook

### 待完成步骤

1. 在 GitHub 创建仓库，把本地 Research 推上去
2. 服务器上执行 `npx quartz create`，选 Blank 模板，填域名 `quartz.mywill.fit`
3. 建符号链接：`ln -s /服务器上Research的完整路径 /Users/yuhongyang/produc/quartz/content`
4. 改 `quartz.config.ts` 中 `baseUrl` 为 `"quartz.mywill.fit"`
5. `npx quartz build --serve` 本地预览确认效果
6. 配置 Nginx，把 `quartz.mywill.fit` 指向 Quartz 生成的 `public/` 目录
7. 在 GitHub 仓库设置 Webhook，POST 到服务器的一个接收脚本
8. 服务器上写一个 webhook 接收脚本：收到通知后自动 `git pull && npx quartz build`
9. 测试完整流程：本地 push → 网站自动更新

### Quartz 配置要点

- `quartz.config.ts` 中 `baseUrl` 必须改成 `quartz.mywill.fit`
- `content/` 目录通过符号链接指向 Research 文件夹，不移动原文件
- Quartz 默认支持 PWA，手机访问后可"添加到主屏幕"，体验接近原生 App
- 文件夹层级（金融/健康/政治 → 子主题 → 主题说明.md）会被完整保留为网站导航

### 注意

- Quartz 是只读展示，不在服务器上编辑内容；编辑在本地进行，push 后自动同步
- 如果 Research 文件夹路径变了，需要重建符号链接
- `npx quartz build` 会清空 `public/` 目录再重新生成，不影响源文件
