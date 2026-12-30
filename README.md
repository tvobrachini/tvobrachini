# Tiago Brachini

[![Portfolio](https://img.shields.io/badge/Portfolio-tvobrachini.github.io-4a6053?style=for-the-badge)](https://tvobrachini.github.io)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-tvobrachini-blue?style=for-the-badge)](https://www.linkedin.com/in/tvobrachini)

## Global IT Audit Specialist · Agentic Auditor

IT internal auditor since 2015, across a Big 4 firm (PwC) and three publicly listed fintechs (Nubank, Mercado Livre, Stone). I audit IT general and application controls (ITGC/ITAC), SOX/ICFR, technology risk and cybersecurity controls on AWS and GCP — including Pix and Open Finance controls in Brazil. In my own time I build open-source audit tools that apply data and AI to audit work, built for human review of the AI output.

Based in Bragança Paulista, São Paulo, Brazil (UTC-3). Native Portuguese, fluent English. Selective about next steps, with working-hours overlap across the Americas and Europe.

> The projects below are personal open-source projects, built on my own time. They are not affiliated with, sponsored by or endorsed by any current or past employer.

---

## Open-source projects

- **[GRC Audit Swarm](https://github.com/tvobrachini/grc-audit-swarm)** — Human-gated IT audit workflow research prototype. LLM agents draft the RACM from the audit scope, then the working papers and report from read-only AWS evidence, with OSCAL 1.2.1 export. Drafts go through 13 deterministic audit-methodology checks and a QA review (optionally on a separate model family), and a named human approves each phase. Reviewer decisions are recorded beside the AI draft in a hash-chained trail. The workflow sends evidence from a real AWS account to a model only if a setting allows it, and a sole practitioner can opt in to a disclosed self-review mode. Runs in `DEMO_MODE` with no API keys. No real-model evaluation results are published yet.
- **[SCF Auto-Crosswalker](https://github.com/tvobrachini/scf-auto-crosswalker)** — Suggests Secure Controls Framework (SCF) control IDs for IT policies, AWS Security Hub findings and audit scopes, for human review, plus deterministic gap analysis against frameworks such as SOC 2. Policy and finding mappings carry a NIST IR 8477 relationship, and code checks any quotes against the source text. Retrieval shortlist contains a published-mapping control in 62% of 221 cases (keyword search: 46%; chance: 23%) — a retrieval ceiling, not an accuracy claim. CSV and OSCAL export.

---

## Expertise

- **Audit & GRC:** IT audit, internal audit, ITGC, ITAC, SOX/ICFR, technology risk, cybersecurity audit, TPRM, SOC 1, SOC 2, ISO 27001, PCI DSS, NIST CSF, Secure Controls Framework (SCF), OSCAL, Pix, Open Finance
- **Cloud & security:** AWS, GCP, IAM audit, SDLC governance, DevSecOps controls, vulnerability management audit
- **Automation & data:** Python, SQL, Scala, Databricks, BigQuery, audit automation, LLM agents with human-in-the-loop review, Docker, GitHub Actions

Frameworks above are audit scope and testing references, not personal certifications.

---

## More

**[Portfolio and CV](https://tvobrachini.github.io)** · **[LinkedIn](https://www.linkedin.com/in/tvobrachini)**
