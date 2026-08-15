# OCR v6 AMD64 GPU 镜像部署与压测设计

## 背景

项目需要交付一个可在 x86_64 Linux NVIDIA 服务器运行的 PP-OCRv6 镜像。最终产物使用 Cython 编译保护核心代码，通过宿主机配置运行，并在 RTX 3090 上完成真实部署和并发压测。源项目的全部相关改动还要语义同步到算法功能调度仓库的 OCR 副本，并补充中央 Harness 证据。

## 目标

- 保留 `config.toml.example` 中有实际调优意义的配置项，并提供简短中文注释。
- 构建唯一的 `linux/amd64` Cython 保护镜像 `ocr:v6_amd`。
- 将镜像保存为 `ocr_v6_amd.tar`，生成 SHA-256 摘要并传输到 `192.168.29.11`。
- 在服务器物理 GPU 2（RTX 3090）上使用宿主机只读配置部署并验证服务。
- 使用单引擎串行推理、HTTP 并发请求排队的模型完成参数对比和压测。
- 生成可复核的 RTX 3090 压测报告，并把 Linux 部署步骤集中写入 `docker/README.md`。
- 精确清理 OCR 中间镜像，同时保护历史项目镜像和服务器全部 `algorithm*` 镜像。
- 将变更同步到 `/Users/zhangshen/Documents/workspace/算法功能调度/ocr`，补充中央 Harness，规范提交并推送两个仓库。

## 非目标

- 不启用 HPI，不增加 `ultra-infer` 依赖。
- 不创建多个 OCR 或公式引擎实例，不实现同一 GPU 上的并行推理池。
- 不修改 HTTP 接口、响应结构、端口或设备格式。
- 不修改 NPU Dockerfile，也不声明 NPU 已完成本次验收。
- 不把正式 `config.toml` 写入镜像或 Git 仓库。

## 配置设计

配置示例保留当前区段和调优项，不以删除字段作为简化目标；通过分组和简短中文注释降低理解成本。

- `enable_hpi = false`：当前环境不包含 UltraInfer，高性能推理插件不属于本次范围。
- `max_concurrency = 1`：允许多个 HTTP 请求到达服务并排队，但同一 OCR 和公式引擎继续串行调用。
- OCR `recognition_batch_size`：在 RTX 3090 上对比 `1`、`4`、`8`、`16`，最终示例采用真实压测下兼顾吞吐、延迟和显存的值。
- 公式 `recognition_batch_size = 1`：公式流水线只做功能和单请求延迟验证，不参与 OCR 主压测参数搜索。
- `box_threshold = 0.5`：保留用户已经确认的检测框阈值调整。
- CPU 专用的 `cpu_threads` 和 `enable_mkldnn` 继续明确标注仅在 `device = "cpu"` 时生效。

镜像不包含正式配置。Linux 部署配置写入宿主机文件，并只读挂载到 `/app/config.toml`。

## 镜像构建与归档

在 MacBook Docker Desktop 中从源项目构建目标平台镜像：

```bash
docker build \
  --platform linux/amd64 \
  --build-arg cython=yes \
  -f docker/Dockerfile \
  -t ocr:v6_amd .
```

构建后验证：

- 架构为 `linux/amd64`。
- 核心业务模块使用原生扩展，不包含对应 Python 源码。
- 不包含 C/C++ 中间文件、编译器、Cython、测试、文档或 `/app/config.toml`。
- 四套模型和 `models/manifest.sha256` 完整，应用入口可以导入。

最终归档：

```bash
docker save -o ocr_v6_amd.tar ocr:v6_amd
shasum -a 256 ocr_v6_amd.tar
```

交付保留镜像 `ocr:v6_amd`、归档 `ocr_v6_amd.tar` 及其 SHA-256 摘要。

## Linux 部署文档

`docker/README.md` 以运维人员已经拿到 `ocr_v6_amd.tar` 为起点，主流程按以下顺序组织：

1. 检查 Docker、NVIDIA 驱动、NVIDIA Container Toolkit 和 GPU。
2. 校验 tar 包 SHA-256，并执行 `docker load -i ocr_v6_amd.tar`。
3. 创建完整的宿主机 `config.toml`，解释设备、模型、批量、并发、检测、公式和日志参数。
4. 使用物理 GPU 2 运行容器；容器内配置使用逻辑设备 `cuda:0`。
5. 说明只读配置挂载、端口 `8866` 和 JSON 日志轮转参数。
6. 给出版本接口、真实 OCR 请求和公式开关验证命令。
7. 使用实际部署输出记录启动成功日志、配置缺失、GPU 不可用、模型缺失和端口占用等失败日志及排查方式。
8. 给出查看日志、检查显存、停止、删除容器、升级镜像和回滚命令。

镜像构建说明保留为维护章节，不放在 Linux 部署主流程之前。

## 服务器部署

目标服务器为 `192.168.29.11:22`，架构为 x86_64。部署使用物理 GPU 2（RTX 3090），通过 Docker GPU 设备过滤映射为容器逻辑 GPU 0，配置写为：

```toml
[ocr]
device = "cuda:0"
```

正式容器使用名称 `ocr-v6-amd`，映射 `8866:8866`，配置只读挂载，并启用 JSON 日志轮转。部署前只处理同名验收容器；不得停止或删除其他业务容器。

## 压测设计

压测在服务器本机发起，避免把局域网抖动计入模型性能。使用项目内固定 OCR 图片；每组先发送 10 个预热请求且不计入结果，再发送 100 个计量请求。

参数矩阵：

- OCR `recognition_batch_size`：`1`、`4`、`8`、`16`。
- 客户端并发：`1`、`2`、`4`、`8`、`16`。
- `enable_hpi` 固定为 `false`。
- `max_concurrency` 固定为 `1`。
- 公式服务默认关闭；另行执行公式开启的功能验证和单请求延迟记录。

每组记录：

- 请求数、成功数、失败数和成功率。
- 总耗时、QPS、平均延迟、最小/最大延迟、P50、P90、P95 和 P99。
- OCR 响应契约和固定输入结果一致性。
- 容器进程显存、GPU 总显存和错误日志。

推荐参数必须满足真实 OCR 成功率为 100%、无 5xx、结果摘要与基线一致，并且容器重启后可重复。先计算全部有效组合的最高 QPS；OCR batch 选择其峰值 QPS 达到全局最高值 95% 的最小值，再选择在该 batch 下达到自身峰值 QPS 95% 的最小客户端并发。满足条件的组合仍有多个时，以 P95 更低者优先。压测结果写入 `docs/ocr-v6-rtx3090-benchmark.md`，记录镜像 ID、tar 摘要、配置摘要、测试命令、原始结果表和结论。

## 清理边界

清理前先检查镜像是否被容器引用。只删除已确认的 OCR 中间镜像和临时容器，不执行 `docker system prune`。

本机：

- 删除本项目旧的 `jy-ocr-v6-service:*`、`algorithm-scheduling-ocr:*` 和本次临时构建标签。
- 保留 `ocr:v6_amd`、`ocr_v6_amd.tar` 和旧项目镜像 `jy-ocr-service:local`。

服务器：

- 删除 `codex-ocr-*`、`jy-ocr-v6-service:*` 和本次临时标签。
- 保留 `ocr:v6_amd`、`ocr_v6_amd.tar`。
- 所有以 `algorithm` 开头的镜像一律保留。
- 被业务容器引用的镜像不强制删除，并在结果中明确记录。

## 双项目同步与 Harness

源项目变更完成后，按显式文件清单同步到算法功能调度 OCR 副本。公共配置注释、测试、Docker 文档和压测报告保持语义一致；目标项目继续保留 `app.main:app`、operator runtime、`REQUIRE_GPU`、registry wheel、平台 entrypoint、正式配置、模型和平台测试。

中央 Harness 位于 `algorithm-scheduling-platform/harness`。更新内容包括最终镜像与 tar 摘要、RTX 3090 部署参数、压测结果、Cython 内容检查、容器重启、清理结果和剩余风险，不新增重复的 `ocr/harness`。

提交时分别遵循两个仓库现有中文 Conventional Commit 风格，使用显式文件清单暂存，不纳入或清理实施前已有的无关改动。提交后核对本地与远端分支哈希一致。

## 验收标准

- 两个项目的配置解析、编译、导入、单元与契约测试通过。
- `ocr:v6_amd` 构建、Cython 内容检查、模型摘要和 AMD64 架构检查通过。
- `ocr_v6_amd.tar` 可在服务器加载为同名同标签镜像，SHA-256 一致。
- RTX 3090 上版本接口、真实 OCR、公式开关、并发压测、日志和重启验证通过。
- Linux 部署文档可以从 tar 包开始独立完成配置、运行、验证和排障。
- 压测报告包含完整参数矩阵、指标、显存、错误和推荐结论。
- 精确清理完成，服务器全部 `algorithm*` 镜像保持不变。
- 源项目、目标 OCR 和中央 Harness 的相关变更已规范提交并推送。
