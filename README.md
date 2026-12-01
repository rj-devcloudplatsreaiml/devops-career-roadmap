# 🎮 DevOps Career Roadmap // Quest Log

![Status](https://img.shields.io/badge/Campaign-17%2F17%20Labs%20Cleared-00e676?style=for-the-badge)
![Platform](https://img.shields.io/badge/Rig-macOS%20zsh-7c4dff?style=for-the-badge)
![CI](https://img.shields.io/badge/CI-Path--Scoped%20GitHub%20Actions-00b0ff?style=for-the-badge)
![Branch](https://img.shields.io/badge/Main%20Quest-origin%2Fmain-ff9100?style=for-the-badge)

Hands-on DevOps, cloud, and AI/ML platform quests structured across three campaign acts, with path-scoped GitHub Actions CI for every lab. Built and tested locally on macOS (`zsh`) and pushed incrementally to `origin/main` as each level was cleared.

---

## 🗺️ Campaign Map & Quests

### 🟢 Act I: Junior DevOps — `LVL 01 → 05`

- 🟩 **`stage-01-junior-devops/lab-01-linux-monitor`** — Linux disk/memory health monitoring in Bash with automated tests
- 🟩 **`stage-01-junior-devops/lab-02-docker-service`** — Containerized Python Flask service with Docker Compose and smoke-test CI
- 🟩 **`stage-01-junior-devops/lab-03-terraform-aws`** — Terraform AWS S3 artifact bucket with encryption, versioning, and validation CI
- 🟩 **`stage-01-junior-devops/lab-04-kubernetes-manifests`** — Kubernetes Namespace, ConfigMap, Deployment, and Service validated with `kubeconform`
- 🟩 **`stage-01-junior-devops/lab-05-observability-stack`** — Hybrid Prometheus, Grafana, Node Exporter, and Datadog Agent observability stack with CI validation

### 🟡 Act II: Mid-Level DevOps — `LVL 06 → 09`

- 🟨 **`stage-02-mid-level-devops/lab-06-terraform-modules-finops`** — Reusable Terraform modules and FinOps cost awareness
- 🟨 **`stage-02-mid-level-devops/lab-07-ci-cd-pipeline-automation`** — Automated CI/CD workflows and release gates
- 🟨 **`stage-02-mid-level-devops/lab-08-ansible-config-management`** — Configuration management and repeatable host setup with Ansible
- 🟨 **`stage-02-mid-level-devops/lab-09-sre-incident-slo-runbooks`** — SLO tracking, incident response, and operational runbooks

### 🔴 Act III: Platform & AI/ML Endgame — `LVL 10 → 17`

- 🟥 **`stage-03-platform-aiml/lab-10-opentofu-platform-modules`** — OpenTofu platform modules for infrastructure provisioning
- 🟥 **`stage-03-platform-aiml/lab-11-mlops-mlflow-model-serving`** — Experiment tracking with MLflow and model serving
- 🟥 **`stage-03-platform-aiml/lab-12-mcp-ai-ops-agent`** — Tool-assisted AI Ops workflows using MCP
- 🟥 **`stage-03-platform-aiml/lab-13-llm-rag-guardrails-eval`** — RAG guardrails against prompt injection and answer grounding checks
- 🟥 **`stage-03-platform-aiml/lab-14-ai-platform-observability-cost`** — Token/request cost tracking (USD/INR) and p95 latency SLO checks
- 🟥 **`stage-03-platform-aiml/lab-15-ai-platform-release-rollback`** — Canary rollout checks and automated promote/rollback decisions
- 🟥 **`stage-03-platform-aiml/lab-16-ai-platform-drift-retraining`** — Feature distribution drift checks and retraining triggers
- 🟥 **`stage-03-platform-aiml/lab-17-ai-platform-governance-audit`** — Pre-deployment model metadata and approval checks

---

## 🕹️ Daily Controls & Commands Used Most Often

Short `zsh` and `git` loops used to run checks, inspect state, and push clean commits per quest:

```zsh
cd ~/devops-career-roadmap
ls -1 stage-03-platform-aiml

# Run local Python checks (Act III boss gates)
python3 stage-03-platform-aiml/lab-13-llm-rag-guardrails-eval/src/eval_guardrails.py
python3 stage-03-platform-aiml/lab-14-ai-platform-observability-cost/src/cost_latency_check.py
python3 stage-03-platform-aiml/lab-15-ai-platform-release-rollback/src/canary_gate.py
python3 stage-03-platform-aiml/lab-16-ai-platform-drift-retraining/src/drift_check.py
python3 stage-03-platform-aiml/lab-17-ai-platform-governance-audit/src/governance_check.py

# Stage, commit, and push
git status -s
git add stage-03-platform-aiml/lab-17-ai-platform-governance-audit
git commit -m "Add Lab 17: AI platform governance and model audit"
git push origin main
git log -n 5 --oneline
