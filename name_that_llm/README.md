# name_that_llm

用于 Kaggle 竞赛的 Python 项目，使用独立虚拟环境并安装 Kaggle CLI。

## 使用（PowerShell）

```powershell
cd name_that_llm
.\.venv\Scripts\python.exe main.py
.\.venv\Scripts\kaggle.exe --version
```

## 安装依赖

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
```

需要访问 Kaggle 账户或下载竞赛数据时，请先配置自己的 Kaggle API 凭据，并确认已接受相应竞赛规则。不要将凭据提交到 Git。

## 本地预训练模型

模型来源：https://huggingface.co/microsoft/deberta-v3-base

模型保存目录：`models/microsoft/deberta-v3-base`。以下命令下载 PyTorch 权重及加载所需的配置和分词器文件，并校验权重 SHA-256。

```powershell
.\.venv\Scripts\python.exe download_model.py
```

下载完成后，目录中的 `download_manifest.json` 记录上游版本和文件校验信息。模型目录已加入 Git 忽略列表。
