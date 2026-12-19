# DevSecOps Pipeline — Security Gates in CI/CD

![devsecops](https://github.com/purushottam-borase/devsecops-pipeline/actions/workflows/devsecops.yml/badge.svg)

Security as pipeline gates, not a pre-release scramble: IaC scanning (Checkov), image scanning
(Trivy), SBOM generation (Syft), secret scanning (gitleaks), and Kubernetes policy enforcement
(Kyverno). Built from PCI-DSS / ISO 27001 production habits.

## Gates (fail the build, not the audit)
| Stage | Tool | Blocks on |
|---|---|---|
| Commit | gitleaks | secrets in code |
| IaC | Checkov | public S3, open SGs, unencrypted storage |
| Image | Trivy | CRITICAL/HIGH CVEs |
| SBOM | Syft | missing inventory artifact |
| Admission | Kyverno | no resource limits, root containers, :latest tags |

## Run the scans locally
```bash
checkov -d terraform/ --framework terraform
trivy image myapp:latest --severity CRITICAL,HIGH
syft myapp:latest -o spdx-json > sbom.spdx.json
```

## Policy examples included
- Require resource requests/limits on every container
- Disallow root containers and `:latest` image tags
- Require the `app` label for observability + cost allocation

## Why this matters
In regulated environments (PCI-DSS, ISO 27001), auditors ask for evidence. A pipeline that produces
scan reports + SBOMs on every build turns audit evidence into a by-product of delivery.

— Purushottam Borase · github.com/purushottam-borase
