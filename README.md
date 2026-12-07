<p align="center">
  <img src="assets/banner.svg" alt="Monitoring and Visualization of System Performance: Python (psutil), Netdata, Grafana and Looker Studio" width="100%">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-psutil-0D9488?style=for-the-badge&logo=python&logoColor=white" alt="Python psutil">
  <img src="https://img.shields.io/badge/Netdata-real--time-0F2A44?style=for-the-badge&logo=netdata&logoColor=white" alt="Netdata">
  <img src="https://img.shields.io/badge/Grafana-dashboards-EA580C?style=for-the-badge&logo=grafana&logoColor=white" alt="Grafana">
  <img src="https://img.shields.io/badge/Looker%20Studio-reports-4285F4?style=for-the-badge&logo=looker&logoColor=white" alt="Looker Studio">
  <img src="https://img.shields.io/badge/Ubuntu-VirtualBox%20VM-334155?style=for-the-badge&logo=ubuntu&logoColor=white" alt="Ubuntu VirtualBox VM">
</p>

<p align="center">
  <b>Which monitoring tool tells you the most about a system under load, and how fast?</b><br>
  A side-by-side evaluation of a custom Python collector, Netdata, Grafana and Looker Studio
  in a safe, controlled lab.
</p>

<p align="center">
  <a href="#overview">Overview</a> ·
  <a href="#architecture">Architecture</a> ·
  <a href="#results">Results</a> ·
  <a href="#quick-start">Quick start</a> ·
  <a href="#repository-structure">Structure</a> ·
  <a href="#team">Team</a>
</p>

---

## Overview

This project compares different ways to **monitor and visualize system performance**. We collect the same
resource metrics (CPU, memory, disk and network) with several tools, push the system from idle to heavy
load, and evaluate how well each tool captures, processes and presents what happened.

| | |
|---|---|
| 🎯 **Goal** | Measure how system resources behave under idle and stress conditions, and judge which tools are best for real-time detection and which for long-term analysis. |
| 🧪 **Environment** | A controlled test lab on our laptops and an Ubuntu virtual machine (VirtualBox). Load is generated with stress tests, so **no malware samples** are needed and testing stays safe. |
| 📈 **Metrics** | CPU %, memory %, disk read/write and network sent/received, sampled every second. |
| 🚨 **Alerts** | Threshold alerts (default 85% for CPU and memory) are written to log files when usage spikes. |
| 💡 **Outcome** | Practical recommendations for system administrators and IT teams on choosing monitoring tools. |

## Architecture

```mermaid
%%{init: {'theme':'base','themeVariables':{'primaryColor':'#0F2A44','primaryTextColor':'#ffffff','primaryBorderColor':'#2DD4BF','lineColor':'#0D9488','secondaryColor':'#E6FFFA','tertiaryColor':'#F1F5F9','fontSize':'15px'}}}%%
flowchart LR
    S["⚙️ Stress tests<br/>CPU · memory · network (iperf3)"] --> VM["🖥️ Ubuntu VM<br/>system under test"]
    VM --> P["🐍 Python collector<br/>psutil, 1 s samples"]
    VM --> N["📡 Netdata<br/>real-time agent"]
    P --> C[("📄 CSV metrics<br/>+ alert logs")]
    C --> G["📊 Grafana<br/>dashboards"]
    N --> G
    C --> L["📑 Looker Studio<br/>reports"]
    G --> R["✅ Findings &amp;<br/>recommendations"]
    L --> R
```

| Layer | Tool | Role |
|---|---|---|
| **Load** | `python-scripts/stress_net.py`, stress tools | Creates realistic CPU, memory and network pressure |
| **Collection** | `python-scripts/collect_metrics.py` (psutil) | Samples metrics every second to CSV and raises threshold alerts |
| **Real-time monitoring** | Netdata | Live, per-second charts of the running system |
| **Visualization** | Grafana | Dashboards over Netdata and the exported CSV data |
| **Reporting** | Looker Studio | Shareable idle vs. stress reports |

## Results

<p align="center">
  <img src="assets/cpu_stress.svg" alt="CPU and memory during the stress test: CPU rises from about 1% to 100% during the stress burst between 13:15:43 and 13:16:10, memory stays near 65%" width="100%">
</p>

| Condition | CPU | Memory | Alerts |
|---|---|---|---|
| **Idle** (`metrics_idle.csv`, 25 samples) | average **5.5%**, peak 20.9% | about **46%** | none |
| **Stress** (`metrics_stress.csv`, 296 samples) | peak **100%** during the burst | about **65–66%** | **23** high-CPU alerts |

> [!TIP]
> **All tools agreed.** The Looker Studio report shows CPU rising from about 6% at idle to about 97% under
> stress, which matches the Python collector's data and the Netdata charts. The monitoring setup is
> consistent across tools. Full write-up: [`documentation/Lookerstudio_final_report.md`](documentation/Lookerstudio_final_report.md)

**What each tool is best at**

| Tool | Strength |
|---|---|
| 🐍 **Python + psutil** | Full control over what is collected; clean CSV and alert logs for offline and forensic analysis |
| 📡 **Netdata** | Instant, per-second, real-time view with little configuration; best for detecting spikes as they happen |
| 📊 **Grafana** | Flexible dashboards that combine several data sources; best for long-term visualization |
| 📑 **Looker Studio** | Polished, shareable reports for non-technical readers |

<details>
<summary><b>🖼️ Netdata view of the stress test</b> (click to open)</summary>
<br>
<p align="center">
  <img src="netdata-configs/Netdata_Stress_CPU.png" alt="Netdata total CPU utilization chart showing a stress burst to 100%" width="90%">
</p>
</details>

📁 More results: Grafana comparison reports in [`grafana-dashboards/`](grafana-dashboards/), Netdata charts in
[`netdata-configs/`](netdata-configs/), and the Netdata report in [`documentation/`](documentation/).

## Quick start

```bash
# 1. Install the dependency
pip install psutil

# 2. Collect metrics (writes output/metrics_idle.csv and output/alerts_idle.log; stop with Ctrl+C)
python python-scripts/collect_metrics.py

# 3. In a second terminal, generate network load (requires iperf3)
python python-scripts/stress_net.py
```

Then import the CSV into Grafana or Looker Studio, or open Netdata at `http://localhost:19999` on the
monitored machine. Alert thresholds are set at the top of `collect_metrics.py` (`cpu: 85`, `mem: 85`).

## Repository structure

```text
├── python-scripts/       Python metric collector and stress test script
├── data-samples/         Sample idle and stress metrics (CSV) and alert logs
├── netdata-configs/      Netdata charts for idle and stress conditions
├── grafana-dashboards/   Grafana reports comparing Python and Netdata
├── Looker Studio-dashboards/   Looker Studio dashboards
├── documentation/        Project timeline, member contributions and reports
├── screenshots/          Visual record of the lab setup
└── assets/               Banner and charts for this page
```

## Team

| Member | Focus |
|---|---|
| **Enas Alnaseri** | Python metric collector, stress tests and sample data |
| **Muhammed Bahar** | Netdata monitoring and performance report |
| **Naga Lakshmi Nimishakavi** | Grafana and Looker Studio dashboards and report |

📅 Project timeline and member contributions:
[`documentation/Enas Alnaseri Timeline and Member Contribution.pdf`](documentation/Enas%20Alnaseri%20Timeline%20and%20Member%20Contribution.pdf)

## Data and privacy

> [!IMPORTANT]
> Only safe, sanitized sample data is stored here. No real forensic data, sensitive data or personal data
> is uploaded, and screenshots are checked so that IP addresses, usernames and passwords are removed or
> blurred before upload.

---

<p align="center">
  <sub>Digital Forensics &amp; Cybersecurity · Team project · Monitoring and Visualization of System Performance</sub>
</p>
