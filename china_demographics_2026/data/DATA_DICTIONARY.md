# 数据字典

| 文件 | 字段 | 说明 | 来源 |
|---|---|---|---|
| tfr_1960_2024.csv | year | 年份 | World Bank SP.DYN.TFRT.IN |
| | tfr | 总和生育率（每名妇女生育子女数） | 同上 |
| | birth_rate_permille | 出生率 ‰ | World Bank SP.DYN.CBRT.IN |
| | note | 政策/事件标注 | 整理 |
| population_structure.csv | total_population | 年末总人口 | World Bank SP.POP.TOTL / NBS |
| | pop_65plus | 65岁及以上人口 | SP.POP.65UP.TO |
| | pop_65plus_pct | 65+占比 % | 计算 / SP.POP.65UP.TO.ZS |
| | pop_0_14_pct | 0-14占比 % | SP.POP.0014.TO.ZS |
| | pop_15_64_pct | 15-64占比 % | SP.POP.1564.TO.ZS |
| | death_rate_permille | 死亡率 ‰ | SP.DYN.CDRT.IN |
| cohort_birth_estimates.csv | total_births_5y_approx_wan | 5年累计出生（万人，近似） | 各年出生人数加总，作趋势对比 |
| | avg_annual_wan | 年均 | 同上 |
| | tfr_mid | 期间中位TFR | 同上 |

口径：2024年TFR 1.013为世界银行2026-07-13更新值；2025+的65+占比为UN WPP2024中方案平滑推算，仅作趋势参考。
