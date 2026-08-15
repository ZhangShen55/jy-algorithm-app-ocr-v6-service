## ADDED Requirements

### Requirement: 源项目变更非破坏性同步到算法功能调度 OCR
源项目本次涉及的配置注释、测试、Docker 文档、压测工具和压测报告 MUST 按显式允许清单同步到 `/Users/zhangshen/Documents/workspace/算法功能调度/ocr`。同步 MUST 使用逐文件复制或语义合并，不得整目录覆盖或使用带删除语义的同步命令。

#### Scenario: 同步公共文件
- **WHEN** 源项目完成最终配置、文档、测试和报告
- **THEN** 目标 OCR 获得语义一致的公共改动，并继续符合目标目录结构和平台规范

### Requirement: 目标平台专属能力和运行资产保持不变
同步 MUST 保留目标 `app.main:app`、operator runtime、`REQUIRE_GPU`、registry wheel、Docker entrypoint、平台依赖、平台测试、正式 `config.toml` 和模型。未经用户单独批准不得复制或删除模型内容。

#### Scenario: 合并目标同名文件
- **WHEN** 源项目与目标项目的同名配置、Docker 文档或测试存在平台差异
- **THEN** 目标获得公共语义，同时保留平台入口、GPU 门禁、wheel 和已有测试契约

#### Scenario: 保留正式配置和模型
- **WHEN** 执行双项目同步
- **THEN** 目标正式配置和模型内容、摘要及权限保持不变

### Requirement: 中央 Harness 记录真实交付证据
算法功能调度中央 Harness MUST 记录最终镜像 ID、AMD64 架构、Cython 内容、`ocr_v6_amd.tar` 摘要、RTX 3090 配置、完整压测结论、公式验证、显存、容器重启、清理结果、证据等级和剩余风险。不得在 `ocr/` 下创建重复 Harness。

#### Scenario: 更新 Harness 结论
- **WHEN** 最终镜像在 RTX 3090 上完成真实 OCR、公式、压测和重启验证
- **THEN** Harness 场景、架构矩阵、变更台账和验证入口引用同一组可复核证据

### Requirement: OCR 中间镜像按保护边界精确清理
清理 MUST 在删除前检查容器引用，并仅处理明确标签。不得执行 `docker system prune`。本机 MUST 保留 `ocr:v6_amd`、`ocr_v6_amd.tar` 和 `jy-ocr-service:local`；服务器 MUST 保留 `ocr:v6_amd`、`ocr_v6_amd.tar` 及全部以 `algorithm` 开头的镜像。

#### Scenario: 清理本机中间镜像
- **WHEN** 最终 tar 已通过服务器加载和验收
- **THEN** 本机旧 `jy-ocr-v6-service:*`、`algorithm-scheduling-ocr:*` 和本次临时标签被删除，受保护交付物和旧项目镜像保留

#### Scenario: 清理服务器中间镜像
- **WHEN** 最终容器和压测证据完成
- **THEN** 服务器 `codex-ocr-*`、`jy-ocr-v6-service:*` 和本次临时标签被删除，所有 `algorithm*` 镜像保持不变

#### Scenario: 镜像仍被业务容器引用
- **WHEN** 待删除标签关联业务容器
- **THEN** 清理流程跳过该镜像并记录原因，不强制删除容器或镜像

### Requirement: 两个仓库规范提交并推送且不污染用户改动
源项目和算法功能调度仓库 MUST 运行各自规定的完整验证，使用显式文件清单暂存本次改动，按现有中文 Conventional Commit 风格提交并推送。实施前已有的无关已修改或未跟踪文件 MUST 保持原状且不得进入暂存区。

#### Scenario: 提交源项目
- **WHEN** 配置、镜像、部署文档、压测报告和 OpenSpec 任务完成
- **THEN** 源项目只提交本次代码与文档并推送 `main`，本地和远端哈希一致

#### Scenario: 提交目标仓库
- **WHEN** OCR 同步和中央 Harness 验证完成
- **THEN** 目标仓库只提交本次 OCR 与 Harness 文件并推送当前工作分支，原有无关改动未进入提交
