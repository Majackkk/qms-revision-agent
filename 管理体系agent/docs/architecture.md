# 管理体系修订 Agent — 系统架构图

> 版本：v3.0 | 更新日期：2026-02-12

---

## 一、系统总体架构

```mermaid
graph TB
    subgraph USER["👤 用户交互层"]
        U1[自然语言输入]
        U2[Kiro IDE]
    end

    subgraph ENGINE["⚙️ 引擎层（标准无关 · 通用逻辑）"]
        direction TB
        subgraph CORE_FLOW["主流程引擎"]
            E1["🔄 interaction.md v3.0<br/>交互引擎"]
            E2["📝 params.md v3.0<br/>参数引擎"]
            E3["📊 progress.md v3.0<br/>进度引擎"]
        end
        subgraph QUALITY_FLOW["质量保障引擎"]
            E4["📄 document.md v2.0<br/>文档引擎"]
            E5["✅ validation.md v2.0<br/>验证引擎"]
            E6["🔍 auto-check.md v2.0<br/>检查引擎"]
        end
    end

    subgraph STANDARD["📦 标准包层（可插拔 · 领域知识）"]
        direction LR
        S1["CNAS-CL01:2018<br/>laboratory"]
        S2["IATF 16949:2016<br/>manufacturing"]
        S3["ISO 9001:2015<br/>🔜 规划中"]
    end

    subgraph DATA["💾 运行时数据"]
        D1["config.yaml<br/>项目配置"]
        D2["_revision_status.yaml<br/>状态文件"]
        D3["outputs/<br/>输出文件"]
    end

    U1 --> U2
    U2 --> E1
    E1 -->|标准确认| D1
    D1 -->|standard_id| STANDARD
    STANDARD -->|manifest.yaml| E2
    E2 -->|参数确认| E3
    E3 -->|任务调度| E4
    E4 -->|生成文件| E5
    E5 -->|验证| E6
    E6 -->|合规检查| D3
    E3 <-->|状态读写| D2

    style USER fill:#e3f2fd,stroke:#1565c0,stroke-width:2px
    style ENGINE fill:#fff3e0,stroke:#e65100,stroke-width:2px
    style STANDARD fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px
    style DATA fill:#f3e5f5,stroke:#6a1b9a,stroke-width:2px
```

---

## 二、引擎协作流程

```mermaid
sequenceDiagram
    participant U as 👤 用户
    participant I as 🔄 交互引擎
    participant P as 📝 参数引擎
    participant PR as 📊 进度引擎
    participant D as 📄 文档引擎
    participant V as ✅ 验证引擎
    participant AC as 🔍 检查引擎
    participant S as 📦 标准包

    U->>I: 自然语言输入
    I->>I: 意图识别
    I->>S: 加载 manifest.yaml
    S-->>I: scope.type + 配置
    I->>P: 启动参数确认
    P->>U: 渐进式对话（逐组3-5项）
    U-->>P: 确认参数
    P->>PR: 初始化状态文件
    PR->>U: 显示任务分组 + 推荐Top3
    U->>PR: 选择任务包

    loop 每个任务包
        PR->>D: 调度文档生成
        D->>S: 读取 knowledge.md + criteria.md
        S-->>D: 条款知识 + 判定准则
        D->>D: 生成程序文件/表单
        D->>AC: 术语 + 引用格式检查
        AC-->>D: 检查结果
        D->>V: 提交验证
        V->>V: 四重验证（+manufacturing专项）
        V-->>PR: 验证结果
        PR->>PR: 更新状态文件
        PR->>U: 汇报进度（摘要≤8行）
    end

    U->>PR: 请求验收
    PR->>V: 技术验收（5+4项）
    PR->>U: 业务验收确认
    PR->>U: 验收结果 + 报告
```

---

## 三、标准包动态加载机制

```mermaid
flowchart LR
    subgraph LOAD["动态加载协议"]
        direction TB
        L1["1. 读取 config.yaml"]
        L2["2. 确定 standard_id"]
        L3["3. 加载 manifest.yaml"]
        L4["4. 提取 scope.type"]
        L5["5. 分发到各引擎"]
        L1 --> L2 --> L3 --> L4 --> L5
    end

    subgraph MANIFEST["manifest.yaml 分发"]
        direction TB
        M1["scope.type → 引擎行为分支"]
        M2["terminology → 术语检查表"]
        M3["red_lines → 红线清单"]
        M4["parameters → 参数确认流程"]
        M5["core_tools → 核心工具验证"]
        M6["process_model → 过程模型"]
        M7["task_packages → 任务包列表"]
    end

    subgraph TARGET["目标引擎"]
        T1["interaction.md"]
        T2["auto-check.md"]
        T3["validation.md"]
        T4["params.md"]
        T5["validation.md"]
        T6["document.md"]
        T7["progress.md"]
    end

    L5 --> MANIFEST
    M1 --> T1
    M2 --> T2
    M3 --> T3
    M4 --> T4
    M5 --> T5
    M6 --> T6
    M7 --> T7

    style LOAD fill:#e3f2fd,stroke:#1565c0
    style MANIFEST fill:#fff3e0,stroke:#e65100
    style TARGET fill:#e8f5e9,stroke:#2e7d32
```

---

## 四、标准包内部结构

```mermaid
graph TB
    subgraph PKG["标准包 standards/[standard-id]/"]
        direction TB
        MF["manifest.yaml<br/>━━━━━━━━━━━━━━<br/>id · name · version<br/>scope.type<br/>audit_methodology<br/>chapters ↔ task_packages<br/>terminology · red_lines<br/>parameters.core/extended<br/>core_tools（可选）<br/>process_model（可选）<br/>SI管理（可选）<br/>CSR框架（可选）"]

        KN["knowledge.md<br/>━━━━━━━━━━━━━━<br/>条款结构概览<br/>核心条款联动矩阵<br/>术语规范<br/>红线清单<br/>关键业务全链路<br/>准则引用格式<br/>──────────<br/>条件章节：<br/>过程模型 · 乌龟图<br/>核心工具映射<br/>SI清单 · CSR矩阵"]

        CR["criteria.md<br/>━━━━━━━━━━━━━━<br/>严重程度分级<br/>高频不符合项<br/>量化判定准则<br/>修正示例<br/>──────────<br/>条件章节：<br/>SPC · MSA · OEE<br/>供应商管理<br/>设备维护"]
    end

    MF -->|"术语/红线 SSoT"| KN
    MF -->|"判定标准引用"| CR
    KN -->|"联动关系"| CR

    style PKG fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px
    style MF fill:#c8e6c9,stroke:#2e7d32
    style KN fill:#c8e6c9,stroke:#2e7d32
    style CR fill:#c8e6c9,stroke:#2e7d32
```

---

## 五、scope.type 行为分支对比

```mermaid
graph LR
    subgraph SCOPE["scope.type 分支"]
        ST{scope.type?}
    end

    subgraph LAB["laboratory 行为"]
        L1["审核方法：条款审核"]
        L2["验证：四重通用"]
        L3["文档：手册→程序→表单"]
        L4["参数：25项实验室模板"]
        L5["检查：术语 + 引用格式"]
        L6["特有：能力验证/期间核查/不确定度"]
    end

    subgraph MFG["manufacturing 行为"]
        M1["审核方法：过程审核"]
        M2["验证：四重 + 核心工具/特殊特性/CSR/产品安全"]
        M3["文档：手册→程序→WI→表单 + 控制计划 + 乌龟图"]
        M4["参数：24+11项制造业模板"]
        M5["检查：术语 + 引用 + FMEA↔CP↔WI一致性"]
        M6["特有：SPC/MSA/PPAP/APQP/FMEA"]
    end

    ST -->|laboratory| LAB
    ST -->|manufacturing| MFG

    style SCOPE fill:#fff3e0,stroke:#e65100,stroke-width:2px
    style LAB fill:#e3f2fd,stroke:#1565c0
    style MFG fill:#fce4ec,stroke:#c62828
```

---

## 六、用户交互状态机

```mermaid
stateDiagram-v2
    [*] --> 意图识别

    意图识别 --> 新建项目: 开始/新建
    意图识别 --> 会话恢复: 继续/恢复
    意图识别 --> 直接任务: 指定条款号
    意图识别 --> 进度查看: 查看状态
    意图识别 --> 标准切换: 切换标准
    意图识别 --> 主菜单: 不明确

    新建项目 --> 标准确认
    标准切换 --> 标准确认
    标准确认 --> 参数确认: 确认标准
    标准确认 --> 标准选择: 切换
    标准选择 --> 参数确认: 选定

    参数确认 --> 快速启动: 3项必填
    快速启动 --> 核心确认: 逐组确认
    核心确认 --> 任务导航: 参数完成

    会话恢复 --> 进度摘要: 读取状态
    进度摘要 --> 任务导航: 选择操作

    任务导航 --> 修订执行: 选择任务
    直接任务 --> 修订执行
    修订执行 --> 验证: 文件生成完成
    验证 --> 任务导航: 通过
    验证 --> 修订执行: 不通过，修复

    任务导航 --> 验收: 请求验收
    验收 --> 技术验收: 自动检查
    技术验收 --> 业务验收: 技术通过
    技术验收 --> 修复指引: 技术不通过
    修复指引 --> 修订执行: 开始修复
    业务验收 --> 验收报告: 全部通过
    业务验收 --> 修复指引: 不通过

    进度查看 --> 进度摘要

    note right of 意图识别: 任何节点均可：\n返回/取消/帮助/跳过/状态
```

---

## 七、质量验证流水线

```mermaid
flowchart TB
    subgraph INPUT["输入"]
        F["生成的文件"]
    end

    subgraph PIPELINE["验证流水线"]
        direction TB
        V1["第一重：准则符合性<br/>100%条款覆盖"]
        V2["第二重：PDCA闭环<br/>关键流程无断环"]
        V3["第三重：健壮性扫描<br/>六大缺陷清零 ≥80分"]
        V4["第四重：卓越性验证<br/>WHC完整 · 三路径 ≥85分"]
        V5["第五重：制造业专项<br/>核心工具 · 特殊特性 · CSR · 产品安全"]

        V1 -->|通过| V2
        V2 -->|通过| V3
        V3 -->|通过| V4
        V4 -->|通过| V5
    end

    subgraph GATE["质量门"]
        G1{scope.type?}
        G2["✅ 通过"]
        G3["❌ 不通过<br/>返回修订"]
    end

    F --> V1
    V1 -->|不通过| G3
    V2 -->|不通过| G3
    V3 -->|不通过| G3
    V4 -->|不通过| G3
    V4 -->|通过 + laboratory| G2
    V5 -->|通过| G2
    V5 -->|不通过| G3
    V4 -.->|manufacturing| V5

    style INPUT fill:#e3f2fd,stroke:#1565c0
    style PIPELINE fill:#fff3e0,stroke:#e65100,stroke-width:2px
    style GATE fill:#e8f5e9,stroke:#2e7d32
    style G3 fill:#ffcdd2,stroke:#c62828
```

---

## 八、文件系统全景

```mermaid
graph TB
    subgraph ROOT["管理体系agent/"]
        CFG["config.yaml<br/>项目配置"]
        README["README.md"]

        subgraph KIRO[".kiro/"]
            subgraph STEERING["steering/"]
                ST1["qms-core-rules.md<br/>质量铁律"]
                ST2["qms-output-guard.md<br/>输出规则"]
            end
            subgraph HOOKS["hooks/"]
                HK1["qms-session-hook.json<br/>会话启动触发"]
            end
        end

        subgraph SKILLS[".skills/qms-revision/"]
            SKILL["SKILL.md v3.0<br/>技能入口"]

            subgraph ENGINES["engines/ — 6个引擎"]
                EN1["interaction v3.0"]
                EN2["params v3.0"]
                EN3["progress v3.0"]
                EN4["document v2.0"]
                EN5["validation v2.0"]
                EN6["auto-check v2.0"]
            end

            subgraph STANDARDS["standards/ — 标准包"]
                IF["_interface.md v2.0<br/>接口规范"]
                subgraph CNAS["cnas-cl01/"]
                    C1["manifest.yaml"]
                    C2["knowledge.md"]
                    C3["criteria.md"]
                end
                subgraph IATF["iatf-16949/"]
                    I1["manifest.yaml"]
                    I2["knowledge.md"]
                    I3["criteria.md"]
                end
            end

            subgraph TEMPLATES["templates/"]
                T1["audit-report.md"]
                T2["acceptance-report.md"]
                T3["status.yaml"]
            end
        end
    end

    style ROOT fill:#fafafa,stroke:#333,stroke-width:2px
    style KIRO fill:#e3f2fd,stroke:#1565c0
    style SKILLS fill:#fff3e0,stroke:#e65100
    style ENGINES fill:#ffe0b2,stroke:#e65100
    style STANDARDS fill:#e8f5e9,stroke:#2e7d32
    style CNAS fill:#c8e6c9,stroke:#2e7d32
    style IATF fill:#c8e6c9,stroke:#2e7d32
    style TEMPLATES fill:#f3e5f5,stroke:#6a1b9a
```

---

## 九、设计原则总结

| 原则 | 实现方式 |
|------|----------|
| SSoT（单一事实来源） | 参数定义在manifest，引擎不重复；术语/红线同理 |
| 标准感知 | 引擎通过 scope.type 动态切换行为分支 |
| 可插拔扩展 | 新标准 = 新目录 + 3个文件，引擎零改动 |
| 关注点分离 | 引擎 = 通用逻辑，标准包 = 领域知识 |
| 渐进式交互 | 对话 > 问卷，摘要 > 全量，按需展开 |
| 质量不妥协 | 多重验证流水线，任何模式下标准一致 |
