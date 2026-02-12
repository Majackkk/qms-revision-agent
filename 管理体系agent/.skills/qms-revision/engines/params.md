# 参数引擎 v3.0

> 参数管理：动态加载、渐进式确认、冲突处理、历史导入
>
> v3.0 变更：
> - 参数定义SSoT在manifest.parameters，本文件不重复定义参数清单
> - 渐进式确认流程（配合interaction.md v3.0）
> - 历史参数导入机制
> - 参数补全和修改机制

---

## 一、SSoT原则

### 1.1 参数定义唯一来源

```
manifest.parameters.core     → 核心参数定义（名称、必填、选项、示例）
manifest.parameters.extended  → 扩展参数定义（名称、默认值）
```

**本文件不重复定义任何参数清单。**
本文件只定义：加载协议、确认流程、冲突处理、替换语法。

### 1.2 动态加载协议

```
1. 读取 config.yaml → standard_id
2. 加载 standards/[standard_id]/manifest.yaml
3. 提取 manifest.parameters.core → 核心参数列表
4. 提取 manifest.parameters.extended → 扩展参数列表
5. 提取 manifest.scope.type → 决定确认流程分组
6. 按分组生成确认对话（见interaction.md 第三节）
```


---

## 二、参数分级体系

### 2.1 四级分级

| 级别 | 来源 | 确认方式 | 说明 |
|------|------|----------|------|
| 第一级：核心参数 | manifest.parameters.core | 对话中逐组确认 | 每个组织必然不同 |
| 第二级：扩展参数 | manifest.parameters.extended | 全局模式确认/默认值 | 有合理默认值 |
| 第三级：文件内嵌参数 | 程序文件正文 | 不在对话中确认 | 复杂度高 |
| 第四级：表单体现参数 | 表单结构 | 不在对话中确认 | 使用中完善 |

### 2.2 确认模式

| 模式 | 确认范围 | 适用场景 |
|------|----------|----------|
| 快速启动 | 仅3项必填（名称/简称/最高管理者） | 快速体验、演示 |
| 核心模式 | 所有核心参数（逐组） | 正式项目 |
| 全局模式 | 核心+扩展参数 | 新建体系、全面修订 |
| 配置加载 | 从config.yaml加载 | 已有配置 |
| 历史导入 | 从历史项目导入 | 同组织不同标准 |

---

## 三、参数来源优先级

```
1. 用户本次会话明确指定 ← 最高优先级
      ↓
2. 原体系文件中提取的参数值
      ↓
3. config.yaml 中配置的值
      ↓
4. 历史项目导入的值
      ↓
5. manifest.parameters 中的默认值 ← 最低优先级
```

---

## 四、参数分组规则

### 4.1 通用分组（所有标准）

从 manifest.parameters.core 中按 id 前缀自动分组：

| 组 | 包含的参数id模式 | 每组上限 |
|----|-----------------|----------|
| 组织身份 | org_* | 5项 |
| 管理承诺 | quality_policy, quality_objectives, ... | 3项 |
| 组织架构 | *_manager, *_management, psb_* | 5项 |
| 编号体系 | *_number*, *_numbering | 4项 |
| 产品与过程 | main_products, *_process* | 4项（manufacturing） |
| 顾客信息 | main_customers, csr_* | 3项（manufacturing） |

### 4.2 分组显示规则

- 每组最多5项参数
- 每组显示：组名、进度（X/Y组）、已完成标记
- 有默认值的参数显示默认值，用户可直接确认
- 必填参数标注 `*`


---

## 五、参数冲突处理

| 冲突类型 | 处理方式 |
|----------|----------|
| 用户指定 vs config.yaml | 用户指定优先，更新config |
| 原文件提取 vs manifest默认值 | 原文件提取优先 |
| 历史导入 vs 当前config | 提示用户选择 |
| 核心参数缺失 | 必须确认，不可跳过 |
| 扩展参数缺失 | 使用manifest默认值，标记待完善 |

---

## 六、参数替换语法

### 6.1 通用替换

```
{{org_name}}           → 组织名称
{{org_short}}          → 组织简称
{{org_code}}           → 组织代码
{{standard_name}}      → 标准名称（从manifest.name）
{{standard_version}}   → 标准版本（从manifest.version）
```

### 6.2 标准特定替换

根据 manifest.scope.type 动态启用：

```
# laboratory 专用
{{lab_name}}           → 实验室名称
{{director}}           → 主任姓名

# manufacturing 专用
{{management_rep}}     → 管理者代表
{{quality_director}}   → 质量总监
{{psb_name}}           → 产品安全代表
{{main_products}}      → 主要产品线
{{special_processes}}  → 特殊过程
```

### 6.3 条件替换

```
{{#if scope.type == "manufacturing"}}
本公司已任命 {{psb_name}} 为产品安全代表(PSB)。
{{/if}}
```

---

## 七、参数补全与修改

### 7.1 随时修改

用户在任何阶段都可以修改参数：

```
用户："修改组织名称为XX有限公司"
系统：✅ 已更新。组织名称：XX有限公司
      注意：以下已生成文件中的组织名称需要同步更新：
      - 质量手册-第4章.md
      - 产品安全管理程序.md
      是否自动更新？
      1. 是  2. 否，稍后手动更新
```

### 7.2 待完善参数提醒

使用默认值的参数在状态文件中标记为 `pending_refinement`：

```yaml
params:
  pending_refinement:
    - id: "oee_target"
      current: "≥85%"  # 默认值
      note: "建议根据实际设备状况调整"
```

在相关任务包修订时自动提醒：
```
💡 提醒：task 8.5 涉及TPM，当前OEE目标使用默认值（≥85%）。
是否现在调整？
1. 调整  2. 保持默认
```

---

**版本**: v3.0.0
**变更记录**:
- v3.0.0: SSoT原则（不重复定义参数）、渐进式确认、历史导入、参数补全提醒
- v2.0.0: 多标准动态参数模板
- v1.0.0: 初始版本