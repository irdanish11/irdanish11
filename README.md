# Hi, I'm Irfan Danish

*I keep GPUs busy, agents honest and cloud bills small.*

**ML & AI platform engineer.** I take ML and LLM systems from prototype to production and own them: serving, platforms, pipelines, cloud, cost and reliability. 7+ years across AWS and Azure, covering computer vision, NLP and agentic AI.

Islamabad, Pakistan · working remotely with teams in the UK, Australia, the UAE and the US since 2019

[Portfolio](https://irfandanish.com) · [LinkedIn](https://www.linkedin.com/in/irdanish) · [Email](mailto:irdanish11@gmail.com)

## What I do

Since late 2022 I've worked as an independent consultant for international clients, and the work has climbed one layer of the stack at a time: first the delivery underneath everything, then the platforms that train and serve models, and most recently the agents built on top.

**It started with delivery.** For a company building responsible AI, I built a change-aware build engine that spread because it made shipping easier: 14 repos across 6 product lines adopted it, 19 engineers onboarded their services with config alone, and a one-component change rebuilds 1 of 12 images instead of all of them. Underneath it went a versioned Terraform library (20 modules, 32 tags) with account vending for 10 projects and 21 environments. Then I took the keys away: 10 repos now deploy to 7 account-environments through GitHub OIDC with no stored AWS keys, people sign in through SSO, and the self-hosted CI runners work 50 hours a week instead of 168.

**On that ground I built the platform for the models.** A high-stakes model there had to be trained, promoted and watched, not just deployed. The SageMaker platform I led promotes 12 container images across 4 AWS accounts with one-step rollback, and monitors data quality, model quality, SHAP drift and bias on protected attributes, with explainability compute cut from a fixed 8 instances to 1 per 20k samples. For another client I brought the same discipline to GPU computer vision: 10+ models moved from Flask to async FastAPI across 8 repos, 7 endpoints orchestrated in one dependency graph that returns partial results instead of failing, and releases I owned across four product lines, shipped from Azure DevOps to AKS with Helm.

**Then the models started calling tools.** On that same client's platform I'm the lead architect and lead backend engineer of a multi-tenant product where businesses build their own chat and voice agents on LangGraph and MCP, and the model turned out to be the easy part. Making it fast meant removing 318 blocking calls (event-loop lag 1,975 ms → 2 ms and ~7× read throughput in load tests) and cutting MCP tool loading from 1.77 s to 3 ms a turn. Making it correct meant finding a multi-agent bug that under-billed turns by 41×, a race that dropped token counts, and three cross-tenant authorization bypasses. Making it safe to ship meant a load-test harness as the release gate, token and cost metering, and a move to our own LangGraph runtime in under two months.

Case studies: [agent platform](https://irfandanish.com/work/agent-platform-performance/) · [SageMaker MLOps](https://irfandanish.com/work/responsible-ai-mlops-sagemaker/) · [GPU CV serving](https://irfandanish.com/work/cv-damage-analysis-modernisation/) · [build engine and keyless OIDC](https://irfandanish.com/work/change-aware-cicd-keyless-oidc/)

## How I got here

I was the **sole ML engineer at Urbanise** (2019–2022), a facilities-management SaaS, where I took five NLP products to production on SageMaker with weekly automated retraining ([case study](https://irfandanish.com/work/multi-tenant-nlp-weekly-retraining/)). Before and alongside that I founded **QARD**, a small Upwork AI agency: 55 contracts and a team of up to seven. I studied electronics at COMSATS, built an Urdu assistant as my final-year project ([batooni-seq2seq](https://github.com/irdanish11/batooni-seq2seq)), and did an MS in Data Science at FAST-NUCES ([stsgg](https://github.com/irdanish11/stsgg)).

**How I work:** measure before changing anything, own systems end to end, make the safe path the easy one, and be candid about what went wrong.

## Repositories at a glance

| Repo | What it is |
|---|---|
| [djscc-for-wireless-image-transmission](https://github.com/irdanish11/djscc-for-wireless-image-transmission) | Reproduction of deep joint source-channel coding for wireless image transmission (TensorFlow/Keras) |
| [sagemaker-neo-serverless-inference](https://github.com/irdanish11/sagemaker-neo-serverless-inference) | PyTorch model compiled with SageMaker Neo, served behind API Gateway and a hardened Lambda, with teardown and cost notes |
| [lstm-sentence-autocomplete](https://github.com/irdanish11/lstm-sentence-autocomplete) | Word-level LSTM that suggests ranked sentence completions, exported as a frozen TensorFlow graph for production |
| [batooni-seq2seq](https://github.com/irdanish11/batooni-seq2seq) | Urdu-language assistant (2019): intent routing to live APIs, a seq2seq fallback with attention, a REST API on AWS |
| [AnomalyEventDetection](https://github.com/irdanish11/AnomalyEventDetection) | Unsupervised ConvLSTM autoencoder for anomalous events in crowd video, with a demo |
| [stsgg](https://github.com/irdanish11/stsgg) | MS thesis: video scene graphs with a skeleton (ST-GCN) stream in a spatio-temporal transformer; the thesis reports up to +6.2 Recall@20 over STTran on Action Genome |
| [graph-recommend](https://github.com/irdanish11/graph-recommend) | GraphSAGE link-prediction recommender with a 1–9 layer depth ablation (DGL, PyTorch) |
| [hadoop-spark-kafka-pipelines](https://github.com/irdanish11/hadoop-spark-kafka-pipelines) | Hadoop Streaming → MongoDB, scraping → 3NF PostgreSQL → PySpark, and Kafka Connect streaming → live dashboard |

## Tools I use in production

**Languages**
![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat&logo=typescript&logoColor=white)
![Bash](https://img.shields.io/badge/Bash-4EAA25?style=flat&logo=gnubash&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-336791?style=flat&logo=postgresql&logoColor=white)

**AI / ML**
![LangGraph](https://img.shields.io/badge/LangGraph-1C3C3C?style=flat&logo=langchain&logoColor=white)
![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=flat&logo=langchain&logoColor=white)
![MCP](https://img.shields.io/badge/Model_Context_Protocol-000000?style=flat)
![OpenAI](https://img.shields.io/badge/OpenAI-412991?style=flat&logo=openai&logoColor=white)
![Anthropic](https://img.shields.io/badge/Anthropic-191919?style=flat&logo=anthropic&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat&logo=pytorch&logoColor=white)
![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?style=flat&logo=tensorflow&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat&logo=scikitlearn&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=flat&logo=opencv&logoColor=white)

**Backend & data**
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat&logo=fastapi&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-000000?style=flat&logo=flask&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat&logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat&logo=redis&logoColor=white)
![Azure Cosmos DB](https://img.shields.io/badge/Azure_Cosmos_DB-0078D4?style=flat)

**Cloud & platform**
![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat&logo=amazonwebservices&logoColor=white)
![SageMaker](https://img.shields.io/badge/Amazon_SageMaker-232F3E?style=flat)
![Azure](https://img.shields.io/badge/Azure-0078D4?style=flat)
![Terraform](https://img.shields.io/badge/Terraform-7B42BC?style=flat&logo=terraform&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=flat&logo=kubernetes&logoColor=white)
![Helm](https://img.shields.io/badge/Helm-0F1689?style=flat&logo=helm&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat&logo=githubactions&logoColor=white)
![Azure DevOps](https://img.shields.io/badge/Azure_DevOps-0078D7?style=flat)

## Writing

Case studies and technical posts on [irfandanish.com](https://irfandanish.com/writing/), including [beam search inside a TensorFlow graph](https://irfandanish.com/writing/beam-search-inside-tensorflow-graph/) and a Terraform-on-AWS series. Older posts are on [Medium](https://irdanish.medium.com/).
