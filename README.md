# Falco + PagerDuty Integration

This repository contains the complete configuration for integrating Falco security monitoring with PagerDuty alerting in our Kubernetes cluster.

## Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                    FALCO SECURITY PIPELINE                   │
└─────────────────────────────────────────────────────────────┘

  Falco (DaemonSet) → Detects security events
         │
         ├──→ Falcosidekick (Deployment) → Routes alerts
         │              │
         │              ├──→ Loki (all events) → Grafana
         │              └──→ PagerDuty (CRITICAL only)
         │
         └──→ Fluent Bit → Loki (all container logs)
```

## Components

### Security Rules (`/rules/`)
- **6 CRITICAL rules** → Trigger PagerDuty
- **3 WARNING rules** → Slack notification
- **1 NOTICE rule** → Loki only

### Manifests (`/manifests/`)
- `falco-externalsecret.yaml` - ExternalSecret for Vault integration
- `falco-pagerduty-secret.yaml` - Static secret (legacy)

### Documentation (`/docs/`)
- `DEPLOYMENT_GUIDE.md` - Step-by-step deployment
- `VAULT_INTEGRATION_GUIDE.md` - Vault + External Secrets setup
- `falco-runbook.md` - On-call response procedures

## Quick Start

### Prerequisites
- kubectl access to cluster
- Vault access
- PagerDuty integration key

### Deploy

```bash
# 1. Store secret in Vault
vault kv put secret/security/falco/falcosidekick \
  PAGERDUTY_ROUTINGKEY="your-key"

# 2. Apply ExternalSecret
kubectl apply -f manifests/falco-externalsecret.yaml

# 3. Apply rules
kubectl apply -f rules/falco-critical-rules.yaml

# 4. Restart Falco
kubectl rollout restart daemonset -n falco-system falco
```

## Secret Management

Secrets are managed via **HashiCorp Vault** + **External Secrets Operator**:

| Secret | Vault Path | K8s Secret |
|--------|-----------|------------|
| PagerDuty Key | `secret/security/falco/falcosidekick` | `falco-system/falco-falcosidekick` |

## Alert Routing

| Priority | Destination | Response Time |
|----------|-------------|---------------|
| CRITICAL | PagerDuty | 15 minutes |
| WARNING | Slack | 1 hour |
| NOTICE | Loki/Grafana | 4 hours |

## Maintenance

### Rotate PagerDuty Key
```bash
vault kv put secret/security/falco/falcosidekick \
  PAGERDUTY_ROUTINGKEY="new-key"
```

### Update Rules
```bash
kubectl create configmap falco-rules \
  --from-file=rules-critical-syscalls.yaml=rules/falco-critical-rules.yaml \
  -n falco-system --dry-run=client -o yaml | kubectl apply -f -
kubectl rollout restart daemonset -n falco-system falco
```

## Files

```
.
├── README.md
├── manifests/
│   ├── falco-externalsecret.yaml
│   └── falco-pagerduty-secret.yaml
├── rules/
│   └── falco-critical-rules.yaml
└── docs/
    ├── DEPLOYMENT_GUIDE.md
    ├── VAULT_INTEGRATION_GUIDE.md
    └── falco-runbook.md
```

## License

Internal use only - Cryptophys Platform Team
