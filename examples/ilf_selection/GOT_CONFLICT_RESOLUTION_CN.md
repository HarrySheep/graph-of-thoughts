# GoT ILF选择优化 - 分级聚合与冲突仲裁机制说明

本文档详细说明了本次针对 Graph of Thoughts (GoT) 方法在 ILF (Internal Logical File) 选择任务中的优化改动。

## 1. 背景与问题

原有的 GoT `merge`（合并）阶段存在以下问题：
*   **重复执行**：使用 `operations.Generate` 操作会导致对每个前驱节点（User, System, Rule 三个视角）分别执行一次合并，产生三个独立的合并结果，而非一个统一的结论。
*   **信息缺失**：每次执行只关注单一视角的输入，导致合并提示词（Prompt）中其他视角的分析结果为空，无法进行有效的跨视角对比。
*   **仲裁逻辑薄弱**：缺乏明确的冲突解决策略，容易导致误判。

## 2. 核心改进：分级聚合与冲突仲裁机制

本次改动引入了严格的**三级冲突仲裁机制**，以提高最终识别的准确性（Precision）和召回率（Recall）。

### 2.1 仲裁逻辑

1.  **强一致性保留 (Strong Consistency)**
    *   **条件**：用户、系统、规则三个视角**同时**识别出该功能点。
    *   **策略**：直接保留。这是置信度最高的情况。

2.  **多数表决与反证 (Majority Vote with Counter-proof)**
    *   **条件**：两个视角认可，一个视角反对（例如 User+Rule 认同，System 误判）。
    *   **策略**：倾向于保留，但必须经过**反证逻辑**检查。
    *   **反证检查**：检查反对视角的理由是否忽略了关键证据（如隐式的写操作）。如果反对理由不成立，则保留该功能点；如果反对理由确凿（如确实无维护流程），则剔除。

3.  **争议项否定 (Disputed Item Negation)**
    *   **条件**：仅单一视角识别出该功能点（例如仅 User 视角认为有效）。
    *   **策略**：**默认剔除**。
    *   **例外**：除非该视角能提供极强的证据证明其他两个视角均发生了漏判（这种情况在实际中较少见），否则视为误报处理。

### 2.2 评分机制优化 (Critic Score)

除了冲突仲裁，系统还引入了不依赖 Ground Truth 的**Critic 评分机制**，用于在搜索路径中评估中间结果的质量。

*   **角色**：LLM Critic (扮演 Function Point Analysis 专家)
*   **输入**：
    *   需求文档
    *   识别出的 ILF 列表
*   **评估标准**：
    1.  **逐项评估**：每个 ILF 是否符合定义（数据组、应用边界内维护、非EIF等）。
    2.  **Recall 分析**：检查是否有明显的遗漏项。
    3.  **综合评分**：结合 Precision（正确率）和 Recall（完整性）给出一个 0.0 - 1.0 的置信度分数。
*   **作用**：该分数 (`critic_score`) 被用于 `Score` 操作，指导 GoT/ToT 的搜索路径选择，确保模型优先探索高质量的思维路径，而仅在最终验证阶段使用 Ground Truth 计算 F1 分数。

## 3. 代码实现细节

### 3.1 操作图结构调整 (`ilf_selection.py`)

将合并阶段的操作类型从 `operations.Generate` 更改为 `operations.Aggregate`。
*   **Benefit**：`Aggregate` 操作会等待所有前驱节点执行完毕后，一次性获取所有前驱的状态，执行单一的合并操作。

```python
# 修改前
merge = operations.Generate(1, 1)

# 修改后
merge = operations.Aggregate(1)
for result in perspective_results:
    merge.add_predecessor(result)
```

### 3.2 提示词生成器 (`FunctionPointPrompter`)

实现了 `aggregation_prompt` 方法：
*   **功能**：遍历所有前驱状态，分别提取“用户视角”、“系统视角”和“IFPUG规则视角”的分析内容。
*   **目的**：确保发送给 LLM 的 `merge_prompt` 中包含了完整的、来自三个不同维度的分析上下文。

### 3.3 结果解析器 (`FunctionPointParser`)

实现了 `parse_aggregation_answer` 方法：
*   **功能**：解析合并阶段的 LLM 输出，提取最终确定的 ILF 列表及仲裁理由。
*   **输出**：生成包含 `final_answer`（最终 ILF 列表）和 `merged_analysis`（包含仲裁过程的文本）的新状态。

### 3.4 系统视角提示词优化

针对系统视角（System Perspective）容易漏判的问题，增强了提示词中关于“写操作证据”的引导：
*   强调寻找“完整的CRUD操作流”。
*   特别提示关注“间接写操作”（如通过挂起文件修正、重新提交导致的更新）。

## 4. 验证结果

在 `sample [1]`（挂起职位管理模块）的测试中，新机制成功纠正了之前的误判：
*   **职位信息**（3票支持）：保留。
*   **职位描述**（系统+规则支持，用户反对）：经反证检查，确认为独立维护的数据组，保留。
*   **职位挂起文件**（仅用户支持）：判定为临时过程文件，剔除。

最终输出结果与 Ground Truth 完全一致。
