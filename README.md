<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0B1033,100:2338E8&height=220&section=header&text=Jinesh%20Patel&fontColor=FFFFFF&fontSize=64&fontAlignY=36&desc=Infrastructure%2C%20automated.&descSize=22&descAlignY=58" width="100%" alt="Jinesh Patel. Infrastructure, automated." />

<img src="https://readme-typing-svg.demolab.com/?font=Fira+Code&size=22&duration=3000&pause=1000&color=00D9FF&center=true&vCenter=true&width=600&lines=Infrastructure+as+Code;GitOps+on+Kubernetes;Shift-left+security;Small+blast+radius" alt="Infrastructure as Code, GitOps, shift-left security, small blast radius" />

[![Resume](https://img.shields.io/badge/Resume-2338E8?style=for-the-badge)](https://jineshptl.github.io/Resume/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge)](https://www.linkedin.com/in/jineshptl/)
[![Email](https://img.shields.io/badge/Email-0B1033?style=for-the-badge)](mailto:Pateljinesh180@gmail.com)

</div>

## About Me

Infrastructure engineer at **Dell Technologies** and MSCS student at **Georgia Tech**.
I automate infrastructure with Terraform, Ansible and Kubernetes, then break it on purpose to prove it recovers.

**Currently:** studying for the Certified Kubernetes Administrator (CKA) exam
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
<a href="https://kubernetes.io"><img src="https://skillicons.dev/icons?i=kubernetes" width="36" alt="Kubernetes" title="Kubernetes" /></a>
<a href="https://www.docker.com"><img src="https://skillicons.dev/icons?i=docker" width="36" alt="Docker" title="Docker" /></a>
<a href="https://www.kernel.org"><img src="https://skillicons.dev/icons?i=linux" width="36" alt="Linux" title="Linux" /></a>
<a href="https://ubuntu.com"><img src="https://skillicons.dev/icons?i=ubuntu" width="36" alt="Ubuntu" title="Ubuntu" /></a>
<a href="https://www.redhat.com"><img src="https://skillicons.dev/icons?i=redhat" width="36" alt="Red Hat" title="Red Hat" /></a>
<a href="https://github.com/features/actions"><img src="https://skillicons.dev/icons?i=githubactions" width="36" alt="GitHub Actions" title="GitHub Actions" /></a>
<a href="https://www.jenkins.io"><img src="https://skillicons.dev/icons?i=jenkins" width="36" alt="Jenkins" title="Jenkins" /></a>
<a href="https://prometheus.io"><img src="https://skillicons.dev/icons?i=prometheus" width="36" alt="Prometheus" title="Prometheus" /></a>
<a href="https://grafana.com"><img src="https://skillicons.dev/icons?i=grafana" width="36" alt="Grafana" title="Grafana" /></a>
<a href="https://www.python.org"><img src="https://skillicons.dev/icons?i=python" width="36" alt="Python" title="Python" /></a>
<a href="https://www.gnu.org/software/bash/"><img src="https://skillicons.dev/icons?i=bash" width="36" alt="Bash" title="Bash" /></a>
<a href="https://flask.palletsprojects.com"><img src="https://skillicons.dev/icons?i=flask" width="36" alt="Flask" title="Flask" /></a>
<a href="https://www.postgresql.org"><img src="https://skillicons.dev/icons?i=postgres" width="36" alt="PostgreSQL" title="PostgreSQL" /></a>

<br/><br/>

<a href="https://github.com/jineshptl?tab=repositories">
  <img src="https://raw.githubusercontent.com/jineshptl/jineshptl/output/stack.svg" width="100%" alt="Live tech stack for jineshptl: each tool and the latest projects that use it" />
</a>

</div>

## GitHub Activity

<div align="center">

<a href="https://github.com/jineshptl/jineshptl/actions/workflows/activity.yml">
  <img src="https://raw.githubusercontent.com/jineshptl/jineshptl/output/activity.svg" width="100%" alt="Live GitHub activity for jineshptl: contributions, streak and latest work" />
</a>

<br/><br/>

MSCS, Georgia Tech (expected May 2027) · BS Computer Science, Framingham State · ServiceNow CSA

**Work hard. Have fun. Make history.**

</div>
<!-- END OF FILE -->
