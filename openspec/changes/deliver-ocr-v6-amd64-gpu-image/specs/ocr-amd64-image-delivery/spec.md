## ADDED Requirements

### Requirement: 配置示例保留可调参数并提供中文说明
项目 MUST 在 `config.toml.example` 中保留应用、服务、OCR、检测、公式和日志的生产调优入口，并为设备相关、批量、并发、阈值和资源参数提供简短中文说明。HPI 默认值 MUST 为 `false`，公式识别批量 MUST 为 `1`，正式配置 MUST 继续由宿主机提供。

#### Scenario: 部署人员阅读配置示例
- **WHEN** 部署人员根据 `config.toml.example` 创建 Linux 宿主机配置
- **THEN** 其能够区分 CPU 专用参数、GPU 设备格式、OCR 与公式批量、请求并发、检测阈值和日志参数

#### Scenario: 镜像未挂载正式配置
- **WHEN** 容器启动时 `/app/config.toml` 不存在
- **THEN** 服务明确启动失败，且不得在镜像内生成默认正式配置

### Requirement: 最终镜像为唯一的 AMD64 Cython 保护版本
项目 MUST 使用 `--platform linux/amd64` 和 `--build-arg cython=yes` 构建最终镜像，并将唯一交付标签设为 `ocr:v6_amd`。最终镜像 MUST 使用原生扩展加载核心模块，不得包含核心 Python 源码、C/C++ 中间文件、编译器、Cython、测试、文档或正式配置。

#### Scenario: 构建最终镜像
- **WHEN** 在项目根目录执行约定的 Docker 构建命令
- **THEN** 生成架构为 AMD64、标签为 `ocr:v6_amd` 且通过应用导入和模型摘要检查的 Cython 镜像

#### Scenario: 检查最终镜像内容
- **WHEN** 检查 `ocr:v6_amd` 的 `/app/app` 和运行环境
- **THEN** 核心模块由原生扩展提供，且源码、编译中间文件、构建工具和 `/app/config.toml` 均不存在

### Requirement: 最终镜像可作为校验过的离线 tar 包交付
项目 MUST 将 `ocr:v6_amd` 保存为 `ocr_v6_amd.tar`，并在本机和 Linux 服务器分别计算 SHA-256。服务器加载后的镜像标签、架构和内容 MUST 与本机交付物一致。

#### Scenario: 保存离线镜像
- **WHEN** 最终镜像内容验收通过
- **THEN** 本机生成 `ocr_v6_amd.tar` 和对应 SHA-256，不生成第二个正式镜像标签

#### Scenario: 服务器加载离线镜像
- **WHEN** `ocr_v6_amd.tar` 传输到服务器并通过 SHA-256 校验
- **THEN** `docker load` 恢复标签 `ocr:v6_amd`，镜像架构为 AMD64

### Requirement: Linux 部署文档从 tar 包开始
`docker/README.md` MUST 以运维人员已经拿到 `ocr_v6_amd.tar` 为起点，集中说明环境检查、摘要校验、镜像加载、完整配置、RTX 3090 映射、运行参数、成功与失败日志、接口验证、日志和显存检查、停止、升级及回滚。构建说明 MUST 位于部署主流程之后。

#### Scenario: 新服务器离线部署
- **WHEN** 运维人员只有 `ocr_v6_amd.tar` 和部署文档
- **THEN** 其能够在 x86_64 NVIDIA Linux 主机完成配置、加载、启动、验证和日志排查

#### Scenario: 配置或运行失败
- **WHEN** 配置缺失、GPU 不可用、模型校验失败或端口占用
- **THEN** 文档给出对应的实际日志特征和可执行排查命令

### Requirement: 部署文档面向拿到离线包的运维人员
`docker/README.md` MUST 从 `docker load -i ocr_v6_amd.tar` 开始，不得要求部署人员构建
镜像或理解源码结构。配置章节 MUST 对每个字段标注“保持默认”“必须修改”或“按需修改”，
并给出 RTX 3090 的已验证推荐值。文档 MUST 提供可复制的启动、日志、健康检查、真实 OCR、
停止、升级和回滚命令，以及明确的成功与失败判定。

#### Scenario: 运维人员首次部署
- **WHEN** 运维人员只有 tar、摘要文件、配置示例和部署文档
- **THEN** 其无需阅读源码或执行 `docker build` 即可完成部署、验证和故障定位

#### Scenario: 运维人员填写配置
- **WHEN** 运维人员创建生产 `config.toml`
- **THEN** 其能够明确识别设备和应用标识等必改项、已验证推荐参数及可以保持默认的参数

### Requirement: 多实例部署使用单卡隔离和 Docker Nginx
单个 OCR 容器 MUST 只映射一张物理 GPU；同一张物理 GPU MAY 运行多个 OCR 容器，每个
容器内配置 MUST 使用 `device = "cuda:0"`。多实例后端 MUST 绑定不同的宿主机回环端口，
不得直接暴露到外部网络。Docker Nginx MUST 使用 `least_conn` 提供统一入口，并配置请求体
大小、连接/读取/发送超时、被动失败摘除和日志轮转。

#### Scenario: 单卡运行多个 OCR 容器
- **WHEN** 两个容器重复映射同一张物理 GPU 并使用不同回环端口
- **THEN** 两个容器都只看到逻辑 GPU 0，版本接口和真实 OCR 均成功

#### Scenario: 多卡多实例统一入口
- **WHEN** 至少两张物理 GPU 上运行多个 OCR 容器并由 Docker Nginx 代理
- **THEN** 调用方只访问统一端口，Nginx 将请求分配给多个健康后端并在单个后端失败时继续转发

#### Scenario: 评估每卡实例数
- **WHEN** 运维人员计划增加同一 GPU 上的容器数量
- **THEN** 文档要求从每卡 1 个实例开始，依据真实业务的显存、QPS、P95 和错误率逐步扩容，不给出脱离负载的固定上限

### Requirement: 正式容器固定使用 RTX 3090 和只读配置
服务器部署 MUST 将物理 GPU 2 限制给容器并映射为逻辑 GPU 0，宿主机配置 MUST 使用 `device = "cuda:0"`。容器名称 MUST 为 `ocr-v6-amd`，端口 MUST 映射为 `8866:8866`，配置 MUST 只读挂载，并启用 JSON 日志轮转。

#### Scenario: 使用 RTX 3090 启动服务
- **WHEN** 使用文档中的 `docker run` 命令启动 `ocr:v6_amd`
- **THEN** 服务只看到指定 RTX 3090，在逻辑 `cuda:0` 初始化并监听端口 8866

#### Scenario: 容器重启
- **WHEN** 对已通过真实 OCR 的容器执行重启
- **THEN** 版本接口和相同 OCR 请求再次成功，响应结果保持一致
