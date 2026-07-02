<div align="center">

# 🛡️ AI Cybersecurity Portfolio

Generative AI, applied to the problems senior SOC engineers, cloud security architects, and threat-intel analysts actually lose sleep over.

Ten production-shaped projects that put a large language model at the core of the security workflow — not bolted on the side. Every project extends real tooling (Splunk ES, Microsoft Sentinel, Palo Alto XSOAR, Elastic SIEM, MITRE ATT&CK, STIX/TAXII, Zero Trust, IAM/PAM, DevSecOps pipelines) with Claude (Anthropic API) as the reasoning backbone.

</div>

## Table of Contents

- Overview
- - Tech Stack at a Glance
  - - Project Index
    - - Getting Started
      - - The Projects
        -   1. TriageCopilot — LLM alert triage for Elastic SIEM
            2.   2. PlaybookForge — AI-generated SOAR playbooks for XSOAR
                 3.   3. PromptArmor — adversarial prompt-injection test harness
                      4.   4. CVE-Digest — LLM vulnerability intelligence summarizer
                           5.   5. ZeroDrift — Zero Trust anomaly detection (PyTorch + LLM)
                                6.   6. AccessLens — AI copilot for IAM access reviews
                                     7.   7. AttackMapper — raw logs → MITRE ATT&CK techniques
                                          8.   8. IntelWeave — STIX/TAXII feed parser with LLM enrichment
                                               9.   9. RiskGate — DevSecOps AI security gate for CI/CD
                                                    10.   10. PhishLens — LLM phishing classifier + explainer
                                                          11. - Repository Layout
                                                              - - About These Projects
                                                               
                                                                - ## Overview
                                                               
                                                                - Most "AI + security" projects treat the model as a chatbot glued onto a dashboard. This portfolio does the opposite: each repo picks a workflow that a SOC, cloud security, or threat-intel team runs every day, identifies the step where human reasoning is the bottleneck, and hands that specific step to Claude while keeping deterministic tooling for everything the model shouldn't be trusted with (parsing, scoring, gating, storage).
                                                               
                                                                - The result is a set of tools that are opinionated about where generative AI belongs in a security stack:
                                                               
                                                                - | The model is good at… | So we use it for… |
                                                                - | --- | --- |
                                                                - | Reasoning over messy, unstructured evidence | Triage verdicts, log→technique mapping, phishing explanation |
                                                                - | Producing structured artifacts from intent | SOAR playbooks, Sigma rules, access-review recommendations |
                                                                - | Explaining risk to a human audience | SAST → business risk reports, anomaly explanations |
                                                                - | Acting as a judge/grader | Adversarial robustness scoring |
                                                               
                                                                - Deterministic code still owns detection math, CVSS/EPSS scoring, exit codes, and anything auditable.
                                                               
                                                                - ## Tech Stack at a Glance
                                                               
                                                                - | Layer | Tools |
                                                                - | --- | --- |
                                                                - | Security tooling | Splunk ES · Microsoft Sentinel · Palo Alto Cortex XSOAR · Elastic SIEM |
                                                                - | Frameworks | MITRE ATT&CK · STIX 2.1 / TAXII 2.1 · OWASP LLM Top 10 · Zero Trust (NIST 800-207) |
                                                                - | Identity | IAM / PAM · least-privilege & SoD analysis |
                                                                - | ML / Gen AI | Claude (Anthropic API) · PyTorch · scikit-learn · sentence-transformers |
                                                                - | Engineering | Python 3.11+ · Pydantic · FastAPI · Docker · GitHub Actions (DevSecOps) |
                                                               
                                                                - ## Project Index
                                                               
                                                                - | # | Project | Domain | Core AI Technique | Anchor Stack |
                                                                - | --- | --- | --- | --- | --- |
                                                                - | 1 | TriageCopilot | Detection / log triage | Structured triage via tool-use | Elastic SIEM, ATT&CK |
                                                                - | 2 | PlaybookForge | SOAR automation | Intent → validated YAML playbook | XSOAR, Sentinel |
                                                                - | 3 | PromptArmor | Gen AI red team | LLM-as-judge robustness eval | OWASP LLM Top 10 |
                                                                - | 4 | CVE-Digest | Vuln intelligence | Multi-source RAG summarization | NVD, EPSS, CISA KEV |
                                                                - | 5 | ZeroDrift | Zero Trust | Autoencoder anomaly + LLM explain | PyTorch, NIST 800-207 |
                                                                - | 6 | AccessLens | IAM / PAM | Entitlement reasoning + SoD | IAM, least privilege |
                                                                - | 7 | AttackMapper | Threat detection | Constrained technique classification | MITRE ATT&CK STIX |
                                                                - | 8 | IntelWeave | Threat intel | Indicator enrichment → Sigma | STIX/TAXII, Elastic |
                                                                - | 9 | RiskGate | DevSecOps | SAST findings → NL risk gate | Semgrep, GitHub Actions |
                                                                - | 10 | PhishLens | Email security | High-volume classification + XAI | Haiku, IOC extraction |
                                                               
                                                                - ## Getting Started
                                                               
                                                                - Every project follows the same conventions so the portfolio feels like one engineering org, not ten one-offs.
                                                               
                                                                - ```bash
                                                                  # Clone
                                                                  git clone https://github.com/ajkt96/forensicai.git
                                                                  cd forensicai

                                                                  # Each project is self-contained
                                                                  cd 01-triage-copilot

                                                                  # Standard setup
                                                                  python -m venv .venv && source .venv/bin/activate
                                                                  pip install -r requirements.txt

                                                                  # One key powers them all
                                                                  export ANTHROPIC_API_KEY="sk-ant-..."
                                                                  ```

                                                                  Model selection is deliberate. High-volume, latency-sensitive paths (phishing, log triage) default to a fast Claude model; deep-reasoning paths (red-team judging, incident playbooks) default to a stronger one. Every project reads `CLAUDE_MODEL` from the environment so you can tune cost vs. capability without touching code.

                                                                  ## Repository Layout

                                                                  ```
                                                                  forensicai/
                                                                  ├── README.md
                                                                  ├── PORTFOLIO.md               # you are here
                                                                  ├── 01-triage-copilot/         # LLM alert triage for Elastic SIEM
                                                                  ├── 02-playbook-forge/         # AI-generated SOAR playbooks for XSOAR
                                                                  ├── 03-prompt-armor/           # adversarial prompt-injection test harness
                                                                  ├── 04-cve-digest/             # LLM vulnerability intelligence summarizer
                                                                  ├── 05-zerodrift/              # Zero Trust anomaly detection (PyTorch + LLM)
                                                                  ├── 06-access-lens/            # AI copilot for IAM access reviews
                                                                  ├── 07-attack-mapper/          # raw logs -> MITRE ATT&CK techniques
                                                                  ├── 08-intelweave/             # STIX/TAXII feed parser with LLM enrichment
                                                                  ├── 09-riskgate/               # DevSecOps AI security gate for CI/CD
                                                                  └── 10-phishlens/              # LLM phishing classifier + explainer
                                                                  ```

                                                                  Each project directory is independently runnable, with its own README.md, requirements.txt, and .env.example. They share one design philosophy: the LLM reasons; deterministic code decides, scores, and gates.

                                                                  ## About These Projects

                                                                  This portfolio is intentionally opinionated. Generative AI in security is easy to demo and hard to do responsibly — so every project here draws a clear line between what the model is trusted with (reasoning over ambiguous evidence, drafting artifacts, explaining risk) and what stays deterministic and auditable (detection math, scoring, exit codes, and any action with blast radius). The red-team project (PromptArmor) exists precisely because the other nine embed an LLM, and any AI added to a security stack becomes part of its attack surface.

                                                                  Everything is built to be realistically shippable on the Anthropic API, extends tooling used in real SOC, cloud-security, and threat-intel work, and is structured the way a security engineering team would actually organize a repo.

                                                                  <div align="center">

                                                                  Built with Python + Claude · Blue-team first · Least privilege by default

                                                                  ⭐ Star the repo if any of these solved a problem you have.

                                                                  </div>
