# 远程岗位月薪数据 · Remote Job Salary Data

TT3Labs 远程招聘月报的开放数据：每月远程岗位的月薪中位数、主流区间（P25–P75），以及要求 AI 技能、要求英语的岗位占比。金额统一折合为**美元月薪**。

Open data behind the [TT3Labs Remote Hiring Monthly](https://tt3labs.com/en/report/remote-tech-hiring): monthly median salary and interquartile range (P25–P75) for remote jobs, by job family and role, plus the share of jobs requiring AI skills or English. All amounts are **USD per month**.

## 最新一期 · Latest (2026-11)

| 方向 Job family | 月薪中位数 Median | 主流区间 P25–P75 |
| --- | --- | --- |
| 数据/AI · Data & AI | $6,000 | $4,000–$7,000 |
| 技术开发 · Engineering | $5,000 | $4,000–$6,500 |
| 产品设计 · Product & Design | $5,000 | $3,750–$6,500 |
| 财务/人力/法务 · Finance / HR / Legal | $4,000 | $2,250–$5,437 |
| 市场增长 · Growth & Marketing | $3,500 | $2,625–$4,937 |
| 运营/客服 · Operations | $3,250 | $2,250–$4,000 |
| 商务/投资 · Business | $3,250 | $2,150–$4,000 |

完整解读 · Full report: [2026-11 远程招聘月报](https://tt3labs.com/report/remote-tech-hiring/2026-11?utm_source=github&utm_medium=dataset)

## 文件 · Files

| 文件 File | 内容 Contents |
| --- | --- |
| [`data/market_monthly.csv`](data/market_monthly.csv) | 每月整体：月薪中位数、P25、P75、月薪 $5,000 以上岗位占比、要求 AI 技能占比、要求英语占比 · Monthly market overview |
| [`data/salary_monthly.csv`](data/salary_monthly.csv) | 每月按方向（category）和细分岗位（role）的月薪中位数、P25、P75、中位数环比 · Salary by job family and role |

## 口径 · Methodology

- 统计范围：TT3Labs（tt3labs.com）平台当月在招的远程岗位（含远程为主的混合办公，不含纯现场岗位）；岗位上线前经过审核。
- 薪资：只统计公布了薪资的岗位，折合美元月薪；年薪除以 12，区间取中点；人民币按当月平均汇率换算；面议的不计入。
- 主流区间：中间 50% 岗位的薪资范围（P25–P75）。
- 样本不足的方向或岗位不公布。
- 中位数环比 `median_change_pct`：和上个月相比的变化百分比。
- 详细口径见每期报告的「方法说明」。

- Scope: remote (and remote-first hybrid) jobs open on TT3Labs (tt3labs.com) during the month, excluding on-site jobs; every job is reviewed before it goes live.
- Only jobs with a disclosed salary count. Salaries are converted to USD per month (annual ÷ 12, ranges use the midpoint, CNY at that month's average rate); "negotiable" is excluded.
- P25–P75 is the middle 50% of jobs. Segments with too few salary-disclosing jobs are not published.

## 引用 · Citation

> TT3Labs 远程招聘月报（2026-11），https://tt3labs.com/report/remote-tech-hiring

数据可以免费使用，引用时请注明来源并附上链接。· Free to use with attribution and a link to the source (CC BY 4.0).

每月月报发布后更新 · Updated after each monthly issue. 关于 TT3Labs：[AI 驱动的远程招聘平台](https://tt3labs.com/?utm_source=github&utm_medium=dataset)，求职者免费浏览投递，招聘方免费发布岗位。
