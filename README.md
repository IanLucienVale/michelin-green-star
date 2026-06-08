# Michelin

本地 SQLite 数据 **`michelin.db`**，以及笔记本 **`EDA.ipynb`**（浏览数据）、**`DID.ipynb`**（绿星相关事件研究与 DiD 草稿，**内含中文注释**）。

## 内容说明

| 文件 | 说明 |
|------|------|
| `michelin.db` | SQLite 3 数据库：餐厅信息与按年奖项/价位等。 |
| `EDA.ipynb` | 读库、`panel` 与 **`country`**（经纬度反查）；本子末尾可选 **Callaway & Sant’Anna (2021)** 示例（`pip install diff-diff`）。|
| `DID.ipynb` | 读库、描述统计、两种事件研究图、DiD 构造与 `linearmodels` 面板回归；**中文注释**；需额外安装 `linearmodels`（及 `matplotlib`、`numpy`）。 |

## 数据库表（代码层注释见笔记本首格）

- **`restaurants`**：餐厅主表，`id` 为主键；`url` 唯一。
- **`restaurant_awards`**：`restaurant_id` 关联餐厅，`year` + 奖项字段；与 `restaurants` 为一对多（按年）。

## 环境

需要 **Python 3** 与 **pandas**（读 SQL 时若报错可 **`pip install sqlalchemy`**）。  
在 `EDA.ipynb` 中用经纬度推断 **`country`** 时：**`pip install reverse_geocoder`**；可选 **`pycountry`** 将二位国别码转为英文国名。  
本子末尾的 **Callaway & Sant’Anna** 示例需额外 **`pip install diff-diff`**。

```bash
cd /path/to/Michelin
jupyter notebook EDA.ipynb
# 或
jupyter notebook DID.ipynb
```

在笔记本中若使用相对路径，请将工作目录设为项目根目录，或继续使用笔记本里写的绝对路径。
