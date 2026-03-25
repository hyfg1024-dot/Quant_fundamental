# Quant_fundamental

独立的基本面分析 App（从 `Quant_System` 的 `apps/fundamental` 复制并独立发布）。

## 功能
- 股票池管理（代码或名称输入，支持加入持仓/观察）
- 基本面评分总表（代码、名称、评分、类型、股息率、更新时间）
- 单只股票八维评分卡
- 总结性文本（分句换行）
- `复制JSON` + `DeepSeek分析`（分析结果在页面内展示并可复制）

## 八维评分框架
1. 生意质量
2. 盈利能力
3. 现金流质量
4. 资产负债安全
5. 增长质量
6. 管理层配置
7. 估值安全边际
8. 风险控制

## 环境要求
- Python 3.9+
- macOS / Linux / Windows

## 安装与启动
```bash
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
streamlit run app.py
```

## DeepSeek API（可选）
- 在侧栏填写“用户名”和“API Key”
- API 本地保存到 `data/local_user_prefs.json`
- 该文件已加入 `.gitignore`，不会上传到 GitHub

## 数据目录
- `data/watchlist.json`：观察池
- `data/cache/`：本地缓存
- `data/local_user_prefs.json`：本地用户偏好（忽略上传）

## 版本
- App Version: `FND-20260324-01`
