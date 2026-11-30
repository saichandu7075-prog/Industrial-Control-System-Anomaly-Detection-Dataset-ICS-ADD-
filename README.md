# ICS-ADD — Industrial Control System Anomaly Detection

A Django-based academic project for cyber-physical security monitoring and anomaly analysis in smart industrial environments.

## Project overview
The project is designed around Industrial Control System (ICS) security monitoring. Its documented scope includes industrial network traffic collection, security-alert integration, threat analysis, performance evaluation and anomaly-detection benchmarking.

## Main modules in the supplied project
- **Accounts** — user authentication, dashboards and system logs
- **Datasets** — dataset upload, listing and management
- **Security tools** — security alert management and integration
- **Threats** — threat records and analysis
- **Performance** — detection performance reports and comparisons
- **Benchmarking** — anomaly-detection model benchmarking

## Technology
- Python 3.11
- Django 5.2
- MySQL
- HTML, CSS, Bootstrap and JavaScript
- NumPy, Pandas and scikit-learn

## Data and security context
The project report describes analysis of industrial network traffic and simulated attack scenarios such as Denial of Service (DoS), Man-in-the-Middle (MITM) and malware activity. It also discusses Suricata and OSSIM security-event integration.

## Repository setup
1. Install Python 3.11 and MySQL.
2. Create a virtual environment:
   ```bash
   python -m venv venv
   ```
3. Activate it:
   - Windows PowerShell: `venv\Scripts\Activate.ps1`
   - macOS/Linux: `source venv/bin/activate`
4. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
5. Create a MySQL database and configure the database connection using environment variables.
6. Apply migrations and start the server:
   ```bash
   python manage.py migrate
   python manage.py runserver
   ```

## Important
- Do not commit virtual environments, local databases, passwords, API keys or private data.
- Large recordings and duplicate generated media are intentionally excluded from Git history. Keep research datasets only when they are appropriate to publish and do not contain sensitive information.
- Configure `SECRET_KEY`, database credentials and `DEBUG` through environment variables before deployment.
- This repository should be treated as an academic/research project, not a production-hardened industrial security system.

## Documentation
The project report supplied with the project describes the proposed architecture and functional modules.
