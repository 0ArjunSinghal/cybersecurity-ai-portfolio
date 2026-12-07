# VulnScope — Web Security Assessment Helper

**Status: Planned.** This project is scoped as a passive helper for systems the operator owns or is explicitly authorised to assess.

## Objective

Create a small, transparent utility that collects basic web security configuration observations and presents them in a report. The first version avoids intrusive testing.

## Planned checks

- HTTPS availability and certificate metadata
- Common security response headers
- Cookie security attributes when visible in responses
- Redirect and response metadata
- Evidence, severity rationale, and remediation guidance

## Proposed stack

Python, requests, argparse, pytest, JSON, and Markdown reporting.

## Intended structure

```text
vulnscope/
├── src/
│   ├── checks/
│   ├── fetch.py
│   ├── report.py
│   └── cli.py
├── tests/
├── examples/
└── requirements.txt
```

## Safety boundaries

- Only assess localhost, lab environments, or domains for which explicit permission exists.
- No exploitation, brute force, credential testing, denial-of-service, stealth, or evasion features.
- Apply conservative timeouts and request limits.
- Distinguish an observation from a confirmed vulnerability.

## Milestones

- [ ] Define allowlist-based target input
- [ ] Implement passive HTTPS and header checks
- [ ] Add tests with local mock responses
- [ ] Generate JSON and Markdown reports
- [ ] Document false positives and limitations
