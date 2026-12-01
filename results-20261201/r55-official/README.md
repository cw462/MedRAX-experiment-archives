# MedRAX R55, official-route results

The evaluation uses the frozen 848-question cohort. The five scoring slices are OpenI (380), Rad-ReStruct (115), CheXBench SLAKE (123), standalone SLAKE (114), and VQA-RAD (116). The laterality group contains 40 frozen questions. The same scoring protocol applies across runs, with CXRAgent also reported using deterministic terminal-answer rescoring.

| File | Contents |
| --- | --- |
| scores.json | Five scoring slices, overall totals, laterality, and original scores. |
| case_scores.csv | Per-question accuracy, scoring state, and recorded tool and model counts. |
| paired_summary.csv, paired_cases.csv | Seven-versus-eight comparison for rows with paired predictions. Corrections are eight-tool errors fixed by seven tools. Regressions are eight-tool correct answers lost by seven tools. |
| official_ark_summary.csv, official_ark_cases.csv | Paired comparison for the suffix of each run that was resumed from its official checkpoint. A boundary question can reuse completed requests from the prefix. |
| provider_usage.csv | Archived API result counts and token use by arm, dataset, platform, model ID, and role. |
| tool_results.csv | Unique on-disk tool results by backend and execution status. Per-question tool calls in case_scores.csv can include cache hits. |
| medical_agents.json | MedAgents consensus and MDAgents assigned complexity. Both use zero tools and zero RAG. |
| ark-tool-audit.json | Observed tool execution rates and confirmed tool result round trips during the mixed-provider trial. |

The official scope uses the original DeepSeek route and the Qwen API where applicable. The mixed trial includes Volcengine Ark and is a separate scope. Ordered memory makes the results dependent on the whole prefix. Earlier and later case mixes can differ.

The `public_price_estimate_cny` field uses receipts with recorded completion time and cache counts. Price estimates use the service's publicly listed online inference rates, with weekday peak windows in China Standard Time. The `cost_proxy_cny` field reports recorded local accounting where available. These fields can overlap and should be kept separate. The estimates and local proxies do not include instance rental, account discounts, or missing-usage receipts. Failed receipts without reported tokens are counted separately. DeepSeek M4 VQA-RAD includes the provider's original-query fallback for one truncated retrieval response.

- [DeepSeek official pricing](https://api-docs.deepseek.com/zh-cn/quick_start/pricing/)
- [Volcengine Ark official pricing](https://docs.volcengine.com/docs/ark/model-pricing?lang=zh)
