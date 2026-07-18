# EC2 Cost Optimization Playbook

## Overview

A lightweight, offline-first tool for identifying EC2 cost optimization opportunities. It collects system-level metrics directly from EC2 instances and generates actionable insights — without requiring AWS credentials or internet access.

🔗 **Access the Playbook**: https://lnkd.in/dywmdmMr

---

## Problem Statement

In many environments, EC2 instances run with low utilization but continue to incur full cost. Identifying these inefficiencies typically requires navigating multiple tools and dashboards. This playbook provides a faster, simpler approach.

---

## How It Works

1. **Run the Script** — A lightweight script executes directly on the EC2 instance
2. **Collect Metrics** — System-level metrics and local metadata are gathered
3. **Generate JSON Output** — Results are exported as a structured JSON file
4. **Analyze in Web Interface** — Upload the JSON to the web UI for clear, visual insights

---

## Key Capabilities

- **No AWS Credentials Required** — Reads only local metadata and system data
- **Works Completely Offline** — No internet connectivity needed
- **Cost Comparison** — Compare pricing across On-Demand, Spot, and Reserved options
- **Over-Provisioning Detection** — Identifies instances running below optimal utilization
- **Rightsizing Suggestions** — Recommends appropriate instance types based on actual usage
- **Disk & Performance Risk Alerts** — Highlights potential storage and performance bottlenecks
- **Savings Estimates** — Calculates potential monthly and yearly cost savings

---

## Requirements

- Linux-based EC2 instance
- Shell access (SSH or SSM)
- No additional dependencies or AWS credentials needed

---

## Quick Start

```bash
# 1. SSH into your EC2 instance
ssh ec2-user@<instance-ip>

# 2. Download and run the collection script
chmod +x collect_metrics.sh
./collect_metrics.sh

# 3. Retrieve the generated JSON output
cat output.json

# 4. Upload the JSON to the web interface for analysis
```

---

## Output

The script generates a JSON file containing:

- Instance type and metadata
- CPU, memory, and disk utilization metrics
- Network throughput data
- Current pricing tier information

---

## Use Cases

- **Cloud cost reviews** — Quickly audit EC2 spend across environments
- **Rightsizing exercises** — Data-driven instance type recommendations
- **Budget planning** — Estimate savings from Reserved or Spot migrations
- **Governance & compliance** — Identify idle or underutilized resources

---

## Security

- No data is sent externally
- No AWS API calls are made
- All analysis is performed locally or in the browser-based UI
- Safe to run in production environments

---

## Goal

Reduce the time it takes to identify wasted cloud spend and make optimization decisions more straightforward.

---

## Author

Umesh Ghate

---

## License

Internal use. Refer to the playbook link for access and distribution details.

