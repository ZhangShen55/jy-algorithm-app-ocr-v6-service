# OCR v6 Linux Docker 部署

本文面向已经取得 `ocr_v6_amd.tar` 的 Linux 运维人员。最终镜像为
`linux/amd64` Cython 保护版本 `ocr:v6_amd`，使用宿主机配置文件启动，镜像内
不包含正式 `config.toml`。

## 1. 检查部署环境

```bash
uname -m
docker version --format '{{.Server.Version}}'
nvidia-smi -L
docker run --rm --gpus '"device=2"' nvidia/cuda:12.4.1-base-ubuntu22.04 nvidia-smi -L
```

要求如下：

- 主机架构为 `x86_64`；
- Docker 服务可用；
- NVIDIA 驱动和 NVIDIA Container Toolkit 可用；
- 本次部署的物理 GPU 2 为 RTX 3090，且没有被其他高负载任务占用。

## 2. 校验并加载离线镜像

交付目录应至少包含：

```text
ocr_v6_amd.tar
ocr_v6_amd.tar.sha256
config.toml.example
```

校验离线包并加载：

```bash
cd /opt/ocr-v6
sha256sum -c ocr_v6_amd.tar.sha256
docker load -i ocr_v6_amd.tar
docker image inspect ocr:v6_amd --format '{{.Id}} {{.Architecture}} {{.Os}}'
```

SHA-256 校验必须输出 `ocr_v6_amd.tar: OK`，镜像架构必须为 `amd64 linux`。
摘要不一致时不要执行 `docker load`，应重新传输 tar 包。

## 3. 创建宿主机配置

在 `/opt/ocr-v6/config.toml` 写入以下完整配置。物理 GPU 2 被单独映射进容器后，
在容器内是逻辑 GPU 0，因此设备写为 `cuda:0`。

```toml
[application]
name = "jy-algorithm-app-ocr-v6-service"
version = "PP-OCRv6"

[server]
host = "0.0.0.0"
port = 8866
workers = 1

[ocr]
device = "cuda:0"
# 仅 CPU 模式生效
cpu_threads = 8
enable_mkldnn = false
detection_model_dir = "models/PP-OCRv6_medium_det"
recognition_model_dir = "models/PP-OCRv6_medium_rec"
# RTX 3090 实测推荐值
recognition_batch_size = 4
# 当前镜像未安装 UltraInfer，必须关闭
enable_hpi = false
# 当前服务为单引擎串行推理，并发请求在入口排队
max_concurrency = 1
image_max_bytes = 20971520

[ocr.detection]
limit_side_len = 960
threshold = 0.3
box_threshold = 0.5
unclip_ratio = 1.5

[formula]
enabled = false
layout_model_dir = "models/PP-DocLayout_plus-L"
recognition_model_dir = "models/PP-FormulaNet_plus-M"
recognition_batch_size = 1
layout_threshold = 0.5

[logging]
level = "INFO"
directory = "logs"
max_size_mb = 100
backup_count = 3
```

参数说明：

| 参数 | 说明 |
| --- | --- |
| `device` | `cpu` 或 `cuda:<容器逻辑编号>`；单独映射物理 GPU 2 时使用 `cuda:0` |
| `cpu_threads`、`enable_mkldnn` | 只在 `device = "cpu"` 时生效 |
| `recognition_batch_size` | 一次送入文字识别模型的文本区域数；增大可能提高吞吐，也会增加显存 |
| `enable_hpi` | Paddle 高性能推理开关；本镜像没有 UltraInfer，保持 `false` |
| `max_concurrency` | 同时进入推理流程的请求数；单引擎部署保持 `1`，客户端并发请求会排队 |
| `image_max_bytes` | 单张图片解码前允许的最大字节数 |
| `limit_side_len` | 检测前缩放边长上限；值越大越有利于小字，也更耗时 |
| `threshold` | 文本像素候选阈值；降低会提高召回，也可能增加噪声 |
| `box_threshold` | 文本框置信度阈值 |
| `unclip_ratio` | 文本框向外扩张比例 |
| `formula.enabled` | 服务端公式识别总开关；关闭时请求开启公式会返回提示信息 |
| 公式 `recognition_batch_size` | 公式识别批量，本次固定为 `1` |
| `max_size_mb`、`backup_count` | 应用文件日志的大小和保留数量；Docker 日志另行轮转 |

检查配置权限和关键值：

```bash
chmod 640 /opt/ocr-v6/config.toml
grep -E 'device|recognition_batch_size|enable_hpi|max_concurrency' /opt/ocr-v6/config.toml
```

## 4. 启动容器

下面的命令只向容器暴露物理 GPU 2。配置以只读方式挂载，Docker 标准输出日志
按 `100m`、最多 `3` 个文件轮转。

```bash
docker rm -f ocr-v6-amd 2>/dev/null || true
docker run -d \
  --name ocr-v6-amd \
  --restart unless-stopped \
  --gpus '"device=2"' \
  -p 8866:8866 \
  -v "/opt/ocr-v6/config.toml:/app/config.toml:ro" \
  --log-driver json-file \
  --log-opt max-size=100m \
  --log-opt max-file=3 \
  ocr:v6_amd
```

等待模型加载并查看状态：

```bash
docker ps --filter name=ocr-v6-amd
docker logs --tail 200 -f ocr-v6-amd
```

### 启动成功日志

成功启动必须至少出现以下 Uvicorn 日志，并且容器保持 `Up`：

```text
Application startup complete.
Uvicorn running on http://0.0.0.0:8866
```

RTX 3090 真机验收时还出现以下模型初始化日志：

```text
Creating model: ('PP-OCRv6_medium_det', '/app/models/PP-OCRv6_medium_det', None)
Creating model: ('PP-OCRv6_medium_rec', '/app/models/PP-OCRv6_medium_rec', None)
```

## 5. 验证镜像和服务

### GPU、Paddle 和模型

```bash
docker exec ocr-v6-amd nvidia-smi -L
docker exec ocr-v6-amd python -c 'import paddle; print(paddle.__version__); print(paddle.device.get_device())'
docker exec ocr-v6-amd sh -c 'cd /app/models && sha256sum -c manifest.sha256'
nvidia-smi --query-compute-apps=pid,process_name,used_memory --format=csv
```

容器内 `nvidia-smi -L` 只应列出一张 RTX 3090，编号为 GPU 0；Paddle 设备应为
`gpu:0`。

### 版本接口

```bash
curl --fail --show-error http://127.0.0.1:8866/ocr/getVersion
```

### 真实 OCR

将测试图片和脚本放到 `/opt/ocr-v6` 后执行：

```bash
python3 /opt/ocr-v6/smoke_test.py \
  --base-url http://127.0.0.1:8866 \
  --image /opt/ocr-v6/ocr-test.jpg
```

### 公式开关

配置中 `formula.enabled = false` 时，请求 `enable_formula=true` 应保持原 OCR 响应结构，
并在 `formula_results` 中返回公式能力未启用的信息。需要实际公式识别时：

```bash
sed -i 's/^enabled = false$/enabled = true/' /opt/ocr-v6/config.toml
docker restart ocr-v6-amd
python3 /opt/ocr-v6/smoke_test.py \
  --base-url http://127.0.0.1:8866 \
  --image /opt/ocr-v6/formula-document.png \
  --enable-formula
```

### Cython 内容检查

```bash
docker run --rm --entrypoint sh ocr:v6_amd -c '
  test -n "$(find /app/app -type f -name "*.so" -print -quit)" &&
  test -z "$(find /app/app -type f -name "*.py" ! -name "__init__.py" -print -quit)" &&
  test -z "$(find /app -type f \( -name "*.c" -o -name "*.cpp" -o -name "*.o" \) -print -quit)" &&
  test ! -e /app/config.toml &&
  test ! -e /app/.build &&
  ! command -v gcc &&
  ! python -m pip show Cython
'
```

命令退出码必须为 `0`。Cython 用于提高源码阅读和逆向门槛，不是密码学加密。

### RTX 3090 实测配置

固定图片矩阵覆盖 OCR batch `1/4/8/16` 和客户端并发 `1/2/4/8/16`，每组 10 次预热、
100 次计量。20 组均为 100% 成功且无 HTTP 5xx。按 95% 峰值规则推荐：

```toml
[ocr]
recognition_batch_size = 4
max_concurrency = 1
enable_hpi = false
```

推荐客户端并发为 `2`。独立复验得到 `13.468 QPS`、P95 `152.716 ms`。客户端并发增加
只会延长排队时间，不应把它描述为 GPU 多引擎并行。完整数据见
`docs/ocr-v6-rtx3090-benchmark.md`。

## 6. 常见失败日志

### 配置文件不存在

日志特征：

```text
app.core.exceptions.ConfigurationError: 配置文件不存在：/app/config.toml
```

检查命令：

```bash
test -f /opt/ocr-v6/config.toml
docker inspect ocr-v6-amd --format '{{json .Mounts}}'
```

### GPU 不可用

本次真机复现的日志特征：

```text
app.core.exceptions.ConfigurationError: GPU 设备 cuda:0 不可用
```

检查物理卡、容器映射和配置中的逻辑编号：

```bash
nvidia-smi -L
docker inspect ocr-v6-amd --format '{{json .HostConfig.DeviceRequests}}'
docker exec ocr-v6-amd nvidia-smi -L
grep '^device' /opt/ocr-v6/config.toml
```

### 模型缺失或摘要错误

本次使用不存在的检测模型路径复现到：

```text
app.core.exceptions.ConfigurationError: 检测模型目录不存在：/app/models/not-found-det
```

模型内容损坏时还可能出现 `模型文件不存在`、`模型文件摘要不一致` 或
`模型清单缺少必需项`。

```bash
docker run --rm --entrypoint sh ocr:v6_amd -c 'cd /app/models && sha256sum -c manifest.sha256'
```

模型校验失败时停止使用该镜像，重新取得校验通过的 tar 包，不在容器内替换单个模型文件。

### 端口占用

日志或 Docker 错误通常包含 `address already in use` 或
`Bind for 0.0.0.0:8866 failed: port is already allocated`。

```bash
ss -lntp | grep ':8866'
docker ps --format '{{.ID}} {{.Names}} {{.Ports}}' | grep 8866
```

本次真机复现的 Docker 错误为：

```text
Bind for 0.0.0.0:8866 failed: port is already allocated.
```

主动执行 `docker restart` 时，Paddle 进程可能记录 `FatalError: Termination signal`；
如果随后重新出现 `Application startup complete.` 且接口通过，这是正常 SIGTERM 重启，
不是推理崩溃。

## 7. 日常运维

查看容器、应用日志和 Docker 日志文件：

```bash
docker ps --filter name=ocr-v6-amd
docker logs --tail 200 ocr-v6-amd
docker inspect ocr-v6-amd --format '{{.LogPath}}'
docker exec ocr-v6-amd tail -n 100 /app/logs/ocr-service.log
```

查看 GPU 和显存：

```bash
watch -n 1 nvidia-smi
curl --fail --show-error http://127.0.0.1:8866/ocr/getVersion
```

重启并复验：

```bash
docker restart ocr-v6-amd
docker logs --tail 100 ocr-v6-amd
curl --fail --show-error http://127.0.0.1:8866/ocr/getVersion
```

停止或删除容器不会删除镜像、tar 包和宿主机配置：

```bash
docker stop ocr-v6-amd
docker rm ocr-v6-amd
```

## 8. 升级与回滚

升级前保留当前 tar 包、摘要文件和配置副本。加载新 tar 后使用新标签启动临时容器，
完成版本接口和真实 OCR 验证，再切换正式容器。

回滚步骤：

```bash
docker stop ocr-v6-amd
docker rm ocr-v6-amd
docker load -i /opt/ocr-v6/ocr_v6_amd.tar
docker run -d \
  --name ocr-v6-amd \
  --restart unless-stopped \
  --gpus '"device=2"' \
  -p 8866:8866 \
  -v "/opt/ocr-v6/config.toml:/app/config.toml:ro" \
  --log-driver json-file \
  --log-opt max-size=100m \
  --log-opt max-file=3 \
  ocr:v6_amd
```

不要删除 `/opt/ocr-v6/ocr_v6_amd.tar`。不得使用 `docker system prune`，也不得删除
服务器上任何 `algorithm*` 镜像。

## 9. 维护人员构建镜像

以下命令只用于拥有完整源码和模型的维护环境，不属于 Linux 离线部署主流程。

```bash
python scripts/verify_models.py
docker build \
  --platform linux/amd64 \
  --build-arg cython=yes \
  -f docker/Dockerfile \
  -t ocr:v6_amd \
  .
docker save -o ocr_v6_amd.tar ocr:v6_amd
shasum -a 256 ocr_v6_amd.tar > ocr_v6_amd.tar.sha256
```

不传 `cython` 时默认保留 Python 源码，仅供开发排障，不作为本次正式交付物。
`--build-arg cython=true` 等非 `yes/no` 值会中止构建。

NPU 构建仍处于独立待确认状态，本次没有修改 `docker/Dockerfile.npu`。
