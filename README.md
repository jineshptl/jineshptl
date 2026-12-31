<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0B1033,100:2338E8&height=220&section=header&text=Jinesh%20Patel&fontColor=FFFFFF&fontSize=64&fontAlignY=36&desc=Infrastructure%2C%20automated.&descSize=22&descAlignY=58" width="100%" alt="Jinesh Patel. Infrastructure, automated." />

<img src="https://readme-typing-svg.demolab.com/?font=Fira+Code&size=22&duration=3000&pause=1000&color=00D9FF&center=true&vCenter=true&width=600&lines=Infrastructure+as+Code;GitOps+on+Kubernetes;Shift-left+security;Small+blast+radius" alt="Infrastructure as Code, GitOps, shift-left security, small blast radius" />

[![Resume](https://img.shields.io/badge/Resume-2338E8?style=for-the-badge)](https://jineshptl.github.io/Resume/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge)](https://www.linkedin.com/in/jineshptl/)
[![Email](https://img.shields.io/badge/Email-0B1033?style=for-the-badge)](mailto:Pateljinesh180@gmail.com)

</div>

## About Me

Engineer II at Dell Technologies. MSCS candidate at Georgia Tech.
I build **idempotent** infrastructure, keep the **blast radius** small, and inject failures to prove it recovers.

```python
class JineshPatel:
    role     = "Engineer II @ Dell Technologies"
    focus    = ["IaC", "GitOps", "Observability", "DevSecOps"]
    learning = "Certified Kubernetes Administrator (CKA)"

    def run(self):
        return "provision -> deploy -> observe -> break -> recover"
```

## How I Ship

```mermaid
flowchart LR
    PR["Pull request"] --> CI{"CI gate"}
    CI -- fail --> X["Merge blocked"]
    CI -- pass --> M["main"]
    M --> CD["ArgoCD sync"]
    CD --> K["Kubernetes on AWS"]
    TF["Terraform"] --> AN["Ansible"]
    AN --> K
    classDef blue fill:#2338E8,stroke:#8FA2FF,color:#FFFFFF
    classDef gold fill:#FFD23F,stroke:#DBA400,color:#0B1033
    classDef red fill:#C93A1E,stroke:#FF8A70,color:#FFFFFF
    class PR,M,CD,K,TF,AN blue
    class CI gold
    class X red
```

- **Shift-left:** scan for CVEs and secrets before merge.
- **GitOps:** Git is the source of truth, and ArgoCD reverts drift.
- **Failure injection:** break it, fix it, write the runbook.

## Featured Projects

| Project | In short |
|:--|:--|
| **[Security Platform](https://github.com/jineshptl/security-platform)** | Reusable CI gate: SBOM, CVE and secret scanning |
| **[AWS + Kubernetes Lab](https://github.com/jineshptl/aws-infrastructure-migration)** | kubeadm cluster as code: eBPF networking, BGP, GitOps |
| **[Linux Automation Lab](https://github.com/jineshptl/linux-infrastructure-automation-lab)** | On-prem config management, hardening and observability |
| **[Python Demo App](https://github.com/jineshptl/python-demo-app)** | Gated CI/CD pipeline with a non-root container |

## Tech Stack

<div align="center">

<a href="https://aws.amazon.com"><img src="https://skillicons.dev/icons?i=aws" width="36" alt="AWS" title="AWS" /></a>
<a href="https://developer.hashicorp.com/terraform"><img src="https://skillicons.dev/icons?i=terraform" width="36" alt="Terraform" title="Terraform" /></a>
<a href="https://www.redhat.com/en/ansible-collaborative"><img src="https://skillicons.dev/icons?i=ansible" width="36" alt="Ansible" title="Ansible" /></a>
<a href="https://kubernetes.io">
