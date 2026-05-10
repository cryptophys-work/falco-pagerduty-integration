# 🚨 Falco Security Alert Runbook

## Overview

This runbook covers response procedures for Falco security alerts in the cluster.
Alerts are routed based on severity:
- **CRITICAL** → PagerDuty (phone + SMS + push)
- **WARNING** → Slack #security-alerts
- **NOTICE/DEBUG** → Loki/Grafana only

---

## Alert Severity Matrix

| Priority | Routing | Response Time | Escalation |
|----------|---------|---------------|------------|
| CRITICAL | PagerDuty | 15 minutes | Auto-page on-call |
| WARNING | Slack | 1 hour | Review in next standup |
| NOTICE | Loki | 4 hours | Weekly security review |
| DEBUG | Loki | N/A | Monthly audit only |

---

## Quick Response Checklist

### For ALL Critical Alerts

1. **Acknowledge** incident in PagerDuty within 5 minutes
2. **Assess** scope and impact (see assessment guide below)
3. **Contain** if active threat (see containment procedures)
4. **Investigate** root cause
5. **Resolve** or escalate
6. **Document** in incident tracker

---

## Alert Types and Response

### 🔴 CRITICAL: Outbound Connection from Sensitive Namespace

**What it means**: A pod in kube-system, falco-system, security-system, or vault-system made an unexpected outbound connection.

**Immediate Actions**:
```bash
# 1. Identify the pod
kubectl get pod -n <namespace> <pod-name> -o yaml

# 2. Check network connections in the pod
kubectl exec -n <namespace> <pod-name> -- netstat -tulpn

# 3. Check recent processes
kubectl logs -n <namespace> <pod-name> --previous

# 4. If confirmed malicious, isolate immediately
kubectl label pod -n <namespace> <pod-name> security.isolated=true
# NetworkPolicy should auto-block
```

**Questions to Answer**:
- Is this expected behavior? (check change log)
- What is the destination IP? (check threat intel)
- Is this a compromised pod or misconfiguration?
- Do we need to rotate credentials?

**Escalation**: Page Security Team Lead if:
- Confirmed data exfiltration
- Multiple pods affected
- Credential compromise suspected

---

### 🔴 CRITICAL: Privilege Escalation Attempt

**What it means**: A non-root user attempted to gain root privileges.

**Immediate Actions**:
```bash
# 1. Check user and command
kubectl logs -n <namespace> <pod-name> | grep -i sudo

# 2. Check if escalation succeeded
kubectl exec -n <namespace> <pod-name> -- id

# 3. Review pod security context
kubectl get pod -n <namespace> <pod-name> -o jsonpath='{.spec.securityContext}'

# 4. If compromised, kill pod immediately
kubectl delete pod -n <namespace> <pod-name> --force
```

**Questions to Answer**:
- Was this a legitimate admin action?
- Did the escalation succeed?
- Are there signs of lateral movement?
- Should we audit other pods in namespace?

**Escalation**: Page Security Team Lead + Platform Lead if:
- Escalation succeeded
- Pod had access to sensitive data
- Multiple pods show similar behavior

---

### 🔴 CRITICAL: Sensitive File Access

**What it means**: A container process accessed /etc/shadow, SSH keys, or Kubernetes service account tokens.

**Immediate Actions**:
```bash
# 1. Check what was accessed
kubectl logs -n <namespace> <pod-name> | grep -E "shadow|ssh|serviceaccount"

# 2. Check file contents if token was accessed
kubectl get secret -n <namespace> | grep <service-account>

# 3. If service account token accessed:
# Rotate service account token
kubectl delete secret -n <namespace> <token-secret>
# Or delete and recreate service account

# 4. Check audit logs for API server access
kubectl logs -n kube-system kube-apiserver-* | grep <service-account>
```

**Questions to Answer**:
- Was this legitimate application behavior?
- What file was accessed and when?
- Did the attacker use stolen tokens?
- Do we need to revoke RBAC permissions?

**Escalation**: Page Security Team Lead + SRE Lead if:
- Kubernetes API token was accessed
- /etc/shadow was exfiltrated
- Signs of credential harvesting

---

### 🔴 CRITICAL: Unauthorized Security Tool Execution

**What it means**: nmap, netcat, tcpdump, or similar tools were executed.

**Immediate Actions**:
```bash
# 1. Check full command line
kubectl logs -n <namespace> <pod-name> | grep -E "nmap|nc |tcpdump"

# 2. Check network connections
kubectl exec -n <namespace> <pod-name> -- ss -tulpn

# 3. Kill pod if unauthorized
kubectl delete pod -n <namespace> <pod-name> --force

# 4. Check if this is a security scan
# If authorized penetration test, whitelist source IP
```

**Questions to Answer**:
- Is this an authorized security scan?
- What was the target of the scan?
- Is this reconnaissance before attack?
- Should we block the source IP?

**Escalation**: Page Security Team Lead if:
- Not an authorized scan
- External IP was targeted
- Multiple tools executed in sequence

---

### 🔴 CRITICAL: Reverse Shell Detected

**What it means**: A reverse shell command was executed (bash -i, nc -e, /dev/tcp/). This is a classic post-exploitation technique.

**Immediate Actions**:
```bash
# 1. EMERGENCY: Kill pod immediately
kubectl delete pod -n <namespace> <pod-name> --force --grace-period=0

# 2. Check if other pods compromised
kubectl get pods -n <namespace> -o wide

# 3. Check network policies
kubectl get networkpolicy -n <namespace>

# 4. Capture logs before they rotate
kubectl logs -n <namespace> <pod-name> --previous > /tmp/incident-$(date +%s).log

# 5. Check for persistence mechanisms
kubectl get cronjobs -n <namespace>
kubectl get daemonsets -n <namespace>
```

**Questions to Answer**:
- How did attacker get initial access?
- Is this part of a larger campaign?
- What data did the pod have access to?
- Are there backdoors installed?

**Escalation**: Page ALL on-call engineers + Security Team Lead + CISO if:
- Confirmed active breach
- Production data accessible
- Lateral movement detected

---

### 🟡 WARNING: Terminal Shell in Production

**What it means**: Someone opened an interactive shell in a production container.

**Response**:
```bash
# 1. Check who accessed the pod
kubectl logs -n <namespace> <pod-name> | grep -i "exec"

# 2. Check audit logs
kubectl logs -n kube-system kube-apiserver-* | grep exec | grep <pod-name>

# 3. If unauthorized, revoke access
kubectl delete rolebinding -n <namespace> <binding-name>
```

**Usually**: Expected during debugging. Document in change log.

---

## Containment Procedures

### Isolate a Pod
```bash
# Add label to trigger NetworkPolicy
kubectl label pod -n <namespace> <pod-name> security.isolated=true

# Or apply emergency deny-all policy
cat <<EOF | kubectl apply -f -
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: emergency-isolate
  namespace: <namespace>
spec:
  podSelector:
    matchLabels:
      security.isolated: "true"
  policyTypes:
  - Ingress
  - Egress
EOF
```

### Scale Down Compromised Deployment
```bash
kubectl scale deployment -n <namespace> <deployment-name> --replicas=0
```

### Cordon Node (if node compromise suspected)
```bash
kubectl cordon <node-name>
kubectl drain <node-name> --ignore-daemonsets --force
```

---

## Investigation Commands

### Check Falco History
```bash
# Query Loki for related events
kubectl port-forward -n observability-system svc/platform-observability-loki 3100:3100

# Query with logcli or curl
curl "http://localhost:3100/loki/api/v1/query_range?query=
  {namespace=\"falco-system\"} |= \"<pod-name>\" &limit=100"
```

### Check Pod History
```bash
# Get pod events
kubectl get events -n <namespace> --field-selector involvedObject.name=<pod-name>

# Check previous container logs
kubectl logs -n <namespace> <pod-name> --previous

# Check image history
kubectl get pod -n <namespace> <pod-name> -o jsonpath='{.spec.containers[0].image}'
```

### Check Network Activity
```bash
# Get pod IP
kubectl get pod -n <namespace> <pod-name> -o jsonpath='{.status.podIP}'

# Check flow logs (if available)
# Check Cilium Hubble (if installed)
hubble observe --pod <namespace>/<pod-name>
```

---

## Post-Incident Actions

1. **Update Falco rules** if false positive
2. **Update whitelist** if legitimate behavior
3. **Document** in security incident tracker
4. **Review** RBAC if privilege escalation
5. **Rotate** credentials if compromise suspected
6. **Retrospective** within 48 hours for CRITICAL

---

## Contact Information

| Role | PagerDuty Schedule | Slack |
|------|-------------------|-------|
| Security On-Call | security-oncall | @security-oncall |
| Platform On-Call | platform-oncall | @platform-oncall |
| SRE Lead | sre-lead | @sre-lead |
| CISO | ciso-escalation | @ciso |

---

## Useful Links

- Grafana: `kubectl port-forward -n observability-system svc/platform-observability-prometheus-grafana 3000:80`
- Loki: `kubectl port-forward -n observability-system svc/platform-observability-loki 3100:3100`
- Falco Logs: `kubectl logs -n falco-system daemonset/falco -f`
- Falcosidekick Logs: `kubectl logs -n falco-system deployment/falco-falcosidekick -f`

---

*Last updated: 2026-05-10*
*Version: 1.0*
