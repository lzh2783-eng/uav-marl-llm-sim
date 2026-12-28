# 非阻塞规划延迟压力测试（Action Window 消融）

- 模型：`deepseek-v4.1-flash-1214`，规划结果缓存于 `latency_plan_cache.json`
- 场景：dynamic_fault, dynamic_reprioritize；延迟步数 k ∈ [0, 5, 10, 15]
- 过渡策略：`hold_old`（维持旧分配）/ `safe_hold`（底层安全兜底）
- 种子数：20

| 场景 | 过渡策略 | 延迟步数 k | 加权回报 | 高优覆盖率(%) | 平均碰撞 | 约束违反率(%) |
| :--- | :--- | ---: | ---: | ---: | ---: | ---: |
| dynamic_fault | hold_old | 0 | 81.63 | 97.5 | 0.10 | 9.9 |
| dynamic_fault | hold_old | 5 | 88.32 | 97.5 | 0.05 | 19.3 |
| dynamic_fault | hold_old | 10 | 94.22 | 97.5 | 0.05 | 27.3 |
| dynamic_fault | hold_old | 15 | 99.67 | 97.5 | 0.05 | 35.6 |
| dynamic_fault | safe_hold | 0 | 81.63 | 97.5 | 0.10 | 9.9 |
| dynamic_fault | safe_hold | 5 | 79.73 | 97.5 | 0.10 | 19.9 |
| dynamic_fault | safe_hold | 10 | 85.05 | 97.5 | 0.05 | 25.9 |
| dynamic_fault | safe_hold | 15 | 84.69 | 95.0 | 0.10 | 32.1 |
| dynamic_reprioritize | hold_old | 0 | 87.77 | 75.0 | 0.05 | 19.1 |
| dynamic_reprioritize | hold_old | 5 | 99.96 | 85.0 | 0.15 | 33.3 |
| dynamic_reprioritize | hold_old | 10 | 116.03 | 82.5 | 0.10 | 48.3 |
| dynamic_reprioritize | hold_old | 15 | 131.28 | 77.5 | 0.10 | 58.9 |
| dynamic_reprioritize | safe_hold | 0 | 87.77 | 75.0 | 0.05 | 19.1 |
| dynamic_reprioritize | safe_hold | 5 | 91.46 | 82.5 | 0.20 | 29.7 |
| dynamic_reprioritize | safe_hold | 10 | 99.72 | 82.5 | 0.15 | 42.9 |
| dynamic_reprioritize | safe_hold | 15 | 106.65 | 70.0 | 0.10 | 51.9 |

> k 为事件触发后、新分配生效前额外经过的环境步数；k=0 等价于 Offline 停表模式。空窗期内 `hold_old` 沿用旧分配，`safe_hold` 由底层把指向避飞/放弃区或故障机的目标临时置 -1。
