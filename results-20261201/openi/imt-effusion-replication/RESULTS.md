# IMT-CXR 正位单侧胸腔积液独立复验

上一批 18 例中，定位框使 Qwen 净增 2 题、DeepSeek 净增 3 题。这批两组净增均为 0，未复现先前的增益。

19 位患者各取一张正位胸片，左侧积液 10 例，右侧 9 例。按报告中的当前积液侧别及对应的 MeSH 标注选例，排除既有 OpenI 题使用过的 350 个检查编号。排除仅给出侧位积液证据、诊断不确定或同时描述为血胸的病例。题目采用与前批相同的英文二选一问法，预先打乱题序和左右选项位置。两种条件各独立更新 M5 记忆，参考答案在本题预测保存后才释放。

| 主模型 | 侧别 | 题数 | 无框答对 | 有框答对 | 纠正 | 误改 | 净增 |
|---|---|---:|---:|---:|---:|---:|---:|
| Qwen3.6-Flash | 左 | 10 | 8 | 8 | 0 | 0 | 0 |
| Qwen3.6-Flash | 右 | 9 | 8 | 8 | 1 | 1 | 0 |
| Qwen3.6-Flash | 合计 | 19 | 16 | 16 | 1 | 1 | 0 |
| DeepSeek V4.1 Flash | 左 | 10 | 8 | 8 | 1 | 1 | 0 |
| DeepSeek V4.1 Flash | 右 | 9 | 7 | 7 | 2 | 2 | 0 |
| DeepSeek V4.1 Flash | 合计 | 19 | 15 | 15 | 3 | 3 | 0 |

IMT-CXR 对 18/19 张输出有效病灶框。所有病例都纳入配对判分。每个模型、每种条件各运行一次。参考侧别来自整次检查的报告。Qwen 两种条件在同一例各有一次辅助工具调用失败，该题的对错未变。DeepSeek 两种条件均未调用辅助工具。

[逐题答案与判分](paired_questions.csv) · [原报告与侧别依据](label_evidence.json) · [定位坐标](boxes/manifest.json) · [四组输入核对](exposure.json) · [影像和报告来源](https://huggingface.co/datasets/sasi2004/chest-xrays-indiana-university) · [原始建库方法](https://pmc.ncbi.nlm.nih.gov/articles/PMC5009925/)

