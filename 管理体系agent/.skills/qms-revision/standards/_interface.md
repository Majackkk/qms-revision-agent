# 标准包接口规范 v2.0

> 定义标准包的结构和必需内容，确保不同标准包的一致性和引擎兼容性
> 
> v2.0 变更：增加多标准支持、引擎动态加载接口、标准继承机制

---

## 一、标准包结构

```
standards/
├── _interface.md          # 本文件：接口规范
└── [standard-id]/         # 标准包目录（如 cnas-cl01、iatf-16949）
    ├── manifest.yaml      # 元数据和配置（引擎动态加载入口）
    ├── knowledge.md       # 条款知识库
    └── criteria.md        # 判定准则库
```

---

## 二、manifest.yaml 规范

### 2.1 必需字段

```yaml
# 标准包元数据
id: "standard-id"                  # 唯一标识符（必须与目录名一致）
name: "标准名称:年份"               # 显示名称
version: "年份"                    # 标准版本
description: "标准描述"

# 基础标准（可选，用于标准继承）
base_standard: "ISO 9001:2015"     # 继承的基础标准

# 适用范围
scope:
  type: "laboratory|manufacturing|service"  # 行业类型（引擎据此切换行为）
  industries: ["行业1", "行业2"]
  applicable_to: ["适用对象1"]               # 可选

# 审核方法论（引擎据此选择验证策略）
audit_methodology:
  approach: "clause|process"       # clause=条款审核, process=过程审核
  process_model: null              # process时必填：COP/SP/MP定义文件路径
  tools: []                        # 审核使用的核心工具列表

# 章节结构（必须与task_packages建立映射）
chapters:
  - id: "章节号"
    name: "章节名称"
    task_packages: ["任务包id"]    # 显式映射到task_packages
    clauses:
      - "条款编号 条款名称"

# 任务包定义
task_packages:
  - id: "任务包id"
    name: "任务包名称"
    clause: "对应条款号"           # 必需：与chapters建立双向映射
    outputs:
      - type: "quality_manual|procedure|forms"
        name: "输出文件名称"
      - type: "forms"
        count: 8

# 术语映射（禁用→正确）— 引擎动态加载
terminology:
  forbidden:
    - term: "禁用术语"
      correct: "正确术语"
      clause: "相关条款"
      reason: "替换原因"

# 红线清单 — 引擎动态加载
red_lines:
  - clause: "条款号"
    description: "红线描述"
    severity: "严重不符合|不符合|不予认可"  # 统一字段名

# 核心参数 — 引擎动态加载生成确认流程
parameters:
  core:
    - id: "param_id"
      name: "参数名称"
      required: true|false
      options: []                  # 可选：选项列表
      example: ""                  # 可选：示例值
  extended:
    - id: "param_id"
      name: "参数名称"
      default: "默认值"
```

### 2.2 可选字段

```yaml
# 核心工具定义（制造业标准专用）
core_tools:
  - id: "tool_id"
    name: "工具简称"
    full_name: "工具全称"
    reference: "参考手册"
    version: "版本年份"           # 必需：版本追踪

# SI/官方解释管理（如适用）
sanctioned_interpretations:
  - id: "SI-xx"
    date: "YYYY-MM"
    clause: "影响条款"
    summary: "变更摘要"
    impact: "high|medium|low"

# 顾客特定要求框架（如适用）
customer_specific_requirements:
  framework: true|false
  major_customers: ["OEM1", "OEM2"]
  csr_template: "CSR差异矩阵模板路径"

# 文件编号规则
numbering:
  manual: "{{org_code}}-SC"
  procedure: "{{org_code}}-QP-{{seq}}"
  form: "{{org_code}}-QP-{{proc_seq}}-{{form_seq}}"

# 过程模型定义（过程审核方法论专用）
process_model:
  cop:  # 顾客导向过程
    - id: "COP-xx"
      name: "过程名称"
      clauses: ["关联条款"]
  sp:   # 支持过程
    - id: "SP-xx"
      name: "过程名称"
      clauses: ["关联条款"]
  mp:   # 管理过程
    - id: "MP-xx"
      name: "过程名称"
      clauses: ["关联条款"]
```

---

## 三、knowledge.md 规范

### 3.1 必需章节

```markdown
# [标准名称] 知识库

## 一、条款结构概览
（标准的完整章节结构树）

## 二、核心条款联动矩阵
（条款之间的依赖关系，使用统一符号）

## 三、术语规范
（标准特有术语、禁用术语、使用层级）

## 四、红线清单
（绝对禁止的行为，按领域分类）

## 五、关键业务场景全链路
（核心业务流程的端到端描述）

## 六、准则引用格式
（正确和错误的引用示例）
```

### 3.2 条件必需章节（按标准类型）

| 章节 | laboratory | manufacturing | 说明 |
|------|:----------:|:-------------:|------|
| 过程模型（COP/SP/MP） | — | 必需 | 过程审核方法论 |
| 乌龟图模板 | — | 必需 | 过程分析工具 |
| 核心工具与条款映射 | — | 必需 | 五大工具映射 |
| SI/官方解释清单 | 可选 | 必需 | 标准补充解释 |
| CSR差异矩阵 | — | 必需 | 顾客特定要求 |
| 能力验证要求 | 必需 | — | PT/比对要求 |
| 测量不确定度 | 必需 | 可选 | 不确定度评定 |

### 3.3 联动矩阵符号（统一）

| 符号 | 含义 | 说明 |
|:---:|------|------|
| `⬤` | 硬性依赖 | A是B的必要前提 |
| `→` | 数据流 | A的输出是B的输入 |
| `⚡` | 条件触发 | A发生时必须启动B |
| `❌` | 否定约束 | 禁止的行为 |
| `⚠` | 风险触发 | 必须触发风险评估 |
| `🛡️` | 风险控制 | 针对上游风险的控制 |
| `🔧` | 核心工具 | 必须使用指定核心工具（manufacturing专用） |

---

## 四、criteria.md 规范

### 4.1 必需章节

```markdown
# [标准名称] 判定准则库

## 一、严重程度分级
（不符合项的分级标准和整改时限）

## 二、高频不符合项
（TOP10/TOP15常见审核发现）

## 三、量化判定准则
（可直接引用的判定标准，按领域分类）

## 四、常见审核发现修正示例
（❌原文 → ✅修正 的对照示例）
```

### 4.2 条件必需章节（按标准类型）

| 章节 | laboratory | manufacturing | 说明 |
|------|:----------:|:-------------:|------|
| 过程能力判定（SPC） | — | 必需 | Ppk/Cpk/控制图 |
| 测量系统分析（MSA） | — | 必需 | GR&R/ndc/Kappa |
| 供应商管理判定 | — | 必需 | 选择/监视/开发 |
| 设备维护判定（OEE） | — | 必需 | OEE/MTBF/MTTR |
| 能力验证判定 | 必需 | — | Z值/En值 |
| 期间核查判定 | 必需 | 可选 | 偏差/允许误差 |
| 不确定度判定 | 必需 | — | 符合性声明规则 |

---

## 五、标准包对比矩阵

### 5.1 CNAS-CL01 vs IATF 16949 架构对比

| 维度 | CNAS-CL01:2018 | IATF 16949:2016 |
|------|----------------|-----------------|
| 行业类型 | laboratory | manufacturing |
| 基础标准 | ISO/IEC 17025:2017 | ISO 9001:2015 |
| 审核方法 | 条款审核（clause） | 过程审核（process） |
| 核心工具 | 无 | APQP/PPAP/FMEA/MSA/SPC |
| 认可/认证机构 | CNAS | IATF认可的CB |
| SI机制 | CNAS-CL01-G001指南 | IATF SI（定期发布） |
| 顾客要求 | 客户合同要求 | CSR（顾客特定要求） |
| 过程模型 | 无（条款驱动） | COP/SP/MP（过程驱动） |
| 产品安全 | 不适用 | 4.4.1.2 强制要求 |
| 供应链管理 | 6.6 外部提供 | 8.4 完整供应链管理 |
| 文件层级 | 手册→程序→表单 | 手册→程序→作业指导书→表单 |
| 特殊特性 | 不适用 | CC/SC/安全特性 |
| 统计工具 | 质控图/PT/比对 | SPC/MSA/DOE |

### 5.2 引擎行为差异矩阵

| 引擎 | CNAS-CL01 行为 | IATF 16949 行为 |
|------|----------------|-----------------|
| params.md | 实验室参数模板（25项） | 汽车制造参数模板（24+11项） |
| validation.md | 四重验证 | 四重验证 + 核心工具一致性 + 特殊特性传递 + CSR覆盖 |
| document.md | 程序文件7部分 | 程序文件7部分 + 作业指导书 + 控制计划格式 |
| auto-check.md | CNAS术语表 + CL01引用格式 | IATF术语表 + IATF引用格式 |
| interaction.md | 实验室参数确认流程 | 汽车制造参数确认流程 |
| progress.md | 通用（标准无关） | 通用（标准无关） |

### 5.3 引擎动态加载协议

引擎在启动时必须执行以下加载流程：

```
1. 读取 config.yaml → 确定 standard_id
2. 加载 standards/[standard_id]/manifest.yaml
3. 从 manifest 提取：
   - scope.type → 决定引擎行为分支
   - audit_methodology.approach → 决定验证策略
   - terminology.forbidden → 加载术语检查表
   - red_lines → 加载红线清单
   - parameters → 生成参数确认流程
   - core_tools → 加载核心工具验证（如有）
   - process_model → 加载过程模型（如有）
4. 加载 knowledge.md → 条款联动知识
5. 加载 criteria.md → 判定准则
```

---

## 六、扩展标准包

### 6.1 创建新标准包步骤

1. 在 `standards/` 下创建目录（如 `iso-9001`）
2. 创建 `manifest.yaml`，确保包含所有必需字段
3. 创建 `knowledge.md`，包含必需章节 + 按类型的条件章节
4. 创建 `criteria.md`，包含必需章节 + 按类型的条件章节
5. 在 `config.yaml` 中配置使用该标准包
6. 执行验证清单

### 6.2 标准包验证清单

```
□ manifest.yaml 包含所有必需字段
□ manifest.id 与目录名一致
□ chapters 与 task_packages 有双向映射（task_packages字段 + clause字段）
□ red_lines 使用 severity 字段（非 consequence）
□ parameters 注释中的数量与实际条目数一致
□ terminology 在 manifest 和 knowledge.md 中保持同步（SSoT在manifest）
□ knowledge.md 包含所有必需章节
□ knowledge.md 包含按 scope.type 要求的条件章节
□ criteria.md 包含所有必需章节
□ criteria.md 包含按 scope.type 要求的条件章节
□ 如有 core_tools，每个工具包含 version 字段
□ 如有 sanctioned_interpretations，每条SI有 clause 映射
□ 准则引用格式在 knowledge.md 中有正确/错误示例
```

---

**版本**: v2.0.0
**变更记录**:
- v2.0.0: 增加多标准支持、引擎动态加载协议、标准对比矩阵、条件必需章节
- v1.0.0: 初始版本
