## ADDED Requirements

### Requirement: 服务采用单引擎串行推理和并发请求排队
服务 MUST 保持单个 OCR 引擎和单个公式引擎实例，并通过现有互斥锁串行执行每类模型推理。`max_concurrency` MUST 保持为 `1`，并发客户端请求 MUST 由服务排队处理，不得宣称为 GPU 并行推理。

#### Scenario: 多个客户端同时请求
- **WHEN** 多个客户端同时调用 `/ocr/prediction`
- **THEN** 服务接受并排队处理请求，单个引擎不会被多个线程同时调用

### Requirement: RTX 3090 压测使用固定参数矩阵
压测 MUST 在服务器本机、同一 RTX 3090、同一最终镜像、同一测试图片和同一非 HPI 配置下执行。OCR `recognition_batch_size` MUST 覆盖 `1`、`4`、`8`、`16`，客户端并发 MUST 覆盖 `1`、`2`、`4`、`8`、`16`。每组 MUST 先执行 10 个不计量预热请求，再执行 100 个计量请求。

#### Scenario: 执行完整压测矩阵
- **WHEN** 最终镜像完成 RTX 3090 功能验证
- **THEN** 依次完成 20 组 OCR 压测，且每组输入、预热数和计量请求数一致

### Requirement: 压测记录完整性能和正确性证据
每个压测组合 MUST 记录请求数、成功数、失败数、成功率、总耗时、QPS、平均延迟、最小/最大延迟、P50、P90、P95、P99、响应摘要、容器进程显存、GPU 总显存和错误日志。有效组合 MUST 达到 100% 成功率、无 5xx 且响应摘要与基线一致。

#### Scenario: 压测组合有效
- **WHEN** 某一 batch 与并发组合完成 100 个计量请求
- **THEN** 报告包含全部指标，且只有满足正确性条件的组合进入推荐参数计算

#### Scenario: 压测出现失败
- **WHEN** 某组合出现请求失败、5xx、结果变化或显存错误
- **THEN** 该组合被标记为无效，报告记录错误日志且不得推荐该组合

### Requirement: 推荐参数使用确定性选优规则
系统 MUST 先计算全部有效组合的最高 QPS。OCR batch MUST 选择其峰值 QPS 达到全局最高值 95% 的最小值；客户端并发 MUST 选择在该 batch 下达到自身峰值 QPS 95% 的最小值；仍有多个候选时 MUST 选择 P95 更低者。

#### Scenario: 生成推荐配置
- **WHEN** 20 组压测存在至少一个有效组合
- **THEN** 报告按固定规则给出唯一推荐 OCR batch 和推荐客户端并发，并把推荐 batch 写回配置示例

### Requirement: 公式路径独立验证且不参与 OCR 参数搜索
公式识别服务 MUST 保持 `recognition_batch_size = 1`。压测流程 MUST 对公式开启路径执行真实功能验证和单请求延迟记录，但不得把公式结果混入 OCR 主压测的 20 组参数矩阵。

#### Scenario: 公式识别功能验证
- **WHEN** 服务端公式开关和请求 `enable_formula` 同时开启
- **THEN** 真实公式图片返回有效 `formula_results`，报告记录单请求延迟和显存

### Requirement: 压测报告可复核
项目 MUST 在 `docs/ocr-v6-rtx3090-benchmark.md` 记录硬件、驱动、Docker、镜像 ID、tar 摘要、配置摘要、测试输入、预热和计量规则、完整结果表、显存、错误、重启结果、推荐参数和适用边界。

#### Scenario: 审查压测报告
- **WHEN** 维护人员打开压测报告
- **THEN** 其能够复现测试并追溯推荐参数到原始组合和明确选优规则
