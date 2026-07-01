# AI-Quant 量化交易看板

基于 Tushare Pro 数据的 A股量化交易分析看板。

## 在线看板

- [寒武纪 (688256.SH) 近一年交易看板](https://terryhuangswu-oss.github.io/AI-Quant/)

## 本地开发

```bash
# 克隆仓库
git clone https://github.com/terryhuangswu-oss/AI-Quant.git
cd AI-Quant

# 用浏览器打开 index.html 即可本地预览
```

## 数据来源

- [Tushare Pro](https://tushare.pro) — A股日线/周线/复权行情数据
- 数据更新时间：2026-07-01

## 看板功能

| 图表 | 说明 |
|------|------|
| K线图 | 前复权日K线 + MA5/10/20/60均线 |
| 成交量 | 红涨绿跌成交量柱 + 成交额曲线 |
| MACD | DIF/DEA/MACD 柱状图（12,26,9） |
| 涨跌幅分布 | 每日涨跌幅直方图 |

## 免责声明

本仓库数据仅供学习研究使用，不构成任何投资建议。

## Jupyter Notebook

- [寒武纪数据分析与看板生成.ipynb](寒武纪数据分析与看板生成.ipynb) — 完整记录数据获取、前复权计算、可视化的全过程，可在 GitHub 直接预览或在本地 Jupyter 中运行。
