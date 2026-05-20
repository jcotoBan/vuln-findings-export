# Sysdig Vulnerability Findings Export

A Python script that queries Sysdig Secure and exports vulnerability findings to CSV, replicating the **Vulnerability Findings** UI view.

## Disclaimer

> **This script relies on a private, internal Sysdig API endpoint.**
> This endpoint is not part of the official public API, is not officially supported, and may change or be removed at any time without notice. Use at your own risk. Sysdig does not guarantee its stability, availability, or backward compatibility.

## Output

Generates `vulnerability_findings_report.csv` with the following columns:

| Column | Description |
|---|---|
| `cve_id` | CVE identifier |
| `resource_name` | Workload / resource name |
| `resource_type` | Resource kind (e.g. DaemonSet, Deployment) |
| `cluster` | Kubernetes cluster name |
| `namespace` | Kubernetes namespace |
| `account_id` | Cloud account ID |
| `region` | Cloud region |
| `container_image` | Container image reference |
| `component_type` | Package type (e.g. Golang, npm) |
| `component_name` | Package name |
| `component_version` | Package version |
| `component_path` | Path inside the image |
| `severity` | Critical / High / Medium / Low |
| `epss` | EPSS score |
| `fix_available` | Whether a fix version exists |
| `has_exploit` | Whether a public exploit is known |
| `first_seen` | Timestamp when the finding was first detected |

## Requirements

- Python 3.8+
- `requests` library

```bash
pip install -r requirements.txt
```

## Usage

```bash
export SYSDIG_SECURE_URL="https://us4.app.sysdig.com"
export SYSDIG_SECURE_API_TOKEN="your-token-here"

python3 vulnerability_findings_report.py
```

The CSV is written to the same directory as the script.
