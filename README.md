# cmdb-preflight-notes
# CMDB & Infrastructure Pre-Flight Audit Toolkit

Zero-dependency Python 3 script to check DNS resolution, TCP port reachability, and TLS/SSL certificate expiry before ServiceNow Discovery runs or server migrations.

## 3-Step Setup

1. **Edit `targets.json`**: Add your target hostnames, TCP ports, `timeout_seconds`, and `ssl_warn_days`.
2. **Run the audit**:
   ```bash
   python3 infra_preflight_audit.py


refer
docs/sample-report.html
samples/output-sample.json

Checkout - https://topmate.io/vit_ag/2489347?utm_source=public_profile&utm_campaign=vit_ag
