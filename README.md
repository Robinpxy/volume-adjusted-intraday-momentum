# 日内因子研报复现 | Intraday Factor Replication

基于东吴证券《成交量对动量因子的修正：日与夜的殊途同归》，研究交易活跃度与日内收益因子的关系。使用2026年获取的中证500固定成分股名单，分析2014年1月至2019年7月的历史数据。

A group project based on Dongwu Securities’ research on volume-based momentum refinement. It examines trading activity and intraday return factors using historical data from January 2014 to July 2019 and a fixed CSI 500 constituent list obtained in 2026.

## 已实现的工作 | Implementation

- **数据准备：** 获取价格、成交量、流通股本及证券状态数据，计算换手率，构建可交易性标记，整理前复权价格。
- **因子构建：** 实现传统日内因子、按换手率划分的五个局部日内因子，以及高低交易活跃度组标准化后相减的新日内因子。新因子当前代码按成交量排序。
- **因子评价：** 计算月度 Rank IC，进行五分组及多空收益分析，绘制净值曲线，并比较信息比率、胜率和最大回撤。

- **Data preparation:** Retrieved prices, volume, free-float shares, and stock-status data; calculated turnover, built eligibility flags, and prepared adjusted prices.
- **Factor construction:** Implemented a traditional intraday factor, five turnover-sorted partial factors, and a refined factor combining standardized high- and low-activity subsets. The current refined-factor code sorts days by volume.
- **Evaluation:** Calculated monthly Rank IC, quintile and long–short returns, NAV curves, information ratios, win rates, and maximum drawdowns.

**技术 | Tools:** Python · pandas · NumPy · Matplotlib · SciPy · SQLAlchemy

## 核心结果 | Selected Results

新日内因子 notebook 保存的历史结果如下。多空组合做多最低因子组、做空最高因子组。

Saved historical results for the refined intraday factor. The long–short portfolio buys the lowest-factor quintile and shorts the highest.

| 指标 / Metric | 结果 / Result |
| --- | ---: |
| 平均 Rank IC / Mean Rank IC | -0.0584 |
| 多空信息比率 / Long–short IR | 1.0517 |
| 月度胜率 / Monthly win rate | 68.66% |
| 最大回撤 / Maximum drawdown | 14.87% |



## 文件导航 | Files

| 文件 / File | 内容 / Contents |
| --- | --- |
| `01_forward_adjusted_return_comparison.ipynb` | 两只个股的前复权收益率对比与检查 / Adjusted-return comparison and checks of two individual stocks |
| `02_csi500_data_preparation.ipynb` | 中证500数据获取与整理 / CSI 500 data retrieval and preparation |
| `03_5_partial_intraday_factors.ipynb` | 五个局部日内因子的构建与评价 / Construction and evaluation of five partial intraday factors |
| `04_modified_intraday_factor.ipynb` | 新日内因子的构建与评价 / Refined intraday factor construction and evaluation |
| `05_integrated_momentum_factor_backtest.ipynb` | 日内、隔夜及合成动量因子的回测比较 / Backtest comparisons of intraday, overnight, and combined momentum factors |
| `research_presentation.pptx` | 研究思路、图表与结果汇报 / Research overview, charts, and results |


## 数据访问 | Data Access

研究依赖课程内部数据库及 `qdatasdk` 等接口，目前无法重新访问。请通过 notebook 中保留的输出与汇报查看成果；完整回测需要原平台权限和配套数据文件。

The analysis relies on course-restricted databases and APIs including `qdatasdk`, which are no longer accessible. Saved notebook outputs and the presentation document the results. A full rerun requires the original platform access and supporting data files.
