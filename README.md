# 李辰罕｜数据实习作品集

面向数据开发与数据分析实习。这里展示三个个人项目的真实运行截图、分析结果与验证过程。数据来自公开数据集或模拟数据，不代表真实企业经营结果。

## 1. 电商用户行为实时与离线大数据分析平台

**数据开发 · Hive / Spark SQL / Flink CDC / Kafka / DolphinScheduler**

- 使用 DataX、HDFS、Spark SQL 搭建 Hive 五层数仓，处理 35 个业务日的 102.5 万条模拟行为记录，输出 7 张 ADS 指标表，覆盖 GMV、转化漏斗和留存。
- 用单独的脚本逐日对账并核对重跑结果；验证 DolphinScheduler 定时触发与失败重试。
- 使用 Flink 计算分钟级 PV、UV 和支付指标；在模拟故障恢复测试中未发现交易重复入账。

**离线经营总览**

![电商数仓离线经营总览](assets/ecommerce-offline.png)

**实时监控**

![Flink 实时监控结果](assets/ecommerce-realtime.png)

## 2. RetailLens｜零售交易分析

**数据分析 / BI · Python / SQLite / Power BI**

- 使用 [UCI Online Retail](https://archive.ics.uci.edu/dataset/352/online+retail) 公开数据集，处理 54.19 万行零售交易明细，执行 12 项 SQL 校验。
- 拆解 2011 年 5 月净销售额环比增长 51.64% 的来源；英国贡献了当月净销售额增量的 70.24%。

**销售趋势与月度核对**

![RetailLens 销售趋势](assets/retail-trend.png)

**销售增长拆解**

![RetailLens 销售增长拆解](assets/retail-growth.png)

## 3. DataInsight｜电商分析平台

**业务分析 · Streamlit / RFM / 同期群分析**

- 基于 Olist 巴西电商公开订单数据，用 Streamlit 展示经营、用户、商品、卖家和物流指标。
- 分析区间为 2016 年 9 月至 2018 年 8 月，覆盖 98,183 笔有效订单；用 RFM 做用户分层，并以首购月份划分同期群观察留存。

**经营总览**

![DataInsight 经营总览](assets/datainsight-overview.png)

**用户分层与留存**

![DataInsight 用户分层与留存](assets/datainsight-users.png)

## 4. QualityHub｜软件测试与自动化测试开发

[查看测试项目与压测成果](qualityhub/)：Pytest 接口回归、Playwright UI 回归、JMeter 并发库存与性能验证。
