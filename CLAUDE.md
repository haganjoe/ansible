# CLAUDE.md - Ansible GitOps Migration Master Plan

> **Purpose**: This document serves as the authoritative specification for migrating the HaganiFi Ansible infrastructure from GitLab CI/CD to GitHub Actions. Claude Code should use this as the primary reference when implementing changes.

---

## Table of Contents

1. [Project Overview](#1-project-overview)
2. [Current State Analysis](#2-current-state-analysis)
3. [Target Architecture](#3-target-architecture)
4. [Migration Phases](#4-migration-phases)
5. [Directory Structure Specification](#5-directory-structure-specification)
6. [Workflow Specifications](#6-workflow-specifications)
7. [Secret Management Strategy](#7-secret-management-strategy)
8. [Playbook Refactoring Plan](#8-playbook-refactoring-plan)
9. [Reusable Components](#9-reusable-components)
10. [Testing Strategy](#10-testing-strategy)
11. [Documentation Requirements](#11-documentation-requirements)
12. [Rollback Procedures](#12-rollback-procedures)
13. [Future Considerations](#13-future-considerations)

---

## 1. Project Overview

### 1.1 Mission Statement

Migrate the HaganiFi homelab Ansible automation from self-hosted GitLab CI/CD to GitHub Actions while:
- Maintaining a **public repository** for community benefit
- Implementing **path-based triggers** for efficient CI/CD
- Splitting monolithic playbooks into **component-based workflows**
- Establishing **clean variable/secret patterns** that others can easily replicate

### 1.2 Infrastructure Context

| Component | Details |
|-----------|---------|
| **Hypervisor** | Proxmox VE 9.1.4 (2 nodes: hfi-server-01, hfi-server-02) |
| **Container Orchestration** | Docker Swarm (1 manager, 2 workers) |
| **Reverse Proxy** | Traefik v3 with Cloudflare DNS challenge |
| **IPAM/DCIM** | Netbox (provides dynamic Ansible inventory) |
| **Observability** | Prometheus, Loki, Grafana (PLG Stack) |
| **DNS** | Technitium DNS (hfi-dns-01, hfi-dns-02) |
| **Networking** | UniFi (UDM SE, USW Pro HD 24, U7 Pro Max APs) |
| **NAS** | UniFi UNAS-PRO (NFS server at 10.0.50.10) |

### 1.3 Network Topology

```
Internet
    │
    ▼
┌─────────────────────┐
│ HFi-FW-Dream-01     │ 10.0.1.1 (UDM SE)
│ (UniFi Gateway)     │
└─────────┬───────────┘
          │
          ▼
┌─────────────────────┐
│ HFi-SW-ProHD-01     │ 10.0.1.10 (USW Pro HD 24)
│ (Core Switch)       │
└─────────┬───────────┘
          │
    ┌─────┴─────┬─────────────┬─────────────┐
    │           │             │             │
    ▼           ▼             ▼             ▼
┌────────┐ ┌────────┐   ┌──────────┐  ┌──────────┐
│ VLAN 10│ │ VLAN 50│   │ VLAN 100 │  │ VLAN 30  │
│ Mgmt   │ │ Storage│   │ Prod VMs │  │ Services │
└────────┘ └────────┘   └──────────┘  └──────────┘
    │           │             │
    ▼           ▼             ▼
 Proxmox    UNAS-PRO      Docker Swarm
 10.0.10.x  10.0.50.10    10.0.100.50-52
```

### 1.4 Managed Hosts

| Hostname | IP Address | Role | Group |
|----------|------------|------|-------|
| hfi-swarm-mgr-01 | 10.0.100.50 | Swarm Manager | managers, docker_swarm |
| hfi-swarm-wrk-01 | 10.0.100.51 | Swarm Worker (Storage) | workers, docker_swarm |
| hfi-swarm-wrk-02 | 10.0.100.52 | Swarm Worker | workers, docker_swarm |
| hfi-dns-01 | 10.0.100.10 | Primary DNS | dns_servers |
| hfi-dns-02 | 10.0.100.11 | Secondary DNS | dns_servers |
| HFi-RN-Cloud-01 | 204.152.219.170 | Cloud VPS (RackNerd) | cloud_vms |

---

## 2. Current State Analysis

### 2.1 Existing GitLab CI/CD Pipeline

**File**: `.gitlab-ci.yml`

```yaml
stages:
  - lint
  - plan
  - apply
```

**Current Flow**:
1. **lint** (MR + main): `ansible-lint` + syntax check
2. **plan** (MR only): `ansible-playbook --check --diff` (dry-run)
3. **apply** (main, manual): Full deployment

**Problems Identified**:

| Issue | Impact | Solution |
|-------|--------|----------|
| 16 secrets passed as `-e` flags | Hard to maintain, duplicated between stages | Use environment files + GitHub secrets |
| Single `site.yml` runs everything | No selective deployment, slow feedback | Split into component playbooks |
| No path-based filtering | All changes trigger full pipeline | Implement `paths` triggers per workflow |
| Mixed concerns in one pipeline | Can't deploy just Traefik without running Swarm init | Separate workflow files |

### 2.2 Current Playbook Structure

```
playbooks/
├── site.yml              # Master orchestrator (imports docker_swarm.yml)
├── docker_swarm.yml      # Monolithic: disk → NFS → swarm → all services
├── bootstrap.yml         # New host initialization
└── netbox_add_vm.yml     # Utility: Add VMs to Netbox
```

**`docker_swarm.yml` Execution Order** (current monolith):
1. `disk_mount` role → all docker_swarm hosts
2. `mount_nfs` role → all docker_swarm hosts
3. `docker_swarm_init` role → managers[0]
4. `docker_swarm_manager_join` role → additional managers
5. `docker_swarm_worker_join` role → workers
6. `portainer_deploy` role → managers[0]
7. `traefik_deploy` role → managers[0]
8. `netbox_deploy` role → managers[0]
9. `observability_deploy` role → managers[0]

### 2.3 Current Secret Inventory

| Secret Name | Used By | Type |
|-------------|---------|------|
| `KRENKO_SSH_PRIVATE_KEY` | All playbooks | SSH key (file) |
| `NETBOX_TOKEN` | Dynamic inventory | API token |
| `CF_DNS_API_TOKEN` | Traefik | Cloudflare API |
| `TRAEFIK_DASHBOARD_USER` | Traefik | Username |
| `TRAEFIK_DASHBOARD_PASSWORD` | Traefik | Password |
| `NETBOX_DB_PASSWORD` | Netbox | Database credential |
| `NETBOX_REDIS_PASSWORD` | Netbox | Cache credential |
| `NETBOX_SECRET_KEY` | Netbox | Django secret (50+ chars) |
| `NETBOX_API_TOKEN_PEPPER` | Netbox | API security (50+ chars) |
| `NETBOX_SUPERUSER_USERNAME` | Netbox | Admin user |
| `NETBOX_SUPERUSER_PASSWORD` | Netbox | Admin password |
| `NETBOX_SUPERUSER_EMAIL` | Netbox | Admin email |
| `GRAFANA_ADMIN_PASSWORD` | Observability | Grafana admin |
| `UNPOLLER_UNIFI_USER` | Observability | UniFi API user |
| `UNPOLLER_UNIFI_PASS` | Observability | UniFi API password |
| `PVE_API_USER` | Observability | Proxmox user |
| `PVE_API_TOKEN_NAME` | Observability | Proxmox token ID |
| `PVE_API_TOKEN_VALUE` | Observability | Proxmox token secret |

### 2.4 Current Roles Directory

```
roles/
├── common/                    # Base packages, timezone, NTP
├── disk_mount/                # Secondary disk setup
├── mount_nfs/                 # NFS client configuration
├── docker_swarm_init/         # Swarm initialization
├── docker_swarm_manager_join/ # Manager node join
├── docker_swarm_worker_join/  # Worker node join
├── portainer_deploy/          # Portainer CE stack
├── traefik_deploy/            # Traefik reverse proxy
├── netbox_deploy/             # Netbox DCIM/IPAM
└── observability_deploy/      # PLG stack (Prometheus, Loki, Grafana)
```

---

## 3. Target Architecture

### 3.1 GitHub Actions Workflow Structure

```
.github/
├── actions/
│   └── ansible-setup/
│       └── action.yml           # Composite action for Ansible environment
├── workflows/
│   ├── _lint.yml                # Reusable: Linting workflow
│   ├── _ansible-run.yml         # Reusable: Ansible execution workflow
│   ├── lint.yml                 # Trigger: PR linting
│   ├── deploy-common.yml        # Deploy: Base configuration
│   ├── deploy-swarm-cluster.yml # Deploy: Swarm init/join only
│   ├── deploy-portainer.yml     # Deploy: Portainer stack
│   ├── deploy-traefik.yml       # Deploy: Traefik stack
│   ├── deploy-netbox.yml        # Deploy: Netbox stack
│   ├── deploy-observability.yml # Deploy: PLG stack
│   ├── deploy-all.yml           # Deploy: Full site.yml (manual)
│   └── bootstrap-host.yml       # Utility: New host setup
└── CODEOWNERS                   # Require approval for workflow changes
```

### 3.2 Refactored Playbook Structure

```
playbooks/
├── site.yml                     # Master orchestrator (unchanged behavior)
├── common.yml                   # Base configuration only
├── swarm-cluster.yml            # Swarm init + node joins (no services)
├── portainer.yml                # Portainer deployment
├── traefik.yml                  # Traefik deployment
├── netbox.yml                   # Netbox deployment
├── observability.yml            # PLG stack deployment
├── bootstrap.yml                # New host initialization
└── utilities/
    └── netbox-add-vm.yml        # Add VMs to Netbox
```

### 3.3 Path-Based Trigger Mapping

| Workflow | Triggered By Paths |
|----------|-------------------|
| `lint.yml` | `**.yml`, `**.yaml`, `roles/**`, `playbooks/**` |
| `deploy-common.yml` | `roles/common/**`, `playbooks/common.yml`, `group_vars/all.yml` |
| `deploy-swarm-cluster.yml` | `roles/docker_swarm_*/**`, `roles/disk_mount/**`, `roles/mount_nfs/**` |
| `deploy-portainer.yml` | `roles/portainer_deploy/**`, `playbooks/portainer.yml` |
| `deploy-traefik.yml` | `roles/traefik_deploy/**`, `playbooks/traefik.yml` |
| `deploy-netbox.yml` | `roles/netbox_deploy/**`, `playbooks/netbox.yml` |
| `deploy-observability.yml` | `roles/observability_deploy/**`, `playbooks/observability.yml` |
| `deploy-all.yml` | Manual trigger only (`workflow_dispatch`) |

### 3.4 Workflow Execution Flow

```
┌─────────────────────────────────────────────────────────────────┐
│                    Pull Request Created                          │
└─────────────────────────────────────────────────────────────────┘
                                │
                                ▼
┌─────────────────────────────────────────────────────────────────┐
│  lint.yml                                                        │
│  ├── ansible-lint                                                │
│  ├── yamllint                                                    │
│  └── ansible-playbook --syntax-check                            │
└─────────────────────────────────────────────────────────────────┘
                                │
                                ▼
┌─────────────────────────────────────────────────────────────────┐
│  deploy-<component>.yml (dry-run)                                │
│  └── ansible-playbook --check --diff                            │
└─────────────────────────────────────────────────────────────────┘
                                │
                                ▼ (PR Merged to main)
┌─────────────────────────────────────────────────────────────────┐
│  deploy-<component>.yml (apply)                                  │
│  └── ansible-playbook (actual execution)                        │
│  └── Requires: environment approval (optional)                  │
└─────────────────────────────────────────────────────────────────┘
```

---

## 4. Migration Phases

### Phase 1: Repository Setup (Week 1)

**Tasks**:
- [ ] Create new GitHub repository `haganifi/ansible`
- [ ] Configure repository settings:
  - [ ] Branch protection on `main` (require PR, require status checks)
  - [ ] Enable "Require approval for first-time contributors"
  - [ ] Set default branch to `main`
- [ ] Create GitHub repository secrets (see Section 7)
- [ ] Create self-hosted runner infrastructure (LXC on Proxmox)
- [ ] Import code from GitLab (without `.gitlab-ci.yml`)

**Deliverables**:
- GitHub repository with all Ansible code
- Self-hosted runner operational
- All secrets configured

### Phase 2: Composite Action Development (Week 1-2)

**Tasks**:
- [ ] Create `.github/actions/ansible-setup/action.yml`
- [ ] Test action in isolation
- [ ] Document inputs/outputs

**Deliverables**:
- Reusable composite action for Ansible environment setup

### Phase 3: Lint Workflow (Week 2)

**Tasks**:
- [ ] Create `.github/workflows/lint.yml`
- [ ] Configure to run on all PRs
- [ ] Add yamllint configuration (`.yamllint.yml`)
- [ ] Verify ansible-lint rules (`.ansible-lint`)

**Deliverables**:
- Working lint workflow on PRs

### Phase 4: Playbook Refactoring (Week 2-3)

**Tasks**:
- [ ] Split `docker_swarm.yml` into component playbooks
- [ ] Create individual playbook files (see Section 8)
- [ ] Update `site.yml` to import new playbooks
- [ ] Test each playbook in isolation

**Deliverables**:
- Refactored playbook structure
- Each component independently deployable

### Phase 5: Component Workflows (Week 3-4)

**Tasks**:
- [ ] Create deployment workflow for each component
- [ ] Implement path-based triggers
- [ ] Add dry-run on PR, apply on merge pattern
- [ ] Configure manual approval gates (optional)

**Deliverables**:
- All deployment workflows operational

### Phase 6: Documentation & Cleanup (Week 4)

**Tasks**:
- [ ] Update `README.md` for GitHub Actions
- [ ] Remove `.gitlab-ci.yml`
- [ ] Create migration guide for other GitLab users
- [ ] Archive GitLab repository (read-only)

**Deliverables**:
- Complete documentation
- Clean repository

---

## 5. Directory Structure Specification

### 5.1 Complete Target Structure

```
ansible/
├── .github/
│   ├── actions/
│   │   └── ansible-setup/
│   │       └── action.yml
│   ├── workflows/
│   │   ├── lint.yml
│   │   ├── deploy-common.yml
│   │   ├── deploy-swarm-cluster.yml
│   │   ├── deploy-portainer.yml
│   │   ├── deploy-traefik.yml
│   │   ├── deploy-netbox.yml
│   │   ├── deploy-observability.yml
│   │   ├── deploy-all.yml
│   │   └── bootstrap-host.yml
│   ├── CODEOWNERS
│   └── dependabot.yml
├── .devcontainer/
│   ├── devcontainer.json
│   ├── Dockerfile
│   └── post-create.sh
├── inventory/
│   ├── netbox.yml                    # Primary: Dynamic inventory
│   └── production/                   # Fallback: Static inventory
│       ├── hosts.yml
│       ├── group_vars/
│       │   ├── all.yml
│       │   ├── docker_swarm.yml
│       │   ├── managers.yml
│       │   ├── workers.yml
│       │   └── dns_servers.yml
│       └── host_vars/
│           └── .gitkeep
├── playbooks/
│   ├── site.yml                      # Master orchestrator
│   ├── common.yml                    # Base configuration
│   ├── swarm-cluster.yml             # Swarm infrastructure
│   ├── portainer.yml                 # Portainer stack
│   ├── traefik.yml                   # Traefik stack
│   ├── netbox.yml                    # Netbox stack
│   ├── observability.yml             # PLG stack
│   ├── bootstrap.yml                 # New host setup
│   └── utilities/
│       └── netbox-add-vm.yml
├── roles/
│   ├── common/
│   ├── disk_mount/
│   ├── mount_nfs/
│   ├── docker_swarm_init/
│   ├── docker_swarm_manager_join/
│   ├── docker_swarm_worker_join/
│   ├── portainer_deploy/
│   ├── traefik_deploy/
│   ├── netbox_deploy/
│   └── observability_deploy/
├── vars/
│   └── examples/                     # Example variable files (no secrets)
│       ├── traefik.yml.example
│       ├── netbox.yml.example
│       └── observability.yml.example
├── docs/
│   ├── adding-hosts.md
│   ├── grafana-dashboards.md
│   ├── secret-setup.md               # NEW: How to configure secrets
│   └── github-actions-migration.md   # NEW: Migration guide
├── ansible.cfg
├── requirements.yml
├── .ansible-lint
├── .yamllint.yml
├── .gitignore
├── .gitattributes
├── CLAUDE.md                         # This file
├── README.md
└── LICENSE
```

### 5.2 Files to Create (New)

| File | Purpose |
|------|---------|
| `.github/actions/ansible-setup/action.yml` | Composite action for environment setup |
| `.github/workflows/*.yml` | All workflow files |
| `.github/CODEOWNERS` | Require approval for workflow changes |
| `.github/dependabot.yml` | Keep actions up to date |
| `.yamllint.yml` | YAML linting configuration |
| `playbooks/common.yml` | Standalone common configuration playbook |
| `playbooks/swarm-cluster.yml` | Swarm infrastructure only |
| `playbooks/portainer.yml` | Portainer deployment only |
| `playbooks/traefik.yml` | Traefik deployment only |
| `playbooks/netbox.yml` | Netbox deployment only |
| `playbooks/observability.yml` | Observability deployment only |
| `vars/examples/*.yml.example` | Example variable files |
| `docs/secret-setup.md` | Secret configuration guide |
| `docs/github-actions-migration.md` | Migration documentation |

### 5.3 Files to Modify

| File | Changes |
|------|---------|
| `site.yml` | Import new component playbooks |
| `README.md` | Update for GitHub Actions |
| `.gitignore` | Add GitHub-specific ignores |

### 5.4 Files to Delete

| File | Reason |
|------|--------|
| `.gitlab-ci.yml` | Replaced by GitHub Actions |
| `GEMINI.md` | Replaced by `CLAUDE.md` |

---

## 6. Workflow Specifications

### 6.1 Composite Action: `ansible-setup`

**File**: `.github/actions/ansible-setup/action.yml`

```yaml
name: 'Ansible Setup'
description: 'Sets up Ansible environment with SSH keys, dependencies, and inventory validation'

inputs:
  ssh_private_key:
    description: 'SSH private key for Ansible connections'
    required: true
  netbox_token:
    description: 'Netbox API token for dynamic inventory'
    required: true
  extra_vars:
    description: 'Additional variables to pass to ansible-playbook (JSON format)'
    required: false
    default: '{}'

runs:
  using: 'composite'
  steps:
    - name: Set up Python
      uses: actions/setup-python@v5
      with:
        python-version: '3.11'
        cache: 'pip'

    - name: Install Ansible and dependencies
      shell: bash
      run: |
        pip install --upgrade pip
        pip install ansible ansible-lint yamllint jmespath netaddr pynetbox pytz

    - name: Install Ansible collections
      shell: bash
      run: |
        ansible-galaxy collection install -r requirements.yml --force

    - name: Configure SSH
      shell: bash
      run: |
        mkdir -p ~/.ssh
        echo "${{ inputs.ssh_private_key }}" > ~/.ssh/id_ed25519
        chmod 600 ~/.ssh/id_ed25519
        # Validate key format
        head -1 ~/.ssh/id_ed25519 | grep -q "BEGIN OPENSSH PRIVATE KEY" || \
          (echo "ERROR: Invalid SSH key format" && exit 1)

    - name: Configure Netbox token
      shell: bash
      run: echo "NETBOX_TOKEN=${{ inputs.netbox_token }}" >> $GITHUB_ENV

    - name: Create cache directories
      shell: bash
      run: |
        mkdir -p .cache/netbox_inventory
        mkdir -p .cache/facts
        mkdir -p logs

    - name: Validate inventory
      shell: bash
      run: |
        ansible-inventory --list > /dev/null
        echo "✅ Inventory validation successful"

    - name: Display Ansible version
      shell: bash
      run: ansible --version
```

### 6.2 Lint Workflow

**File**: `.github/workflows/lint.yml`

```yaml
name: Lint

on:
  pull_request:
    paths:
      - '**.yml'
      - '**.yaml'
      - 'roles/**'
      - 'playbooks/**'
      - 'inventory/**'
  push:
    branches: [main]
    paths:
      - '**.yml'
      - '**.yaml'
      - 'roles/**'
      - 'playbooks/**'
      - 'inventory/**'

jobs:
  lint:
    name: Ansible Lint
    runs-on: self-hosted
    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Setup Ansible
        uses: ./.github/actions/ansible-setup
        with:
          ssh_private_key: ${{ secrets.SSH_PRIVATE_KEY }}
          netbox_token: ${{ secrets.NETBOX_TOKEN }}

      - name: Run yamllint
        run: yamllint -c .yamllint.yml .

      - name: Run ansible-lint
        run: ansible-lint --force-color playbooks/

      - name: Syntax check
        run: ansible-playbook playbooks/site.yml --syntax-check
```

### 6.3 Component Deployment Workflow Template

**File**: `.github/workflows/deploy-traefik.yml` (Example)

```yaml
name: Deploy Traefik

on:
  pull_request:
    paths:
      - 'roles/traefik_deploy/**'
      - 'playbooks/traefik.yml'
      - 'inventory/**/group_vars/docker_swarm.yml'
  push:
    branches: [main]
    paths:
      - 'roles/traefik_deploy/**'
      - 'playbooks/traefik.yml'
      - 'inventory/**/group_vars/docker_swarm.yml'
  workflow_dispatch:
    inputs:
      dry_run:
        description: 'Run in check mode (dry-run)'
        required: false
        default: 'false'
        type: boolean

env:
  ANSIBLE_FORCE_COLOR: 'true'
  ANSIBLE_HOST_KEY_CHECKING: 'False'

jobs:
  plan:
    name: Plan (Dry-Run)
    runs-on: self-hosted
    if: github.event_name == 'pull_request'
    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Setup Ansible
        uses: ./.github/actions/ansible-setup
        with:
          ssh_private_key: ${{ secrets.SSH_PRIVATE_KEY }}
          netbox_token: ${{ secrets.NETBOX_TOKEN }}

      - name: Ansible Check (Dry-Run)
        run: |
          ansible-playbook playbooks/traefik.yml --check --diff \
            -e "cf_dns_api_token=${{ secrets.CF_DNS_API_TOKEN }}" \
            -e "traefik_dashboard_user=${{ secrets.TRAEFIK_DASHBOARD_USER }}" \
            -e "traefik_dashboard_password=${{ secrets.TRAEFIK_DASHBOARD_PASSWORD }}"

  apply:
    name: Apply
    runs-on: self-hosted
    if: github.ref == 'refs/heads/main' && github.event_name == 'push'
    # Optional: Require manual approval
    # environment: production
    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Setup Ansible
        uses: ./.github/actions/ansible-setup
        with:
          ssh_private_key: ${{ secrets.SSH_PRIVATE_KEY }}
          netbox_token: ${{ secrets.NETBOX_TOKEN }}

      - name: Deploy Traefik
        run: |
          ansible-playbook playbooks/traefik.yml \
            -e "cf_dns_api_token=${{ secrets.CF_DNS_API_TOKEN }}" \
            -e "traefik_dashboard_user=${{ secrets.TRAEFIK_DASHBOARD_USER }}" \
            -e "traefik_dashboard_password=${{ secrets.TRAEFIK_DASHBOARD_PASSWORD }}"

  manual:
    name: Manual Deploy
    runs-on: self-hosted
    if: github.event_name == 'workflow_dispatch'
    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Setup Ansible
        uses: ./.github/actions/ansible-setup
        with:
          ssh_private_key: ${{ secrets.SSH_PRIVATE_KEY }}
          netbox_token: ${{ secrets.NETBOX_TOKEN }}

      - name: Deploy Traefik
        run: |
          CHECK_FLAG=${{ github.event.inputs.dry_run == 'true' && '--check --diff' || '' }}
          ansible-playbook playbooks/traefik.yml $CHECK_FLAG \
            -e "cf_dns_api_token=${{ secrets.CF_DNS_API_TOKEN }}" \
            -e "traefik_dashboard_user=${{ secrets.TRAEFIK_DASHBOARD_USER }}" \
            -e "traefik_dashboard_password=${{ secrets.TRAEFIK_DASHBOARD_PASSWORD }}"
```

### 6.4 All Workflow Files Required

| Workflow File | Triggers | Secrets Required |
|---------------|----------|------------------|
| `lint.yml` | PR + push (all YAML) | `SSH_PRIVATE_KEY`, `NETBOX_TOKEN` |
| `deploy-common.yml` | PR + push (`roles/common/**`) | `SSH_PRIVATE_KEY`, `NETBOX_TOKEN` |
| `deploy-swarm-cluster.yml` | PR + push (`roles/docker_swarm_*/**`) | `SSH_PRIVATE_KEY`, `NETBOX_TOKEN` |
| `deploy-portainer.yml` | PR + push (`roles/portainer_deploy/**`) | `SSH_PRIVATE_KEY`, `NETBOX_TOKEN` |
| `deploy-traefik.yml` | PR + push (`roles/traefik_deploy/**`) | + `CF_DNS_API_TOKEN`, `TRAEFIK_DASHBOARD_*` |
| `deploy-netbox.yml` | PR + push (`roles/netbox_deploy/**`) | + All `NETBOX_*` secrets |
| `deploy-observability.yml` | PR + push (`roles/observability_deploy/**`) | + `GRAFANA_*`, `UNPOLLER_*`, `PVE_*` |
| `deploy-all.yml` | `workflow_dispatch` only | All secrets |
| `bootstrap-host.yml` | `workflow_dispatch` only | `SSH_PRIVATE_KEY`, `NETBOX_TOKEN` |

---

## 7. Secret Management Strategy

### 7.1 GitHub Repository Secrets Configuration

Since this is a **public repository**, all secrets must be stored in GitHub repository settings.

**Navigation**: Repository → Settings → Secrets and variables → Actions → Repository secrets

### 7.2 Secret Inventory

| Secret Name | Description | Used By |
|-------------|-------------|---------|
| **Core (All Workflows)** |||
| `SSH_PRIVATE_KEY` | Ed25519 private key for Ansible SSH | All |
| `NETBOX_TOKEN` | Netbox API token for dynamic inventory | All |
| **Traefik** |||
| `CF_DNS_API_TOKEN` | Cloudflare API token (DNS challenge) | Traefik |
| `TRAEFIK_DASHBOARD_USER` | Dashboard username | Traefik |
| `TRAEFIK_DASHBOARD_PASSWORD` | Dashboard password | Traefik |
| **Netbox** |||
| `NETBOX_DB_PASSWORD` | PostgreSQL password | Netbox |
| `NETBOX_REDIS_PASSWORD` | Redis password | Netbox |
| `NETBOX_SECRET_KEY` | Django secret key (50+ chars) | Netbox |
| `NETBOX_API_TOKEN_PEPPER` | API token pepper (50+ chars) | Netbox |
| `NETBOX_SUPERUSER_USERNAME` | Admin username | Netbox |
| `NETBOX_SUPERUSER_PASSWORD` | Admin password | Netbox |
| `NETBOX_SUPERUSER_EMAIL` | Admin email | Netbox |
| **Observability** |||
| `GRAFANA_ADMIN_PASSWORD` | Grafana admin password | Observability |
| `UNPOLLER_UNIFI_USER` | UniFi controller username | Observability |
| `UNPOLLER_UNIFI_PASS` | UniFi controller password | Observability |
| `PVE_API_USER` | Proxmox user | Observability |
| `PVE_API_TOKEN_NAME` | Proxmox token ID | Observability |
| `PVE_API_TOKEN_VALUE` | Proxmox token secret | Observability |

### 7.3 Future: HashiCorp Vault Integration (Optional)

For a more advanced setup, consider self-hosted HashiCorp Vault:

**Benefits**:
- Centralized secret management across all repos
- Dynamic secrets (auto-rotating credentials)
- Audit logging
- Integration with Terraform, Ansible, CI/CD

**Architecture**:
```
┌─────────────────┐     ┌─────────────────┐
│ GitHub Actions  │────▶│ HashiCorp Vault │
└─────────────────┘     │ (Self-Hosted)   │
                        └────────┬────────┘
                                 │
        ┌────────────────────────┼────────────────────────┐
        ▼                        ▼                        ▼
┌───────────────┐      ┌───────────────┐      ┌───────────────┐
│ Ansible Vars  │      │ Terraform     │      │ Application   │
│ (Dynamic)     │      │ (Dynamic)     │      │ Secrets       │
└───────────────┘      └───────────────┘      └───────────────┘
```

**Implementation** (Phase 2 project):
1. Deploy Vault on Docker Swarm (behind Traefik)
2. Configure GitHub Actions OIDC authentication
3. Migrate secrets from GitHub to Vault
4. Update workflows to fetch secrets at runtime

### 7.4 Variable File Pattern for Public Repos

Create example files that show structure without real values:

**File**: `vars/examples/traefik.yml.example`
```yaml
---
# Traefik Configuration Variables
# Copy to vars/traefik.yml and fill in your values
# OR set these as environment variables / GitHub secrets

# Cloudflare DNS Challenge
cf_dns_api_token: "{{ lookup('env', 'CF_DNS_API_TOKEN') }}"

# Dashboard Authentication
traefik_dashboard_user: "{{ lookup('env', 'TRAEFIK_DASHBOARD_USER') | default('admin') }}"
traefik_dashboard_password: "{{ lookup('env', 'TRAEFIK_DASHBOARD_PASSWORD') }}"

# Domain Configuration
traefik_dashboard_host: "traefik.home.haganifi.com"
traefik_acme_email: "admin@haganifi.com"
```

---

## 8. Playbook Refactoring Plan

### 8.1 New Playbook Definitions

#### `playbooks/common.yml`
```yaml
---
# Base configuration for all hosts
# Includes: packages, timezone, NTP, SSH hardening

- name: Apply common configuration
  hosts: all
  become: true
  roles:
    - common
```

#### `playbooks/swarm-cluster.yml`
```yaml
---
# Docker Swarm cluster infrastructure
# Includes: disk mount, NFS, swarm init, node joins
# Does NOT include service deployments

- name: Mount secondary disk
  hosts: docker_swarm
  become: true
  roles:
    - disk_mount

- name: Mount NFS share
  hosts: docker_swarm
  become: true
  roles:
    - mount_nfs

- name: Initialize Docker Swarm
  hosts: managers[0]
  become: true
  roles:
    - docker_swarm_init

- name: Join additional managers
  hosts: managers:!managers[0]
  become: true
  serial: 1
  roles:
    - docker_swarm_manager_join

- name: Join workers
  hosts: workers
  become: true
  roles:
    - docker_swarm_worker_join
```

#### `playbooks/portainer.yml`
```yaml
---
# Portainer CE deployment
# Prerequisite: Docker Swarm must be initialized

- name: Deploy Portainer CE
  hosts: managers[0]
  become: true
  roles:
    - portainer_deploy
```

#### `playbooks/traefik.yml`
```yaml
---
# Traefik reverse proxy deployment
# Prerequisite: Docker Swarm must be initialized

- name: Deploy Traefik
  hosts: managers[0]
  become: true
  roles:
    - traefik_deploy
```

#### `playbooks/netbox.yml`
```yaml
---
# Netbox DCIM/IPAM deployment
# Prerequisite: Docker Swarm and Traefik must be running

- name: Deploy Netbox
  hosts: managers[0]
  become: true
  roles:
    - netbox_deploy
```

#### `playbooks/observability.yml`
```yaml
---
# Observability stack deployment (Prometheus, Loki, Grafana)
# Prerequisite: Docker Swarm and Traefik must be running

- name: Deploy Observability Stack
  hosts: managers[0]
  become: true
  roles:
    - observability_deploy
```

#### `playbooks/site.yml` (Updated)
```yaml
---
# Master playbook - full infrastructure deployment
# Use component playbooks for targeted deployments

- name: Apply common configuration
  ansible.builtin.import_playbook: common.yml

- name: Configure Docker Swarm cluster
  ansible.builtin.import_playbook: swarm-cluster.yml

- name: Deploy Portainer
  ansible.builtin.import_playbook: portainer.yml

- name: Deploy Traefik
  ansible.builtin.import_playbook: traefik.yml

- name: Deploy Netbox
  ansible.builtin.import_playbook: netbox.yml

- name: Deploy Observability
  ansible.builtin.import_playbook: observability.yml
```

### 8.2 Dependency Graph

```
                    ┌─────────────┐
                    │   common    │
                    └──────┬──────┘
                           │
                           ▼
                ┌──────────────────┐
                │  swarm-cluster   │
                └────────┬─────────┘
                         │
         ┌───────────────┼───────────────┐
         │               │               │
         ▼               ▼               ▼
┌─────────────┐   ┌───────────┐   ┌─────────────┐
│  portainer  │   │  traefik  │   │    (NFS)    │
└─────────────┘   └─────┬─────┘   └─────────────┘
                        │
            ┌───────────┴───────────┐
            │                       │
            ▼                       ▼
     ┌───────────┐          ┌───────────────┐
     │  netbox   │          │ observability │
     └───────────┘          └───────────────┘
```

---

## 9. Reusable Components

### 9.1 Composite Action Design Principles

1. **Single Responsibility**: Each action does one thing well
2. **Configurable**: Accept inputs for flexibility
3. **Cacheable**: Use GitHub Actions cache where possible
4. **Idempotent**: Safe to run multiple times

### 9.2 Planned Composite Actions

| Action | Purpose | Inputs |
|--------|---------|--------|
| `ansible-setup` | Environment setup | `ssh_private_key`, `netbox_token` |
| `ansible-lint` | Linting (future) | `paths`, `config_file` |
| `notify-slack` | Slack notifications (future) | `webhook_url`, `status`, `message` |

### 9.3 Reusable Workflow Pattern

For DRY workflow code, use reusable workflows:

**File**: `.github/workflows/_ansible-deploy.yml`
```yaml
name: Ansible Deploy (Reusable)

on:
  workflow_call:
    inputs:
      playbook:
        required: true
        type: string
      check_mode:
        required: false
        type: boolean
        default: false
    secrets:
      SSH_PRIVATE_KEY:
        required: true
      NETBOX_TOKEN:
        required: true
      EXTRA_VARS:
        required: false

jobs:
  deploy:
    runs-on: self-hosted
    steps:
      - uses: actions/checkout@v4
      
      - uses: ./.github/actions/ansible-setup
        with:
          ssh_private_key: ${{ secrets.SSH_PRIVATE_KEY }}
          netbox_token: ${{ secrets.NETBOX_TOKEN }}
      
      - name: Run Ansible Playbook
        run: |
          CHECK_FLAG=${{ inputs.check_mode && '--check --diff' || '' }}
          ansible-playbook playbooks/${{ inputs.playbook }} $CHECK_FLAG \
            ${{ secrets.EXTRA_VARS }}
```

---

## 10. Testing Strategy

### 10.1 Pre-Merge Testing

| Test | Tool | Trigger |
|------|------|---------|
| YAML syntax | `yamllint` | All PRs |
| Ansible syntax | `ansible-playbook --syntax-check` | All PRs |
| Best practices | `ansible-lint` | All PRs |
| Dry-run | `ansible-playbook --check --diff` | PRs touching playbooks/roles |

### 10.2 Post-Merge Validation

| Validation | Method | Trigger |
|------------|--------|---------|
| Service health | Ansible `uri` module checks | After deploy |
| Swarm status | `docker node ls` | After swarm changes |
| Certificate validity | Traefik ACME logs | After Traefik deploy |

### 10.3 Ansible-Lint Configuration

**File**: `.ansible-lint`
```yaml
---
# Ansible-lint configuration

# Exclude paths
exclude_paths:
  - .cache/
  - .github/
  - docs/

# Skip specific rules
skip_list:
  - yaml[line-length]  # Allow long lines in templates
  - name[template]     # Allow variables in task names

# Enable optional rules
enable_list:
  - no-log-password
  - no-same-owner

# Treat warnings as errors in CI
strict: true

# Use progressive mode (fewer errors on existing code)
progressive: true
```

### 10.4 Yamllint Configuration

**File**: `.yamllint.yml`
```yaml
---
extends: default

rules:
  line-length:
    max: 120
    level: warning
  truthy:
    allowed-values: ['true', 'false', 'yes', 'no']
  comments:
    min-spaces-from-content: 1
  indentation:
    spaces: 2
    indent-sequences: consistent

ignore:
  - .cache/
  - .github/
  - '*.j2'
```

---

## 11. Documentation Requirements

### 11.1 README.md Updates

The README must be updated to reflect GitHub Actions:

**Sections to Update**:
- [ ] Badge: Change from GitLab pipeline to GitHub Actions
- [ ] Architecture diagram: Show GitHub Actions flow
- [ ] Quick Start: Update CI/CD references
- [ ] CI/CD Pipeline: Document all workflows
- [ ] Required Secrets: Link to secret setup guide

**New Badge**:
```markdown
[![Lint](https://github.com/haganifi/ansible/actions/workflows/lint.yml/badge.svg)](https://github.com/haganifi/ansible/actions/workflows/lint.yml)
```

### 11.2 New Documentation Files

#### `docs/secret-setup.md`
```markdown
# Secret Configuration Guide

This document explains how to configure GitHub repository secrets for the HaganiFi Ansible automation.

## Prerequisites

- GitHub repository admin access
- SSH key pair (Ed25519 recommended)
- Netbox API token
- Service-specific credentials

## Required Secrets

### Core Secrets (All Workflows)

| Secret | Description | How to Generate |
|--------|-------------|-----------------|
| `SSH_PRIVATE_KEY` | Ansible SSH key | `ssh-keygen -t ed25519 -C "ansible@haganifi"` |
| `NETBOX_TOKEN` | Netbox API token | Netbox UI → Admin → API Tokens |

... (continue for all secrets)
```

#### `docs/github-actions-migration.md`
```markdown
# GitLab to GitHub Actions Migration Guide

This document describes the migration from GitLab CI/CD to GitHub Actions.

## Key Differences

| Feature | GitLab CI | GitHub Actions |
|---------|-----------|----------------|
| Config file | `.gitlab-ci.yml` | `.github/workflows/*.yml` |
| Secrets | CI/CD Variables | Repository Secrets |
| Runners | GitLab Runner | Self-hosted runner |
| Artifacts | Job artifacts | Actions artifacts |

... (continue with migration details)
```

### 11.3 Inline Documentation Standards

Every workflow file should have:
- Header comment explaining purpose
- Input documentation
- Trigger documentation

---

## 12. Rollback Procedures

### 12.1 Workflow Rollback

If a deployment fails:

1. **Immediate**: Re-run previous successful workflow
   ```bash
   gh run rerun <run-id>
   ```

2. **Git revert**: Revert the problematic commit
   ```bash
   git revert <commit-sha>
   git push origin main
   # This triggers a new deployment with reverted code
   ```

### 12.2 Service Rollback

For Docker Swarm services:

```bash
# List service history
docker service inspect <service> --format '{{.PreviousSpec}}'

# Rollback to previous version
docker service update --rollback <service>

# Or via Ansible
ansible-playbook playbooks/traefik.yml -e "traefik_version=v3.0.0"
```

### 12.3 Swarm Cluster Rollback

If swarm cluster is corrupted:

1. **Leave and rejoin workers**:
   ```bash
   # On worker node
   docker swarm leave
   
   # Run join playbook
   ansible-playbook playbooks/swarm-cluster.yml --tags join
   ```

2. **Full cluster rebuild** (nuclear option):
   ```bash
   # On all nodes
   docker swarm leave --force
   
   # Run full cluster playbook
   ansible-playbook playbooks/swarm-cluster.yml
   ```

---

## 13. Future Considerations

### 13.1 Self-Hosted Runner Infrastructure

**Recommended Setup**: LXC container on Proxmox

| Resource | Value |
|----------|-------|
| vCPU | 2 |
| RAM | 2GB |
| Disk | 20GB |
| OS | Ubuntu 24.04 |
| Network | VLAN 100 (Prod) |

**Installation**:
```bash
# Create runner user
useradd -m -s /bin/bash runner
usermod -aG docker runner

# Download and configure
cd /home/runner
curl -o actions-runner-linux-x64.tar.gz -L https://github.com/actions/runner/releases/download/v2.XXX.X/actions-runner-linux-x64-2.XXX.X.tar.gz
tar xzf actions-runner-linux-x64.tar.gz

# Configure (interactive)
./config.sh --url https://github.com/haganifi/ansible --token <TOKEN>

# Install as service
sudo ./svc.sh install
sudo ./svc.sh start
```

### 13.2 MinIO for Terraform State (Related Project)

When migrating Terraform repos, deploy MinIO for S3-compatible state storage:

```yaml
# Docker Swarm stack for MinIO
version: '3.8'
services:
  minio:
    image: minio/minio:latest
    command: server /data --console-address ":9001"
    volumes:
      - /mnt/swarm_data/minio:/data
    environment:
      MINIO_ROOT_USER_FILE: /run/secrets/minio_root_user
      MINIO_ROOT_PASSWORD_FILE: /run/secrets/minio_root_password
    networks:
      - traefik_public
    deploy:
      labels:
        - "traefik.enable=true"
        - "traefik.http.routers.minio.rule=Host(`s3.home.haganifi.com`)"
        - "traefik.http.routers.minio.tls.certresolver=cloudflare"
        - "traefik.http.services.minio.loadbalancer.server.port=9000"
```

### 13.3 Notifications Integration

Add Slack/Discord notifications for deployment status:

```yaml
- name: Notify Slack
  if: always()
  uses: 8398a7/action-slack@v3
  with:
    status: ${{ job.status }}
    fields: repo,commit,author,action,eventName
  env:
    SLACK_WEBHOOK_URL: ${{ secrets.SLACK_WEBHOOK }}
```

### 13.4 Scheduled Maintenance Workflows

Add scheduled workflows for maintenance tasks:

```yaml
name: Weekly Maintenance

on:
  schedule:
    - cron: '0 4 * * 0'  # Sunday 4 AM

jobs:
  cleanup:
    runs-on: self-hosted
    steps:
      - name: Prune Docker
        run: ansible managers -m command -a "docker system prune -af"
      
      - name: Update packages
        run: ansible all -m apt -a "upgrade=dist update_cache=yes"
```

---

## Appendix A: Command Reference

### A.1 Local Development

```bash
# Clone repository
git clone https://github.com/haganifi/ansible.git
cd ansible

# Install dependencies
pip install ansible ansible-lint yamllint pynetbox

# Install collections
ansible-galaxy collection install -r requirements.yml

# Set Netbox token
export NETBOX_TOKEN="your-token-here"

# Test inventory
ansible-inventory --list

# Lint check
ansible-lint playbooks/

# Dry-run specific playbook
ansible-playbook playbooks/traefik.yml --check --diff

# Deploy specific component
ansible-playbook playbooks/traefik.yml
```

### A.2 GitHub CLI Commands

```bash
# Trigger manual workflow
gh workflow run deploy-all.yml

# View workflow runs
gh run list

# View specific run logs
gh run view <run-id> --log

# Re-run failed workflow
gh run rerun <run-id>

# List secrets (names only)
gh secret list
```

### A.3 Ansible Ad-Hoc Commands

```bash
# Ping all hosts
ansible all -m ping

# Check swarm status
ansible managers[0] -m command -a "docker node ls"

# View service logs
ansible managers[0] -m command -a "docker service logs traefik_traefik --tail 50"

# Restart service
ansible managers[0] -m command -a "docker service update --force traefik_traefik"
```

---

## Appendix B: Checklist for Claude Code

When implementing this migration, complete these tasks in order:

### Phase 1: Repository Setup
- [ ] Create `.github/` directory structure
- [ ] Create `.github/actions/ansible-setup/action.yml`
- [ ] Create `.yamllint.yml`
- [ ] Update `.ansible-lint`
- [ ] Update `.gitignore` for GitHub

### Phase 2: Lint Workflow
- [ ] Create `.github/workflows/lint.yml`
- [ ] Test lint workflow on a PR

### Phase 3: Playbook Refactoring
- [ ] Create `playbooks/common.yml`
- [ ] Create `playbooks/swarm-cluster.yml`
- [ ] Create `playbooks/portainer.yml`
- [ ] Create `playbooks/traefik.yml`
- [ ] Create `playbooks/netbox.yml`
- [ ] Create `playbooks/observability.yml`
- [ ] Update `playbooks/site.yml`
- [ ] Move `netbox_add_vm.yml` to `playbooks/utilities/`

### Phase 4: Deployment Workflows
- [ ] Create `.github/workflows/deploy-common.yml`
- [ ] Create `.github/workflows/deploy-swarm-cluster.yml`
- [ ] Create `.github/workflows/deploy-portainer.yml`
- [ ] Create `.github/workflows/deploy-traefik.yml`
- [ ] Create `.github/workflows/deploy-netbox.yml`
- [ ] Create `.github/workflows/deploy-observability.yml`
- [ ] Create `.github/workflows/deploy-all.yml`
- [ ] Create `.github/workflows/bootstrap-host.yml`

### Phase 5: Documentation
- [ ] Create `docs/secret-setup.md`
- [ ] Create `docs/github-actions-migration.md`
- [ ] Update `README.md`
- [ ] Create `vars/examples/` directory with example files
- [ ] Delete `GEMINI.md`
- [ ] Delete `.gitlab-ci.yml`

### Phase 6: Final Validation
- [ ] Run all lint checks locally
- [ ] Test each workflow manually
- [ ] Verify path-based triggers work correctly
- [ ] Document any issues encountered

---

**Document Version**: 1.0  
**Last Updated**: 2026-01-18  
**Author**: Claude (via HaganiFi)
