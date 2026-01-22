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
| `SSH_PRIVATE_KEY` | Ed25519 private key for Ansible SSH | `ssh-keygen -t ed25519 -C "ansible@haganifi"` |
| `NETBOX_TOKEN` | Netbox API token for dynamic inventory | Netbox UI → Admin → API Tokens |

### Traefik Secrets

| Secret | Description | How to Generate |
|--------|-------------|-----------------|
| `CF_DNS_API_TOKEN` | Cloudflare API token for DNS challenge | Cloudflare Dashboard → API Tokens |
| `TRAEFIK_DASHBOARD_USER` | Dashboard username | Choose a username |
| `TRAEFIK_DASHBOARD_PASSWORD` | Dashboard password | Generate with `openssl rand -base64 24` |

### Netbox Secrets

| Secret | Description | How to Generate |
|--------|-------------|-----------------|
| `NETBOX_DB_PASSWORD` | PostgreSQL password | `openssl rand -base64 32` |
| `NETBOX_REDIS_PASSWORD` | Redis password | `openssl rand -base64 32` |
| `NETBOX_SECRET_KEY` | Django secret key (50+ chars) | `openssl rand -base64 50` |
| `NETBOX_API_TOKEN_PEPPER` | API token pepper (50+ chars) | `openssl rand -base64 50` |
| `NETBOX_SUPERUSER_USERNAME` | Admin username | Choose a username |
| `NETBOX_SUPERUSER_PASSWORD` | Admin password | Generate with `openssl rand -base64 24` |
| `NETBOX_SUPERUSER_EMAIL` | Admin email | Your email address |

### Observability Secrets

| Secret | Description | How to Generate |
|--------|-------------|-----------------|
| `GRAFANA_ADMIN_PASSWORD` | Grafana admin password | `openssl rand -base64 24` |
| `UNPOLLER_UNIFI_USER` | UniFi controller username | Create in UniFi controller |
| `UNPOLLER_UNIFI_PASS` | UniFi controller password | Set in UniFi controller |
| `PVE_API_USER` | Proxmox API user | Format: `user@pam` or `user@pve` |
| `PVE_API_TOKEN_NAME` | Proxmox token ID | Create in Proxmox → Datacenter → API Tokens |
| `PVE_API_TOKEN_VALUE` | Proxmox token secret | Shown once when creating token |

## Setting Up Secrets

### Step 1: Generate SSH Key

```bash
# Generate Ed25519 key pair
ssh-keygen -t ed25519 -C "ansible@haganifi" -f ~/.ssh/ansible_ed25519

# Display private key (copy this to SSH_PRIVATE_KEY secret)
cat ~/.ssh/ansible_ed25519

# Display public key (add this to managed hosts)
cat ~/.ssh/ansible_ed25519.pub
```

### Step 2: Add Secrets to GitHub

1. Navigate to your repository on GitHub
2. Go to **Settings** → **Secrets and variables** → **Actions**
3. Click **New repository secret**
4. Add each secret from the tables above

### Step 3: Verify SSH Key Format

The SSH private key must include the full header and footer:

```
-----BEGIN OPENSSH PRIVATE KEY-----
b3BlbnNzaC1rZXktdjEAAAAABG5vbmUAAAAE...
...
-----END OPENSSH PRIVATE KEY-----
```

> ⚠️ **Important**: Include the entire key including `-----BEGIN` and `-----END` lines.

## Cloudflare API Token Setup

For Traefik's DNS challenge (Let's Encrypt certificates):

1. Go to [Cloudflare Dashboard](https://dash.cloudflare.com/profile/api-tokens)
2. Click **Create Token**
3. Use **Edit zone DNS** template
4. Configure:
   - **Zone Resources**: Include → Specific zone → `haganifi.com`
   - **Permissions**: Zone → DNS → Edit
5. Copy the token to `CF_DNS_API_TOKEN` secret

## Netbox API Token Setup

1. Log into Netbox as admin
2. Navigate to **Admin** → **API Tokens**
3. Click **Add**
4. Configure:
   - **User**: Your admin user
   - **Write enabled**: Yes (if needed for inventory updates)
5. Copy the token to `NETBOX_TOKEN` secret

## Proxmox API Token Setup

1. Log into Proxmox web UI
2. Navigate to **Datacenter** → **Permissions** → **API Tokens**
3. Click **Add**
4. Configure:
   - **User**: Select a user with appropriate permissions
   - **Token ID**: e.g., `ansible`
   - **Privilege Separation**: Unchecked (for full access)
5. Copy the token ID to `PVE_API_TOKEN_NAME`
6. Copy the secret to `PVE_API_TOKEN_VALUE`

## Security Best Practices

1. **Rotate secrets regularly** - Especially after team member changes
2. **Use minimal permissions** - API tokens should have only required access
3. **Never commit secrets** - The `.gitignore` excludes common secret files
4. **Audit access** - Review GitHub Actions logs for secret usage

## Troubleshooting

### SSH Connection Fails

```
UNREACHABLE! => {"msg": "Failed to connect to the host"}
```

**Solutions**:
1. Verify the public key is in `~/.ssh/authorized_keys` on target hosts
2. Check the private key format includes BEGIN/END lines
3. Ensure the key has correct permissions (600)

### Netbox Inventory Empty

```
[WARNING]: No inventory was parsed
```

**Solutions**:
1. Verify `NETBOX_TOKEN` is set correctly
2. Check Netbox has VMs/devices with proper tags
3. Test with `ansible-inventory --list`

### Cloudflare DNS Challenge Fails

```
acme: error: 403 :: Forbidden
```

**Solutions**:
1. Verify API token has DNS edit permissions
2. Check the token is scoped to the correct zone
3. Ensure the domain is active in Cloudflare
