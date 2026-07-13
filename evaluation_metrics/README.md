# Evaluation Metrics

评测脚本默认将每次运行的指标报告保存到以下目录：

```text
evaluation_metrics/
├── rag/          # run_eval.py：基础 RAG 指标
├── ragas/        # run_ragas_eval.py：Ragas 语义指标
└── compliance/   # run_compliance_eval.py：合规审查指标
```

每个目录都会保留带时间戳的历史报告，并生成一个最新报告：

- `rag/latest.json`
- `ragas/ragas_latest.json`
- `compliance/compliance_latest.json`

如需临时修改保存位置，可以继续使用评测脚本的 `--report-dir` 参数。
