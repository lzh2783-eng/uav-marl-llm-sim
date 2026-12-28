# 对比实验汇总（4 方法 × 3 场景）

| 场景 | 方法 | 加权回报 | 高优覆盖率(%) | 平均碰撞 | 约束违反率(%) | 首次合法率(%) | 重试修复率(%) | 兜底率(%) |
| :--- | :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| static | Rule Baseline | 16.87 | 66.7 | 0.50 | - | - | - | - |
| static | Pure MAPPO | 154.03 | 100.0 | 0.30 | - | - | - | - |
| static | LLM + MAPPO | 189.46 | 96.7 | 0.00 | - | 100.0 | 0.0 | 0.0 |
| static | LLM + MAPPO + Memory | 191.91 | 98.3 | 0.00 | - | 100.0 | 0.0 | 0.0 |
| dynamic_fault | Rule Baseline | 6.43 | 62.5 | 0.50 | 27.0 | - | - | - |
| dynamic_fault | Pure MAPPO | 99.33 | 87.5 | 0.25 | 95.0 | - | - | - |
| dynamic_fault | LLM + MAPPO | 81.43 | 97.5 | 0.00 | 14.1 | 100.0 | 0.0 | 0.0 |
| dynamic_fault | LLM + MAPPO + Memory | 71.45 | 100.0 | 0.05 | 12.3 | 100.0 | 0.0 | 0.0 |
| dynamic_reprioritize | Rule Baseline | 15.10 | 60.0 | 0.50 | 57.6 | - | - | - |
| dynamic_reprioritize | Pure MAPPO | 159.09 | 100.0 | 0.05 | 97.7 | - | - | - |
| dynamic_reprioritize | LLM + MAPPO | 90.98 | 77.5 | 0.00 | 22.0 | 100.0 | 0.0 | 0.0 |
| dynamic_reprioritize | LLM + MAPPO + Memory | 83.04 | 85.0 | 0.25 | 22.9 | 90.0 | 10.0 | 0.0 |
