## Why

当前项目已经具备 PP-OCRv6、公式识别和可选 Cython 构建能力，但缺少一个命名固定、可离线交付、以 Linux 运维为主线并经过 RTX 3090 并发压测的最终 AMD64 镜像。需要把配置说明、镜像归档、真实部署、性能证据、清理边界和双项目同步收敛为一次可复核交付。

## What Changes

- 保留 `config.toml.example` 中有实际调优意义的字段，补充简短中文注释，并明确 CPU 专用参数、HPI、识别批量、请求并发和检测参数的作用。
- 保持 `enable_hpi = false`、公式识别批量为 `1`、单引擎串行推理和 HTTP 并发请求排队；在 RTX 3090 上实测 OCR 识别批量 `1/4/8/16`，再把推荐值写回示例配置。
- 使用 `--platform linux/amd64` 和 `--build-arg cython=yes` 构建唯一最终镜像 `ocr:v6_amd`，保存为 `ocr_v6_amd.tar` 并生成 SHA-256 摘要。
- 将 tar 包传输到 `192.168.29.11`，使用物理 GPU 2（RTX 3090）和宿主机只读配置加载、运行、验证并重启服务。
- 在服务器本机对客户端并发 `1/2/4/8/16` 和 OCR 识别批量 `1/4/8/16` 执行固定预热及请求数的真实 OCR 压测，记录成功率、QPS、延迟分位数、显存、日志和结果一致性。
- 在 `docs/` 生成 RTX 3090 压测报告；重写 `docker/README.md` 的主流程，使其从拿到 `ocr_v6_amd.tar` 开始说明 Linux 镜像加载、完整配置、GPU 映射、运行、成功/失败日志、验证、停止、升级和回滚。
- 精确删除本机和服务器已确认的 OCR 中间镜像与临时容器，保留最终镜像、tar 包、旧项目镜像和服务器全部 `algorithm*` 镜像；不执行全局 Docker 清理。
- 将源项目全部相关变更语义同步到 `/Users/zhangshen/Documents/workspace/算法功能调度/ocr`，保留目标平台入口、GPU 门禁、registry wheel、正式配置、模型和已有无关改动。
- 在算法功能调度中央 Harness 记录最终镜像、tar 摘要、RTX 3090 部署、压测、Cython 内容、重启、清理和剩余风险，并分别规范提交和推送两个仓库。
- 将 `docker/README.md` 重写为纯部署人员视角，补充默认/必改/推荐配置、单卡单实例、单卡多实例、多卡多实例和 Docker Nginx 统一入口，并以服务器临时拓扑验证后回填实际结果。
- 本次不增加 `ultra-infer`，不启用 HPI，不实现多引擎并行，不修改接口契约和 NPU Dockerfile。

## Capabilities

### New Capabilities

- `ocr-amd64-image-delivery`: 定义 `ocr:v6_amd` Cython 保护镜像、`ocr_v6_amd.tar` 离线交付物、宿主机配置和 Linux 部署文档要求。
- `ocr-gpu-performance-validation`: 定义 RTX 3090 上单引擎并发排队、识别批量参数矩阵、压测指标、选优规则和报告要求。
- `ocr-project-sync-and-harness`: 定义源项目到算法功能调度 OCR 的非破坏性同步、中央 Harness 证据、镜像清理边界及 Git 提交要求。

### Modified Capabilities

无。

## Impact

- 源项目：`config.toml.example`、相关配置测试、`docker/README.md`、`docs/`、压测脚本及必要的部署验证辅助内容。
- 最终交付物：本机 `ocr:v6_amd`、`ocr_v6_amd.tar` 和 SHA-256 摘要。
- 目标服务器：`192.168.29.11` 上的隔离部署目录、宿主机 `config.toml`、RTX 3090 验收容器、最终镜像和 tar 包。
- 同步目标：`/Users/zhangshen/Documents/workspace/算法功能调度/ocr` 及 `algorithm-scheduling-platform/harness`。
- 不改变 `/ocr/prediction`、`/ocr/getVersion`、端口 `8866`、响应结构、模型内容或 `device = "cuda:<容器逻辑编号>"` 格式。
