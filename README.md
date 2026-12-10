# Hi, I'm Karim Alchatti 👋

**Cloud, DevOps & Platform Engineer** based in **Stockholm, Sweden** 🇸🇪  
Building reproducible cloud infrastructure, automated Linux baselines, pull-based GitOps pipelines, and observable Kubernetes platforms with strict FinOps discipline.

---

### 🏗️ Core Architecture & Platform Stack
* **Infrastructure as Code (IaC):** Terraform (Modular AWS VPC, EC2, Security Groups, remote state locking)
* **Configuration & Hardening:** Ansible (Zero-touch Ubuntu provisioning, SSH key-only hardening, UFW default-deny firewall, `k3s` & Helm installation)
* **Container Orchestration & GitOps:** Kubernetes (`k3s`), Helm v3 (OCI charts), ArgoCD (automated drift detection & `selfHeal`), GitHub Actions CI/CD
* **Observability & SRE:** Prometheus, Grafana, Alertmanager, `k9s`, chaos engineering & blameless Root-Cause Analysis (RCA)
* **FinOps Discipline:** Automated `terraform destroy` lifecycle workflows maintaining **$0.00 idle cloud spend**

---

### 🚀 Featured Engineering Repositories

| Project | Stack | What It Solves |
| :--- | :--- | :--- |
| **[terraform-aws-k3s-cloud-infra](https://github.com/karimalchatti/terraform-aws-k3s-cloud-infra)** | Terraform, AWS (`eu-north-1`), FinOps | Provisions isolated VPC networking, dynamic IP-restricted Security Groups, and Free-Tier `m7i-flex.large` (`8 GiB RAM`) compute for on-demand `k3s` clusters. |
| **[ansible-homelab-automation](https://github.com/karimalchatti/ansible-homelab-automation)** | Ansible, Ubuntu, UFW, SSH | Idempotent playbooks (`migrate_node.yml`) that harden fresh Linux servers and deploy `k3s`, Helm, and workloads with zero manual SSH setup. |
| **[k3s-helm-gitops-capstone](https://github.com/karimalchatti/k3s-helm-gitops-capstone)** | Kubernetes, Helm, ArgoCD, GitHub Actions | End-to-end GitOps application delivery featuring custom Helm charts, liveness/readiness probes, CI linting, and automated ArgoCD reconciliation. |
| **[k8s-observability-and-chaos-rcas](https://github.com/karimalchatti/k8s-observability-and-chaos-rcas)** | Prometheus, Grafana, `k9s`, SRE | Reproducible chaos experiments (`OOMKilled` Exit Code 137, zero-endpoint Service selector drift, failing `livenessProbe`) with forensic RCA post-mortems. |
| **[linux-server-hardening-and-dotfiles](https://github.com/karimalchatti/linux-server-hardening-and-dotfiles)** | Bash, Linux, Systemd, Networking | Diagnostic scripts and operational runbooks for automated health checks, port/firewall auditing, and incident triage. |

---

### 📫 Connect
* **Location:** Stockholm, Sweden (Open to Cloud / DevOps / Platform / SRE roles)
* **GitHub:** [@karimalchatti](https://github.com/karimalchatti)
