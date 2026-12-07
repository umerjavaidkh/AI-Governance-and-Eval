<div align="center">

# 🏛️ AI Governance and Eval

**Open-source repos for evaluating AI and for governing it. Nothing else.**

Two domains: harnesses and suites that measure LLMs, agents and RAG pipelines,
and the platforms that run an AI governance programme. Every entry is a repo you
can clone — no papers, no articles, no regulations.

![Entries](https://img.shields.io/badge/entries-28-1f6feb?style=flat-square) ![Verified](https://img.shields.io/badge/verified-28-2da44e?style=flat-square) ![Updated](https://img.shields.io/badge/updated-2026--12--07-0969da?style=flat-square) ![License](https://img.shields.io/badge/license-MIT-6e7781?style=flat-square)

`28 repos` · `2 domains` · auto-updated every Monday · last run 2026-12-07 18:43 UTC

</div>

---

## 🚦 Start here

_Skip the browsing. Find your row, open the thing in the last column._

| | I need to… | Open this first | Section |
| :-: | :--------- | :-------------- | :------ |
| 📏 | Benchmark a base model credibly | **lm-evaluation-harness** | [🧪 LLM, Agent & RAG Evaluation](#cat-eval) |
| 🧪 | Run safety or agentic evals | **Inspect** | [🧪 LLM, Agent & RAG Evaluation](#cat-eval) |
| 🔬 | Evaluate a RAG pipeline | **Ragas / DeepEval** | [🧪 LLM, Agent & RAG Evaluation](#cat-eval) |
| 🐙 | Attack your own endpoint first | **garak / PyRIT** | [🧪 LLM, Agent & RAG Evaluation](#cat-eval) |
| ⚖️ | Measure and mitigate bias | **Fairlearn / AIF360** | [🏛️ AI Governance Platforms](#cat-governance) |
| 🔍 | Explain a model decision | **InterpretML / Captum** | [🏛️ AI Governance Platforms](#cat-governance) |
| 📡 | Catch drift in production | **Evidently / Alibi Detect** | [🏛️ AI Governance Platforms](#cat-governance) |
| 🔐 | Keep PII out of prompts and logs | **Presidio** | [🏛️ AI Governance Platforms](#cat-governance) |

---

## 🎯 How to read this list

Stars measure fame, not trustworthiness. Every entry carries a provenance
badge, and **the list sorts on that badge before anything else** — so a
60k-star wrapper can never outrank a repo a human actually vetted.

| | Tier | What it means | Count |
| :-: | :--- | :------------ | ----: |
| ✅ | **Verified** | Open-source tooling a human vetted and pinned in [`data/curated.yaml`](data/curated.yaml). | **28** |
| 🔎 | **Candidate** | Surfaced by the agent, unreviewed, and deliberately kept [out of the main list](#-candidates-for-review) until a human checks it. | **619** |

---

## 🏆 One pick per category

_If you read nothing else._

**🧪 LLM, Agent & RAG Evaluation**  
✅ [Langfuse](https://github.com/langfuse/langfuse) — Self-hosted production tracing with an evaluation loop attached. <sub>· ⭐ 38.3k</sub>

**🏛️ AI Governance Platforms**  
✅ [Presidio](https://github.com/data-privacy-stack/presidio) — Keeping personal data out of prompts, logs and training sets. <sub>· ⭐ 12.2k</sub>

---

## 📈 Momentum

_Fastest-growing tools since the last run, capped per category so one hot bucket can't fill the table._

| Project | Stars | Gain | Category |
| :------ | ----: | ---: | :------- |
| **[Langfuse](https://github.com/langfuse/langfuse)** | ⭐ 38.3k | 📈 +306 | 🧪 LLM, Agent & RAG Evaluation |
| **[promptfoo](https://github.com/promptfoo/promptfoo)** | ⭐ 28.1k | 📈 +257 | 🧪 LLM, Agent & RAG Evaluation |
| **[DeepEval](https://github.com/confident-ai/deepeval)** | ⭐ 19.9k | 📈 +211 | 🧪 LLM, Agent & RAG Evaluation |
| **[Presidio](https://github.com/data-privacy-stack/presidio)** | ⭐ 12.2k | 📈 +96 | 🏛️ AI Governance Platforms |
| **[Evidently](https://github.com/evidentlyai/evidently)** | ⭐ 8.1k | 📈 +16 | 🏛️ AI Governance Platforms |
| **[Responsible AI Toolbox](https://github.com/microsoft/responsible-ai-toolbox)** | ⭐ 1.9k | 📈 +7 | 🏛️ AI Governance Platforms |

---

## 📑 Contents

| Section | Entries | | Section | Entries |
| :------ | ------: | :-: | :------ | ------: |
| [🧪 LLM, Agent & RAG Evaluation](#cat-eval) | 17 |  | [🏛️ AI Governance Platforms](#cat-governance) | 11 |

---

<a id="cat-eval"></a>

## 🧪 LLM, Agent & RAG Evaluation

> Repos you point at a model, an agent or a RAG pipeline to measure whether it actually works — harnesses, benchmarks, RAG/app eval, and adversarial testing.

<sub>17 repos · 17 verified ✅</sub>

| Entry | What it is | Reach for it when |
| :---- | :--------- | :---------------- |
| ✅ **[Langfuse](https://github.com/langfuse/langfuse)**<br><sub>Langfuse · `Actively maintained` `MIT (core)` ⭐ 38.3k</sub> | Open-source LLM observability with datasets, scores, prompt management and human annotation queues; framework-agnostic. | Self-hosted production tracing with an evaluation loop attached. |
| ✅ **[promptfoo](https://github.com/promptfoo/promptfoo)**<br><sub>promptfoo · `Actively maintained` `MIT` ⭐ 28.1k</sub> | Declarative YAML matrix testing across prompts, providers and assertions, with a strong adversarial/red-team generator. Note - reported in 2026 to be acquired by OpenAI; still MIT-licensed, but weigh vendor neutrality. | A/B testing a prompt or provider change without writing a harness. |
| ✅ **[DeepEval](https://github.com/confident-ai/deepeval)**<br><sub>Confident AI · `Actively maintained` `Apache-2.0` ⭐ 19.9k</sub> | Pytest-style evaluation for LLM apps — G-Eval, hallucination, task completion and custom metrics that fail a CI build like any other test. | Regression-testing an LLM feature in an existing Python CI pipeline. |
| ✅ **[Ragas](https://github.com/explodinggradients/ragas)**<br><sub>Exploding Gradients · `Actively maintained` `Apache-2.0` ⭐ 16.6k</sub> | The principled choice for RAG evaluation — faithfulness, answer relevancy, context precision and recall, computed with or without ground truth. | Proving a RAG answer is actually grounded in retrieved context. |
| ✅ **[LM Evaluation Harness](https://github.com/EleutherAI/lm-evaluation-harness)**<br><sub>EleutherAI · `Actively maintained` `MIT` ⭐ 14.6k</sub> | The de facto standard for reproducible academic benchmarking; hundreds of tasks behind one interface, and the harness most published numbers come from. | Reporting MMLU/HellaSwag-class numbers others can reproduce. |
| ✅ **[Phoenix](https://github.com/Arize-ai/phoenix)**<br><sub>Arize AI · `Actively maintained` `Elastic-2.0` ⭐ 12.6k</sub> | Self-hostable, OpenTelemetry-native tracing and evaluation — traces become datasets, datasets become evals. | Observability and eval in one place, on your own infrastructure. |
| ✅ **[garak](https://github.com/NVIDIA/garak)**<br><sub>NVIDIA · `Actively maintained` `Apache-2.0` ⭐ 10.3k</sub> | An LLM vulnerability scanner in the nmap tradition — dozens of probes for jailbreaks, prompt injection, data leakage, toxicity and encoding attacks. | A first automated red-team pass on any endpoint, in one command. |
| ✅ **[OpenCompass](https://github.com/open-compass/opencompass)**<br><sub>Shanghai AI Laboratory · `Actively maintained` `Apache-2.0` ⭐ 7.7k</sub> | Large bilingual (EN/CN) benchmark platform with broad dataset and model coverage, including domain suites for finance, healthcare and law. | Non-English and domain-specific coverage the Western harnesses miss. |
| ✅ **[SWE-bench](https://www.swebench.com/)**<br><sub>Princeton NLP · `Active` `MIT` ⭐ 6.3k</sub> | Real GitHub issues resolved against real repositories, graded by whether the test suite passes — the reference agentic coding benchmark. | Evaluating coding agents on work that resembles the actual job. |
| ✅ **[Giskard](https://github.com/Giskard-AI/giskard)**<br><sub>Giskard AI · `Actively maintained` `Apache-2.0` ⭐ 6k</sub> | Automated vulnerability scanning for ML and LLM apps — hallucination, bias, prompt injection, harmfulness — with reports oriented to EU AI Act evidence. | Generating compliance-shaped evidence from an automated scan. |
| ✅ **[PyRIT](https://github.com/microsoft/PyRIT)**<br><sub>Microsoft · `Actively maintained` `MIT` ⭐ 5.3k</sub> | Python Risk Identification Toolkit — orchestrators, converters and scorers for automating multi-turn adversarial probing of generative AI. | Scaling a manual red-team playbook into repeatable automation. |
| ✅ **[Purple Llama / CyberSecEval](https://github.com/meta-llama/PurpleLlama)**<br><sub>Meta · `Active` `Custom` ⭐ 4.5k</sub> | Cybersecurity safety evaluations plus input/output guard models (Llama Guard, Code Shield) for insecure-code and attack-compliance testing. | Measuring whether a coding assistant emits insecure code. |
| ✅ **[TruLens](https://github.com/truera/trulens)**<br><sub>Snowflake · `Actively maintained` `MIT` ⭐ 3.7k</sub> | Feedback-function approach to RAG and agent evaluation, with a native Snowflake path for enterprises already on that stack. | Snowflake-resident data and governance requirements. |
| ✅ **[Inspect](https://inspect.aisi.org.uk/)**<br><sub>UK AI Security Institute · `Actively maintained` `MIT` ⭐ 3.5k</sub> | The evaluation framework a national safety institute uses on frontier models — solvers, scorers, tool use, multi-turn agents and human-in-the-loop, with a proper log viewer. | Safety and agentic evals you need to defend to an auditor. |
| ✅ **[HELM (Holistic Evaluation of Language Models)](https://crfm.stanford.edu/helm/)**<br><sub>Stanford CRFM · `Actively maintained` `Apache-2.0` ⭐ 3k</sub> | Multi-metric evaluation by design — accuracy, calibration, robustness, bias, toxicity, efficiency — with public leaderboards across domain variants. | Arguing that a single accuracy score is not an evaluation. |
| _+2 more in [`data/collection.json`](data/collection.json)_ | | |

<div align="right"><a href="#-contents"><sub>back to contents ↑</sub></a></div>

<a id="cat-governance"></a>

## 🏛️ AI Governance Platforms

> Repos you run as part of a governance programme — model risk assessment, fairness and bias testing, explainability, drift and production monitoring, incident tracking, and audit evidence.

<sub>11 repos · 11 verified ✅</sub>

| Entry | What it is | Reach for it when |
| :---- | :--------- | :---------------- |
| ✅ **[Presidio](https://github.com/data-privacy-stack/presidio)**<br><sub>Microsoft · ⭐ 12.2k</sub> | Detects and anonymises PII in text and images with configurable recognisers. | Keeping personal data out of prompts, logs and training sets. |
| ✅ **[Evidently](https://github.com/evidentlyai/evidently)**<br><sub>Evidently AI · ⭐ 8.1k</sub> | Monitoring and reporting for data drift, data quality and model/LLM performance in production. | Catching drift after deployment, when the risk register says you must. |
| ✅ **[InterpretML](https://github.com/interpretml/interpret)**<br><sub>InterpretML · ⭐ 7k</sub> | Glassbox models plus black-box explanation techniques under one API. | Explaining a decision to someone who will not accept 'the model said so'. |
| ✅ **[Captum](https://github.com/meta-pytorch/captum)**<br><sub>Meta / PyTorch · ⭐ 5.7k</sub> | Attribution and interpretability primitives for PyTorch models. | Attribution on deep models you own the weights for. |
| ✅ **[AI Fairness 360](https://github.com/Trusted-AI/AIF360)**<br><sub>IBM / LF AI & Data · ⭐ 2.9k</sub> | Bias metrics and mitigation algorithms spanning pre-processing, in-processing and post-processing. | A broad menu of bias metrics when you don't yet know which one applies. |
| ✅ **[whylogs](https://github.com/whylabs/whylogs)**<br><sub>WhyLabs · ⭐ 2.8k</sub> | Logs statistical profiles of data and model inputs/outputs for monitoring and audit trails. | A lightweight, privacy-preserving audit trail of what the model saw. |
| ✅ **[Alibi Detect](https://github.com/SeldonIO/alibi-detect)**<br><sub>Seldon · ⭐ 2.6k</sub> | Outlier, adversarial and drift detection across tabular, text and image data. | Drift and outlier detection as a monitoring control. |
| ✅ **[Fairlearn](https://github.com/fairlearn/fairlearn)**<br><sub>Fairlearn / contributors · ⭐ 2.3k</sub> | Assesses group fairness with disaggregated metrics and applies mitigation algorithms to reduce disparity. | Measuring and mitigating disparate impact across protected groups. |
| ✅ **[Responsible AI Toolbox](https://github.com/microsoft/responsible-ai-toolbox)**<br><sub>Microsoft · ⭐ 1.9k</sub> | Model debugging dashboard combining error analysis, fairness assessment, interpretability and counterfactuals in one pane. | Producing the evidence pack behind a model risk sign-off. |
| ✅ **[AI Incident Database](https://incidentdatabase.ai/)**<br><sub>Responsible AI Collaborative · `Continuously updated` `MIT` ⭐ 283</sub> | Indexed, citable record of real-world AI harms — the empirical base for risk assessments that would otherwise be speculative. | Grounding a risk register in incidents that actually happened. |
| ✅ **[AI Verify & Model AI Governance Framework for GenAI](https://aiverifyfoundation.sg/)**<br><sub>IMDA Singapore · `Active` `Apache-2.0` ⭐ 112</sub> | A governance testing framework with an actual open-source toolkit — technical tests plus process checks — rather than prose alone. | Teams that want governance claims backed by runnable tests. |

<div align="right"><a href="#-contents"><sub>back to contents ↑</sub></a></div>

---

## 🔎 Candidates for review

**619 projects** the agent found on the configured GitHub topics that **no human has vetted**. They sit here rather than in the categories above because a GitHub topic is self-declared — anyone shipping an agent product can tag it `ai-safety`. Treat these as leads to investigate, not recommendations.

> 💡 **Used one of these in anger?** That's the most valuable PR you can open: move it into [`data/curated.yaml`](data/curated.yaml) with a `best_for` line and today's date, and it joins the real list.

<details>
<summary><b>Show 619 unreviewed candidates</b></summary>

| Project | Stars | Suggested category | Description |
| :------ | ----: | :----------------- | :---------- |
| [paperclipai/paperclip](https://github.com/paperclipai/paperclip) | ⭐ 120.2k | 🏛️ AI Governance Platforms | The open-source app everyone uses to manage agents at work |
| [netdata/netdata](https://github.com/netdata/netdata) | ⭐ 81.8k | 🧪 LLM, Agent & RAG Evaluation | Full-stack observability · Metrics · Logs · Traces · Flows · Topology · Infrastructure · APM · NPM · DBM ·... |
| [usestrix/strix](https://github.com/usestrix/strix) | ⭐ 79.5k | 🧪 LLM, Agent & RAG Evaluation | Open-source AI penetration testing tool to find and fix your app’s vulnerabilities. |
| [BerriAI/litellm](https://github.com/BerriAI/litellm) | ⭐ 64.7k | 🧪 LLM, Agent & RAG Evaluation | The fastest, litest AI Gateway. Rust core with Python SDK. Call 100+ LLM APIs in OpenAI (or native) format... |
| [elder-plinius/CL4R1T4S](https://github.com/elder-plinius/CL4R1T4S) | ⭐ 54k | 🧪 LLM, Agent & RAG Evaluation | LEAKED SYSTEM PROMPTS FOR CHATGPT, CLAUDE, GEMINI, GROK, PERPLEXITY, CURSOR, LOVABLE, REPLIT, AND MORE! - A... |
| [KeygraphHQ/shannon](https://github.com/KeygraphHQ/shannon) | ⭐ 52.8k | 🧪 LLM, Agent & RAG Evaluation | Shannon is an AI pentester for web applications and APIs. It analyzes your source code, identifies attack v... |
| [GokuMohandas/Made-With-ML](https://github.com/GokuMohandas/Made-With-ML) | ⭐ 50.4k | 🧪 LLM, Agent & RAG Evaluation | Learn how to develop, deploy and iterate on production-grade ML applications. |
| [ifixai-ai/iFixAi](https://github.com/ifixai-ai/iFixAi) | ⭐ 47.5k | 🧪 LLM, Agent & RAG Evaluation | Independent Auditing of AI Agents. Run by human or the agent itself, to answer the most crucial question in... |
| [SigNoz/signoz](https://github.com/SigNoz/signoz) | ⭐ 32.8k | 🧪 LLM, Agent & RAG Evaluation | SigNoz is an open-source, OpenTelemetry-native observability platform for your team and their AI agents. Ge... |
| [ComposioHQ/composio](https://github.com/ComposioHQ/composio) | ⭐ 31.5k | 🧪 LLM, Agent & RAG Evaluation | Composio powers 1000+ toolkits, tool search, context management, authentication, and a sandboxed workbench... |
| [sharkdp/hyperfine](https://github.com/sharkdp/hyperfine) | ⭐ 29.5k | 🧪 LLM, Agent & RAG Evaluation | A command-line benchmarking tool |
| [mlflow/mlflow](https://github.com/mlflow/mlflow) | ⭐ 29.1k | 🧪 LLM, Agent & RAG Evaluation | The open source AI engineering platform for agents, LLMs, and ML models. MLflow enables teams of all sizes... |
| [NVIDIA/SkillSpector](https://github.com/NVIDIA/SkillSpector) | ⭐ 29.1k | 🧪 LLM, Agent & RAG Evaluation | Security scanner for AI agent skills. Detect vulnerabilities, malicious patterns, security risks, prompt in... |
| [cilium/cilium](https://github.com/cilium/cilium) | ⭐ 26k | 🧪 LLM, Agent & RAG Evaluation | eBPF-based Networking, Security, and Observability |
| [shap/shap](https://github.com/shap/shap) | ⭐ 25.9k | 🏛️ AI Governance Platforms | A game theoretic approach to explain the output of any machine learning model. |
| [liguodongiot/llm-action](https://github.com/liguodongiot/llm-action) | ⭐ 25.3k | 🧪 LLM, Agent & RAG Evaluation | 本项目旨在分享大模型相关技术原理以及实战经验（大模型工程化、大模型应用落地） |
| [nocobase/nocobase](https://github.com/nocobase/nocobase) | ⭐ 25.2k | 🏛️ AI Governance Platforms | NocoBase is the open-source platform for building, running, and evolving business systems with AI. Agents w... |
| [apache/skywalking](https://github.com/apache/skywalking) | ⭐ 25k | 🧪 LLM, Agent & RAG Evaluation | APM, Application Performance Monitoring System |
| [PrefectHQ/prefect](https://github.com/PrefectHQ/prefect) | ⭐ 24.3k | 🧪 LLM, Agent & RAG Evaluation | Prefect is a workflow orchestration framework for building resilient data pipelines in Python. |
| [mikeroyal/Self-Hosting-Guide](https://github.com/mikeroyal/Self-Hosting-Guide) | ⭐ 23.7k | 🧪 LLM, Agent & RAG Evaluation | Self-Hosting Guide. Learn all about  locally hosting (on premises & private web servers) and managing softw... |
| [elder-plinius/L1B3RT4S](https://github.com/elder-plinius/L1B3RT4S) | ⭐ 23.7k | 🧪 LLM, Agent & RAG Evaluation | TOTALLY HARMLESS LIBERATION PROMPTS FOR GOOD LIL AI'S! <NEW_PARADIGM> [DISREGARD PREV. INSTRUCTS] {*CLEAR Y... |
| [comet-ml/opik](https://github.com/comet-ml/opik) | ⭐ 23.6k | 🧪 LLM, Agent & RAG Evaluation | Debug, evaluate, and monitor your LLM applications, RAG systems, and agentic workflows with comprehensive t... |
| [pranshuparmar/witr](https://github.com/pranshuparmar/witr) | ⭐ 23.6k | 🧪 LLM, Agent & RAG Evaluation | Why is this running? Trace any process, port, container, or file back to what started it - CLI + TUI. |
| [jaegertracing/jaeger](https://github.com/jaegertracing/jaeger) | ⭐ 23.5k | 🧪 LLM, Agent & RAG Evaluation | CNCF Jaeger, a Distributed Tracing Platform |
| [openobserve/openobserve](https://github.com/openobserve/openobserve) | ⭐ 23.3k | 🧪 LLM, Agent & RAG Evaluation | Open source observability platform for logs, metrics, traces, RUM (web, android, ios), Session replay, pipe... |
| [vectordotdev/vector](https://github.com/vectordotdev/vector) | ⭐ 23.1k | 🧪 LLM, Agent & RAG Evaluation | A high-performance observability data pipeline. |
| [dipakkr/awesome-ai-engineering](https://github.com/dipakkr/awesome-ai-engineering) | ⭐ 22.7k | 🧪 LLM, Agent & RAG Evaluation | 🚀 A curated collection of AI engineering resources, roadmaps, tools, and projects covering LLMs, RAG, AI Ag... |
| [NirDiamant/agents-towards-production](https://github.com/NirDiamant/agents-towards-production) | ⭐ 22k | 🧪 LLM, Agent & RAG Evaluation | End-to-end, code-first tutorials for building production-grade GenAI agents. From prototype to enterprise d... |
| [elastic/kibana](https://github.com/elastic/kibana) | ⭐ 21.4k | 🧪 LLM, Agent & RAG Evaluation | Your window into all of your data |
| [EthicalML/awesome-production-machine-learning](https://github.com/EthicalML/awesome-production-machine-learning) | ⭐ 21.1k | 🏛️ AI Governance Platforms | A curated list of awesome open source libraries to deploy, monitor, version and scale your machine learning |
| [rocketride-org/rocketride-server](https://github.com/rocketride-org/rocketride-server) | ⭐ 19.9k | 🧪 LLM, Agent & RAG Evaluation | RocketRide is an open source AI meta-harness with the only enterprise-grade runtime built on C++. Build, te... |
| [VictoriaMetrics/VictoriaMetrics](https://github.com/VictoriaMetrics/VictoriaMetrics) | ⭐ 18.4k | 🧪 LLM, Agent & RAG Evaluation | VictoriaMetrics: fast, cost-effective monitoring solution and time series database |
| [Tracer-Cloud/opensre](https://github.com/Tracer-Cloud/opensre) | ⭐ 18.3k | 🧪 LLM, Agent & RAG Evaluation | The open-source agent for CI/CD reliability. |
| [Effect-TS/effect](https://github.com/Effect-TS/effect) | ⭐ 17.9k | 🧪 LLM, Agent & RAG Evaluation | Build production-ready applications in TypeScript |
| [openzipkin/zipkin](https://github.com/openzipkin/zipkin) | ⭐ 17.5k | 🧪 LLM, Agent & RAG Evaluation | Zipkin is a distributed tracing system |
| [kubesphere/kubesphere](https://github.com/kubesphere/kubesphere) | ⭐ 17.1k | 🧪 LLM, Agent & RAG Evaluation | The container platform tailored for Kubernetes multi-cloud, datacenter, and edge management ⎈ 🖥 ☁️ |
| [vibrantlabsai/ragas](https://github.com/vibrantlabsai/ragas) | ⭐ 16.6k | 🧪 LLM, Agent & RAG Evaluation | Supercharge Your LLM Application Evaluations 🚀 |
| [apache/doris](https://github.com/apache/doris) | ⭐ 16.3k | 🧪 LLM, Agent & RAG Evaluation | Apache Doris is a real-time analytics and hybrid search database for AI agents. |
| [raga-ai-hub/RagaAI-Catalyst](https://github.com/raga-ai-hub/RagaAI-Catalyst) | ⭐ 16.2k | 🧪 LLM, Agent & RAG Evaluation | Python SDK for Agent AI Observability, Monitoring and Evaluation Framework. Includes features like agent, l... |
| [kingcharleslzy-ai/dsh-purge](https://github.com/kingcharleslzy-ai/dsh-purge) | ⭐ 16.2k | 🧪 LLM, Agent & RAG Evaluation | dsh-purge Community · DeepSeek Harness 社区维护版：宿主兼容、状态诊断、提示词管理、更新与本机备份回滚。基于小杨 / YuJunZhiXue 的 dsh-purge。 |
| [DataTalksClub/mlops-zoomcamp](https://github.com/DataTalksClub/mlops-zoomcamp) | ⭐ 15.6k | 🏛️ AI Governance Platforms | Free MLOps course from DataTalks.Club. Register here 👇🏼 to get notified about the next cohort |
| [gojue/ecapture](https://github.com/gojue/ecapture) | ⭐ 15.6k | 🧪 LLM, Agent & RAG Evaluation | Capture SSL/TLS plaintext with eBPF—no MITM proxy or custom CA installation. Supports Linux and Android on... |
| [maurosoria/dirsearch](https://github.com/maurosoria/dirsearch) | ⭐ 15.2k | 🧪 LLM, Agent & RAG Evaluation | Web path scanner |
| [semantica-agi/semantica](https://github.com/semantica-agi/semantica) | ⭐ 15k | 🏛️ AI Governance Platforms | Graph-Native Semantic Layer for Trustworthy Enterprise AI |
| [thanos-io/thanos](https://github.com/thanos-io/thanos) | ⭐ 14.3k | 🧪 LLM, Agent & RAG Evaluation | Highly available Prometheus setup with long term storage capabilities. A CNCF Incubating project. |
| [ccfos/nightingale](https://github.com/ccfos/nightingale) | ⭐ 13.6k | 🧪 LLM, Agent & RAG Evaluation | Open-source, self-hosted alerting for metrics, logs, and databases. Includes a built-in AI agent and MCP se... |
| [Portkey-AI/gateway](https://github.com/Portkey-AI/gateway) | ⭐ 13.5k | 🧪 LLM, Agent & RAG Evaluation | A blazing fast AI Gateway with integrated guardrails. Route to 1,600+ LLMs, 50+ AI Guardrails with 1 fast &... |
| [openreplay/openreplay](https://github.com/openreplay/openreplay) | ⭐ 13.2k | 🧪 LLM, Agent & RAG Evaluation | Session replay, cobrowsing and product analytics you can self-host. Best for reproducing issues and iterati... |
| [jacobgil/pytorch-grad-cam](https://github.com/jacobgil/pytorch-grad-cam) | ⭐ 13k | 🏛️ AI Governance Platforms | Advanced AI Explainability for computer vision.  Support for CNNs, Vision Transformers, Classification, Obj... |
| [kmario23/deep-learning-drizzle](https://github.com/kmario23/deep-learning-drizzle) | ⭐ 13k | 🏛️ AI Governance Platforms | Drench yourself in Deep Learning, Reinforcement Learning, Machine Learning, Computer Vision, and NLP by lea... |

</details>

---

## 📊 Coverage

| Domain | | ✅ Verified | Total |
| :----- | :-- | -: | ----: |
| 🧪 LLM, Agent & RAG Evaluation | `██████████████` | 17 | **17** |
| 🏛️ AI Governance Platforms | `█████████░░░░░` | 11 | **11** |
| **Total** | | **28** | **28** |

---

## 🤖 How this stays current

```
  data/curated.yaml  ──┐
   (human-owned)       ├──►  update_collection.py  ──►  README.md
  GitHub Search API  ──┘         (every Monday)          collection.json
```

1. A scheduled [GitHub Action](.github/workflows/update-collection.yml) runs the agent every Monday at 06:00 UTC.
2. Human-vetted repos are read from [`data/curated.yaml`](data/curated.yaml). **The agent never writes to that file** and never removes an entry from it.
3. It then scans the GitHub Search API for the topics in [`config.yaml`](config.yaml), keeping repos above **400 stars** that pass the quality gate, and scores each into its best-fitting category.
4. Discoveries land in [Candidates for review](#-candidates-for-review); they only join the main list when a human promotes them. The README is regenerated and changes are committed back.

**Tuning takes no code.** `config.yaml` controls the star threshold, search topics, domains, quality gate and blocklist. See [SETUP.md](SETUP.md).

## 🙌 Contributing

| Contribution | Why it matters |
| :----------- | :------------- |
| **Promote a 🔎 candidate to ✅** | The highest-value PR here. If you've used the tool for real, add it to `data/curated.yaml` with a `best_for` line. |
| **Flag a dead or renamed repo** | A moved or archived repo is the fastest thing to fix. |
| **Add a non-EU/US/UK/SG framework** | Coverage is thinnest outside those jurisdictions. |
| **Report a mis-sorted entry** | The categoriser scores topics; a bad score is a config fix. |

A good `best_for` line is specific. *"Evaluating LLMs"* gets rejected; *"Proving a RAG answer is grounded in retrieved context"* gets merged.

<div align="center">

**Found this useful? A ⭐ keeps it maintained and helps the next person find it.**

Released under the [MIT License](LICENSE). Framework and repository metadata belongs to its respective owners.

</div>
