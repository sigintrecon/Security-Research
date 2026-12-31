# Security Research — Technical References

<p align="center">
  <img src="https://img.shields.io/badge/Documentation-Technical%20Reference-374151?style=flat-square" alt="Technical Reference">
  <img src="https://img.shields.io/badge/Scope-Security%20Testing-2563eb?style=flat-square" alt="Security Testing">
</p>

This directory contains reference material for vulnerability assessment, penetration testing, vulnerability research, and security reporting.

---

## 1. Vulnerability Assessment and Penetration Testing

Vulnerability Assessment (VA) and Penetration Testing (PT) are related security testing activities, but they have different objectives.

| Vulnerability Assessment | Penetration Testing |
|---|---|
| Identifies potential security weaknesses. | Tests whether security weaknesses can be exploited. |
| Focuses on coverage and vulnerability identification. | Focuses on exploitability and impact. |
| Findings are validated and prioritized. | Findings are verified through controlled testing. |
| Usually produces a vulnerability assessment report. | Produces a penetration testing report. |

**Vulnerability Assessment process:**

```text
Asset Discovery
      |
      v
Vulnerability Scanning
      |
      v
Finding Validation
      |
      v
Risk Prioritization
      |
      v
Assessment Report
```

**Penetration Testing process:**

1. Define scope and rules of engagement.
2. Perform reconnaissance and enumeration.
3. Identify potential vulnerabilities.
4. Verify exploitability.
5. Perform authorized exploitation.
6. Assess the impact.
7. Document findings and remediation.

A vulnerability assessment does not necessarily require exploitation. Penetration testing uses controlled exploitation where permitted by the agreed scope.

---

## 2. CVE, NVD and Exploit Research

A software version or service banner can provide a starting point for vulnerability research. It does not, by itself, confirm that a system is vulnerable.

### Research process

```text
Service and Version Identification
              |
              v
       Vulnerability Research
              |
              v
       Review Relevant CVEs
              |
              v
    Check Affected Versions
              |
              v
     Review Vendor Advisories
              |
              v
       Assess Applicability
              |
              v
      Validate in Authorized
             Environment
              |
              v
        Document Findings
```

### Important terminology

| Term | Description |
|---|---|
| CVE | A standardized identifier assigned to a publicly disclosed vulnerability. |
| NVD | NIST's vulnerability database, providing CVE enrichment and security analysis. |
| CVSS | A framework for communicating the technical severity of vulnerabilities. |
| CWE | A classification system for common software and hardware weakness types. |
| Exploit | Code or a technique that takes advantage of a vulnerability. |
| PoC | Proof of Concept demonstrating a vulnerability or its behavior. |

### Research considerations

- Confirm that the affected product and version match the target.
- Check vendor advisories for patch and configuration requirements.
- Review whether the vulnerability requires specific conditions to be exploitable.
- Treat public exploit availability as supporting research, not proof of vulnerability.
- Verify findings before reporting them as confirmed.

**References:**

- [CVE — MITRE](https://www.cve.org/)
- [NVD — NIST](https://nvd.nist.gov/)
- [Exploit Database](https://www.exploit-db.com/)
- [Searchsploit](https://www.exploit-db.com/searchsploit)

---

## 3. Manual Vulnerability Mapping

Manual vulnerability mapping involves comparing discovered services, software versions, and configurations against known security weaknesses.

| Stage | Activity | Information Collected |
|---|---|---|
| 1. Discovery | Identify accessible ports. | Port and protocol |
| 2. Enumeration | Identify running services. | Service name and version |
| 3. Identification | Examine software and configuration. | Product, version, configuration |
| 4. Research | Search relevant security advisories. | CVE, CWE, vendor references |
| 5. Assessment | Determine whether the issue applies. | Affected conditions and exposure |
| 6. Verification | Validate the suspected weakness. | Technical evidence |
| 7. Reporting | Record the finding. | Impact and remediation |

### Example

Suppose service enumeration identifies an Apache HTTP Server instance.

The next steps should include:

1. Identify the reported Apache version.
2. Determine the actual installed package version where possible.
3. Check the relevant Apache security advisories.
4. Compare affected version ranges and required conditions.
5. Examine whether patches or distribution-specific backports are present.
6. Verify the finding using an authorized testing method.

**Important:** Banner information can be modified, incomplete, or misleading. A version match alone is insufficient to establish a confirmed vulnerability.

---

## 4. CVSS Base Metrics

CVSS provides a standardized way to communicate vulnerability severity. The following reference describes the **CVSS v3.1 Base Metrics**.

### Metric groups

| Group | Metric | Abbreviation |
|---|---|---|
| Exploitability | Attack Vector | AV |
| Exploitability | Attack Complexity | AC |
| Exploitability | Privileges Required | PR |
| Exploitability | User Interaction | UI |
| Scope | Scope | S |
| Impact | Confidentiality | C |
| Impact | Integrity | I |
| Impact | Availability | A |

### Metric values

| Metric | Possible Values |
|---|---|
| Attack Vector | Network, Adjacent, Local, Physical |
| Attack Complexity | Low, High |
| Privileges Required | None, Low, High |
| User Interaction | None, Required |
| Scope | Unchanged, Changed |
| Confidentiality | None, Low, High |
| Integrity | None, Low, High |
| Availability | None, Low, High |

### CVSS v3.1 severity ratings

| Base Score | Severity |
|---:|---|
| 0.0 | None |
| 0.1–3.9 | Low |
| 4.0–6.9 | Medium |
| 7.0–8.9 | High |
| 9.0–10.0 | Critical |

CVSS Base Score represents the intrinsic technical severity of a vulnerability. It does not automatically represent the risk to a particular organization. Asset importance, exposure, threat activity, and environmental conditions should also be considered when prioritizing remediation.

**Reference:** [FIRST — CVSS v3.1 Specification](https://www.first.org/cvss/v3.1/specification-document)

---

## 5. Vulnerability Assessment Lifecycle

A typical vulnerability assessment follows these stages:

| Phase | Description |
|---|---|
| Scope Definition | Establish assessment boundaries and authorized targets. |
| Asset Discovery | Identify systems and accessible assets. |
| Enumeration | Collect information about ports, services, and applications. |
| Vulnerability Identification | Identify potential security weaknesses. |
| Validation | Examine findings and eliminate false positives. |
| Risk Assessment | Evaluate severity and potential impact. |
| Reporting | Document evidence and findings. |
| Remediation | Recommend corrective actions. |
| Retesting | Verify whether remediation was successful. |

The workflow may vary depending on the assessment type, target environment, and testing requirements.

---

## 6. Security Assessment Reporting

A technical assessment report should provide enough information for another security professional to understand, reproduce, and evaluate each finding.

### Recommended report structure

| Section | Required Information |
|---|---|
| Executive Summary | Assessment purpose, overall risk, key findings |
| Scope | Targets, exclusions, and assessment limitations |
| Methodology | Testing approach and tools used |
| Findings | Vulnerability details and affected assets |
| Evidence | Commands, outputs, screenshots, and observations |
| Risk Assessment | Severity, CVSS information, and potential impact |
| Remediation | Recommended corrective measures |
| Conclusion | Overall assessment outcome |
| References | Relevant advisories and technical documentation |

### Finding documentation

Each finding should include:

- Finding ID and title.
- Affected asset and component.
- Vulnerability description.
- Severity and CVSS information, where applicable.
- Technical evidence.
- Reproduction steps.
- Potential impact.
- Remediation guidance.
- Relevant references.

A finding should be clearly distinguished as confirmed, suspected, or informational. This prevents unverified observations from being presented as established vulnerabilities.

---

## References and Standards

- [NIST National Vulnerability Database](https://nvd.nist.gov/)
- [MITRE CVE](https://www.cve.org/)
- [MITRE CWE](https://cwe.mitre.org/)
- [FIRST CVSS](https://www.first.org/cvss/)
- [OWASP](https://owasp.org/)
- [Penetration Testing Execution Standard](http://www.pentest-standard.org/)

---

*Maintained by [SigintRecon](https://github.com/sigintrecon).*
