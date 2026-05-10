# Falco + Vault + External Secrets Integration Guide

## Overview

This guide explains how to manage Falco secrets (PagerDuty key, API tokens) using HashiCorp Vault and External Secrets Operator (ESO) instead of static Kubernetes Secrets.

## Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                    SECRET MANAGEMENT FLOW                    │
└─────────────────────────────────────────────────────────────┘

  HashiCorp Vault (Source of Truth)
  └── secret/security/falco/falcosidekick
      ├── PAGERDUTY_ROUTINGKEY: [encrypted]
      └── LOKI_APIKEY: [encrypted]
              │
              │ External Secrets Operator (sync every 1h)
              ▼
  Kubernetes Secret (falco-system/falco-falcosidekick)
  ├── PAGERDUTY_ROUTINGKEY: [value from Vault]
  ├── LOKI_HOSTPORT: http://loki:3100
  └── ...
              │
              │ Mounted as env vars
              ▼
  Falcosidekick Pod
  ├── Reads PAGERDUTY_ROUTINGKEY from env
  └── Sends alerts to PagerDuty
```

## Benefits

1. **No static secrets in Git**: Secrets live in Vault only
2. **Automatic rotation**: Change in Vault → auto-sync to K8s
3. **Audit trail**: Vault logs all secret access
4. **Centralized management**: One place for all secrets
5. **Access control**: Vault policies control who can read/write

---

## Prerequisites

- [ ] Vault is running (`vault-system` namespace)
- [ ] External Secrets Operator is installed (`external-secrets` namespace)
- [ ] ClusterSecretStore `vault-backend` is configured
- [ ] You have admin access to Vault UI or CLI

---

## Step 1: Store Secret in Vault

### Option A: Vault UI (Recommended)

1. Port-forward Vault:
   ```bash
   kubectl port-forward -n vault-system svc/vault 8200:8200
   ```

2. Open browser: http://localhost:8200

3. Login with your Vault token

4. Navigate to: **Secrets Engines** → `secret/` → **Create secret**

5. Path: `security/falco/falcosidekick`

6. Secret data:
   | Key | Value |
   |-----|-------|
   | `PAGERDUTY_ROUTINGKEY` | `your-new-pagerduty-key` |
   | `LOKI_APIKEY` | (leave empty if not used) |
   | `LOKI_USER` | (leave empty) |
   | `LOKI_TENANT` | (leave empty) |

7. Click **Save**

### Option B: Vault CLI

```bash
# Login to Vault
export VAULT_ADDR=http://vault.vault-system.svc:8200
vault login  # Enter your token

# Create the secret
vault kv put secret/security/falco/falcosidekick \
  PAGERDUTY_ROUTINGKEY="r03...your-new-key..." \
  LOKI_APIKEY="" \
  LOKI_USER="" \
  LOKI_TENANT=""

# Verify
vault kv get secret/security/falco/falcosidekick
```

### Option C: Vault API (curl)

```bash
# Get Vault token from Kubernetes
VAULT_TOKEN=$(kubectl get secret -n external-secrets vault-eso-token \
  -o jsonpath='{.data.token}' | base64 -d)

# Write secret
curl -X POST \
  http://vault.vault-system.svc:8200/v1/secret/data/security/falco/falcosidekick \
  -H "X-Vault-Token: $VAULT_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "data": {
      "PAGERDUTY_ROUTINGKEY": "your-new-key",
      "LOKI_APIKEY": "",
      "LOKI_USER": "",
      "LOKI_TENANT": ""
    }
  }'
```

---

## Step 2: Create ExternalSecret Resource

Apply the ExternalSecret manifest:

```bash
kubectl apply -f /tmp/falco-externalsecret.yaml
```

This creates a resource that:
- Syncs from Vault path `secret/security/falco/falcosidekick`
- Creates K8s Secret `falco-falcosidekick` in `falco-system` namespace
- Refreshes every 1 hour
- Uses template to add non-sensitive config

### Verify ExternalSecret

```bash
# Check status
kubectl get externalsecret -n falco-system falco-falcosidekick

# Expected output:
# NAME                 STORE           REFRESH INTERVAL   STATUS         READY
# falco-falcosidekick  vault-backend   1h                 SecretSynced   True

# Check created secret
kubectl get secret -n falco-system falco-falcosidekick

# Verify secret content (keys only, not values)
kubectl get secret -n falco-system falco-falcosidekick \
  -o jsonpath='{.data}' | jq 'keys'
```

---

## Step 3: Update Falcosidekick Deployment

The deployment should reference the secret via `envFrom`:

```yaml
# Already configured in your deployment:
spec:
  template:
    spec:
      containers:
      - name: falcosidekick
        envFrom:
        - secretRef:
            name: falco-falcosidekick
```

If you need to update:

```bash
# Restart Falcosidekick to pick up new secret
kubectl rollout restart deployment -n falco-system falco-falcosidekick

# Verify
kubectl get pods -n falco-system -l app.kubernetes.io/name=falcosidekick
kubectl logs -n falco-system deployment/falco-falcosidekick | grep -i pagerduty
```

---

## Step 4: Test Integration

```bash
# Check PagerDuty config loaded
kubectl exec -n falco-system deployment/falco-falcosidekick -- env | grep PAGERDUTY

# Trigger test alert
curl -X POST \
  https://events.eu.pagerduty.com/v2/enqueue \
  -H "Content-Type: application/json" \
  -d '{
    "payload": {
      "summary": "Vault-managed Falco Test",
      "severity": "critical",
      "source": "falco-vault-test"
    },
    "routing_key": "YOUR_KEY",
    "event_action": "trigger"
  }'
```

---

## Secret Rotation

When you need to rotate the PagerDuty key:

### 1. Update Vault

```bash
# Write new key to Vault
vault kv put secret/security/falco/falcosidekick \
  PAGERDUTY_ROUTINGKEY="new-key-here"
```

### 2. Force Sync (Optional)

ExternalSecret syncs every 1h automatically. To force immediate sync:

```bash
# Annotate to trigger sync
kubectl annotate externalsecret -n falco-system falco-falcosidekick \
  force-sync="$(date +%s)"

# Or delete and recreate secret
kubectl delete externalsecret -n falco-system falco-falcosidekick
kubectl apply -f /tmp/falco-externalsecret.yaml
```

### 3. Restart Falcosidekick

```bash
kubectl rollout restart deployment -n falco-system falco-falcosidekick
```

---

## Troubleshooting

### ExternalSecret Status: SecretSyncedError

```bash
# Check events
kubectl describe externalsecret -n falco-system falco-falcosidekick

# Common causes:
# - Vault path doesn't exist
# - ESO token doesn't have permission
# - Vault is sealed
```

### Vault Path Not Found

```bash
# Verify path exists
vault kv get secret/security/falco/falcosidekick

# If not, create it (see Step 1)
```

### Permission Denied

```bash
# Check ESO token permissions
vault token lookup $(kubectl get secret -n external-secrets vault-eso-token \
  -o jsonpath='{.data.token}' | base64 -d)

# Verify policy allows read on path
vault policy read external-secrets
```

### Secret Not Updating

```bash
# Check ExternalSecret status
kubectl get externalsecret -n falco-system falco-falcosidekick -o yaml

# Check ESO logs
kubectl logs -n external-secrets deployment/external-secrets | grep falco
```

---

## Security Best Practices

1. **Never commit secrets to Git**: Use Vault + ExternalSecret
2. **Rotate keys regularly**: Monthly or quarterly
3. **Use least privilege**: Vault policy only allows read on needed paths
4. **Audit access**: Enable Vault audit logs
5. **Monitor sync failures**: Alert if ExternalSecret status != Ready

---

## Files Reference

| File | Purpose |
|------|---------|
| `/tmp/falco-externalsecret.yaml` | ExternalSecret resource definition |
| `/tmp/falco-pagerduty-secret.yaml` | Legacy static secret (don't use) |
| `/tmp/DEPLOYMENT_GUIDE.md` | Full deployment guide |
| `/tmp/falco-runbook.md` | On-call response procedures |

---

*Generated: 2026-05-10*
*Vault Path: `secret/security/falco/falcosidekick`*
*ExternalSecret: `falco-system/falco-falcosidekick`*
