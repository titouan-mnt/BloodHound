---
subtitle: Template report
author: Gabriel MADELAINE-TOUBLANC, Gaspard VARENNES
version: 0.1.2
---

## Executive Summary

High-level and concise overview covering business impact, key findings, and critical recommendations.

## Investigation & Technical Analysis

### Technical Incident Overview

Concise summary of the case.

### Scope & Methodology

Systems investigated, tools used, enumeration approach taken, and evidence sources examined.

### Attack Chain & Detailed Findings

Detailed step-by-step exploitation : attack vectors, technique names mapped to MITRE ATT&CK framework *(e.g. T1550.003 for Pass-the-Ticket)*, commands executed with outputs, evidence collected.

### Root Cause Analysis

Identification of the initial entry point and conditions that enabled the compromise *(e.g. Kerberoastable SPN, pre-authentication disabled, unconstrained delegation)*.

### Indicators of Compromise

Complete list of IoCs (IPs, domains, account, service, group, policy, trust relationship, etc.).

## Impact Analysis

Severity assessment using CVSS, and estimation of the blast radius *(e.g. lateral movement potential, data exposed, privilege escalation path, operational disruption)*, and potential business or legal consequences.

## Remediation & Recommendations

Prioritized improvements and measures aimed at strengthening detection and response capabilities *(e.g. log signatures, event IDs, SIEM rules, CIS Benchmarks, ANSSI AD guide)*.

## Appendices

Supporting evidence and technical artifacts, such as logs, IOC lists, hashes, tool outputs, AD Object, chain-of-custody documentation.

> [!IMPORTANT]
> You must illustrate your writings with screenshots, diagrams, timelines and more.
