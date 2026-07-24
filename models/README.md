# 普通 OCR 与公式模型

项目使用 PaddleOCR 3.7 官方 PP-OCRv6 medium、PP-DocLayout_plus-L 和 PP-FormulaNet_plus-M 推理模型。

## 来源

### 普通 OCR

- 检测模型：`PP-OCRv6_medium_det_infer.tar`
  - https://paddle-model-ecology.bj.bcebos.com/paddlex/official_inference_model/paddle3.0.0/PP-OCRv6_medium_det_infer.tar
  - 归档 SHA-256：`144d0621e059566e5086e228829171591c144c2deb07b2dad4962214fbabfcf7`
- 识别模型：`PP-OCRv6_medium_rec_infer.tar`
  - https://paddle-model-ecology.bj.bcebos.com/paddlex/official_inference_model/paddle3.0.0/PP-OCRv6_medium_rec_infer.tar
  - 归档 SHA-256：`4eecc1c6a4623765042e6fc15446da0da110b7d875b6b72b2d351d2b2dbd4da6`

### 公式定位与识别

- 版面定位模型：`PP-DocLayout_plus-L_infer.tar`
  - https://paddle-model-ecology.bj.bcebos.com/paddlex/official_inference_model/paddle3.0.0/PP-DocLayout_plus-L_infer.tar
  - 归档 SHA-256：`80fff9c2fb598ca27380a48e733ac47ba022aaf06706ea9c39273ae63d7940dc`
- 公式识别模型：`PP-FormulaNet_plus-M_infer.tar`
  - https://paddle-model-ecology.bj.bcebos.com/paddlex/official_inference_model/paddle3.0.0/PP-FormulaNet_plus-M_infer.tar
  - 归档 SHA-256：`f208430a7ec1079fce53a447b340e0183bf6c5c14e32915886635c37ec4c5fd9`

两个公式模型解压后的运行文件合计约 716 MiB。模型随 PaddleOCR 3.7 使用。PaddleOCR 项目采用 Apache License 2.0，发布或再分发前应同时核对目标仓库的许可证和模型使用条款。

## model目录结构
jy-algorithm-app-ocr-v6-service/models
├── manifest.sha256
├── PP-DocLayout_plus-L
│   ├── inference.json
│   ├── inference.pdiparams
│   └── inference.yml
├── PP-FormulaNet_plus-M
│   ├── inference.json
│   ├── inference.pdiparams
│   └── inference.yml
├── PP-OCRv6_medium_det
│   ├── inference.json
│   ├── inference.pdiparams
│   └── inference.yml
├── PP-OCRv6_medium_rec
│   ├── inference.json
│   ├── inference.pdiparams
│   └── inference.yml
└── README.md

## 完整性检查

```bash
conda run -n ocr-v6 python scripts/verify_models.py
```

清单位于 `models/manifest.sha256`。服务只加载项目内模型，缺少模型时不会联网下载。

## 版本控制与交付

当前目录尚未初始化为 Git 仓库，本机也未安装 Git LFS，因此暂不写入 LFS 跟踪规则。模型随项目目录交付，接收方按以下信息审计：

- 归档来源和归档 SHA-256 见上文。
- 解压后的 12 个运行文件由 `models/manifest.sha256` 固定摘要。
- 拉取或复制项目后必须先执行 `scripts/verify_models.py`。

目标仓库启用 Git LFS 后，应跟踪 `models/**/*.pdiparams` 和 `models/**/*.json`，提交前再次运行摘要校验；启用前不得只提交 LFS 指针而遗漏模型实体。
