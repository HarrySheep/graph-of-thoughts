# 运行实例详解：职位信息管理 (Running Example: Job Information Management)

为了完整展示自动化功能点评估流程，本文档提供了“职位信息管理”模块的详细数据流，包括原始输入文档、完整提示词、模型输出及评价结果。

## 1. 输入 (Input)

我们使用项目中的真实测试用例 `1Application Data1.txt` 作为输入。这是一份非结构化的需求描述文档。

```text
# 需求文档：人力资源管理系统 - 职位信息管理模块

## 1. 用户需求概述
用户需要能够录入、查询和生成关于职位信息的报表。

## 2. 核心数据需求
必须维护的职位相关信息包括：
- 职位编号 (Job number)
- 职位名称 (Job name)
- 职位薪资等级 (Job pay grade)
- 职位描述行号 (Job description line number)
- 职位描述内容 (Job description lines)

特别说明：职位描述应由多条80字符长度的描述行组成。

## 3. 数据模型设计

### 3.1 实体关系图
系统包含两个主要实体，通过数据规范化得出：
JOB
↓
JOB DESCRIPTION

图例说明：
- □ 表示实体类型
- □ 表示属性实体类型
- → 表示强制的一对多关系

### 3.2 实体属性
JOB实体包含：
- 职位编号 (Job number)
- 职位名称 (Job name)
- 职位薪资等级 (Job pay grade)

JOB DESCRIPTION实体包含：
- 职位编号 (Job number)
- 职位描述行号 (Job description line number)
- 职位描述内容 (Job description lines)

## 4. 数据库结构设计 (DB2)

### 4.1 主要数据表
1. EMPL表（员工信息）：
   - NAME, FST_NAME, MID_INT, LST_NAME (姓名相关字段)
   - SSN (社会保险号)
   - TYPE, #_DEP, SUPV_CD (类型、部门数、主管代码)
   - HR_RATE, US_HOURLY RATE (薪资相关)
   - CBU #, LOC_NAME_FK, CURRENCY_LOC_FK (业务单元、位置外键)

2. JOB_ASSGNMT表（职位分配）：
   - DATE, PERF_RATING, SALARY (日期、绩效评级、薪资)
   - JOB #_FK, SSN_FK (职位编号和外键、员工SSN外键)

3. JOB_DESC表（职位描述）：
   - LINE # (行号)
   - DESC_LINE (描述内容)
   - JOB #_FK (职位编号外键)

4. JOB表（职位信息）：
   - JOB_NAME (职位名称)
   - JOB # (职位编号)
   - PAY_GRADE (薪资等级)

5. LOCATION表（位置信息）：
   - LOC_NAME, LOC_ADDR, CITY, STATE, ZIP, COUNTRY (地址详细信息)
   - EMPL_SSN_FK (员工SSN外键)

6. PAY_GRADE表（薪资等级）：
   - PAY_GRADE (薪资等级)
   - PAY_GRADE_DESC (等级描述)

## 5. 功能需求
1. 数据录入功能：
   - 支持职位基本信息和描述信息的录入
   - 支持多行职位描述的输入（每行80字符限制）

2. 查询功能：
   - 按职位编号名称查询完整职位信息
   - 支持关联查询（如查询某职位的所有描述行）

3. 报表功能：
   - 生成职位信息汇总报表
   - 支持按薪资等级分类的职位报表

## 6. 其他说明
- 文档版本日期：January 1999
- 相关标准：Function Point Counting Practices 6-21至6-22节
```

## 2. 处理 (Processing)

我们将上述文档嵌入到 `identify_prompt` 模板中，构建最终发给 LLM 的输入。

**完整 Prompt:**
```text
分析以下需求文档，识别所有可能的内部逻辑文件(ILF)候选项。对于每个候选项，说明其名称、包含的属性、维护方式，以及是否构成ILF的初步判断和理由。

请按以下格式输出结果：
<Candidates>
[候选项1]
名称：[数据组名称]
属性：[属性列表]
维护：[维护方式]
判断：[是/否]
理由：[判断理由]

<!-- 对其他候选项重复上述格式 -->
</Candidates>

需求文档内容：
# 需求文档：人力资源管理系统 - 职位信息管理模块

## 1. 用户需求概述
... (此处嵌入完整的输入文档内容，见第1节) ...
```

## 3. 输出 (Output)

LLM 根据上述 Prompt 生成的 XML 格式响应。

```xml
<Candidates>
[候选项1]
名称：Job
属性：
- Job number
- Job name
- Job pay grade
维护：通过职位信息管理模块的基本流程维护
判断：否
理由：Job单独使用时不符合用户逻辑需求，必须包含Job description才能完整表示用户需求。

[候选项2]
名称：Job description
属性：
- Job number
- Job description line number
- Job description lines
维护：通过职位信息管理模块的基本流程维护
判断：否
理由：Job description单独使用时不符合用户逻辑需求，必须与Job结合使用才能完整表示用户需求。

[候选项3]
名称：Job information
属性：
- Job number
- Job name
- Job pay grade
- Job description line number
- Job description lines
维护：通过职位信息管理模块的基本流程维护
判断：是
理由：Job和Job description合并后形成一个逻辑组，符合用户需求，并通过基本流程在应用边界内维护。
</Candidates>
```

## 4. 评价 (Evaluation)

我们将模型的输出结果与专家手动标注的 Ground Truth 进行比对。

### 4.1 专家标注 (Ground Truth)
*   **功能点名称**: Job Information
*   **类型**: ILF
*   **复杂度**: Low (DET=5, RET=1)
*   **计数**: 1

### 4.2 评价结果
*   **Precision (精确率)**: 1.0
    *   模型预测为 ILF 的 `Job Information` 正确匹配了专家标注。
*   **Recall (召回率)**: 1.0
    *   模型没有遗漏任何专家标注的 ILF。
*   **F1 Score**: 1.0

### 4.3 详细分析
模型正确识别出 `Job` 和 `Job Description` 虽然在数据库层面是分离的实体（由于规范化设计），但在用户业务逻辑层面应合并为一个单一的逻辑文件（ILF）。这体现了模型对 IFPUG 规则中“用户视角”和“逻辑相关性”的正确理解。
