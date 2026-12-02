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
