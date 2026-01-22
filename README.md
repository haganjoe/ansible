# HaganiFi Ansible Automation

[![Lint](https://github.com/haganifi/ansible/actions/workflows/lint.yml/badge.svg)](https://github.com/haganifi/ansible/actions/workflows/lint.yml)

Infrastructure as Code for the HaganiFi homelab using Ansible and GitHub Actions.

## 🏗️ Infrastructure Overview

| Component | Details |
|-----------|---------|
| **Hypervisor** | Proxmox VE 9.1.4 (2 nodes) |
| **Container Orchestration** | Docker Swarm (1 manager, 2 workers) |
| **Reverse Proxy** | Traefik v3 with Cloudflare DNS challenge |
| **IPAM/DCIM** | Netbox (provides dynamic Ansible inventory) |
| **Observability** | Prometheus, Loki, Grafana (PLG Stack) |
| **DNS** | Technitium DNS (2 servers) |
| **Networking** | UniFi (UDM SE, USW Pro HD 24) |

## 📁 Repository Structure

```
ansible/
├── .github/
│   ├── actions/ansible-setup/  # Composite action for Ansible environment
│   └── workflows/              # GitHub Actions workflows
├── playbooks/
│   ├── site.yml                # Master playbook (imports all)
│   ├── common.yml              # Base configuration
│   ├── swarm-cluster.yml       # Docker Swarm infrastructure
│   ├── portainer.yml           # Portainer CE
│   ├── traefik.yml             # Traefik reverse proxy
│   ├── netbox.yml              # Netbox DCIM/IPAM
│   ├── observability.yml       # PLG stack
│   └── utilities/              # Utility playbooks
├── roles/                      # Ansible roles
├── inventory/                  # Inventory configuration
├── vars/examples/              # Example variable files
└── docs/                       # Documentation
```

## 🚀 Quick Start

### Prerequisites

- Python 3.11+
- Ansible 2.15+
- Access to target hosts via SSH

### Local Development

```bash
# Clone repository
git clone https://github.com/haganifi/ansible.git
cd ansible

# Install dependencies
pip install ansible ansible-lint yamllint pynetbox

# Install Ansible collections
ansible-galaxy collection install -r requirements.yml

# Set Netbox token for dynamic inventory
export NETBOX_TOKEN="your-token-here"

# Verify inventory
ansible-inventory --list

# Run linting
ansible-lint playbooks/

# Dry-run a playbook
ansible-playbook playbooks/traefik.yml --check --diff
```

## 🔄 CI/CD Pipeline

This repository uses **path-based GitHub Actions workflows** for selective deployments:

| Workflow | Triggers | Description |
|----------|----------|-------------|
| `lint.yml` | All YAML changes | Linting and syntax checks |
| `deploy-common.yml` | `roles/common/**` | Base configuration |
| `deploy-swarm-cluster.yml` | `roles/docker_swarm_*/**` | Swarm infrastructure |
| `deploy-portainer.yml` | `roles/portainer_deploy/**` | Portainer CE |
| `deploy-traefik.yml` | `roles/traefik_deploy/**` | Traefik reverse proxy |
| `deploy-netbox.yml` | `roles/netbox_deploy/**` | Netbox DCIM/IPAM |
| `deploy-observability.yml` | `roles/observability_deploy/**` | PLG stack |
| `deploy-all.yml` | Manual only | Full infrastructure |
| `bootstrap-host.yml` | Manual only | New host setup |

### Workflow Pattern

1. **Pull Request**: Runs `--check --diff` (dry-run)
2. **Merge to main**: Deploys changes
3. **Manual dispatch**: On-demand deployment with optional dry-run

## 🔐 Secrets Configuration

All secrets are stored as GitHub repository secrets. See [docs/secret-setup.md](docs/secret-setup.md) for detailed setup instructions.

### Required Secrets

| Secret | Used By |
|--------|---------|
| `SSH_PRIVATE_KEY` | All workflows |
| `NETBOX_TOKEN` | All workflows (inventory) |
| `CF_DNS_API_TOKEN` | Traefik |
| `TRAEFIK_DASHBOARD_*` | Traefik |
| `NETBOX_*` | Netbox |
| `GRAFANA_ADMIN_PASSWORD` | Observability |
| `UNPOLLER_UNIFI_*` | Observability |
| `PVE_API_*` | Observability |

## 📖 Documentation

- [Secret Configuration Guide](docs/secret-setup.md)
- [GitHub Actions Migration Guide](docs/github-actions-migration.md)

## 🛠️ Common Tasks

### Deploy Specific Component

```bash
# Via GitHub CLI
gh workflow run deploy-traefik.yml

# With dry-run
gh workflow run deploy-traefik.yml -f dry_run=true
```

### Add New Host

1. Run bootstrap workflow:
   ```bash
   gh workflow run bootstrap-host.yml -f target_host=10.0.100.99
   ```
2. Add host to Netbox inventory
3. Run appropriate deployment workflow

### View Workflow Status

```bash
gh run list
gh run view <run-id> --log
```

## 📊 Network Topology

```
Internet
    │
    ▼
┌─────────────────────┐
│ HFi-FW-Dream-01     │ 10.0.1.1 (UDM SE)
└─────────┬───────────┘
          │
          ▼
┌─────────────────────┐
│ HFi-SW-ProHD-01     │ 10.0.1.10 (USW Pro HD 24)
└─────────┬───────────┘
          │
    ┌─────┴─────┬─────────────┬─────────────┐
    ▼           ▼             ▼             ▼
┌────────┐ ┌────────┐   ┌──────────┐  ┌──────────┐
│ VLAN 10│ │ VLAN 50│   │ VLAN 100 │  │ VLAN 30  │
│ Mgmt   │ │ Storage│   │ Prod VMs │  │ Services │
└────────┘ └────────┘   └──────────┘  └──────────┘
```

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Make changes and test locally
4. Submit a pull request
5. CI will run linting and dry-run

## 📜 License

This project is open source and available for community reference.

---

**Maintained by HaganiFi** | [GitHub](https://github.com/haganifi)
