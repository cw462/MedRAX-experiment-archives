# MedRAX 实验结果汇总 · 2026 年 12 月 1 日

[最新 Word 成绩表](reports/MedRAX_R55_R56_Results_Rescored.docx) · [最新表格数据（CSV）](reports/tables-rescored.csv) · [历史表格（JSON）](reports/tables.json) · [M4 单页 Word 三线表](reports/Qwen37_M4_Full848_Table.docx) · [热图下载](https://github.com/cw462/MedRAX-experiment-archives/releases/tag/results-20261201)

![Qwen3.7-Plus M4 扩展组](reports/Qwen37_M4_Full848_Table.png)

## M4 Agent-KB

Qwen3.7-Plus 使用原七个影像工具、Verify、BioViL-T 热图、IMT-CXR 定位框和 X-Raydar 征象概率。与同模型七工具 M4 对照逐题配对。

| 数据集 | 七工具对照 | 完整扩展 | 纠正 | 误改 | 净增 |
| --- | ---: | ---: | ---: | ---: | ---: |
| OpenI | 252/380 | 252/380 | 59 | 59 | 0 |
| Rad-ReStruct | 80/115 | 86/115 | 8 | 2 | +6 |
| CheXBench 内 SLAKE | 115/123 | 115/123 | 1 | 1 | 0 |
| **CheXBench 小计** | **447/618** | **453/618** | **68** | **62** | **+6** |
| 独立 SLAKE | 105/114 | 107/114 | 6 | 4 | +2 |
| VQA-RAD | 94/116 | 91/116 | 3 | 6 | −3 |
| **全部** | **646/848** | **651/848（76.77%）** | **77** | **72** | **+5** |

[Qwen 逐题配对 CSV](m4/qwen/Qwen37_M4_848_paired_results.csv) · [Qwen 各题预测和工具观察](m4/qwen)

DeepSeek V4.1 Flash 的 M4 扩展组已保存 355/848 题（北京时间 23:02 断点）。CheXBench 完成 125/618，独立 SLAKE 答对 100/114，VQA-RAD 答对 93/116。CheXBench 尚无全量分数。[逐题断点](m4/deepseek-checkpoint) · [分数据集状态](m4/status.json)

## 其他实验结果

| 实验 | 结果与逐题记录 |
| --- | --- |
| OpenI 热图、框与概率配对 | [120 题及各批次结果](openi) · [首批 18 题与新增 19 题的原始轨迹](../openi-effusion-37-20261127) |
| 七工具 M5、工具扩展与官方接口对照 | [CheXBench 618 题](chexbench-seven-tool) · [额外两集及接口切换记录](seven-tool-extra230-provider-switch) · [Qwen M5 对照](qwen-m5-baseline) · [官方接口配对与工具审计](r55-official) |
| DeepSeek 热图＋框 | [M3](deepseek-m3) · [官方接口 M10](deepseek-m10-official) |
| Qwen3.7-Plus 八工具 M5 | [30 题预实验、848 题配对与完整扩展成绩](qwen37-m5) |
| Qwen3.7-Plus 七工具方法对照与记忆实验 | [ReAct、CRITIC、Reflexion、各记忆方法与 M11 判分复核](memory) |
| CXRAgent 和 Direct | [原始预测、分数与重评分](cxragent) |
| Qwen3.7-Plus 十一工具历史对照 | [六组共 5,088 条逐题记录](qwen37-r55-memory-six-arms) |

## 接口与判分说明

七工具实际调用为零的 DeepSeek M10 Ark 运行收录在[排除组](audit/deepseek-m10-ark)，正式比较使用[官方接口复验](deepseek-m10-official)。M5 的接口切换发生在断点后，原始切换批次与正式复验的适用范围见[逐题接口审计](r55-official)。最新 Word 表纳入短答等义改判。Qwen3.7-Plus 七工具 CXRAgent 为 639/848（75.35%），Direct 为 600/848（70.75%）。DeepSeek V4.1 Flash 七工具 CXRAgent 为 588/848（69.34%）。[原评分和逐题改判记录](cxragent)提供各评分口径的对照。
