# Observability Stack

A complete observability stack with OpenTelemetry, Prometheus, Grafana, and Loki, deployed on AWS using Terraform.

![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=for-the-badge&logo=prometheus&logoColor=white)
![Grafana](https://img.shields.io/badge/Grafana-F46800?style=for-the-badge&logo=grafana&logoColor=white)
![OpenTelemetry](https://img.shields.io/badge/OpenTelemetry-000000?style=for-the-badge&logo=opentelemetry&logoColor=white)
![Terraform](https://img.shields.io/badge/Terraform-7B42BC?style=for-the-badge&logo=terraform&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-232F3E?style=for-the-badge&logo=amazonwebservices&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)

## Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                         AWS Cloud                                │
│  ┌───────────────────────────────────────────────────────────┐  │
│  │                      VPC (10.0.0.0/16)                    │  │
│  │  ┌─────────────────────────────────────────────────────┐  │  │
│  │  │               Public Subnet (10.0.1.0/24)           │  │  │
│  │  │  ┌───────────────────────────────────────────────┐  │  │  │
│  │  │  │              EC2 Instance                     │  │  │  │
│  │  │  │  ┌─────────────┐    ┌─────────────┐          │  │  │  │
│  │  │  │  │ Prometheus  │───▶│   Grafana   │          │  │  │  │
│  │  │  │  │   :9090     │    │    :3000    │          │  │  │  │
│  │  │  │  └─────────────┘    └─────────────┘          │  │  │  │
│  │  │  │  ┌─────────────┐    ┌─────────────┐          │  │  │  │
│  │  │  │  │    Loki     │───▶│    OTel     │          │  │  │  │
│  │  │  │  │   :3100     │    │ :4317/4318  │          │  │  │  │
│  │  │  │  └─────────────┘    └─────────────┘          │  │  │  │
│  │  │  └───────────────────────────────────────────────┘  │  │  │
│  │  └─────────────────────────────────────────────────────┘  │  │
│  └───────────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────┘
```

## Stack Components

| Component | Port | Description |
|-----------|------|-------------|
| Prometheus | 9090 | Metrics collection and storage |
| Grafana | 3000 | Visualization and dashboards |
| Loki | 3100 | Log aggregation |
| OpenTelemetry Collector | 4317/4318 | Telemetry data collection (gRPC/HTTP) |
| Portainer | 9000 | Container management UI |
| Nginx | 80/443 | Reverse proxy with SSL |

## Prerequisites

- AWS Account with appropriate permissions
- Terraform >= 1.0
- Docker and Docker Compose
- AWS CLI configured

## Quick Start

### 1. Clone the repository

```bash
git clone https://github.com/salles-anderson/observability-stack.git
cd observability-stack
```

### 2. Deploy Infrastructure with Terraform

```bash
cd terraform
terraform init
terraform plan
terraform apply
```

### 3. Connect to EC2 and Start Services

```bash
ssh -i your-key.pem ubuntu@<ec2-public-ip>
docker-compose up -d
```

### 4. Access Services

- **Grafana**: http://<ec2-ip>:3000 (admin/admin)
- **Prometheus**: http://<ec2-ip>:9090
- **Portainer**: http://<ec2-ip>:9000

## Project Structure

```
.
├── docker-compose.yaml          # Main compose file
├── terraform/
│   ├── main.tf                  # AWS resources (VPC, EC2, SG)
│   ├── variables.tf             # Input variables
│   └── provider.tf              # AWS provider config
├── prometheus/
│   └── config/
│       └── prometheus.yml       # Prometheus configuration
├── grafana/
│   └── config/
│       └── grafana.ini          # Grafana settings
├── loki/
│   └── config/
│       └── loki-config.yaml     # Loki configuration
├── opentelemetry/
│   └── config/
│       └── otel-collector-config.yaml  # OTel collector config
└── nginx/
    └── nginx.conf               # Reverse proxy config
```

## Monitoring Your Applications

### Send Metrics to Prometheus

```yaml
scrape_configs:
  - job_name: 'my-app'
    static_configs:
      - targets: ['app-host:8080']
```

### Send Traces to OpenTelemetry

```
OTEL_EXPORTER_OTLP_ENDPOINT=http://<ec2-ip>:4317
```

### Send Logs to Loki

```
http://<ec2-ip>:3100/loki/api/v1/push
```

## Security Considerations

- Change default passwords before production use
- Restrict security group rules to specific IPs
- Enable SSL/TLS for all services
- Use AWS Secrets Manager for sensitive data

## Author

**Anderson Sales** - DevOps Cloud Engineer

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/salesanderson)
