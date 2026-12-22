# HIPAA Compliance-as-Code Policy Templates

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25538552.svg)](https://doi.org/10.5281/zenodo.25538552)

Generic, sanitized policy and schema templates illustrating five engineering practices for moving HIPAA Security Rule controls into the continuous-delivery pipeline and service platform. This repository is the open-source companion artifact to *"Compliance as Code for HIPAA-Regulated Telehealth Software Delivery: Five Engineering Practices"* (DOI: [10.2139/ssrn.7807939](https://doi.org/10.2139/ssrn.7807939)).

> **Disclaimer:** These templates are architectural references for engineering teams. They do not constitute legal advice and contain no proprietary credentials, vendor configurations, or protected health information (PHI).

## Five Engineering Practices Covered

1. **PHI Detection in Continuous Integration** (`templates/phi-ci-detection-rules.yaml`) — Pull-request static checks ensuring PHI-classified stores, fields, and endpoints are accessed only through an approved data-access layer.
2. **Infrastructure-Level, Declarative Access Control** (`templates/access-control-policy.yaml`) — Version-controlled RBAC/ABAC route policies enforced by an authorization proxy in front of each service.
3. **Automatic Infrastructure-Level Audit Logging** (`templates/audit-log-schema.json`) — Standardized audit record schema emitted by the authorization proxy to an independent store with separate access controls.
4. **Compliance Test Suite** (`templates/compliance-test-checklist.yaml`) — Executable build-time assertions verifying authentication, TLS transport, log hygiene, retention enforcement, encrypted inter-service transfers, and encrypted backups.
5. **Compliant-by-Default Service Templates & Risk-Tiered Review** (`templates/compliance-test-checklist.yaml`) — Baseline components inherited by every new service, paired with pre-approved architectural patterns and risk-tiered code review.

## Repository Structure

```text
.
├── CITATION.cff
├── LICENSE
├── README.md
└── templates/
    ├── access-control-policy.yaml
    ├── audit-log-schema.json
    ├── compliance-test-checklist.yaml
    └── phi-ci-detection-rules.yaml
```

## How to Cite

If you use these templates in your engineering organization or cite the underlying practices, please reference the accompanying paper:

### APA

Khrypchenko, I. (2026). *Compliance as code for HIPAA-regulated telehealth software delivery: Five engineering practices*. SSRN Electronic Journal. https://doi.org/10.2139/ssrn.7807939

### BibTeX

```bibtex
@article{khrypchenko2026hipaa,
  author  = {Khrypchenko, Ihor},
  title   = {Compliance as Code for HIPAA-Regulated Telehealth Software Delivery: Five Engineering Practices},
  journal = {SSRN Electronic Journal},
  year    = {2026},
  doi     = {10.2139/ssrn.7807939},
  url     = {https://papers.ssrn.com/sol3/papers.cfm?abstract_id=7807939}
}
```

## License

Released under the [MIT License](LICENSE).
