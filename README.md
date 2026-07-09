# Secure Virtualized Infrastructure Project

![VMware](https://img.shields.io/badge/VMware-607078?style=for-the-badge&logo=vmware&logoColor=white)
![Ubuntu](https://img.shields.io/badge/Ubuntu_Server_22.04-E95420?style=for-the-badge&logo=ubuntu&logoColor=white)
![pfSense](https://img.shields.io/badge/pfSense-212121?style=for-the-badge&logo=pfsense&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Nginx](https://img.shields.io/badge/Nginx-009639?style=for-the-badge&logo=nginx&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=for-the-badge&logo=prometheus&logoColor=white)
![Grafana](https://img.shields.io/badge/Grafana-F46800?style=for-the-badge&logo=grafana&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-000000?style=for-the-badge&logo=flask&logoColor=white)

This repository documents a completed virtualization project focused on the design, deployment, and validation of a **secure virtualized infrastructure** using VMware Workstation Pro, pfSense, Ubuntu Server, Docker, Nginx, MySQL, NFS, Prometheus, Grafana, and a real-time Big Data analytics application.

The project simulates a production-like environment with segmented virtual networks, controlled inter-zone traffic, centralized monitoring, secure administration through a bastion host, and a containerized analytics application exposed through HTTPS.

> [!NOTE]
> This repository is intended for documentation, learning, and demonstration purposes.  
> Review all IP addresses, credentials, firewall rules, and local paths before reproducing the lab.

---

## Table of Contents

- [Project Overview](#project-overview)
- [Architecture](#architecture)
- [Technologies Used](#technologies-used)
- [Repository Structure](#repository-structure)
- [Part 1 - VMware Virtual Infrastructure](#part-1---vmware-virtual-infrastructure)
- [Part 2 - Network Virtualization and Segmentation](#part-2---network-virtualization-and-segmentation)
- [Part 3 - pfSense Firewall Configuration](#part-3---pfsense-firewall-configuration)
- [Part 4 - Service Virtualization](#part-4---service-virtualization)
- [Part 5 - Storage Virtualization](#part-5---storage-virtualization)
- [Part 6 - Security Implementation](#part-6---security-implementation)
- [Part 7 - Monitoring with Prometheus and Grafana](#part-7---monitoring-with-prometheus-and-grafana)
- [Part 8 - Big Data Analytics Application](#part-8---big-data-analytics-application)
- [Validation and Testing](#validation-and-testing)
- [Security Notes](#security-notes)
- [Future Improvements](#future-improvements)
- [Author](#author)
- [Conclusion](#conclusion)

---

## Project Overview

The objective of this project is to build a complete secure virtualized infrastructure that covers the following areas:

| Area | Description |
| --- | --- |
| Network virtualization | Segmented VMware virtual networks with isolated security zones. |
| Firewalling | pfSense firewall with controlled routing and deny-all filtering policy. |
| Service virtualization | Nginx reverse proxy, Dockerized Flask application, phpMyAdmin, and MySQL database. |
| Storage virtualization | NFS shared storage between virtual machines and VMware snapshots. |
| Security | Defense-in-depth model using pfSense, UFW, SSL/TLS, network isolation, MySQL access restrictions, and SSH bastion. |
| Monitoring | Node Exporter, Prometheus, and Grafana dashboards for infrastructure metrics. |
| Big Data analytics | Real-time Flask dashboard with generated transactions, APIs, charts, and anomaly detection. |

---

## Architecture

The infrastructure is deployed locally using **VMware Workstation Pro 17** and is composed of five main virtual machines.

> Add the final architecture schema here.

![Global Architecture Placeholder](docs/diagrams/global-architecture.png)

```text
Internet / Windows Admin
        |
        v
+-------------------+
| pfSense Firewall  |
| WAN / LAN / Mgmt  |
+-------------------+
        |
        v
+-------------------+        +-------------------+        +-------------------+
| VM1 - Nginx       | -----> | VM2 - Docker/App  | -----> | VM3 - MySQL/NFS   |
| Reverse Proxy     |        | Flask + Analytics |        | Database Storage  |
+-------------------+        +-------------------+        +-------------------+

                 +----------------------------+
                 | VM5 - Grafana / Bastion SSH |
                 | Prometheus + Grafana        |
                 +----------------------------+
```

### Virtual Machine Inventory

| VM | Hostname | Role | RAM | vCPU | Disk |
| --- | --- | --- | --- | --- | --- |
| VM1 | `nginx-server` | Nginx reverse proxy + SSL/TLS | 1 GB | 1 | 6 GB |
| VM2 | `docker-server` | Docker application + analytics | 4 GB | 2 | 20 GB |
| VM3 | `mysql-server` | MySQL database + NFS server | 2 GB | 1 | 15 GB |
| VM4 | `pfsense` | pfSense firewall/router | 512 MB | 1 | 6 GB |
| VM5 | `grafana-server` | Monitoring + SSH bastion | 2 GB | 1 | 15 GB |

---

## Technologies Used

| Technology | Role in the Project |
| --- | --- |
| VMware Workstation Pro 17 | Type 2 hypervisor used to host all virtual machines. |
| Ubuntu Server 22.04 LTS | Operating system for Linux-based VMs. |
| pfSense CE 2.8.1 | Virtual firewall and router. |
| Docker Engine | Container runtime for Flask and phpMyAdmin services. |
| Docker Compose | Container orchestration for application services. |
| Nginx | HTTPS reverse proxy and traffic entry point. |
| MySQL 8 | Database backend for the application. |
| NFS | Shared storage between VM3 and VM2. |
| UFW | Local firewall on Ubuntu VMs. |
| OpenSSL | Self-signed certificate generation for HTTPS. |
| Prometheus | Metrics collection and time-series storage. |
| Node Exporter | System metrics exporter for Linux VMs. |
| Grafana | Monitoring dashboard and visualization. |
| Flask | Big Data analytics web application. |
| Chart.js | Real-time analytics charts. |

---

## Repository Structure

```text
.
|-- README.md
|-- .gitignore
|-- docs/
|   |-- diagrams/
|   |   |-- global-architecture.png
|   |   |-- network-segmentation.png
|   |   |-- request-flow.png
|   |   |-- security-layers.png
|   |   |-- monitoring-pipeline.png
|   |   `-- big-data-pipeline.png
|   `-- report/
|       `-- virtualization-report.pdf
|-- screenshots/
|   |-- vmware/
|   |   |-- vm-list.png
|   |   `-- snapshot-manager.png
|   |-- network/
|   |   |-- virtual-network-editor.png
|   |   |-- ip-verification.png
|   |   `-- connectivity-tests.png
|   |-- pfsense/
|   |   |-- dashboard.png
|   |   |-- firewall-lan-rules.png
|   |   `-- firewall-wan-rules.png
|   |-- services/
|   |   |-- mysql-tables.png
|   |   |-- docker-compose-ps.png
|   |   |-- nginx-status.png
|   |   `-- service-status.png
|   |-- security/
|   |   |-- ufw-status.png
|   |   |-- ssl-certificate.png
|   |   `-- ssh-bastion.png
|   |-- monitoring/
|   |   |-- prometheus-targets.png
|   |   |-- grafana-vm2.png
|   |   `-- grafana-vm3.png
|   `-- analytics/
|       |-- dashboard-overview.png
|       |-- kpis.png
|       `-- anomalies.png
|-- configs/
|   |-- netplan/
|   |   `-- vm1-nginx-server.yaml
|   |-- nginx/
|   |   `-- reverse-proxy.conf
|   |-- nfs/
|   |   |-- exports
|   |   `-- fstab-client-entry.txt
|   |-- pfsense/
|   |   `-- firewall-rules.md
|   |-- prometheus/
|   |   `-- prometheus.yml
|   `-- ssh/
|       `-- ssh-config-example
|-- app/
|   |-- flask-analytics/
|   |-- docker-compose.yml
|   `-- README.md
`-- scripts/
    |-- verify-connectivity.sh
    |-- check-services.sh
    |-- mount-nfs.sh
    `-- monitoring-check.sh
```

---

## Part 1 - VMware Virtual Infrastructure

The infrastructure was created using VMware Workstation Pro 17. The lab contains five virtual machines representing different roles in a production-like architecture.

### VMware Environment

> Add a screenshot of the VMware VM list here.

![VMware VM List Placeholder](screenshots/vmware/vm-list.png)

### VM Roles

| VM | Main Function |
| --- | --- |
| VM1 | Receives user traffic through Nginx and redirects requests to internal services. |
| VM2 | Hosts the containerized Flask analytics application and phpMyAdmin. |
| VM3 | Hosts MySQL and shared NFS storage. |
| VM4 | Filters and routes traffic using pfSense. |
| VM5 | Hosts Prometheus/Grafana and acts as an SSH bastion. |

---

## Part 2 - Network Virtualization and Segmentation

The project uses multiple VMware virtual networks to isolate traffic by function.

> Add the VMware Virtual Network Editor screenshot here.

![Virtual Network Editor Placeholder](screenshots/network/virtual-network-editor.png)

### Network Zones

| VMnet | Zone | Role | Type | Subnet |
| --- | --- | --- | --- | --- |
| VMnet10 | DMZ | User-facing traffic | Host-only | `192.168.10.0/24` |
| VMnet11 | Application | Nginx to Docker communication | Host-only | `192.168.20.0/24` |
| VMnet12 | Management | Administration, monitoring, SSH bastion | Host-only | `192.168.40.0/24` |
| VMnet13 | Database | Docker to MySQL communication | Custom | `192.168.30.0/24` |

### Static IP Addressing Plan

| Machine | VMnet10 / DMZ | VMnet11 / App | VMnet13 / DB | VMnet12 / Mgmt |
| --- | --- | --- | --- | --- |
| `nginx-server` | `192.168.10.10` | `192.168.20.1` | - | `192.168.40.11` |
| `docker-server` | - | `192.168.20.10` | `192.168.30.1` | `192.168.40.12` |
| `mysql-server` | - | - | `192.168.30.10` | `192.168.40.13` |
| `pfsense` | `192.168.10.1` | - | - | - |
| `grafana-server` | - | - | - | `192.168.40.10` |
| Windows Admin | `192.168.10.100` | - | - | `192.168.40.100` |

### Example Netplan Configuration

```yaml
network:
  version: 2
  ethernets:
    ens36:
      addresses: [192.168.10.10/24]
      gateway4: 192.168.10.1
    ens37:
      addresses: [192.168.20.1/24]
    ens40:
      addresses: [192.168.40.11/24]
```

> Add a screenshot of IP verification on all VMs here.

![IP Verification Placeholder](screenshots/network/ip-verification.png)

---

## Part 3 - pfSense Firewall Configuration

pfSense is used as the main firewall and router of the virtual infrastructure.

### pfSense Interfaces

| Interface | Role |
| --- | --- |
| WAN | Internet/NAT access. |
| LAN | DMZ network access. |
| OPT1 / Management | Management network access. |

> Add pfSense dashboard screenshot here.

![pfSense Dashboard Placeholder](screenshots/pfsense/dashboard.png)

### Firewall Policy

The firewall follows a **deny-all by default** approach. Only required traffic is explicitly allowed.

| Interface | Source | Destination | Action |
| --- | --- | --- | --- |
| WAN | Internet | Nginx `:80`, `:443` | Allow |
| LAN | Nginx | Docker `:3000`, `:8080` | Allow |
| LAN | Any | pfSense WebGUI `:80` | Allow |
| LAN | Any | Grafana `:3000` | Allow |
| Management | Any | Node Exporter `:9100` | Allow |
| Any | Any | Any other traffic | Block |

> Add screenshots of LAN and WAN firewall rules here.

![pfSense LAN Rules Placeholder](screenshots/pfsense/firewall-lan-rules.png)

![pfSense WAN Rules Placeholder](screenshots/pfsense/firewall-wan-rules.png)

---

## Part 4 - Service Virtualization

The service layer is composed of an HTTPS reverse proxy, containerized application services, and a MySQL database.

### User Request Flow

> Add request flow diagram here.

![Request Flow Placeholder](docs/diagrams/request-flow.png)

```text
User
  |
  | HTTPS request
  v
pfSense
  |
  | Allowed traffic on port 443
  v
Nginx Reverse Proxy - VM1
  |
  | Proxy pass
  v
Flask Analytics App - VM2
  |
  | SQL queries
  v
MySQL Database - VM3
```

### VM3 - MySQL Database

MySQL is configured to accept database connections only from the Docker server through the database network.

> Add MySQL database verification screenshot here.

![MySQL Verification Placeholder](screenshots/services/mysql-tables.png)

### VM2 - Docker Application Server

The Flask application and phpMyAdmin are deployed with Docker Compose.

> Add Docker Compose status screenshot here.

![Docker Compose Placeholder](screenshots/services/docker-compose-ps.png)

### VM1 - Nginx Reverse Proxy

Nginx is configured as the single entry point for web traffic. It redirects HTTP to HTTPS and proxies traffic to internal services.

```nginx
server {
    listen 80;
    return 301 https://$host$request_uri;
}

server {
    listen 443 ssl;

    ssl_certificate     /etc/ssl/certs/nginx.crt;
    ssl_certificate_key /etc/ssl/private/nginx.key;

    location / {
        proxy_pass http://192.168.20.10:3000;
    }

    location /phpmyadmin/ {
        allow 192.168.10.0/24;
        deny all;
        proxy_pass http://192.168.20.10:8080/;
    }
}
```

> Add Nginx and service status screenshots here.

![Nginx Status Placeholder](screenshots/services/nginx-status.png)

![Service Status Placeholder](screenshots/services/service-status.png)

---

## Part 5 - Storage Virtualization

Storage virtualization is implemented using NFS between VM3 and VM2.

### NFS Shared Storage

VM3 acts as the NFS server and VM2 mounts the shared directory as a local mount point.

```bash
# VM3 - NFS server
sudo nano /etc/exports

/srv/nfs/shared 192.168.30.1(rw,sync,no_subtree_check,no_root_squash)

sudo exportfs -a
sudo systemctl restart nfs-kernel-server
```

```bash
# VM2 - NFS client
sudo mount 192.168.30.10:/srv/nfs/shared /mnt/nfs
```

```text
# Persistent mount example in /etc/fstab
192.168.30.10:/srv/nfs/shared /mnt/nfs nfs defaults 0 0
```

> Add NFS mount verification screenshot here.

![NFS Mount Placeholder](screenshots/services/nfs-mount.png)

### VMware Snapshots

VMware snapshots were created after important milestones to allow quick rollback in case of misconfiguration.

> Add VMware Snapshot Manager screenshot here.

![VMware Snapshot Placeholder](screenshots/vmware/snapshot-manager.png)

---

## Part 6 - Security Implementation

The project applies a defense-in-depth strategy using multiple independent layers of protection.

> Add security layers diagram here.

![Security Layers Placeholder](docs/diagrams/security-layers.png)

### Security Layers

| Layer | Protection |
| --- | --- |
| pfSense Firewall | Perimeter filtering with deny-all default policy. |
| UFW on each VM | Local host-based firewall with source-specific rules. |
| SSL/TLS | HTTPS encryption using an OpenSSL self-signed certificate. |
| Network Isolation | Segmentation through separated VMware VMnets. |
| MySQL Access Control | Database accessible only from VM2. |
| SSH Bastion Host | Single administrative entry point through VM5. |

### UFW Local Firewall

Each Ubuntu VM allows only the ports required for its role and only from authorized source IP addresses.

> Add UFW status screenshot here.

![UFW Status Placeholder](screenshots/security/ufw-status.png)

### SSL/TLS HTTPS

A self-signed RSA certificate is generated with OpenSSL. HTTP traffic is automatically redirected to HTTPS through Nginx.

> Add SSL certificate screenshot here.

![SSL Certificate Placeholder](screenshots/security/ssl-certificate.png)

### SSH Bastion Host

VM5 is used as the only SSH entry point. Internal VMs are accessed through SSH ProxyJump using Ed25519 key-based authentication.

```text
Windows Admin
     |
     | SSH Ed25519 key
     v
VM5 - Bastion Host
     |
     | ProxyJump
     v
VM1 / VM2 / VM3
```

> Add SSH bastion connection screenshot here.

![SSH Bastion Placeholder](screenshots/security/ssh-bastion.png)

---

## Part 7 - Monitoring with Prometheus and Grafana

The monitoring stack collects and visualizes system metrics from all Linux VMs.

> Add monitoring pipeline diagram here.

![Monitoring Pipeline Placeholder](docs/diagrams/monitoring-pipeline.png)

### Monitoring Components

| Component | Port | Role |
| --- | --- | --- |
| Node Exporter | `9100` | Exposes CPU, RAM, disk, and network metrics from each VM. |
| Prometheus | `9090` | Scrapes metrics every 15 seconds. |
| Grafana | `3000` | Displays dashboards and visualizations. |

### Prometheus Target Verification

> Add Prometheus targets screenshot here.

![Prometheus Targets Placeholder](screenshots/monitoring/prometheus-targets.png)

### Grafana Dashboards

> Add Grafana dashboard screenshots here.

![Grafana VM2 Placeholder](screenshots/monitoring/grafana-vm2.png)

![Grafana VM3 Placeholder](screenshots/monitoring/grafana-vm3.png)

---

## Part 8 - Big Data Analytics Application

A Flask-based Big Data analytics dashboard was developed and deployed on VM2.

### Big Data Justification

| Dimension | Application in the Project |
| --- | --- |
| Volume | Continuous transaction generation in MySQL. |
| Velocity | One transaction inserted every second by a Python thread. |
| Variety | Multiple dimensions: product, quantity, amount, region, and status. |

### Application Architecture

> Add Big Data pipeline diagram here.

![Big Data Pipeline Placeholder](docs/diagrams/big-data-pipeline.png)

```text
Python Data Generator
        |
        v
MySQL Transactions Table
        |
        v
Flask REST APIs
        |
        v
Chart.js Real-Time Dashboard
        |
        v
Anomaly Detection Module
```

### Application Features

| Feature | Description |
| --- | --- |
| Transaction generator | Inserts simulated transactions continuously. |
| REST APIs | Provides aggregated data to the dashboard. |
| Dashboard | Displays KPIs, revenue, product statistics, regional sales, and status rates. |
| Auto refresh | Updates charts every few seconds. |
| Anomaly detection | Detects high-value transactions using statistical thresholding. |

### Anomaly Detection Query

```sql
SELECT t.id, p.nom, t.montant, t.region, t.created_at
FROM transactions t
JOIN produits p ON t.produit_id = p.id
WHERE t.montant > (
    SELECT AVG(montant) + 2 * STDDEV(montant)
    FROM transactions
)
ORDER BY t.created_at DESC
LIMIT 10;
```

> Add analytics dashboard screenshots here.

![Analytics Dashboard Placeholder](screenshots/analytics/dashboard-overview.png)

![Analytics KPIs Placeholder](screenshots/analytics/kpis.png)

![Analytics Anomalies Placeholder](screenshots/analytics/anomalies.png)

---

## Validation and Testing

The infrastructure was validated using connectivity tests, service checks, firewall verification, and monitoring dashboards.

| Test | Expected Result | Status |
| --- | --- | --- |
| Inter-VM ping tests | Authorized zones communicate successfully. | Completed |
| pfSense rules | Unauthorized traffic is blocked. | Completed |
| Nginx HTTPS access | Web traffic is redirected to HTTPS. | Completed |
| Docker containers | Flask and phpMyAdmin containers are running. | Completed |
| MySQL access | Database is reachable only from VM2. | Completed |
| NFS mount | VM2 can mount VM3 shared storage. | Completed |
| UFW rules | Only required ports are allowed. | Completed |
| SSH bastion | Internal VMs are accessed through VM5. | Completed |
| Prometheus targets | Metrics endpoints are up. | Completed |
| Grafana dashboards | VM metrics are displayed in real time. | Completed |
| Analytics dashboard | Transactions, KPIs, and anomalies are displayed. | Completed |

> Add connectivity test screenshot here.

![Connectivity Tests Placeholder](screenshots/network/connectivity-tests.png)

---

## Security Notes

This repository should not contain sensitive data.

Do not commit:

- Private SSH keys.
- Real passwords.
- pfSense admin credentials.
- MySQL root passwords.
- `.env` files.
- SSL private keys.
- Terraform state files, if added later.
- Local machine paths.
- Logs containing credentials or internal tokens.

Use placeholders such as:

```env
MYSQL_ROOT_PASSWORD=<MYSQL_ROOT_PASSWORD>
MYSQL_USER=<MYSQL_USER>
MYSQL_PASSWORD=<MYSQL_PASSWORD>
GRAFANA_ADMIN_PASSWORD=<GRAFANA_ADMIN_PASSWORD>
PFSENSE_ADMIN_PASSWORD=<PFSENSE_ADMIN_PASSWORD>
```

---

## Future Improvements

Possible improvements for future versions:

- Replace self-signed SSL with a trusted internal CA.
- Add automated deployment scripts with Ansible.
- Add centralized logging with Loki or the ELK stack.
- Add IDS/IPS functionality with Suricata or Snort on pfSense.
- Add alerting rules in Prometheus Alertmanager.
- Create a full CI/CD pipeline for the Flask application.
- Add backup automation for MySQL and NFS data.
- Export Grafana dashboards as JSON files.
- Add automated security scanning for Docker images.
- Add a complete disaster recovery procedure.

---

## Author

**Ahmed Elrhorba**  
Master SITBD  
Faculte des Sciences et Techniques de Tanger  
Universite Abdelmalek Essaadi

---

## Conclusion

This project demonstrates the design and deployment of a secure virtualized infrastructure using network segmentation, pfSense firewalling, containerized services, shared storage, HTTPS, SSH bastion access, monitoring, and real-time analytics.

The final infrastructure reflects core principles used in modern production environments: isolation, controlled exposure, service separation, observability, and defense in depth.
