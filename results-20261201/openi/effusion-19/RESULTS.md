# 正位胸腔积液侧别复验

19 位患者各一张正位胸片，10 例左侧、9 例右侧。所有条件使用相同问题、选项位置和题序，每个模型、每种条件运行一次。每个 M5 条件从相同的初始记忆独立作答。

| 主模型 | 对照 | 辅助条件 | 对照答对 | 辅助答对 | 纠正 | 误改 | 净增 |
|---|---|---|---:|---:|---:|---:|---:|
| qwen | 本轮原片 | BioViL-T 热图 | 17 | 16 | 1 | 2 | -1 |
| qwen | 本轮原片 | IMT-CXR 框 | 17 | 16 | 0 | 1 | -1 |
| qwen | 本轮原片 | 热图＋框 | 17 | 15 | 0 | 2 | -2 |
| qwen | 本轮原片 | X-Raydar 概率 | 17 | 19 | 2 | 0 | 2 |
| qwen | BioViL-T 热图 | 热图＋框 | 16 | 15 | 1 | 2 | -1 |
| qwen | IMT-CXR 框 | 热图＋框 | 16 | 15 | 0 | 1 | -1 |
| qwen | 前次原片 | IMT-CXR 框 | 16 | 16 | 1 | 1 | 0 |
| deepseek | 本轮原片 | BioViL-T 热图 | 13 | 16 | 4 | 1 | 3 |
| deepseek | 本轮原片 | IMT-CXR 框 | 13 | 15 | 5 | 3 | 2 |
| deepseek | 本轮原片 | 热图＋框 | 13 | 16 | 5 | 2 | 3 |
| deepseek | 本轮原片 | X-Raydar 概率 | 13 | 16 | 5 | 2 | 3 |
| deepseek | BioViL-T 热图 | 热图＋框 | 16 | 16 | 1 | 1 | 0 |
| deepseek | IMT-CXR 框 | 热图＋框 | 15 | 16 | 1 | 0 | 1 |
| deepseek | 前次原片 | IMT-CXR 框 | 15 | 15 | 3 | 3 | 0 |

本轮重跑两组原片对照。单框结果沿用前次在同一批 19 道题上的逐题作答。联合组全部接收原片、热图和框图。19 张框图中有一张未检出有效框。

热图使用左右选项共有的英文短语 pleural effusion。X-Raydar 使用官方 299、512、1024 三尺度模型，提供整片积液概率，左右由主模型判断。参考侧别来自整次检查的报告。

[逐题配对](paired_questions.csv) · [含左右分层的对照统计](paired_comparisons.csv) · [模型辅助工具调用](tool_calls.csv) · [联合组和 X-Raydar 输入核对](joint_xraydar_exposure.json) · [X-Raydar 官方推理](https://github.com/x-raydar/x-raydar-cv)
