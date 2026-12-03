### Hi, I'm Wahiduzzaman 👋

AI engineer and EEG/BCI researcher in Dhaka. Lead AI Engineer at **Odin, Townhouse Partners** (US clients), and an MSc student in Computer Science (Intelligent Systems) at **AIUB** (BSc CGPA 3.97, Summa Cum Laude).

At work I build LLM systems that people rely on: document extraction that writes into live Excel models, tool-calling agents across 40+ services, and hybrid retrieval. In research I work on EEG decoding and on evaluation that holds up across sessions and subjects.

Open to **remote applied-AI / infrastructure roles** and **PhD positions** in machine learning and brain–computer interfaces.

**What I focus on**
- 📏 **Measuring quality:** labelled test sets, and gates that block changes that make results worse
- 🛡️ **Agents with guardrails:** what an agent may do is enforced in code, not asked for in a prompt
- 🧪 **Tests that can fail:** every safety and eval suite ships with a broken variant that proves it catches the bug
- 🔬 **Honest evaluation:** no leakage between train and test, and numbers reported including the runs that missed

**Open-source tools**
- [`mcpfuzz`](https://github.com/wshuv-o/mcpfuzz): security scanner for MCP servers: 18 checks for tool poisoning, prompt injection, secret leaks, path traversal, SSRF, command injection and crashes, before you install a server in Claude Code, Cursor or Codex. SARIF output, GitHub Action and Claude Code plugin
- [`leakproof`](https://github.com/wshuv-o/leakproof): is your ML result real? Detects evaluation leakage (subject/session overlap, overlapping windows, preprocessing before the split, duplicates) and measures how much it inflated the score. On real EEG, random K-fold inflated accuracy by 34.6 points

**Systems**
- [`governed-agents`](https://github.com/wshuv-o/governed-agents): platform for internal AI agents: durable Postgres run queue, **tool grants by risk tier enforced in code**, human approval with all-or-nothing rollback, a **React Native** approvals app with biometric, action-bound sign-off, an audit log, and a golden eval suite (prompt injection, invented progress, data leaks) that gates CI; Terraform for Google Cloud
- [`raft-replicated-job-queue`](https://github.com/wshuv-o/raft-replicated-job-queue): **Raft written from scratch in Go** behind a replicated job queue for agent runs; a deterministic simulator kills, partitions and duplicates messages across thousands of seeds and catches each of 8 injected bugs
- [`go-load-balancer-oncall`](https://github.com/wshuv-o/go-load-balancer-oncall): L4/L7 load balancer in Go with the on-call setup around it: Prometheus and Alertmanager burn-rate alerts tested with promtool, runbooks, postmortems, and scripted game days that measure time-to-page and time-to-fix
- [`llm-gateway`](https://github.com/wshuv-o/llm-gateway): OpenAI-compatible gateway in Go (standard library only): failover across OpenAI, Anthropic, **AWS Bedrock** and **Azure OpenAI** (SigV4 written from scratch and checked against AWS test vectors), circuit breakers, rate limits, token budgets and a request-collapsing cache
- [`secure-mcp-server-rust`](https://github.com/wshuv-o/secure-mcp-server-rust): MCP server safe to put on a network: **OAuth 2.1**, per-tool scopes and argument limits, secret and PII redaction, all checked by a **Rust** core (PyO3); a 37-case attack suite gates CI
- [`kafka-realtime-moderation`](https://github.com/wshuv-o/kafka-realtime-moderation): real-time moderation on **Kafka** in Go: no lost verdicts across crashes and rebalances, exactly-once mode, a dead-letter queue, and model timeouts that degrade to rules instead of dropping messages
- [`code-search`](https://github.com/wshuv-o/code-search) · [`doc-extraction-evals`](https://github.com/wshuv-o/doc-extraction-evals): retrieval and document extraction, each with a labelled eval that decides what ships

**Research**
- *IEEE Transactions on Artificial Intelligence* (2025): Lorentz-equivariant quantum graph neural network for high-energy physics
- *Physica Scripta* (2026, first author): symmetry-aware equivariant quantum clustering · code: [`quantum-clustering`](https://github.com/wshuv-o/quantum-clustering)
- *Journal of Neural Engineering* (provisionally accepted): adaptive tangent-space features for cross-session EEG decoding · code: [`calmnet`](https://github.com/wshuv-o/calmnet)
- Under review: inner-speech decoding from EEG ([arXiv:2611.02180](https://arxiv.org/abs/2611.02180), first author) · MM-Net, multimodal sleep staging after stroke ([arXiv:2610.36583](https://arxiv.org/abs/2610.36583), first author) · code: [`MM-Net`](https://github.com/wshuv-o/MM-Net)

**Stack:** Python · Go · TypeScript · Rust · FastAPI · PostgreSQL · Redis · Kafka · Kubernetes · Terraform · AWS / GCP / Azure · Prometheus · OpenTelemetry

📫 [LinkedIn](https://linkedin.com/in/wahid-shuvo) · [Portfolio](https://wshuv-o.github.io) · [ORCID](https://orcid.org/0009-0007-6227-7282)
