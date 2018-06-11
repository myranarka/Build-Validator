# Build-Validator

A comprehensive collection of scripts, guides, and configuration files designed for automating system setup, advanced configuration management, network diagnostics, memory testing, and pipeline validation processes. This repository provides the tools necessary to streamline complex deployment and verification workflows.

## Features

Build-Validator encompasses a wide range of utilities organized into core functional areas:

**System & Setup Automation:**
*   Automated system setup and installation scripts (`install_script.sh`, `setup_script.sh`).
*   Configuration generation scripts (`config_gen_script.sh`) for streamlined environment setup.
*   Desktop installation routines (`desktop_installation.bash`).

**Configuration Management & Validation:**
*   Strategies for merging processes (`merging_strategy.md`).
*   Pipeline description and validation scripts to ensure build integrity (`pipeline_description.sh`, `github_output_matrix.sh`).
*   Version management utilities (`version_bump.sh`).

**Network & Diagnostics:**
*   Tools for assessing network quality and configuration (`wifi_quality_script.sh`, `network_setup.sh`).
*   IP address reporting and diagnostics (`ip_address_report.sh`).
*   System logging guides (`syslog_guide.bash`).

**Performance & Memory Testing:**
*   Memory leak detection capabilities using statistical analysis (`memory_leak_detection.yaml`, `long_statics.sh`).
*   Core functions for checking shared memory operations (`shared_memory_check.sh`).

**Utilities & Guides:**
*   Guides for system triage and troubleshooting (`setup_guide.md`, `quickstart_guide.sh`).
*   Scripts for workflow automation, including Slack integration (`slack_synthesizer.sh`) and custom tunnel management (`mcp_tunnel_guide.sh`).
*   General utilities like HTML flattening (`html_flattener.sh`) and thread operations (`thread_operations.sh`).

## Setup and Usage

### Prerequisites

This repository is primarily composed of shell scripts, bash files, and configuration documents, meaning standard Linux or macOS environments are assumed. Docker-based workflows may also be integrated via provided `Dockerfile`s.

### Installation

1.  **Clone the Repository:**
    ```bash
    git clone https://github.com/myranarka/Build-Validator.git
    cd Build-Validator
    ```

2.  **Execute Setup Scripts:**
    To initialize system configurations or run setup guides, use the provided entry scripts:
    *   Run the initial setup guide: `./scripts/setup_guide.md` (for documentation review).
    *   Run the main installation sequence: `./scripts/install_script.sh`.

### Running Validators and Diagnostics

Scripts within the `scripts/` and `src/` directories are designed to be executed directly for specific tasks:

*   **Pipeline Validation:** Review output matrix configurations or pipeline descriptions.
    *   `./scripts/pipeline_description.sh`
    *   `./scripts/github_output_matrix.sh`
*   **Network Check:** Perform diagnostics on network connectivity and quality.
    *   `./src/network/ip_address_report.sh`
    *   `./src/network/wifi_quality_script.sh`
*   **Memory Testing:** Execute static analysis and leak detection checks.
    *   `./scripts/long_statics.sh`
    *   `./src/core/shared_memory_check.sh`

### Docker Workflow (Optional)

If containerized workflows are required, utilize the provided Docker definitions:

*   `Dockerfile`
*   `trustformers_serve.dockerfile`

## Documentation

Detailed guidance on configuring and running specific processes is available in the `scripts/` directory, particularly:

*   **Configuration & Merging Strategy:** `./scripts/merging_strategy.md`
*   **System Guides:** `./scripts/syslog_guide.bash`
*   **Quick Start:** `./scripts/quickstart_guide.sh`