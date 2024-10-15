# Update: 2024_02_25
- confirmed: source code or trained model is available.

## m_health (ALL)
| confirmed | study | year | note | acc | mf1 | wf1 | note|
| ----: | :---- | :---- | :---- | :---- | :---- | :---- | :---- |
| x | [Y. Enokibori](https://github.com/eno-lab/rTsfNet) | 2024 | rTsfNet | 0.9959 | 0.9965 | 0.9959 | |

# m_health-combination_0_2_3 (no ECGs)
| confirmed | study | year | note | acc | mf1 | wf1 | note|
| ----: | :---- | :---- | :---- | :---- | :---- | :---- | :---- |
| x | [Y. Enokibori](https://github.com/eno-lab/rTsfNet) | 2024 | rTsfNet | 0.9898 | 0.9911 | 0.9898 | |

# "[f'm_health-combination_0_2_3-losocv_{i}' for i in range(1, 11)]"
| confirmed | study | year | note | acc | mf1 | wf1 | note|
| ----: | :---- | :---- | :---- | :---- | :---- | :---- | :---- |
| x | [Y. Enokibori](https://github.com/eno-lab/rTsfNet) | 2024 | rTsfNet | 0.9521 | 0.9527 | 0.9519 | not optimized. using rTsfNet parameters optimized for "m_health-combination_0_2_3"|