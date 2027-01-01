![Awesome AI Identity Threat Protection Banner](assets/banner.svg)

<p align="left">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# Awesome AI Identity Threat Protection (ITDR & ISPM)

## Curated Ecosystem of AI-Powered Identity Security, SaaS Platforms & Open-Source Tools

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on AI-Powered Identity Threat Detection & Response (ITDR), Identity Security Posture Management (ISPM), Non-Human Identity (NHI) Defense & Graph Attack-Path Analysis*  

**Last updated: January 2027**

This repository tracks the top **SaaS platforms** and **open-source projects** for **AI Identity Threat Protection (ITDR & ISPM)**. These tools detect compromised human and non-human identities (NHIs / autonomous AI agents), block session-token hijacking, AiTM phishing, and MFA fatigue attacks, map privilege-escalation paths across Active Directory, Microsoft Entra ID, Okta, and cloud IAM, and automate identity containment and recovery.



**Examples** include Okta AI-Powered Threat Protection, CrowdStrike Falcon Identity Protection, Silverfort, Semperis, Saviynt, SailPoint, Microsoft Entra ID Protection, PingOne Protect, Obsidian Security, and Authomize (the category leaders). 



**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosting, graph-based identity attack-path analysis, Active Directory & Entra ID threat detection, OAuth/token anomaly monitoring, and open-source IAM/PAM — ideal for IAM engineers, SOC analysts, blue teams, and security architects defending modern identity perimeters.



Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.



## 📑 Table of Contents

- [SaaS/Hosted Platforms](#saashosted-platforms)

- [Open-Source GitHub Projects](#open-source-github-projects)

- [How to Contribute](#how-to-contribute)

- [Disclaimer](#disclaimer)



## 📊 Sector Overview & Market Dynamics

The global Identity Threat Detection and Response (ITDR) and AI-driven identity security market is estimated at **$14B–$18B in 2026–2027** (growing at ~20%+ CAGR), driven by AI-enabled phishing, token theft, and the explosion of non-human identities (NHIs) and autonomous AI agents. The market is **moderately fragmented**, with hyperscale platform incumbents (Microsoft, CrowdStrike, Okta) consolidating core enterprise spend while specialized pure-play vendors (Silverfort, Semperis, Obsidian Security) capture high-growth niches across hybrid Active Directory, SaaS OAuth governance, and NHI defense.

## ☁️ SaaS/Hosted Platforms

| Platform | Description | Pricing | Free Tier Limit | Company Size (Revenue / Valuation) |
| :--- | :--- | :--- | :--- | :--- |
| **[Microsoft Entra ID Protection](https://microsoft.com)** | Cloud-native AI/ML identity risk engine detecting leaked credentials, anomalous sign-ins, token theft, and AiTM phishing with automated Conditional Access remediation. | Starts at $9/user/mo (Microsoft Entra ID P2; P1 at $6/user/mo) | 30-day free trial of Entra ID P2 (up to 100 licenses); Entra ID Free forever for basic SSO | $245B+ annual revenue ($3T+ market cap) |
| **[CrowdStrike Falcon Identity Protection](https://crowdstrike.com)** | Real-time Identity Threat Detection and Response (ITDR) platform combining behavioral AI analytics, live Kerberos/NTLM attack blocking, and unified endpoint-to-identity correlation. | Starts at $59.99/device/yr (Falcon Go; Identity Protection from $8.99/user/mo) | 15-day free trial, full Falcon Prevent & Identity Threat Detection | $4.0B+ ARR ($85B+ market cap) |
| **[Okta AI-Powered Threat Protection](https://okta.com)** | AI-driven identity security suite featuring Identity Threat Protection with Okta AI, continuous session risk evaluation, Universal Logout revocation, and adaptive MFA against credential and token theft. | Starts at $6/user/mo (Workforce Identity; ITP add-on from $4/user/mo) | 30-day free trial, up to 100 users, full Workforce Identity features | $2.6B+ ARR ($15B+ market cap) |
| **[SailPoint (Identity Security Cloud)](https://sailpoint.com)** | Enterprise AI-driven identity security platform automating role discovery, access certifications, non-human identity governance, and anomalous entitlement remediation. | Starts at $10/user/mo (Identity Security Cloud Standard) | 14-day guided demo environment with pre-configured SaaS connectors | $6.9B valuation ($850M+ ARR) |
| **[PingOne Protect](https://pingidentity.com)** | AI-powered risk management and fraud detection service analyzing behavioral biometrics, device posture, and network signals in real time to block account takeover and bot attacks. | Starts at $3/user/mo (PingOne Risk / Protect add-on) | 30-day free trial, full PingOne Cloud & Protect risk policies | $2.8B valuation ($350M+ ARR) |
| **[Saviynt](https://saviynt.com)** | AI-powered converged Identity Governance and Administration (IGA) platform offering intelligent access analytics, privilege risk scoring, and automated lifecycle governance across human and AI identities. | Starts at $8/user/mo (Enterprise Identity Cloud Starter) | 30-day sandbox trial with sample connectors and guided IGA workflows | $1.0B+ valuation ($200M+ est. rev) |
| **[Silverfort](https://silverfort.com)** | Unified Identity Security Platform extending AI-driven risk analysis, MFA enforcement, and automated ITDR across on-premises Active Directory, cloud IdPs, service accounts, and legacy systems. | Starts at $7/user/mo (Core ITDR & MFA tier, annual billing) | 30-day guided free trial + free Identity Risk Assessment for 1 AD domain | $1.0B+ valuation ($100M+ ARR) |
| **[Authomize (Delinea)](https://delinea.com/)** | Identity Threat Detection and Response (ITDR) and CIEM platform mapping effective access privileges across cloud, SaaS, and IAM infrastructure to prevent privilege escalation and lateral movement. | Starts at $5/user/mo (ITDR & CIEM Starter) | 14-day free trial + Open-ITDR community framework | $350M+ Delinea est. rev ($75M acq.) |
| **[Semperis](https://semperis.com)** | Identity-first cyber resilience and ITDR platform providing continuous Active Directory and Entra ID posture auditing, real-time indicator-of-exposure/compromise detection, and automated forest recovery. | Starts at $5/user/mo (Directory Services Protector, min. 500 users) | Free Purple Knight AD/Entra ID security assessment tool (unlimited scans) | $100M+ est. rev ($200M+ funding) |
| **[Obsidian Security](https://obsidiansecurity.com)** | SaaS and AI agent identity security platform delivering continuous posture management, third-party OAuth app governance, and real-time account takeover detection across SaaS environments. | Starts at $6/user/mo (SaaS Security Posture & ITDR) | 14-day free SaaS & OAuth risk assessment for up to 3 core SaaS apps | $40M+ est. rev ($90M+ funding) |



## 🛠️ Open-Source GitHub Projects

- **[Keycloak](https://github.com/keycloak/keycloak)** [![GitHub_Stars](https://img.shields.io/github/stars/keycloak/keycloak?style=social&color=white)](https://github.com/keycloak/keycloak/stargazers)  
  CNCF open-source Identity and Access Management (IAM) platform featuring adaptive risk-based authentication flows, OAuth2/OIDC token hardening, and brute-force detection.

- **[Teleport](https://github.com/gravitational/teleport)** [![GitHub_Stars](https://img.shields.io/github/stars/gravitational/teleport?style=social&color=white)](https://github.com/gravitational/teleport/stargazers)  
  Open-source infrastructure identity and zero-trust access platform replacing static credentials with short-lived cryptographic certificates, session recording, and behavioral access policies.

- **[Authentik](https://github.com/goauthentik/authentik)** [![GitHub_Stars](https://img.shields.io/github/stars/goauthentik/authentik?style=social&color=white)](https://github.com/goauthentik/authentik/stargazers)  
  Self-hosted, open-source identity provider supporting dynamic policy evaluation, device trust checks, anomaly-aware authentication stages, and granular RBAC.

- **[Wazuh](https://github.com/wazuh/wazuh)** [![GitHub_Stars](https://img.shields.io/github/stars/wazuh/wazuh?style=social&color=white)](https://github.com/wazuh/wazuh/stargazers)  
  Open-source SIEM/XDR platform for correlating Windows Security, Linux PAM, and cloud IdP authentication anomalies in real time.

- **[Prowler](https://github.com/prowler-cloud/prowler)** [![GitHub_Stars](https://img.shields.io/github/stars/prowler-cloud/prowler?style=social&color=white)](https://github.com/prowler-cloud/prowler/stargazers)  
  Open-source multi-cloud security posture and CIEM scanner auditing IAM roles, over-permissive policies, MFA gaps, and credential hygiene across AWS, Azure, GCP, and M365.

- **[SigmaHQ Rules](https://github.com/SigmaHQ/sigma)** [![GitHub_Stars](https://img.shields.io/github/stars/SigmaHQ/sigma?style=social&color=white)](https://github.com/SigmaHQ/sigma/stargazers)  
  Vendor-agnostic detection rules covering Entra ID, Okta, AWS CloudTrail, and Active Directory identity attacks.

- **[OpenCTI](https://github.com/OpenCTI-Platform/opencti)** [![GitHub_Stars](https://img.shields.io/github/stars/OpenCTI-Platform/opencti?style=social&color=white)](https://github.com/OpenCTI-Platform/opencti/stargazers)  
  Open-source cyber threat intelligence platform built on STIX 2.1 that correlates compromised credentials, malicious IP/ASN infrastructure, and identity attack TTPs for SOC enrichment.

- **[Ory Kratos](https://github.com/ory/kratos)** [![GitHub_Stars](https://img.shields.io/github/stars/ory/kratos?style=social&color=white)](https://github.com/ory/kratos/stargazers)  
  Cloud-native open-source identity and user management system supporting WebAuthn/FIDO2 passwordless authentication, MFA, and zero-trust session management.

- **[Cartography (CNCF)](https://github.com/cartography-cncf/cartography)** [![GitHub_Stars](https://img.shields.io/github/stars/cartography-cncf/cartography?style=social&color=white)](https://github.com/cartography-cncf/cartography/stargazers)  
  Open-source Neo4j-powered infrastructure and identity graph tool that maps relationships between AWS IAM, Okta, Entra ID, Kubernetes, and workloads to expose blast-radius paths.

- **[BloodHound Community Edition](https://github.com/SpecterOps/BloodHound)** [![GitHub_Stars](https://img.shields.io/github/stars/SpecterOps/BloodHound?style=social&color=white)](https://github.com/SpecterOps/BloodHound/stargazers)  
  Industry-standard graph-based identity attack-path analysis platform maintained by SpecterOps that maps hidden privilege-escalation routes across Active Directory, Entra ID, and OpenGraph sources.

- **[OpenFGA](https://github.com/openfga/openfga)** [![GitHub_Stars](https://img.shields.io/github/stars/openfga/openfga?style=social&color=white)](https://github.com/openfga/openfga/stargazers)  
  CNCF fine-grained authorization engine inspired by Google Zanzibar for modeling and enforcing least-privilege relationships across human and non-human identities.

- **[Certipy](https://github.com/ly4k/Certipy)** [![GitHub_Stars](https://img.shields.io/github/stars/ly4k/Certipy?style=social&color=white)](https://github.com/ly4k/Certipy/stargazers)  
  Open-source offensive and defensive auditing suite for enumerating misconfigured ADCS certificate templates, Golden Certificates, and Kerberos PKINIT identity risks.

- **[SPIFFE / SPIRE](https://github.com/spiffe/spire)** [![GitHub_Stars](https://img.shields.io/github/stars/spiffe/spire?style=social&color=white)](https://github.com/spiffe/spire/stargazers)  
  CNCF cryptographic workload and non-human identity (NHI) attestation platform eliminating long-lived API secrets.

- **[PingCastle](https://github.com/vletoux/pingcastle)** [![GitHub_Stars](https://img.shields.io/github/stars/vletoux/pingcastle?style=social&color=white)](https://github.com/vletoux/pingcastle/stargazers)  
  Widely adopted Active Directory security posture and risk assessment engine that audits domain hygiene, trust relationships, and delegation misconfigurations with actionable health scores.

- **[MidPoint (Evolveum)](https://github.com/Evolveum/midpoint)** [![GitHub_Stars](https://img.shields.io/github/stars/Evolveum/midpoint?style=social&color=white)](https://github.com/Evolveum/midpoint/stargazers)  
  Open-source Identity Governance and Administration (IGA) platform for role mining, policy enforcement, and automated access recertification.

- **[Locksmith](https://github.com/JakeHildreth/Locksmith)** [![GitHub_Stars](https://img.shields.io/github/stars/JakeHildreth/Locksmith?style=social&color=white)](https://github.com/JakeHildreth/Locksmith/stargazers)  
  Open-source PowerShell auditing and remediation tool specialized in identifying and fixing Active Directory Certificate Services (ADCS) ESC1–ESC14 privilege-escalation vulnerabilities.

- **[nicolonsky/ITDR](https://github.com/nicolonsky/ITDR)** [![GitHub_Stars](https://img.shields.io/github/stars/nicolonsky/ITDR?style=social&color=white)](https://github.com/nicolonsky/ITDR/stargazers)  
  Curated open-source repository of Microsoft Entra ID and Azure AD detection rules, KQL hunting queries, AAGUID watchlists, and automated service-principal containment playbooks.

- **[Authomize Open-ITDR](https://github.com/authomize/Open-ITDR)** [![GitHub_Stars](https://img.shields.io/github/stars/authomize/Open-ITDR?style=social&color=white)](https://github.com/authomize/Open-ITDR/stargazers)  
  Open-source ITDR framework offering Node-RED automated response workflows, identity connectors, and security testing utilities for mitigating account takeover and enforcing least privilege.

- **[Jagadish Azure AI SOC (ITDR Pack)](https://github.com/jagadishmazure-jpg/Jagadish-azure-ai-soc)** [![GitHub_Stars](https://img.shields.io/github/stars/jagadishmazure-jpg/Jagadish-azure-ai-soc?style=social&color=white)](https://github.com/jagadishmazure-jpg/Jagadish-azure-ai-soc/stargazers)  
  Open-source AI-assisted identity threat detection pack targeting stolen session tokens, illicit OAuth consent grants, device-code phishing, legacy protocol bypasses, and malicious inbox rules.

**Frameworks for building custom systems**: Combine **BloodHound Community Edition** + **PingCastle** (identity posture & attack-path graphing) with **Wazuh** + **SigmaHQ Rules** (real-time AD/IdP telemetry detection), **Keycloak** or **Teleport** (zero-trust authentication), and **Open-ITDR** (automated token/account revocation) for end-to-end open-source identity threat protection.



## 🤝 How to Contribute



1. Fork the repo.

2. Add/edit entries in `README.md` (follow existing format).

3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.

4. Submit PR with a short explanation.



Star the repo if you find it useful!



## ⚠️ Disclaimer



- This is a **community-curated** list — not exhaustive and not an endorsement.

- Identity threat protection requires defense-in-depth: pair behavioral detection and graph auditing with phishing-resistant MFA (FIDO2/WebAuthn), short-lived tokens, and strict Tier-0/privileged access isolation.

## 📈 Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-AI-Identity-Threat-Protection&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-AI-Identity-Threat-Protection&type=date&legend=top-left)

## 💖 Support

Thank you for exploring **Awesome AI Identity Threat Protection**! If you found this curated list helpful, please consider giving it a **star**, **forking** it, and **sharing** it with your security and IAM community.

☕ [Buy me a coffee / Sponsor on GitHub](https://github.com/sponsors/ishandutta2007)

## ⭐ Star History

<a href="https://star-history.com/#ishandutta2007/Awesome-AI-Identity-Threat-Protection&Timeline" align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/ishandutta2007_Awesome-AI-Identity-Threat-Protection_growth.svg">
    <img alt="Star History Chart" src="assets/ishandutta2007_Awesome-AI-Identity-Threat-Protection_growth.svg">
  </picture>
</a>
