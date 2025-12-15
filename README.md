# Docker Monitoring Stack (Prometheus + Grafana)

A complete, containerized monitoring solution using **Prometheus** for metrics collection, **Grafana** for visualization, and **Node Exporter** for hardware and OS metrics. This stack is designed to be deployed quickly using Docker Compose.

## 📂 Architecture

- **Prometheus**: Time-series database that scrapes metrics from services.
- **Grafana**: Dashboarding tool to visualize data stored in Prometheus.
- **Node Exporter**: Exposes hardware and OS metrics (\*nix kernels).

## 🚀 Getting Started

### Prerequisites

- Docker
- Docker Compose

### Installation & Run

1. Clone the repository:
   ```bash
   git clone [https://github.com/YOUR_USERNAME/docker-monitoring-stack.git](https://github.com/YOUR_USERNAME/docker-monitoring-stack.git)
   cd docker-monitoring-stack
   ```
