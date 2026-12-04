# Binance Hot-Wallet Security Analysis

**A Software Security Research Project | Wachemo University**

[![Research](https://img.shields.io/badge/Project-Academic%20Research-blue)]()
[![Domain](https://img.shields.io/badge/Domain-Software%20Security-purple)]()
[![Status](https://img.shields.io/badge/Status-PDF%20Rebuild%20Pending-orange)]()
[![Documentation](https://img.shields.io/badge/Documentation-Markdown-green)]()

## 1. Project Overview

This repository contains an individual academic research project examining the October 29, 2026 Binance hot-wallet security incident.

The research investigates how compromised engineer workstations, exposed credentials, internal development tools, and weaknesses in access control contributed to the compromise of Binance's hot-wallet signing infrastructure.

The primary focus is not blockchain programming. Instead, this project examines the software security principles, authentication and authorization mechanisms, trust boundaries, and secure system design practices relevant to protecting sensitive internal services.

The project aims to understand the attack, evaluate its technical causes, and propose security controls that can prevent or reduce the impact of similar incidents.

## 2. Research Objectives

The main objectives of this research are to:

- Reconstruct the attack sequence using available company reports and independent security analyses.
- Investigate the authentication, authorization, and credential-management weaknesses involved.
- Analyze the security consequences of compromising internal engineering infrastructure.
- Apply threat modeling and risk assessment techniques to a simplified transaction-signing architecture.
- Propose secure design principles and practical security controls.
- Develop abuse cases and a verification plan for evaluating authorization and access-control mechanisms.

## 3. Research Scope

This research focuses on four major areas:

| Area | Research Focus |
|---|---|
| Attack Reconstruction | Timeline, attack vectors, trust boundaries, and evidence analysis |
| Security Analysis | Technical vulnerabilities, root causes, and security consequences |
| Secure System Design | Data Flow Diagrams, STRIDE, risk assessment, and security controls |
| Verification | Abuse cases, security test cases, and critical evaluation |

The analysis follows the four assessed tasks specified in the university assignment.

## 4. Research Methodology

This project follows an evidence-based security analysis approach.

The methodology includes:

1. **Document Review:** Examine the university assignment requirements and relevant security publications.
2. **Evidence Collection:** Gather information from Binance, independent security researchers, and relevant cybersecurity authorities.
3. **Attack Reconstruction:** Organize the incident into stages and identify the assets and trust boundaries involved.
4. **Technical Analysis:** Evaluate security weaknesses and distinguish documented facts from analytical inferences.
5. **Threat Modeling:** Apply STRIDE to the simplified system architecture.
6. **Risk Assessment:** Identify, evaluate, and rank security risks.
7. **Control Design:** Recommend security controls based on established secure design principles.
8. **Verification Planning:** Develop abuse cases and test scenarios using a safe local mock environment.

## 5. Repository Structure

```text
binance-hot-wallet-security-analysis/
│
├── README.md
│
├── report/
│   ├── 01-introduction.md
│   ├── 02-task-1-evidence.md
│   ├── 03-task-2-analysis.md
│   ├── 04-task-3-design.md
│   ├── 05-task-4-verification.md
│   ├── 06-conclusion.md
│   └── references.md
│
├── diagrams/
│   ├── binance-attack-sequence.png
│   ├── system-data-flow-and-trust-boundaries.png
│   ├── security-risk-register.png
│   ├── security-controls-by-attack-stage.png
│   └── security-test-matrix.png
│
├── presentation/
│   └── presentation-outline.md
│
└── submission/
    └── final-report.pdf
```

## 6. Technologies and Tools

The following tools and documentation technologies are used to organize and develop the research:

- **Visual Studio Code:** Primary research and documentation environment.
- **Markdown:** Structured technical documentation.
- **Git:** Version control and change tracking.
- **GitHub:** Repository hosting and research organization.
- **PNG diagrams:** Technical visualizations for the attack timeline, data flow, risks, controls, and verification matrix.
- **Microsoft Word / PDF:** Final academic report preparation and submission.

## 7. Evidence and Referencing

The research uses the sources recommended in the university assignment, together with other relevant and credible publications where necessary.

Factual claims are supported by citations using the IEEE numeric referencing style.

Evidence is classified into four categories:

- **Confirmed:** Supported by on-chain records or a first-hand statement about the relevant party's own systems.
- **Reported:** A claim made by an individual source that has not been independently corroborated.
- **Inference:** An analytical conclusion derived from available evidence.
- **Assumption:** A condition introduced where information has not been publicly disclosed.

Undisclosed technical details are not presented as established facts.

## 8. Research Limitations and Safety

This project is an independent academic analysis and is not an official investigation conducted by Binance.

The analysis is limited to publicly available evidence and the simplified system architecture provided by the course assignment.

Any practical security demonstrations will use local mock services and synthetic data only.

No real funds, production credentials, incident-related infrastructure, or public blockchain networks will be used or accessed.

9. Academic Context

Attribute         Description

University--------Wachemo University

College-----------College of Engineering and Technology

Department--------Software Engineering

Program-----------B.Sc. Software Engineering

Academic Year-----Year III

Semester----------Semester I

Course------------SEng7431 – Fundamental of Software Security

Project Type------Individual Academic Research

10. Project Status

Current Status: Research and Markdown documentation complete; final PDF rebuild pending.

The repository contains the evidence-based report, threat model, risk assessment, security design, proposed verification plan, conclusion, references, and presentation outline. The verification chapter provides a local-test specification, but the test cases were not executed in Binance systems or against real credentials, wallets, or public blockchain networks.

The existing file at `submission/final-report.pdf` predates the latest Markdown corrections and should be regenerated from the final report before submission.

11. References

The primary references are listed in report/references.md.

These include the sources specified by the course instructor, including Binance's incident report, TRM Labs' on-chain analysis, StepSecurity's technical investigation, and relevant cybersecurity authority publications.

Academic Research Project | Software Engineering | Wachemo University
