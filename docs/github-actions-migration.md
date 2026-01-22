# GitLab to GitHub Actions Migration Guide

This document describes the migration from GitLab CI/CD to GitHub Actions for the HaganiFi Ansible automation.

## Overview

The migration transforms a single monolithic GitLab pipeline into multiple path-triggered GitHub Actions workflows, enabling:

- **Selective deployments**: Only deploy components that changed
- **Faster feedback**: Component-specific linting and testing
- **Better visibility**: Separate workflow runs per component
- **Easier maintenance**: Isolated workflow files

## Key Differences

| Feature | GitLab CI | GitHub Actions |
|---------|-----------|----------------|
| Config file | `.gitlab-ci.yml` | `.github/workflows/*.yml` |
| Secrets | CI/CD Variables | Repository Secrets |
| Runners | GitLab Runner | Self-hosted runner |
| Artifacts | Job artifacts | Actions artifacts |
| Path filtering | `only.changes` | `on.push.paths` |
| Manual jobs | `when: manual` | `workflow_dispatch` |
| Environments | Environments | Environments (optional) |

## Architecture Changes

### Before: Monolithic Pipeline

```
.gitlab-ci.yml
├── lint (all code)
├── plan (full site.yml --check)
└── apply (full site.yml)
```

### After: Component Workflows

```
.github/workflows/
├── lint.yml              → All YAML changes
├── deploy-common.yml     → roles/common/**
├── deploy-swarm-cluster.yml → roles/docker_swarm_*/**
├── deploy-portainer.yml  → roles/portainer_deploy/**
├── deploy-traefik.yml    → roles/traefik_deploy/**
├── deploy-netbox.yml     → roles/netbox_deploy/**
├── deploy-observability.yml → roles/observability_deploy/**
├── deploy-all.yml        → Manual full deployment
└── bootstrap-host.yml    → Manual new host setup
```

## Playbook Restructuring

### Before: Monolithic Playbooks

```
playbooks/
├── site.yml              # Imports docker_swarm.yml
├── docker_swarm.yml      # Everything: disk, NFS, swarm, ALL services
└── bootstrap.yml
```

### After: Component Playbooks

```
playbooks/
├── site.yml              # Master orchestrator (imports all)
├── common.yml            # Base configuration
├── swarm-cluster.yml     # Infrastructure only (no services)
├── portainer.yml         # Portainer CE
├── traefik.yml           # Traefik reverse proxy
├── netbox.yml            # Netbox DCIM/IPAM
├── observability.yml     # PLG stack
├── bootstrap.yml         # New host setup
└── utilities/
    └── netbox-add-vm.yml # Add VMs to Netbox
```

## Workflow Patterns

### Path-Based Triggers

Each component workflow triggers only when relevant files change:

```yaml
on:
  pull_request:
    paths:
      - 'roles/traefik_deploy/**'
      - 'playbooks/traefik.yml'
  push:
    branches: [main]
    paths:
      - 'roles/traefik_deploy/**'
      - 'playbooks/traefik.yml'
```

### PR → Dry-Run, Merge → Apply

```yaml
jobs:
  plan:
    if: github.event_name == 'pull_request'
    # ansible-playbook --check --diff

  apply:
    if: github.ref == 'refs/heads/main' && github.event_name == 'push'
    # ansible-playbook (actual deployment)
```

### Manual Deployments

```yaml
on:
  workflow_dispatch:
    inputs:
      dry_run:
        description: 'Run in check mode'
        type: boolean
        default: false
```

## Secret Migration

### GitLab CI/CD Variables → GitHub Secrets

| GitLab Variable | GitHub Secret |
|-----------------|---------------|
| `KRENKO_SSH_PRIVATE_KEY` | `SSH_PRIVATE_KEY` |
| `NETBOX_TOKEN` | `NETBOX_TOKEN` |
| `CF_DNS_API_TOKEN` | `CF_DNS_API_TOKEN` |
| `TRAEFIK_DASHBOARD_USER` | `TRAEFIK_DASHBOARD_USER` |
| `TRAEFIK_DASHBOARD_PASSWORD` | `TRAEFIK_DASHBOARD_PASSWORD` |
| `NETBOX_DB_PASSWORD` | `NETBOX_DB_PASSWORD` |
| `NETBOX_REDIS_PASSWORD` | `NETBOX_REDIS_PASSWORD` |
| `NETBOX_SECRET_KEY` | `NETBOX_SECRET_KEY` |
| `NETBOX_API_TOKEN_PEPPER` | `NETBOX_API_TOKEN_PEPPER` |
| `NETBOX_SUPERUSER_*` | `NETBOX_SUPERUSER_*` |
| `GRAFANA_ADMIN_PASSWORD` | `GRAFANA_ADMIN_PASSWORD` |
| `UNPOLLER_UNIFI_*` | `UNPOLLER_UNIFI_*` |
| `PVE_API_*` | `PVE_API_*` |

## Self-Hosted Runner Setup

### Requirements

- Ubuntu 24.04 LXC container on Proxmox
- Docker installed (for local testing)
- Network access to managed hosts

### Installation

```bash
# Create runner user
useradd -m -s /bin/bash runner
usermod -aG docker runner

# Download runner
cd /home/runner
curl -o actions-runner-linux-x64.tar.gz -L \
  https://github.com/actions/runner/releases/latest/download/actions-runner-linux-x64-2.XXX.X.tar.gz
tar xzf actions-runner-linux-x64.tar.gz

# Configure (get token from GitHub → Settings → Actions → Runners)
./config.sh --url https://github.com/haganifi/ansible --token <TOKEN>

# Install as service
sudo ./svc.sh install
sudo ./svc.sh start
```

## Composite Action

The `ansible-setup` composite action replaces repeated setup steps:

```yaml
- uses: ./.github/actions/ansible-setup
  with:
    ssh_private_key: ${{ secrets.SSH_PRIVATE_KEY }}
    netbox_token: ${{ secrets.NETBOX_TOKEN }}
```

This action:
1. Sets up Python 3.11
2. Installs Ansible and dependencies
3. Installs Ansible collections
4. Configures SSH key
5. Sets NETBOX_TOKEN environment variable
6. Creates cache directories
7. Validates inventory

## Common Operations

### Trigger Specific Deployment

```bash
# Via GitHub CLI
gh workflow run deploy-traefik.yml

# With dry-run
gh workflow run deploy-traefik.yml -f dry_run=true
```

### View Workflow Runs

```bash
gh run list
gh run view <run-id> --log
```

### Re-run Failed Workflow

```bash
gh run rerun <run-id>
```

## Rollback Procedures

### Revert Deployment

```bash
# Revert the problematic commit
git revert <commit-sha>
git push origin main
# This triggers a new deployment with reverted code
```

### Manual Rollback

```bash
# Trigger deploy-all with a previous commit
git checkout <previous-commit>
gh workflow run deploy-all.yml
```

## Troubleshooting

### Workflow Not Triggering

1. Check path filters match your changes
2. Verify branch protection allows the action
3. Check workflow syntax with `actionlint`

### Self-Hosted Runner Offline

```bash
# On runner host
sudo ./svc.sh status
sudo ./svc.sh start

# Check logs
journalctl -u actions.runner.<repo>.<runner-name>
```

### Secrets Not Available

1. Verify secret names match exactly (case-sensitive)
2. Check secrets are repository secrets, not environment secrets
3. Ensure workflow has permission to access secrets
