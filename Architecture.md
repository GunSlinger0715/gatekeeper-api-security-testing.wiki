# Project GateKeeper Architecture

## Overview

Project GateKeeper is a modular API security analysis framework designed to combine deterministic security validation with structured risk analysis and extensible intelligent detection capabilities.

The framework blends traditional API testing methodologies with lightweight security analysis to identify vulnerabilities, misconfigurations, information leakage, and sensitive data exposure within API responses.

---

## Detection Pipeline

<div style="background-color:#161b22;padding:15px;border-left:4px solid #58a6ff;">

API Response  
↓  
Security Analysis  
↓  
Structured Findings Generation  
↓  
Severity-Based Scoring  
↓  
Risk Classification  
↓  
Terminal Output / Reporting  

</div>

---

## Structured Findings Model

GateKeeper standardizes security detections using a centralized structured findings model.

```python
{
    "finding": "Information Leakage",
    "severity": "MEDIUM",
    "details": "Server header exposed: cloudflare"
}
```

This architecture enables:

- Centralized severity scoring
- Consistent reporting output
- Structured JSON exports
- Future AI-assisted analysis integration
- Scalable detection expansion

---

## Scoring Engine

GateKeeper uses a weighted severity scoring engine to calculate overall API security posture.

| Severity | Description |
|---|---|
| LOW | Minor security concerns |
| MEDIUM | Moderate risk findings present |
| HIGH | Significant security weaknesses detected |
| CRITICAL | Severe exposure or exploitation risk |

Risk scores are dynamically calculated based on structured finding severity and detection frequency.

---

## Module Responsibilities

| Module | Responsibility |
|---|---|
| `security.py` | Core detection and validation logic |
| `output.py` | Terminal formatting and rendering |
| `token_analysis.py` | JWT and token anomaly analysis |
| `test_endpoints.py` | Endpoint execution orchestration |

---

## Current Detection Capabilities

### API Validation
- Endpoint testing
- HTTP response validation
- Expected/invalid endpoint handling

### Information Leakage Detection
- Server header exposure
- X-Powered-By detection
- Header disclosure analysis

### Security Header Validation
- Missing security header detection
- Misconfigured header analysis
- Header strength validation

### Token Analysis
- JWT structure validation
- Token anomaly detection
- Length and entropy analysis

### Sensitive Data Exposure
- Password detection
- Token exposure detection
- Internal field discovery
- Sensitive response analysis

### Authorization Awareness
- Protected endpoint classification
- Contextual authorization validation scaffolding
- Secure trust-boundary evaluation
- Unauthorized access detection architecture

## Trust-Boundary Validation

GateKeeper includes trust-boundary validation capabilities designed to identify endpoints that improperly allow unauthorized access.

Current capabilities include:
- Unauthorized access detection
- Missing authentication analysis
- HIGH severity structured findings generation

This architecture establishes the foundation for future:
- Role-based access validation
- Behavioral access analysis
- Adversarial API security testing
- AI-assisted trust modeling (Heimdal roadmap)

---

## Future Roadmap

Planned future enhancements include:

- AI-assisted finding correlation
- Advanced attack pattern recognition
- OWASP API Top 10 coverage expansion
- Enhanced reporting dashboards
- CI/CD integration pipelines
- Config-driven rule management
- Intelligent anomaly detection

---

## Long-Term Vision

GateKeeper is designed to evolve beyond lightweight API security testing into a scalable intelligent security analysis platform capable of combining deterministic validation with future AI-assisted security reasoning.
