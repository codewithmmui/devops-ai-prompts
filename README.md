<div align="center">

# 🧠 DevOps AI Prompts

**Copy-paste prompts that turn ChatGPT, Claude, Gemini or Copilot into a senior DevOps engineer.**

Debug Kubernetes, review Terraform, write postmortems, harden Dockerfiles and fix CI pipelines, with prompts built for real ops work.

[![GitHub stars](https://img.shields.io/github/stars/codewithmmui/devops-ai-prompts?style=social)](https://github.com/codewithmmui/devops-ai-prompts)
[![PRs welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md)
[![License: CC0-1.0](https://img.shields.io/badge/License-CC0_1.0-lightgrey.svg)](LICENSE)

⭐ **Star it to keep it handy for your next on-call.**

</div>

---

## How to use

1. Find the task below.
2. Copy the prompt and fill in the `{{placeholders}}`.
3. Paste in real output: logs, `kubectl` output, `terraform plan` or YAML. **Remove secrets, tokens and customer data first.**

> ⚠️ AI can be confidently wrong. Review every command before you run it, and never paste production credentials into a chat.

## Contents

- [Kubernetes](#kubernetes)
- [Terraform and IaC](#terraform-and-iac)
- [Docker](#docker)
- [CI/CD](#cicd)
- [Incidents and SRE](#incidents-and-sre)
- [Security](#security)
- [Cloud cost](#cloud-cost)
- [Linux and networking](#linux-and-networking)
- [Docs and communication](#docs-and-communication)
- [Learning and interviews](#learning-and-interviews)

---

## Kubernetes

### Debug a pod that won't start
```text
You are a senior Kubernetes SRE. My pod is stuck in {{CrashLoopBackOff / Pending / ImagePullBackOff}}.

Here is the output of `kubectl describe pod`, `kubectl logs --previous` and recent events:
{{paste output}}

1. Tell me the most likely root cause and how confident you are.
2. List the exact commands to confirm it.
3. Give the fix as a YAML diff or command.
4. Tell me how to stop it from happening again.
Don't suggest deleting resources unless it's the only option, and say so if you need more information.
```

### Review a manifest before deploying
```text
Review this Kubernetes manifest as if you were approving a production pull request:
{{paste YAML}}

Check resource requests and limits, liveness/readiness/startup probes, securityContext (runAsNonRoot, readOnlyRootFilesystem, dropped capabilities), image tags (no :latest), replicas and PodDisruptionBudget, labels, and anything deprecated in Kubernetes {{version}}.
Return a table of issues (severity, line, problem, fix), then the corrected YAML.
```

### Explain why a Service isn't reachable
```text
Traffic to my Service `{{name}}` isn't reaching the pods. Here is the output:
- kubectl get svc,endpoints {{name}} -o yaml
- kubectl get pods --show-labels
- Ingress / NetworkPolicy YAML (if any)
{{paste}}

Walk through the path from client → Ingress → Service → Endpoints → Pod step by step, mark where it breaks, and give the fix.
```

## Terraform and IaC

### Review a terraform plan
```text
Act as a cautious cloud platform engineer. Review this `terraform plan` output before I apply it:
{{paste plan}}

1. Summarize what will be created, changed and DESTROYED, in plain English.
2. Flag anything that forces replacement, causes downtime or risks data loss.
3. Flag security issues: public access, open security groups, missing encryption, wildcard IAM.
4. Give a go / no-go recommendation with your reasons.
```

### Write a reusable module
```text
Write a production-ready Terraform module for {{e.g. an S3 bucket with versioning, encryption, lifecycle rules and blocked public access}}.

Requirements: Terraform >= {{1.x}}, provider {{aws ~> 5.0}}, variables with descriptions, types and validation, sensible secure defaults, outputs, and a README with an example. Use for_each over count where it makes sense. Don't hardcode regions, account IDs or secrets.
Files: main.tf, variables.tf, outputs.tf, versions.tf, README.md.
```

### Fix a Terraform error
```text
I got this Terraform error:
{{paste error}}

Relevant code:
{{paste .tf}}

Explain what the error means, the root cause in my code and the minimal fix. If it involves state (drift, a locked state, a resource that exists already), give the exact `terraform import` / `state` commands and warn me about the risks.
```

### Convert manual infra to code
```text
I created this by hand in {{AWS/Azure/GCP}}:
{{describe the resources or paste CLI output}}

Write Terraform that matches it exactly, plus the `import` blocks to bring the existing resources under management without recreating them.
```

## Docker

### Harden and shrink a Dockerfile
```text
Optimize this Dockerfile for production:
{{paste Dockerfile}}

Goals: a smaller image (multi-stage build, a slim or distroless base), better layer caching, a non-root user, pinned versions, no secrets in layers, a HEALTHCHECK and a .dockerignore.
Show the new Dockerfile, explain each change in one line, and estimate the size difference.
```

### Debug a container that exits immediately
```text
My container exits right after starting. Exit code: {{code}}.
Dockerfile: {{paste}}
docker logs: {{paste}}

Explain what the exit code means, find the cause and give the fix. Include the commands to debug it interactively.
```

## CI/CD

### Fix a failing pipeline
```text
My {{GitHub Actions / GitLab CI / Jenkins}} pipeline fails at step `{{step}}`.

Pipeline file:
{{paste YAML}}

Log from the failing step:
{{paste log}}

Find the root cause, give the corrected YAML and tell me whether it's a flaky failure or a real bug.
```

### Write a pipeline from scratch
```text
Write a GitHub Actions workflow for a {{language/framework}} app that:
- runs lint and tests on every pull request
- builds and pushes a Docker image to {{registry}} on merge to main, tagged with the git SHA
- deploys to {{target}} with a manual approval for production
- caches dependencies, uses OIDC instead of long-lived cloud keys, and sets minimal `permissions:`
Pin actions to versions and explain any secrets I need to create.
```

### Speed up a slow pipeline
```text
My pipeline takes {{N}} minutes. Here's the workflow and the timing of each step:
{{paste}}

Suggest the top 5 changes by time saved (caching, parallel jobs, matrix builds, path filters, smaller images) with the YAML for each.
```

## Incidents and SRE

### Triage an alert
```text
I'm on call and got this alert:
{{alert name, message, graph values}}

Recent changes: {{deploys, config changes}}

Give me: (1) a 2-minute triage checklist, (2) the most likely causes ranked by probability, (3) commands or queries (PromQL / kubectl / logs) to tell them apart, (4) safe mitigations to stop the impact first.
```

### Write a blameless postmortem
```text
Write a blameless postmortem from these notes:
{{timeline, impact, root cause, what fixed it}}

Sections: Summary, Impact (users, duration, SLO budget used), Timeline (UTC), Root cause, Contributing factors, What went well, What went wrong, Action items (owner, priority, due date).
Focus on systems and processes, not people.
```

### Define SLOs
```text
Help me define SLIs and SLOs for {{service}}, which does {{what it does}} and serves {{users / traffic}}.
Propose 2–3 SLIs with exact PromQL, SLO targets with reasons, the error budget per month, and multi-window burn-rate alert rules.
```

## Security

### Review IAM permissions
```text
Review this IAM policy for least privilege:
{{paste JSON}}

It's used by {{who/what}} to {{do what}}. Flag wildcards, privilege-escalation paths and unused permissions, then write a tighter policy that still does the job.
```

### Explain a vulnerability scan
```text
Here is my Trivy / Snyk / Grype output:
{{paste}}

Group the findings by what actually matters: reachable in production, fix available, severity. Give me a prioritized fix plan (base-image bump vs. package upgrade vs. accept the risk) for the top 10.
```

## Cloud cost

### Find savings
```text
Here is my {{AWS/Azure/GCP}} bill broken down by service and resource:
{{paste cost export or summary}}

Find the top 10 savings opportunities (idle resources, rightsizing, storage tiers, reserved/savings plans, data transfer) with the estimated monthly savings, the risk and how to do each.
```

## Linux and networking

### Debug a slow server
```text
My Linux server is slow. Output of top, free -m, df -h, iostat -x 1 3 and vmstat 1 5:
{{paste}}

Tell me whether the bottleneck is CPU, memory, disk or network, what process is causing it and what to do next.
```

### Explain a networking problem
```text
{{service A}} can't reach {{service B}} on port {{port}}. Here's what I tried:
{{curl / nc / dig / traceroute output}}

Work through DNS → routing → firewall/security groups → the listening process, and tell me where it fails.
```

## Docs and communication

### Write a runbook
```text
Write a runbook for "{{alert or task}}" for an engineer who's never seen this system.
Sections: When to use it, Impact, Prerequisites (access, tools), Diagnosis steps with exact commands and expected output, Mitigation, Escalation, Rollback.
```

### Explain infra to non-engineers
```text
Explain {{our Kubernetes migration / this outage / why we need this budget}} to {{a manager / the finance team}} in under 150 words, with no jargon, focusing on business impact and what we need from them.
```

## Learning and interviews

### Mock DevOps interview
```text
Interview me for a {{junior / mid / senior}} DevOps engineer role focused on {{AWS, Kubernetes, Terraform, CI/CD}}.
Ask one question at a time, wait for my answer, score it out of 10 with feedback and a model answer, then ask a harder follow-up. Mix in theory, troubleshooting scenarios and one system-design question.
```

### Learn a tool fast
```text
Teach me {{tool}} as a DevOps engineer who already knows {{related tools}}.
Give me a 7-day plan with one hands-on lab per day that I can run locally, and the 10 commands or concepts I'll use 80% of the time.
```

---

## Contributing

Got a prompt that saved you during an incident? Add it! See [CONTRIBUTING.md](CONTRIBUTING.md).

## More from me

- [k8s-troubleshooting-playbook](https://github.com/codewithmmui/k8s-troubleshooting-playbook) - Step-by-step fixes for common Kubernetes errors.
- [devops-scenario-interviews](https://github.com/codewithmmui/devops-scenario-interviews) - Real-world DevOps interview scenarios with model answers.
- [awesome-ai-devops](https://github.com/codewithmmui/awesome-ai-devops) - 43 open-source AI tools for DevOps, SRE and Kubernetes.
- [agents-md-for-infra](https://github.com/codewithmmui/agents-md-for-infra) - AGENTS.md / CLAUDE.md templates so AI coding agents work safely in infrastructure repos.

<div align="center">

Maintained by [@codewithmmui](https://github.com/codewithmmui) · **⭐ Star** · **🍴 Fork** · **Share with your team**

</div>
