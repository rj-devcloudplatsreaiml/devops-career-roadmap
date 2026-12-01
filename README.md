# DevOps Career Roadmap

Structured hands-on DevOps, cloud, and AI/ML platform labs organized by stage, with path-scoped GitHub Actions CI for every lab. Built and tested locally on macOS (`zsh`) and pushed incrementally to `origin/main` as each lab was completed.

## What Is Inside

### Stage 01: Junior DevOps

- `stage-01-junior-devops/lab-01-linux-monitor` — Linux disk/memory health monitoring in Bash with automated tests
- `stage-01-junior-devops/lab-02-docker-service` — Containerized Python Flask service with Docker Compose and smoke-test CI
- `stage-01-junior-devops/lab-03-terraform-aws` — Terraform AWS S3 artifact bucket with encryption, versioning, and validation CI
- `stage-01-junior-devops/lab-04-kubernetes-manifests` — Kubernetes Namespace, ConfigMap, Deployment, and Service validated with `kubeconform`
- `stage-01-junior-devops/lab-05-observability-stack` — Hybrid Prometheus, Grafana, Node Exporter, and Datadog Agent observability stack with CI validation

### Stage 02: Mid-Level DevOps

- `stage-02-mid-level-devops/lab-06-terraform-modules-finops` — Reusable Terraform modules and FinOps cost awareness
- `stage-02-mid-level-devops/lab-07-ci-cd-pipeline-automation` — Automated CI/CD workflows and release gates
- `stage-02-mid-level-devops/lab-08-ansible-config-management` — Configuration management and repeatable host setup with Ansible
- `stage-02-mid-level-devops/lab-09-sre-incident-slo-runbooks` — SLO tracking, incident response, and operational runbooks

### Stage 03: Platform & AI/ML

- `stage-03-platform-aiml/lab-10-opentofu-platform-modules` — OpenTofu platform modules for infrastructure provisioning
- `stage-03-platform-aiml/lab-11-mlops-mlflow-model-serving` — Experiment tracking with MLflow and model serving
- `stage-03-platform-aiml/lab-12-mcp-ai-ops-agent` — Tool-assisted AI Ops workflows using MCP
- `stage-03-platform-aiml/lab-13-llm-rag-guardrails-eval` — RAG guardrails against prompt injection and answer grounding checks
- `stage-03-platform-aiml/lab-14-ai-platform-observability-cost` — Token/request cost tracking (USD/INR) and p95 latency SLO checks
- `stage-03-platform-aiml/lab-15-ai-platform-release-rollback` — Canary rollout checks and automated promote/rollback decisions
- `stage-03-platform-aiml/lab-16-ai-platform-drift-retraining` — Feature distribution drift checks and retraining triggers
- `stage-03-platform-aiml/lab-17-ai-platform-governance-audit` — Pre-deployment model metadata and approval checks

## Commands Used Most Often

Most work followed a short loop: inspect the repo, run local checks or scripts, verify `git status`, and commit per lab:

```zsh
cd ~/devops-career-roadmap
ls -1 stage-03-platform-aiml

# Run local Python checks (Stage 03 examples)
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
