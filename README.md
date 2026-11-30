# Industrial Control System – Anomaly Detection Dataset (ICS-ADD)

A project focused on cyber-physical security monitoring in smart industrial environments.

## Overview
ICS-ADD is presented as a dataset and analysis environment for studying anomaly detection in Industrial Control Systems (ICS). The project document describes raw network traffic captures from an industrial control system subjected to simulated cyberattacks, including Denial of Service (DoS), Man-in-the-Middle (MITM), and malware execution.

It also describes integrating outputs from OSSIM (Open Source Security Information Management) and Suricata so security alerts can be examined alongside corresponding network events.

## Project modules
1. **Data Collection Module** – captures industrial network traffic and system activity logs.
2. **Security Tool Output Integration Module** – aligns OSSIM and Suricata results with network events.
3. **Threat Analysis Module** – examines captured data for cyber threats and their impact on ICS components.
4. **Performance Evaluation Module** – evaluates detection using accuracy, precision, recall and false-positive rate.
5. **Benchmarking and Research Module** – supports experiments with anomaly-detection models.

## Functional scope
### User
- Registration and login
- Dataset viewing and download
- Viewing OSSIM and Suricata alerts
- Exploring threat analysis
- Viewing and comparing performance metrics
- Testing and benchmarking anomaly-detection models

### Admin
- Admin authentication
- Dataset and activity-log management
- Security-tool integration management
- Threat monitoring and classification
- Performance report management
- User management and system reporting

## System architecture
The architecture diagram in the project documentation depicts an industrial setup involving pfSense, SCADA components, Suricata, OpenPLC, VirtualBox and networked PLC/SCADA systems.

## Technology and repository status
The uploaded starter file indicates a Django project entry point (manage.py). The complete Django settings, application modules, templates, static files, database configuration, dependencies and dataset files were not included in the files provided for this upload.

This repository currently contains the initial project documentation and Django entry-point scaffold. It is **not yet a complete runnable application**.

## Getting started
After the complete Django project files are added:
1. Install Python 3.
2. Create and activate a virtual environment.
3. Install dependencies from the project's requirements file.
4. Configure the database and environment variables.
5. Run Django migrations and start the development server.

Exact commands and dependencies will be documented once the full source tree is available.

## Documentation
See the project report: Industrial Control System(1).docx (if included in the repository).

## Disclaimer
This repository is intended for academic and research work on industrial control system security. Use only authorized test environments.
