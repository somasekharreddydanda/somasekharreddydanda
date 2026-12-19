# Somasekhar Reddy Danda

**AI/ML Engineer at Tech Mahindra** · Chennai, India · [LinkedIn](https://www.linkedin.com/in/somasekhardanda) · [GitHub](https://github.com/somasekharreddydanda)

I build Python applications that help financial services teams investigate support tickets. At Tech Mahindra, I work on hybrid retrieval and LLM evaluation. I also contribute to agent workflows that require human approval before sensitive actions.

I’m especially interested in how teams answer two questions before shipping an AI change. Did the system retrieve the right evidence? Did the agent take only the actions it was allowed to take?

## Independent projects

Start with **[AegisOps](https://github.com/somasekharreddydanda/aegis-ops-agent)** for a ticket investigation workflow or **[EvalGate](https://github.com/somasekharreddydanda/evalgate-llm)** for a small command-line tool that tests model changes.

| Project | Engineering question | Implementation |
| --- | --- | --- |
| [AegisOps](https://github.com/somasekharreddydanda/aegis-ops-agent) | How can an agent investigate a payment issue while respecting access permissions? | Hybrid search, LangGraph, MCP, human approval · [Code](https://github.com/somasekharreddydanda/aegis-ops-agent/blob/main/eval/run_eval.py) |
| [EvalGate](https://github.com/somasekharreddydanda/evalgate-llm) | How can a team catch a retrieval or tool-use regression before merging a change? | Python CLI, paired bootstrap comparisons, CI · [Code](https://github.com/somasekharreddydanda/evalgate-llm/blob/main/src/evalgate/cli.py) |
| [Nova Sync](https://github.com/somasekharreddydanda/nova-sync) | What happens when one application fails halfway through a multi-system update? | Schema matching, approval checkpoints, rollback · [Code](https://github.com/somasekharreddydanda/nova-sync/blob/main/evaluation/run_eval.py) |
| [NetPulse](https://github.com/somasekharreddydanda/netpulse-incident-ai) | Which detector catches network faults quickly without too many false alarms? | Streaming telemetry, Isolation Forest, PyTorch · [Code](https://github.com/somasekharreddydanda/netpulse-incident-ai/blob/main/benchmarks/anomaly_detector_benchmark.py) |
| [TelcoGuard](https://github.com/somasekharreddydanda/telco-capacity-risk-mlops) | How can we forecast capacity and flag failure risk without using future data? | Time-based validation, XGBoost, LSTM, drift monitoring · [Code](https://github.com/somasekharreddydanda/telco-capacity-risk-mlops/blob/main/pipelines/train_and_register.py) |

Each repository documents its own test data and evaluation methods. Results refer to those project experiments. Nova Sync is an independent portfolio project, separate from my employer’s internal platform.

## Tools I use

- **Applications** · Python, SQL, FastAPI, PostgreSQL, pytest, Docker, GitHub Actions
- **Retrieval and agents** · pgvector, OpenSearch, BM25, reranking, LangGraph, MCP, Amazon Bedrock
- **Machine learning and infrastructure** · PyTorch, XGBoost, MLflow, BigQuery, AWS ECS Fargate, Terraform

## Credentials and training

- [AWS Certified AI Practitioner](https://www.credly.com/badges/37744f40-5510-427d-99f0-d4031bb554d0) · Valid through August 2028
- [Microsoft Certified Azure AI Engineer Associate](https://learn.microsoft.com/en-us/users/somasekharreddydanda-9896/credentials/ae5b055887d72872) · Earned August 2025, expired August 2026
- Microsoft training in GitHub Copilot (GH-300) and GitHub Advanced Security (GH-500)
