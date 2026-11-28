# Firewall Security Auditor — Development Roadmap

**BT Security LLC | MSSP & Cybersecurity Software Development**

**Status:** Planning and research phase. All milestones below are planned, not completed.

## Phase 1 — Planning and Architecture
- [ ] Define audit requirements and supported firewall versions.
- [ ] Design Python analysis engine and Streamlit interface.
- [ ] Define secure configuration handling and audit criteria.

## Phase 2 — Core Prototype
- [ ] Implement offline FortiGate configuration import and parsing.
- [ ] Normalize firewall policies, objects and interfaces.
- [ ] Detect overly permissive, duplicate and redundant rules.
- [ ] Analyze NAT, VPN and VLAN configurations.

## Phase 3 — Firewall Integrations
- [ ] Evaluate read-only FortiGate API integration.
- [ ] Add Sophos Firewall configuration analysis and evaluate API support.
- [ ] Add OPNsense configuration analysis and evaluate API support.
- [ ] Document supported versions and limitations.

## Phase 4 — AI-Powered Risk Assessment
- [ ] Integrate OpenAI API for explaining validated audit findings.
- [ ] Remove credentials, secrets and sensitive network details before external AI requests.
- [ ] Generate risk assessments and hardening recommendations with supporting evidence.
- [ ] Require human review; do not automatically modify firewall configurations.

## Phase 5 — Dashboard and Reporting
- [ ] Develop Streamlit dashboard with findings and severity filters.
- [ ] Generate PDF audit reports using ReportLab.
- [ ] Include affected rules, evidence, limitations and recommended remediation.

## Phase 6 — Testing and Security
- [ ] Test parsers against synthetic and authorized configurations.
- [ ] Validate detection accuracy and document false positives.
- [ ] Implement secure credential handling, input validation and access controls.
- [ ] Review dependencies, API terms and data protection requirements.

## Phase 7 — Demonstration and Release
- [ ] Prepare a demonstration using synthetic firewall configurations.
- [ ] Publish screenshots, sample reports and release notes.
- [ ] Validate the initial prototype before announcing a release.
- [ ] Maintain proprietary source code in a separate private repository.

## Future Enhancements
- [ ] Additional firewall vendors and configuration formats.
- [ ] Scheduled audits and configuration change tracking.
- [ ] Multi-client reporting for managed security services.
- [ ] Integration with vulnerability management and security monitoring tools.

## Project Governance

Milestones are subject to technical validation and may change. No release dates are committed. Audits must be performed only on authorized systems. Public documentation and demonstrations do not include proprietary source code or customer configurations.

Copyright © 2026 BT Security LLC. All rights reserved.
