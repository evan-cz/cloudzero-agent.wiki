# CloudZero Agent Installation Debugging Guide

This guide helps you diagnose and resolve CloudZero Agent installation issues based on the symptoms you observe. Start with what you see, follow the diagnostic steps, and find the resolution.

## Quick Symptom Lookup

| What You See | Go To Section |
|-------------|---------------|
| `helm install` command fails | [2. Helm Installation Issues](#2-helm-installation-issues) |
| Pods stuck in `Pending` | [4.1.1 Pods in Pending State](#411-pods-in-pending-state) |
| `ImagePullBackOff` or `ErrImagePull` | [4.1.2 ImagePullBackOff / ErrImagePull](#412-imagepullbackoff--errimagepull) |
| `CrashLoopBackOff` | [4.1.3 CrashLoopBackOff](#413-crashloopbackoff) |
| `init-cert` job failed | [4.2.1 init-cert Job Failed](#421-init-cert-job-failed) |
| `backfill` job failed | [4.2.2 backfill Job Failed](#422-backfill-job-failed) |
| Webhook validation errors | [4.3.1 Webhook Validation Failures](#431-webhook-validation-failures) |
| Connection timeouts in logs | [4.4 Network Connectivity Issues](#44-network-connectivity-issues) |
| Data not appearing in CloudZero | [4.5 Data Not Appearing](#45-data-not-appearing-in-cloudzero-platform) |
| High memory usage / OOMKilled | [4.6.1 High Memory Usage](#461-high-memory-usage) |
| Schema validation errors | [5.1 Deployment Automation Challenges](#51-deployment-automation-challenges) |

## When to Escalate

Contact CloudZero Support when:
- Data not appearing after 15+ minutes with all pods healthy
- Persistent certificate issues after following [troubleshooting steps](cert-trouble-shooting.md)
- Performance issues in large clusters after attempting scaling solutions
- Issues not covered in this guide

Gather the [diagnostic information](#7-information-collection-for-support) before contacting support.

---

## 1. Overview

This guide covers:
- **Helm installation failures** - Chart deployment issues
- **Pod startup problems** - Resources not starting correctly
- **Job failures** - One-time initialization tasks failing
- **Network and connectivity** - Access to required endpoints
- **Certificate and webhook issues** - Admission controller problems
- **Data pipeline** - Metrics not reaching CloudZero platform
- **Performance and scaling** - Resource constraints and optimization

**Related Documentation:**
- [Operational Troubleshooting Guide](troubleshooting-guide.md) - For running agent issues
- [Certificate Troubleshooting](cert-trouble-shooting.md) - Detailed certificate debugging
- [Helm Chart README](../../helm/README.md) - Configuration reference

---

## 2. Helm Installation Issues

### 2.1 Helm Commands Fail

#### Symptom: `helm install` or `helm upgrade` returns an error

**Common errors:**

**Schema validation error:**
```
Error: values don't meet the specifications of the schema(s)
```

**Diagnostic:**
```bash
# Validate your values file
helm template cloudzero-agent cloudzero/cloudzero-agent \
  -f your-values.yaml \
  --validate
```

**Resolution:**
- Check values syntax (YAML indentation, quotes)
- Ensure values match schema requirements
- Review schema errors for specific fields
- Use minimal overrides instead of copying entire values.yaml

**Chart not found:**
```
Error: failed to download "cloudzero/cloudzero-agent"
```

**Diagnostic:**
```bash
# Update helm repo
helm repo update cloudzero

# List available versions
helm search repo cloudzero/cloudzero-agent --versions
```

**Resolution:**
- Add CloudZero helm repository if not present
- Update repository index
- Check network access to chart repository

**Namespace or RBAC issues:**
```
Error: namespaces "cloudzero-agent" not found
```

**Diagnostic:**
```bash
# Check namespace
kubectl get namespace cloudzero-agent

# Check permissions
kubectl auth can-i create deployments -n cloudzero-agent
```

**Resolution:**
- Create namespace first: `kubectl create namespace cloudzero-agent`
- Verify RBAC permissions for Helm
- Use `--create-namespace` flag with helm install

### 2.2 Helm Succeeds But Resources Not Created

#### Symptom: `helm install` succeeds but pods don't appear

**Diagnostic:**
```bash
# Check helm release status
helm list -n cloudzero-agent

# Check helm release details
helm status cloudzero-agent -n cloudzero-agent

# Check for pending resources
kubectl get all -n cloudzero-agent
```

**Common causes:**
- Deployment hooks failing (check jobs)
- Resource quotas exceeded
- Admission webhooks (other than CloudZero) blocking resources

**Resolution:**
```bash
# Check events for clues
kubectl get events -n cloudzero-agent --sort-by='.lastTimestamp'

# Check resource quotas
kubectl get resourcequota -n cloudzero-agent
```

---

## 3. Initial Diagnostics: kubectl get all

After installation, start with a comprehensive view of all resources.

### 3.1 Expected Healthy State

```bash
kubectl get all -n cloudzero-agent
```

**Expected output for a healthy installation:**

```
NAME                                                    READY   STATUS      RESTARTS   AGE
pod/cloudzero-agent-aggregator-xxxxx-yyyyy              2/2     Running     0          10m
pod/cloudzero-agent-aggregator-xxxxx-zzzzz              2/2     Running     0          10m
pod/cloudzero-agent-aggregator-xxxxx-aaaaa              2/2     Running     0          10m
pod/cloudzero-agent-server-xxxxx-yyyyy                  2/2     Running     0          10m
pod/cloudzero-agent-webhook-server-xxxxx-yyyyy          1/1     Running     0          10m
pod/cloudzero-agent-webhook-server-xxxxx-zzzzz          1/1     Running     0          10m
pod/cloudzero-agent-webhook-server-xxxxx-aaaaa          1/1     Running     0          10m
pod/cloudzero-agent-cloudzero-state-metrics-xxxxx       1/1     Running     0          10m
pod/cloudzero-agent-backfill-xxxxx                      0/1     Completed   0          10m
pod/cloudzero-agent-confload-xxxxx                      0/1     Completed   0          10m
pod/cloudzero-agent-helmless-xxxxx                      0/1     Completed   0          10m
pod/cloudzero-agent-init-cert-xxxxx                     0/1     Completed   0          10m

NAME                                          TYPE        CLUSTER-IP      EXTERNAL-IP   PORT(S)    AGE
service/cloudzero-agent-aggregator            ClusterIP   10.100.x.x      <none>        8080/TCP   10m
service/cloudzero-agent-server                ClusterIP   10.100.x.x      <none>        8080/TCP   10m
service/cloudzero-agent-webhook-server        ClusterIP   10.100.x.x      <none>        443/TCP    10m
service/cloudzero-agent-cloudzero-state-metrics ClusterIP 10.100.x.x      <none>        8080/TCP   10m

NAME                                                  READY   UP-TO-DATE   AVAILABLE   AGE
deployment.apps/cloudzero-agent-aggregator            3/3     3            3           10m
deployment.apps/cloudzero-agent-server                1/1     1            1           10m
deployment.apps/cloudzero-agent-webhook-server        3/3     3            3           10m
deployment.apps/cloudzero-agent-cloudzero-state-metrics 1/1   1            1           10m
```

**Key indicators of health:**

✅ **All deployments:** READY matches expected replicas (e.g., 3/3, 1/1)
✅ **All long-running pods:** STATUS = `Running`, READY shows all containers (e.g., 2/2, 1/1)
✅ **All job pods:** STATUS = `Completed`
✅ **No restarts:** RESTARTS column = 0 (some restarts during startup are normal)

### 3.2 Quick Diagnostic Commands

**Get detailed pod status:**
```bash
kubectl get pods -n cloudzero-agent -o wide
```

**Check for problems:**
```bash
# Pods not running or not ready
kubectl get pods -n cloudzero-agent --field-selector=status.phase!=Running

# Recent events
kubectl get events -n cloudzero-agent --sort-by='.lastTimestamp' | tail -20

# Pod resource usage
kubectl top pods -n cloudzero-agent
```

**Check logs for errors:**
```bash
# Aggregator collector
kubectl logs -n cloudzero-agent deployment/cloudzero-agent-aggregator -c collector --tail=50

# Aggregator shipper
kubectl logs -n cloudzero-agent deployment/cloudzero-agent-aggregator -c shipper --tail=50

# Server collector
kubectl logs -n cloudzero-agent deployment/cloudzero-agent-server -c collector --tail=50

# Webhook server
kubectl logs -n cloudzero-agent deployment/cloudzero-agent-webhook-server --tail=50
```

**If you see problems, go to the relevant section:**
- Pods not `Running` → [4.1 Pods Not Starting](#41-pods-not-starting)
- Jobs not `Completed` → [4.2 Jobs Not Completing](#42-jobs-not-completing)
- Connection errors in logs → [4.4 Network Connectivity](#44-network-connectivity-issues)
- Certificate errors → [4.3 Certificate and Webhook Issues](#43-certificate-and-webhook-issues)

---

## 4. Symptom-Based Troubleshooting

### 4.1 Pods Not Starting

#### 4.1.1 Pods in Pending State

**Symptom:** Pods show `STATUS: Pending` for more than 2 minutes

**Diagnostic:**
```bash
# Get detailed pod info
kubectl describe pod -n cloudzero-agent <pod-name>

# Look for events at the bottom:
# - "FailedScheduling" indicates scheduling issues
# - Check "Conditions" section for specific blockers
```

**Common causes and resolutions:**

**A. Insufficient resources (CPU/Memory)**

Event message:
```
0/3 nodes are available: 3 Insufficient cpu, 3 Insufficient memory
```

Resolution:
```yaml
# values-override.yaml
components:
  aggregator:
    resources:
      requests:
        memory: "1Gi"  # Reduce if cluster is constrained
        cpu: "500m"
```

Or scale cluster to add more nodes.

**B. Node selector / affinity mismatch**

Event message:
```
0/3 nodes are available: 3 node(s) didn't match Pod's node affinity/selector
```

Resolution:
```bash
# Check node labels
kubectl get nodes --show-labels

# Adjust node selector in values
# Or remove nodeSelector if not needed
```

**C. PVC binding failures**

Event message:
```
persistentvolumeclaim "cloudzero-data" not found
```

Resolution:
```bash
# Check PVC status
kubectl get pvc -n cloudzero-agent

# Check storage class
kubectl get storageclass

# Verify storage provisioner is running
```

**D. Taints preventing scheduling**

Event message:
```
0/3 nodes are available: 3 node(s) had taints that the pod didn't tolerate
```

Resolution:
```yaml
# values-override.yaml
components:
  aggregator:
    tolerations:
      - key: "your-taint-key"
        operator: "Equal"
        value: "your-taint-value"
        effect: "NoSchedule"
```

#### 4.1.2 ImagePullBackOff / ErrImagePull

**Symptom:** Pods show `STATUS: ImagePullBackOff` or `ErrImagePull`

**CloudZero agent uses:** `public.ecr.aws/cloudzero/cloudzero-agent`

**Diagnostic:**
```bash
# Describe pod to see error details
kubectl describe pod -n cloudzero-agent <pod-name>

# Look for:
# - "Failed to pull image"
# - "unauthorized" or "authentication required"
# - "manifest unknown" or "not found"
# - Network timeouts

# Test if image is accessible from cluster
kubectl run test-image --image=public.ecr.aws/cloudzero/cloudzero-agent:latest --rm -it -- /bin/sh
```

**Common causes and resolutions:**

**A. Private registry requires authentication**

Event message:
```
Failed to pull image "your-registry/cloudzero-agent": unauthorized
```

Resolution:
```bash
# Create image pull secret
kubectl create secret docker-registry cloudzero-registry \
  --docker-server=your-registry.example.com \
  --docker-username=your-username \
  --docker-password=your-password \
  -n cloudzero-agent

# Add to values
```yaml
imagePullSecrets:
  - name: cloudzero-registry
```

**Example:** Init-cert jobs may fail because `bitnami/kubectl` image required pull secrets that weren't configured for the job.

**B. Image doesn't exist or wrong tag**

Event message:
```
Failed to pull image: manifest for cloudzero-agent:wrong-tag not found
```

Resolution:
```yaml
# Verify and correct image tag
image:
  repository: public.ecr.aws/cloudzero/cloudzero-agent
  tag: "1.2.3"  # Use specific version, not "latest" in production
```

**C. Network policy blocks registry access**

Event message:
```
Failed to pull image: dial tcp: i/o timeout
```

Resolution:
```bash
# Test connectivity to registry
kubectl run test-registry --image=curlimages/curl --rm -it -- \
  curl -v https://public.ecr.aws/v2/

# Check network policies
kubectl get networkpolicies -n cloudzero-agent
```

Allow egress to image registry in network policy.

**D. Rate limiting from registry**

Event message:
```
toomanyrequests: You have reached your pull rate limit
```

Resolution:
- Use authenticated registry access
- Configure image pull secrets with paid account
- Consider mirroring images to private registry

#### 4.1.3 CrashLoopBackOff

**Symptom:** Pods show `STATUS: CrashLoopBackOff` with increasing restart count

**Diagnostic:**
```bash
# Check current logs
kubectl logs -n cloudzero-agent <pod-name> -c <container-name> --tail=100

# Check previous container logs (before crash)
kubectl logs -n cloudzero-agent <pod-name> -c <container-name> --previous

# Describe pod for exit codes
kubectl describe pod -n cloudzero-agent <pod-name>
# Look for "Last State" showing exit code and reason
```

**Common causes and resolutions:**

**A. Application configuration error**

Log pattern:
```
Error: invalid configuration
Error: missing required parameter
panic: runtime error
```

Resolution:
- Review application logs for specific error
- Check values-override.yaml for configuration issues
- Verify all required secrets exist
- Check API key validity

**B. OOMKilled (Out of Memory)**

Last State shows:
```
Last State: Terminated
  Reason: OOMKilled
  Exit Code: 137
```

**Example:** Backfill jobs may be OOMKilled due to large cluster size.

Resolution:
```yaml
# values-override.yaml
components:
  aggregator:
    resources:
      limits:
        memory: "4Gi"  # Increase memory limit
      requests:
        memory: "2Gi"
```

For very large clusters, consider [federated mode](#461-high-memory-usage).

**C. Liveness probe failing**

Event message:
```
Liveness probe failed: HTTP probe failed
```

Resolution:
```yaml
# Adjust probe timing
components:
  aggregator:
    livenessProbe:
      initialDelaySeconds: 60  # Increase if slow startup
      timeoutSeconds: 10
```

**D. Dependency not available**

Log pattern:
```
Error: failed to connect to dependency
Error: timeout waiting for service
```

Resolution:
- Check that dependent services are running (e.g., webhook-server for backfill)
- Verify service DNS resolution
- Check network policies allow internal communication

### 4.2 Jobs Not Completing

The agent uses one-time jobs for initialization. If these fail, the agent may not function correctly.

**Common causes of job failures:**
- **RBAC permissions insufficient** - Jobs need permissions to create resources
- **Policy engines blocking** - OPA Gatekeeper, Kyverno policies denying job creation
- **Image pull issues** - Cannot access job images
- **Resource constraints** - Insufficient cluster resources

**Check for policy engines:**
```bash
# OPA Gatekeeper
kubectl get pods -n gatekeeper-system
kubectl get constraints

# Kyverno
kubectl get pods -n kyverno
kubectl get cpol,pol

# Check if policies are blocking jobs
kubectl get events -n cloudzero-agent | grep -i "denied\|blocked\|policy"
```

#### 4.2.1 init-cert Job Failed

**Symptom:** `cloudzero-agent-init-cert-*` pod shows `STATUS: Error` or `Failed`

**Purpose:** Generates TLS certificates for webhook server

**Diagnostic:**
```bash
# Check job status
kubectl get job -n cloudzero-agent | grep init-cert

# Get pod logs
kubectl logs -n cloudzero-agent job/cloudzero-agent-init-cert

# Describe job for events
kubectl describe job -n cloudzero-agent cloudzero-agent-init-cert
```

**Common causes and resolutions:**

**A. Image pull failure**

**Example:** Init-cert jobs may fail due to missing `imagePullSecrets` for `bitnami/kubectl` image.

Resolution:
```yaml
# values-override.yaml
initCertJob:
  imagePullSecrets:
    - name: your-registry-secret
```

**B. RBAC permissions insufficient**

The agent requires cluster-level read access to various Kubernetes resources.

Log pattern:
```
Error: failed to create secret: forbidden
```

Resolution:
```bash
# Verify service account permissions
kubectl auth can-i create secrets -n cloudzero-agent \
  --as=system:serviceaccount:cloudzero-agent:cloudzero-agent-init-cert

# Check if ClusterRole/ClusterRoleBinding were created
kubectl get clusterrole cloudzero-agent-init-cert
kubectl get clusterrolebinding cloudzero-agent-init-cert

# Verify general agent permissions
kubectl auth can-i get nodes --as=system:serviceaccount:cloudzero-agent:cloudzero-agent
kubectl auth can-i list pods --all-namespaces --as=system:serviceaccount:cloudzero-agent:cloudzero-agent
```

**C. Policy engine denying job**

OPA Gatekeeper, Kyverno, or other policy engines may block job creation based on security policies.

Log pattern:
```
Error: admission webhook denied the request
```

Resolution:
- Check policy engine logs for specific denial reason
- Review constraints/policies to understand requirements
- Verify the chart's default security context meets policy requirements (runs as non-root user 65534)
- Create policy exception if needed

**D. Certificate generation error**

Log pattern:
```
Error: failed to generate certificate
openssl: error while loading shared libraries
```

Resolution:
- Check init-cert image is correct and available
- Verify image is not corrupted
- Try re-running: `kubectl delete job -n cloudzero-agent cloudzero-agent-init-cert`
- Helm will recreate the job on next upgrade

#### 4.2.2 backfill Job Failed

**Symptom:** `cloudzero-agent-backfill-*` pod shows `STATUS: Error` or `Failed`

**Purpose:** Backfills existing Kubernetes resources into CloudZero's tracking system

**Diagnostic:**
```bash
# Check job status
kubectl get job -n cloudzero-agent | grep backfill

# Get pod logs
kubectl logs -n cloudzero-agent job/cloudzero-agent-backfill --tail=100

# Check previous attempts if job restarted
kubectl logs -n cloudzero-agent job/cloudzero-agent-backfill --previous
```

**Common causes and resolutions:**

**A. Cannot reach webhook server**

Log pattern:
```
Error: failed to connect to webhook
Error: dial tcp: connection refused
Error: TLS handshake timeout
```

**Example:** TLS handshake errors may occur between backfill job and webhook due to certificate issues.

Resolution:
1. Verify webhook service is running:
```bash
kubectl get pods -n cloudzero-agent | grep webhook-server
kubectl get svc -n cloudzero-agent cloudzero-agent-webhook-server
```

2. Check webhook service endpoint:
```bash
kubectl get endpoints -n cloudzero-agent cloudzero-agent-webhook-server
# Should show IP addresses of webhook pods
```

3. Test connectivity from backfill job:
```bash
kubectl run test-webhook --image=curlimages/curl --rm -it -n cloudzero-agent -- \
  curl -k https://cloudzero-agent-webhook-server.cloudzero-agent.svc.cluster.local:443/healthz
```

**B. Istio/service mesh interference**

**Example:** Backfill may fail due to Istio mTLS issues.

**Note:** The chart already configures `appProtocol: https` and disables Istio injection for webhook pods by default.

If backfill still fails with Istio, check:
```bash
# Verify webhook service has appProtocol
kubectl get svc -n cloudzero-agent -o yaml | grep -A2 "name: http"

# Check if namespace-level injection is forcing sidecars
kubectl get namespace cloudzero-agent -o yaml | grep istio-injection
```

If issues persist, you may need additional Istio exclusions:
```yaml
# values-override.yaml
insightsController:
  server:
    service:
      annotations:
        traffic.sidecar.istio.io/excludeInboundPorts: "443"

components:
  webhookServer:
    backfill:
      podAnnotations:
        sidecar.istio.io/inject: "false"
```

See also: [4.3.2 Service Mesh Interference](#432-service-mesh-interference-istiolinkerd)

**C. RBAC/API access insufficient**

Log pattern:
```
Error: failed to list pods: forbidden
Error: failed to get namespace: forbidden
```

Resolution:
```bash
# Verify ClusterRole includes necessary permissions
kubectl describe clusterrole cloudzero-agent-backfill

# Check ClusterRoleBinding
kubectl get clusterrolebinding cloudzero-agent-backfill
```

**D. OOMKilled during processing**

Last State shows:
```
Reason: OOMKilled
Exit Code: 137
```

**Example:** Backfill jobs may be OOMKilled in large cluster.

Resolution:
```yaml
# values-override.yaml
components:
  webhookServer:
    backfill:
      resources:
        limits:
          memory: "4Gi"
        requests:
          memory: "2Gi"
```

**E. Policy engine denying job**

OPA Gatekeeper, Kyverno, or other policy engines may block job creation.

Log pattern:
```
Error: admission webhook denied the request
```

Resolution:
- Check policy engine logs for specific denial reason
- Review the chart's default security context (runs as non-root user 65534)
- Verify job configuration meets policy requirements
- Create policy exception if needed

#### 4.2.3 confload/helmless Job Failed

**Symptom:** `cloudzero-agent-confload-*` or `cloudzero-agent-helmless-*` pod shows `STATUS: Error` or `Failed`

**Purpose:** Load configuration and perform Helm-less setup tasks

**Diagnostic:**
```bash
# Check job status
kubectl get job -n cloudzero-agent | grep -E 'confload|helmless'

# Get logs
kubectl logs -n cloudzero-agent job/cloudzero-agent-confload
kubectl logs -n cloudzero-agent job/cloudzero-agent-helmless
```

**Common causes and resolutions:**

**A. Configuration errors**

Log pattern:
```
Error: invalid configuration
Error: failed to parse config
```

Resolution:
- Review values-override.yaml for syntax errors
- Verify all required configuration fields present
- Check logs for specific validation errors

**B. Cannot reach CloudZero API**

Log pattern:
```
Error: failed to connect to api.cloudzero.com
Error: timeout connecting to API
```

Resolution:
- Verify network egress to `api.cloudzero.com`
- Check network policies allow API access
- Test connectivity: see [4.4.1 Cannot Reach CloudZero API](#441-cannot-reach-cloudzero-api)

**C. Invalid API key**

Log pattern:
```
Error: authentication failed
Error: invalid API key
Error: 401 Unauthorized
```

Resolution:
- Verify API key is correct in secret
- Check secret exists and is mounted correctly:
```bash
kubectl get secret -n cloudzero-agent cloudzero-agent-api-key
kubectl describe pod -n cloudzero-agent <confload-pod> | grep -A5 Mounts
```

**D. Policy engine blocking job**

OPA Gatekeeper, Kyverno, or other policy engines may block job creation.

Resolution:
- Check policy engine logs for specific denial reason
- Review the chart's default security context (runs as non-root user 65534)
- Verify job configuration meets policy requirements
- Create policy exception if needed

### 4.3 Certificate and Webhook Issues

#### 4.3.1 Webhook Validation Failures

**Symptom:** Webhook not validating resources, or validation errors in pod creation

**Diagnostic:**
```bash
# Check ValidatingWebhookConfiguration
kubectl get validatingwebhookconfiguration cloudzero-agent-webhook

# Describe for details
kubectl describe validatingwebhookconfiguration cloudzero-agent-webhook

# Check webhook service
kubectl get svc -n cloudzero-agent cloudzero-agent-webhook-server

# Test webhook endpoint
kubectl run test-webhook --image=curlimages/curl --rm -it -n cloudzero-agent -- \
  curl -k https://cloudzero-agent-webhook-server.cloudzero-agent.svc.cluster.local:443/healthz
```

**Common causes and resolutions:**

**A. Certificate not issued or expired**

Webhook configuration shows:
```yaml
caBundle: ""  # Empty or missing
```

Resolution:
```bash
# Check if init-cert job completed
kubectl get job -n cloudzero-agent cloudzero-agent-init-cert

# Check if secret was created
kubectl get secret -n cloudzero-agent cloudzero-agent-webhook-tls

# If missing, delete and recreate init-cert job
kubectl delete job -n cloudzero-agent cloudzero-agent-init-cert
helm upgrade cloudzero-agent cloudzero/cloudzero-agent -n cloudzero-agent -f values-override.yaml
```

**B. CA bundle mismatch**

Log pattern in webhook pods:
```
Error: TLS handshake error
Error: certificate signed by unknown authority
```

Resolution:
- Verify caBundle in ValidatingWebhookConfiguration matches the CA used to sign certificate
- Check that init-cert job completed successfully and updated the configuration

**C. Service mesh creating TLS conflicts**

**Example:** TLS handshake errors may occur due to Istio mTLS interference.

See: [4.3.2 Service Mesh Interference](#432-service-mesh-interference-istiolinkerd)

**D. Webhook pods not ready**

Check webhook pod status:
```bash
kubectl get pods -n cloudzero-agent | grep webhook-server

# If not Running, investigate pod issues
kubectl describe pod -n cloudzero-agent <webhook-pod>
```

**E. Webhook not receiving requests**

Test webhook directly:
```bash
# Create test AdmissionReview request file
cat > /tmp/admission-review.json <<EOF
{
  "apiVersion": "admission.k8s.io/v1",
  "kind": "AdmissionReview",
  "request": {
    "uid": "test-12345",
    "kind": {"group": "", "version": "v1", "kind": "Pod"},
    "resource": {"group": "", "version": "v1", "resource": "pods"},
    "namespace": "default",
    "operation": "CREATE",
    "object": {
      "apiVersion": "v1",
      "kind": "Pod",
      "metadata": {"name": "test-pod"},
      "spec": {"containers": [{"name": "test", "image": "nginx"}]}
    }
  }
}
EOF

# Port-forward and test
kubectl port-forward -n cloudzero-agent svc/cloudzero-agent-webhook-server 8443:443

# In another terminal
curl -k -X POST https://localhost:8443/validate \
  -H "Content-Type: application/json" \
  -d @/tmp/admission-review.json
```

**For detailed certificate troubleshooting**, see: [cert-trouble-shooting.md](cert-trouble-shooting.md)

#### 4.3.2 Service Mesh Interference (Istio/Linkerd)

**Symptom:** Webhook issues, extra containers in pods, TLS handshake errors

**Default Mesh Configuration:**

The CloudZero agent chart is pre-configured for service mesh compatibility:
- ✅ Webhook pods have `sidecar.istio.io/inject: "false"` by default
- ✅ Webhook service has `appProtocol: https` configured
- ✅ All components run as non-root user (65534)

**Most service mesh issues should not occur with default configuration.** If you still experience issues:
- Check for namespace-level mesh injection overriding pod-level exclusions
- Verify mesh configuration doesn't force sidecars on all pods
- Review cross-cluster routing if applicable

**Diagnostic:**
```bash
# Check for service mesh
kubectl get pods -n istio-system  # Istio
kubectl get pods -n linkerd        # Linkerd

# Check if namespace has mesh injection enabled
kubectl get namespace cloudzero-agent -o jsonpath='{.metadata.labels}' | grep -E "istio-injection|linkerd"

# Check webhook pods for sidecar injection
kubectl describe pod -n cloudzero-agent <webhook-pod> | grep -E "istio|linkerd|envoy"

# Look for extra containers (should be 1/1 for webhook, 2/2 for aggregator/server)
kubectl get pods -n cloudzero-agent -o wide
```

**Common issues and resolutions:**

**A. Automatic mTLS injection on webhook pods**

Symptom: Webhook pods show 2/2 containers instead of 1/1

**Note:** The chart already disables Istio sidecar injection by default (`sidecar.istio.io/inject: "false"`).

If you still see sidecars, check:
```bash
# Verify webhook pod doesn't have sidecars
kubectl get pods -n cloudzero-agent | grep webhook
# Should show 1/1, not 2/2

# Check if namespace has mesh injection enabled
kubectl get namespace cloudzero-agent -o jsonpath='{.metadata.labels}' | grep istio-injection
```

If namespace-level injection is overriding pod-level exclusion, work with your platform team to exclude the cloudzero-agent namespace.

**B. Service appProtocol configuration**

**Note:** The chart already sets `appProtocol: https` on the webhook service by default for proper Istio routing.

If you still experience issues, verify the configuration:
```bash
# Check webhook service configuration
kubectl get svc -n cloudzero-agent cloudzero-agent-webhook-server -o yaml | grep appProtocol
# Should show: appProtocol: https
```

**C. Cross-cluster routing issues**

**Example:** Issues with Istio multi-cluster routing affecting webhook communication.

Resolution:
- Configure Istio ServiceEntry for webhook service
- Exclude webhook from cross-cluster routing
- Consult Istio documentation for multi-cluster webhook configuration

**D. Port protocol issues**

Symptom: Connection failures or unexpected protocol errors

**Note:** The chart already sets `appProtocol: https` which should handle most protocol routing issues.

If issues persist with complex Istio configurations, you may need to exclude specific ports:
```yaml
# values-override.yaml
insightsController:
  server:
    service:
      annotations:
        # Exclude webhook port from Istio interception
        traffic.sidecar.istio.io/excludeInboundPorts: "443"
        traffic.sidecar.istio.io/excludeOutboundPorts: "443"
```

### 4.4 Network Connectivity Issues

#### 4.4.1 Cannot Reach CloudZero API

**Symptom:** Connection timeouts or failures to `api.cloudzero.com` in logs

**Required endpoints:**
- `api.cloudzero.com` - CloudZero API
- `https://cz-live-container-analysis-<ORGID>.s3.amazonaws.com` - Customer S3 bucket
- `*.s3.amazonaws.com` - S3 service endpoints (if using VPC endpoints)

**Diagnostic:**
```bash
# Test from within cluster (creates temporary pod)
kubectl run test-api --image=curlimages/curl --rm -it -- \
  curl -v https://api.cloudzero.com/healthz

# Check logs for connection errors
kubectl logs -n cloudzero-agent deployment/cloudzero-agent-aggregator -c shipper | grep -i "api.cloudzero"
kubectl logs -n cloudzero-agent job/cloudzero-agent-confload | grep -i error

# Check for network policies that might block egress
kubectl get networkpolicies -n cloudzero-agent
kubectl get networkpolicies --all-namespaces | grep cloudzero
```

**Common causes and resolutions:**

**A. Network policy blocking egress**

**Example:** Organizations with restrictive default-deny egress policies requiring explicit whitelist.

Resolution:
```yaml
# Create NetworkPolicy allowing CloudZero API access
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: cloudzero-agent-egress
  namespace: cloudzero-agent
spec:
  podSelector:
    matchLabels:
      app.kubernetes.io/name: cloudzero-agent
  policyTypes:
  - Egress
  egress:
  - to:
    - namespaceSelector: {}
    ports:
    - protocol: TCP
      port: 443
  - to:  # Allow DNS
    - namespaceSelector: {}
      podSelector:
        matchLabels:
          k8s-app: kube-dns
    ports:
    - protocol: UDP
      port: 53
```

Or update existing network policies to allow egress to external HTTPS (port 443).

**B. Firewall or security group blocking**

Resolution:
- Work with network team to whitelist `api.cloudzero.com` (IP: check current)
- Allow outbound HTTPS (port 443) from cluster nodes/pods
- If using proxy, configure proxy settings

**C. DNS resolution failure**

Diagnostic:
```bash
kubectl run test-dns --image=busybox --rm -it -- nslookup api.cloudzero.com
```

Resolution:
- Verify CoreDNS/kube-dns is running
- Check DNS configuration in cluster
- Verify DNS egress is allowed in network policies

**D. Proxy authentication required**

Log pattern:
```
Error: Proxy Authentication Required (407)
```

Resolution:
```yaml
# values-override.yaml
components:
  aggregator:
    env:
      - name: HTTP_PROXY
        value: "http://proxy.example.com:8080"
      - name: HTTPS_PROXY
        value: "http://proxy.example.com:8080"
      - name: NO_PROXY
        value: "localhost,127.0.0.1,.svc,.cluster.local"
```

#### 4.4.2 Cannot Reach S3 Buckets

**Symptom:** S3 upload failures, connection timeouts to S3 endpoints

**Diagnostic:**
```bash
# Check shipper logs for S3 errors
kubectl logs -n cloudzero-agent deployment/cloudzero-agent-aggregator -c shipper | grep -i s3

# Test S3 connectivity
kubectl run test-s3 --image=amazon/aws-cli --rm -it -- \
  aws s3 ls s3://cz-live-container-analysis-<ORGID>/ --region us-east-1
```

**Common causes and resolutions:**

**A. Network policy blocking S3 access**

**Example:** VPC policies may be blocking S3 service endpoints.

Resolution:
```yaml
# Allow egress to S3 (may need specific IP ranges)
# Option 1: Allow all HTTPS egress
# Option 2: Use VPC endpoints for S3
```

Work with network team to:
- Whitelist `*.s3.amazonaws.com`
- Configure VPC endpoints for S3 access
- Allow outbound HTTPS to S3 IP ranges

**B. IAM/IRSA permissions incorrect**

Log pattern:
```
Error: Access Denied (403)
Error: InvalidAccessKeyId
```

Resolution:
- Verify IAM role has S3 PutObject permissions for customer bucket
- Check IRSA (IAM Roles for Service Accounts) configuration
- Verify service account annotations match IAM role

**C. Bucket doesn't exist or wrong region**

Log pattern:
```
Error: NoSuchBucket
Error: PermanentRedirect
```

Resolution:
- Verify bucket name matches `cz-live-container-analysis-<ORGID>`
- Check bucket exists in correct region (us-east-1)
- Verify organization ID is correct

**D. Pre-signed URL issues**

Resolution:
- Check CloudZero Service Side DB for S3 bucket configuration
- Verify API key has access to generate presigned URLs
- Contact CloudZero support if bucket configuration issue

#### 4.4.3 Internal Component Communication Failures

**Symptom:** Components cannot reach each other within cluster

**Diagnostic:**
```bash
# Test agent-server -> aggregator
kubectl run test-internal --image=curlimages/curl --rm -it -n cloudzero-agent -- \
  curl -v http://cloudzero-agent-aggregator.cloudzero-agent.svc.cluster.local:8080/healthz

# Check service endpoints
kubectl get endpoints -n cloudzero-agent

# Check for network policies
kubectl get networkpolicies -n cloudzero-agent
kubectl describe networkpolicy -n cloudzero-agent
```

**Common causes and resolutions:**

**A. Network policy blocking internal traffic**

Resolution:
```yaml
# Ensure NetworkPolicy allows internal communication
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: cloudzero-agent-internal
  namespace: cloudzero-agent
spec:
  podSelector:
    matchLabels:
      app.kubernetes.io/name: cloudzero-agent
  policyTypes:
  - Ingress
  - Egress
  ingress:
  - from:
    - namespaceSelector:
        matchLabels:
          name: cloudzero-agent
    - podSelector: {}
  egress:
  - to:
    - namespaceSelector:
        matchLabels:
          name: cloudzero-agent
    - podSelector: {}
```

**B. Service misconfiguration**

Resolution:
```bash
# Verify services have endpoints
kubectl get endpoints -n cloudzero-agent

# If no endpoints, check pod labels match service selector
kubectl get svc -n cloudzero-agent cloudzero-agent-aggregator -o yaml | grep -A5 selector
kubectl get pods -n cloudzero-agent --show-labels | grep aggregator
```

**C. Service mesh routing issues**

**Example:** Some environments encounter Istio multi-cluster routing problems affecting internal communication.

Resolution:
- Check service mesh configuration
- Verify VirtualServices and DestinationRules
- Consider excluding certain services from mesh

### 4.5 Data Not Appearing in CloudZero Platform

#### 4.5.1 All Pods Healthy But No Data

**Symptom:** All pods running, no errors, but data not appearing in CloudZero dashboard

**Expected timeline:** Data should appear within **10-15 minutes** after installation.

**Diagnostic:**
```bash
# Check all pods are healthy
kubectl get pods -n cloudzero-agent

# Check shipper is uploading files
kubectl logs -n cloudzero-agent deployment/cloudzero-agent-aggregator -c shipper --tail=50 | grep -i upload

# Check for errors
kubectl logs -n cloudzero-agent deployment/cloudzero-agent-aggregator -c collector --tail=50 | grep -i error
kubectl logs -n cloudzero-agent deployment/cloudzero-agent-aggregator -c shipper --tail=50 | grep -i error
```

**Common causes and resolutions:**

**A. Waiting period normal (< 15 minutes)**

Resolution: **Wait** - Initial data ingestion takes 10-15 minutes.

**B. Validator detected issues**

**Example:** Clusters may enter ERROR state detected by validator.

Resolution:
- Check CloudZero Service Side DB for validator output
- Contact CloudZero support with cluster name and organization ID
- Review validator findings

**C. S3 upload failures**

Log pattern:
```
Error uploading to S3
Failed to upload file
```

Resolution: See [4.4.2 Cannot Reach S3 Buckets](#442-cannot-reach-s3-buckets)

**D. API key invalid or revoked**

Log pattern:
```
Authentication failed
401 Unauthorized
Invalid API key
```

Resolution:
```bash
# Verify secret exists and has correct key
kubectl get secret -n cloudzero-agent cloudzero-agent-api-key

# If needed, update secret
kubectl delete secret -n cloudzero-agent cloudzero-agent-api-key
kubectl create secret generic cloudzero-agent-api-key \
  --from-literal=api-key=<your-api-key> \
  -n cloudzero-agent

# Restart pods to pick up new secret
kubectl rollout restart deployment -n cloudzero-agent
```

**E. Data being collected but not shipped**

Resolution:
```bash
# Check aggregator disk space
kubectl exec -n cloudzero-agent deployment/cloudzero-agent-aggregator -c shipper -- df -h /data

# Check for stuck files
kubectl exec -n cloudzero-agent deployment/cloudzero-agent-aggregator -c shipper -- ls -lh /data
```

#### 4.5.2 Some Metrics Missing

**Symptom:** Some data appears, but specific metrics or labels missing

**Diagnostic:**
```bash
# Check kube-state-metrics pod
kubectl get pods -n cloudzero-agent | grep state-metrics
kubectl logs -n cloudzero-agent deployment/cloudzero-agent-cloudzero-state-metrics

# Check agent-server targets
kubectl logs -n cloudzero-agent deployment/cloudzero-agent-server -c collector | grep -i target

# Check webhook is processing resources
kubectl logs -n cloudzero-agent deployment/cloudzero-agent-webhook-server | grep -i "processing"
```

**Common causes and resolutions:**

**A. KSM metrics not being scraped**

**Example:** Missing kube-state-metrics data.

Resolution:
```bash
# Verify KSM endpoint is reachable
kubectl run test-ksm --image=curlimages/curl --rm -it -n cloudzero-agent -- \
  curl http://cloudzero-agent-cloudzero-state-metrics.cloudzero-agent.svc.cluster.local:8080/metrics

# Check if agent-server is configured to scrape KSM
kubectl get configmap -n cloudzero-agent cloudzero-agent-server-config -o yaml | grep -i kube-state
```

**B. Webhook not capturing resource metadata**

**Example:** Annotations may not appear in CloudZero.

Resolution:
- Verify webhook is running and receiving admission requests
- Check webhook logs for processing errors
- Verify webhook configuration includes relevant resource types
- Check that resources have expected annotations/labels

```bash
# Test webhook is receiving requests
kubectl logs -n cloudzero-agent deployment/cloudzero-agent-webhook-server --tail=100 | grep -i admission
```

**C. Label/annotation filtering**

Resolution:
```yaml
# Adjust label selectors if needed
# Check values for any exclusions or filters
```

**D. Specific resource types not monitored**

Resolution:
```bash
# Verify resource types are included in scrape configuration
kubectl get configmap -n cloudzero-agent cloudzero-agent-server-config -o yaml
```

#### 4.5.3 Data Stopped Flowing

**Symptom:** Data was appearing, but has stopped

**Diagnostic:**
```bash
# Check for pod restarts
kubectl get pods -n cloudzero-agent -o wide

# Check recent events
kubectl get events -n cloudzero-agent --sort-by='.lastTimestamp' | tail -20

# Check logs for new errors
kubectl logs -n cloudzero-agent deployment/cloudzero-agent-aggregator -c shipper --tail=100 | grep -i error
```

**Common causes and resolutions:**

**A. Pod restarts due to resource issues**

Resolution: See [4.6.1 High Memory Usage](#461-high-memory-usage)

**B. Network connectivity changed**

**Example:** Clusters may enter error state after network changes.

Resolution:
- Check recent network policy changes
- Verify egress rules still allow CloudZero API and S3
- Test connectivity: See [4.4 Network Connectivity](#44-network-connectivity-issues)

**C. API key rotated**

Resolution:
- Update secret with new API key
- Shipper supports dynamic secret rotation (no restart needed)
- Verify new key is valid

**D. Storage full**

Resolution:
```bash
# Check disk space
kubectl exec -n cloudzero-agent deployment/cloudzero-agent-aggregator -c shipper -- df -h

# If full, check for stuck files or shipping issues
```

### 4.6 Performance and Scale Issues

#### 4.6.1 High Memory Usage

**Symptom:** Agent pods consuming excessive memory, OOMKilled events

**Diagnostic:**
```bash
# Check current memory usage
kubectl top pods -n cloudzero-agent

# Check for OOMKilled events
kubectl get events -n cloudzero-agent --field-selector reason=OOMKilled

# Check pod memory limits
kubectl get pods -n cloudzero-agent -o jsonpath='{range .items[*]}{.metadata.name}{"\t"}{.spec.containers[*].resources.limits.memory}{"\n"}{end}'
```

**Example:** Backfill jobs may be OOMKilled in large cluster.

**Common causes and resolutions:**

**A. Cluster too large for default resources**

Resolution:
```yaml
# values-override.yaml
components:
  aggregator:
    resources:
      limits:
        memory: "4Gi"  # Increase based on cluster size
      requests:
        memory: "2Gi"

  server:
    resources:
      limits:
        memory: "4Gi"
      requests:
        memory: "2Gi"
```

**B. Consider federated/daemonset mode for large clusters**

For clusters with:
- 1000+ nodes
- 10000+ pods
- High cardinality metrics

Enable federated mode:
```yaml
# values-override.yaml
federated:
  enabled: true
```

This deploys agent as DaemonSet with local sampling, reducing centralized processing load.

**C. Backfill job memory insufficient**

Resolution:
```yaml
# values-override.yaml
components:
  webhookServer:
    backfill:
      resources:
        limits:
          memory: "4Gi"
        requests:
          memory: "2Gi"
```

**For detailed sizing guidance**, see: `docs/sizing-guide.md`

#### 4.6.2 Slow Webhook Response Times

**Symptom:** Webhook latency high, admission timeouts

**Example:** Some environments experience slow webhook response times.

**Diagnostic:**
```bash
# Check webhook pod resource usage
kubectl top pods -n cloudzero-agent | grep webhook

# Check webhook logs for slow requests
kubectl logs -n cloudzero-agent deployment/cloudzero-agent-webhook-server | grep -i latency

# Check for resource throttling
kubectl describe pod -n cloudzero-agent <webhook-pod> | grep -i throttl
```

**Common causes and resolutions:**

**A. Insufficient webhook replicas**

Resolution:
```yaml
# values-override.yaml
components:
  webhookServer:
    replicas: 5  # Increase based on cluster activity
```

**B. Resource limits too low**

Resolution:
```yaml
# values-override.yaml
components:
  webhookServer:
    resources:
      limits:
        cpu: "1000m"
        memory: "512Mi"
      requests:
        cpu: "500m"
        memory: "256Mi"
```

**C. Network latency**

Resolution:
- Ensure webhook pods are on same nodes/zones as API server if possible
- Check for network policies adding latency
- Consider service mesh overhead

#### 4.6.3 Data Processing Delays

**Symptom:** Aggregator falling behind, queue depth increasing

**Diagnostic:**
```bash
# Check aggregator logs for queue depth
kubectl logs -n cloudzero-agent deployment/cloudzero-agent-aggregator -c collector | grep -i queue

# Check aggregator resource usage
kubectl top pods -n cloudzero-agent | grep aggregator

# Check remote write metrics
kubectl logs -n cloudzero-agent deployment/cloudzero-agent-server -c collector | grep -i "remote write"
```

**Resolution:**

**A. Scale aggregator horizontally**

```yaml
# values-override.yaml
components:
  aggregator:
    replicas: 5  # Increase based on cluster size
```

**B. Increase aggregator resources**

```yaml
# values-override.yaml
components:
  aggregator:
    resources:
      limits:
        cpu: "2000m"
        memory: "4Gi"
      requests:
        cpu: "1000m"
        memory: "2Gi"
```

**C. Adjust retention/buffer settings**

Consult sizing guide and CloudZero support for advanced tuning.

---

## 5. Configuration and Deployment Issues

### 5.1 Deployment Automation Challenges

#### Common Problems

- Using raw template files instead of helm template rendering
- Copying entire values.yaml instead of minimal overrides
- Upgrade difficulties due to excessive customization
- Schema validation errors

#### Symptoms

- Frequent deployment failures during updates
- "Template changes broke our deployment" complaints
- Schema validation errors
- Upgrade issues between versions

#### Best Practices

**For Karpenter Users:**

❌ **Avoid:** Using raw template files directly (subject to change)

✅ **Recommended:** Use `helm template` to generate single rendered file:
```bash
helm template cloudzero-agent cloudzero/cloudzero-agent \
  -f values-override.yaml > cloudzero-agent-rendered.yaml
```

Abstract the required variables in values-override.yaml:
- `apiKey` (or `existingSecretName` for existing secrets)
- `clusterName` (required on AWS; auto-detected on GKE; may be needed on Azure)

**For ArgoCD/Flux Users:**

❌ **Avoid:** Copying entire values.yaml file

✅ **Recommended:** Only override necessary values in values-override.yaml

Example minimal override:
```yaml
# values-override.yaml
apiKey: "your-api-key"
clusterName: "production-cluster"

# cloudAccountId and region are usually auto-detected
# Only override if auto-detection fails or you need specific values
# cloudAccountId: "123456789012"
# region: "us-east-1"

# Only override what you need to change
components:
  aggregator:
    replicas: 5
```

#### Schema Validation Benefits

The chart includes JSON schema validation to prevent deployment errors:

```bash
# Validate your values before deploying
helm template cloudzero-agent cloudzero/cloudzero-agent \
  -f values-override.yaml \
  --validate
```

Schema validation catches:
- Invalid field names
- Wrong data types
- Missing required fields
- Out-of-range values

#### Resolution

1. **Switch to minimal overrides** - Only specify values you need to change
2. **Use helm template** - Generate static manifests for GitOps workflows
3. **Leverage schema validation** - Catch errors before deployment
4. **Test upgrades** - Always test chart upgrades in non-production first

### 5.2 Secret Management Issues

#### Supported Methods

1. **Kubernetes Native Secrets** (default)
2. **Direct Values** - API key as direct value in configuration
3. **External Secret Managers** - AWS Secrets Manager, HashiCorp Vault, etc.

#### Common Problems

**A. API key validation failures**

Symptom: Validator fails install immediately if secret is bad

Diagnostic:
```bash
# Check validator logs from confload job
kubectl logs -n cloudzero-agent job/cloudzero-agent-confload

# Check if secret exists
kubectl get secret -n cloudzero-agent cloudzero-agent-api-key
```

Resolution:
- Verify API key is correct
- Check secret format matches expected structure
- Validator will report test failure in logs if secret is invalid

**B. External secret manager configuration**

For external secret management, ensure correct:
- Pre-existing secret name
- Secret file path
- Provider-specific settings

Example using existing Kubernetes secret:
```yaml
# values-override.yaml
existingSecretName: "cloudzero-api-key"
clusterName: "production-cluster"
```

**Note:** When using `existingSecretName`, do not set `apiKey`. The secret must contain the API key data.

**C. Secret rotation**

The shipper component supports **dynamic secret rotation** - no pod restart needed.

Process:
1. Update secret in Kubernetes or external manager
2. Shipper detects new secret automatically
3. Starts using new secret for uploads

Diagnostic:
```bash
# Monitor shipper logs for secret reload
kubectl logs -n cloudzero-agent deployment/cloudzero-agent-aggregator -c shipper -f
```

#### Resolution

- Validator provides immediate feedback on secret validity
- Shipper handles rotation gracefully without restarts
- Refer to `docs/aws-secrets-manager-guide.md` for AWS Secrets Manager setup
- For other secret managers, ensure proper configuration per vendor docs

### 5.3 Image Management

#### Private Registry Configuration

**Capability:** Customers can mirror CloudZero agent image to private registries

**Configuration:**
```yaml
# values-override.yaml
image:
  repository: your-registry.example.com/cloudzero-agent
  tag: "1.2.3"
  pullPolicy: IfNotPresent

imagePullSecrets:
  - name: your-registry-secret
```

#### Single Image Design

All agent utilities use a **single image** for simplified management:
- collector
- shipper
- webhook
- validator
- utility jobs (backfill, confload, etc.)

This means only one image needs to be mirrored and managed.

#### Image Pull Secrets for Jobs

**Example:** Init-cert jobs may fail due to missing imagePullSecrets for `bitnami/kubectl` image.

Ensure imagePullSecrets are configured for all components including jobs:
```yaml
# values-override.yaml
imagePullSecrets:
  - name: your-registry-secret

initCertJob:
  imagePullSecrets:
    - name: your-registry-secret
```

#### Air-Gapped Limitations

**Not supported:** Air-gapped systems without external connectivity

**Required:** Agent must have external connectivity to:
- CloudZero API (`api.cloudzero.com`)
- Customer S3 bucket

**Support scope:** Limited support for air-gapped environments

#### Resolution

1. Mirror image to private registry if needed
2. Configure image repository and pull secrets
3. Ensure external connectivity requirements are met
4. Contact support if special requirements exist

---

## 6. Component-Specific Deep Dives

### 6.1 Agent Server (Prometheus)

**Purpose:** Collects metrics via Prometheus scraping and remote write to aggregator

**Common issues:**

**A. Targets not discovered**

Diagnostic:
```bash
kubectl logs -n cloudzero-agent deployment/cloudzero-agent-server -c collector | grep -i "target"
```

Resolution:
- Verify RBAC permissions for discovery
- Check ServiceMonitor/PodMonitor configurations
- Verify network policies allow scraping

**B. Scrape failures**

Log pattern:
```
Error scraping target
Context deadline exceeded
```

Resolution:
- Check target endpoints are reachable
- Verify target pods are running
- Increase scrape timeout if needed

**C. Remote write errors**

Log pattern:
```
Error sending remote write
Failed to write to aggregator
```

Resolution:
- Verify aggregator is reachable
- Check aggregator capacity
- Review network policies

### 6.2 Webhook Server

**Purpose:** Captures resource metadata during creation/update for cost allocation

**Common issues:**

**A. Not receiving admission requests**

Diagnostic:
```bash
# Check ValidatingWebhookConfiguration
kubectl get validatingwebhookconfiguration cloudzero-agent-webhook

# Check webhook logs
kubectl logs -n cloudzero-agent deployment/cloudzero-agent-webhook-server
```

Resolution:
- Verify ValidatingWebhookConfiguration exists and is correct
- Check caBundle is populated
- See: [4.3 Certificate and Webhook Issues](#43-certificate-and-webhook-issues)

**B. Certificate issues**

See: [4.3.1 Webhook Validation Failures](#431-webhook-validation-failures)

**C. Resource filtering problems**

Diagnostic:
```bash
# Check webhook configuration for filters
kubectl get validatingwebhookconfiguration cloudzero-agent-webhook -o yaml | grep -A10 rules
```

Resolution:
- Verify webhook configuration includes desired resource types
- Check namespace selectors
- Review object selectors

### 6.3 Aggregator (Collector + Shipper)

**Purpose:** Receives remote write metrics, stores locally, and ships to S3

**Common issues:**

**A. Collector not receiving metrics**

Diagnostic:
```bash
kubectl logs -n cloudzero-agent deployment/cloudzero-agent-aggregator -c collector | grep -i "received"
```

Resolution:
- Verify agent-server is sending remote write
- Check aggregator service endpoints
- Review network policies

**B. Disk space issues**

Diagnostic:
```bash
kubectl exec -n cloudzero-agent deployment/cloudzero-agent-aggregator -c shipper -- df -h /data
```

Resolution:
- Increase PVC size if using persistent storage
- Check for stuck files not being shipped
- Review retention settings

**C. Shipper upload failures**

See: [4.4.2 Cannot Reach S3 Buckets](#442-cannot-reach-s3-buckets)

**D. File processing errors**

Log pattern:
```
Error processing file
Failed to compress
Failed to encrypt
```

Resolution:
- Check disk space
- Verify file permissions
- Review shipper configuration

### 6.4 Supporting Components

**A. kube-state-metrics issues**

Diagnostic:
```bash
kubectl get pods -n cloudzero-agent | grep state-metrics
kubectl logs -n cloudzero-agent deployment/cloudzero-agent-cloudzero-state-metrics
```

Resolution:
- Verify KSM pod is running
- Check RBAC permissions
- Verify agent-server is scraping KSM endpoint

**B. Job failures**

See: [4.2 Jobs Not Completing](#42-jobs-not-completing)

---

## 7. Information Collection for Support

When contacting CloudZero Support, gather this information to expedite resolution:

### 7.1 Essential Customer Information

**Cluster details:**
```bash
# Cluster info
kubectl cluster-info
kubectl get nodes -o wide
kubectl version --short

# Resource usage
kubectl top nodes
kubectl top pods -n cloudzero-agent
```

**Issue description:**
- What exactly is not working?
- When did the issue start?
- Any recent changes (deployments, network, configuration)?
- What functionality is affected?
- Exact error messages from logs or UI

**Chart and configuration:**
```bash
# Chart version
helm list -n cloudzero-agent

# Current values (sanitize API keys!)
helm get values cloudzero-agent -n cloudzero-agent

# Chart history
helm history cloudzero-agent -n cloudzero-agent
```

Provide your values-override.yaml (with API keys redacted).

**Screenshots:**
- CloudZero dashboard showing missing data
- kubectl output showing errors
- Error messages from deployment tools
- Network policy or security tool alerts

### 7.2 Pod and Container Information

**List all resources:**
```bash
kubectl get all -n cloudzero-agent
kubectl get pods -n cloudzero-agent -o wide
kubectl describe pods -n cloudzero-agent
```

**Container logs:**
```bash
# Aggregator
kubectl logs -n cloudzero-agent deployment/cloudzero-agent-aggregator -c collector --tail=100
kubectl logs -n cloudzero-agent deployment/cloudzero-agent-aggregator -c shipper --tail=100

# Server
kubectl logs -n cloudzero-agent deployment/cloudzero-agent-server -c collector --tail=100
kubectl logs -n cloudzero-agent deployment/cloudzero-agent-server -c shipper --tail=100

# Webhook
kubectl logs -n cloudzero-agent deployment/cloudzero-agent-webhook-server --tail=100

# KSM
kubectl logs -n cloudzero-agent deployment/cloudzero-agent-cloudzero-state-metrics --tail=100

# Jobs (if failed)
kubectl logs -n cloudzero-agent job/cloudzero-agent-init-cert --tail=100
kubectl logs -n cloudzero-agent job/cloudzero-agent-backfill --tail=100
kubectl logs -n cloudzero-agent job/cloudzero-agent-confload --tail=100
```

**Previous logs (if pods restarted):**
```bash
kubectl logs -n cloudzero-agent deployment/cloudzero-agent-aggregator -c collector --previous
kubectl logs -n cloudzero-agent deployment/cloudzero-agent-aggregator -c shipper --previous
```

### 7.3 Infrastructure Investigation

**Secrets (don't expose values!):**
```bash
kubectl get secrets -n cloudzero-agent
kubectl describe secret -n cloudzero-agent cloudzero-agent-api-key
```

**Network policies:**
```bash
kubectl get networkpolicies -n cloudzero-agent
kubectl get networkpolicies --all-namespaces | grep cloudzero
kubectl describe networkpolicy -n cloudzero-agent
```

**Service mesh and policy engines:**
```bash
# Istio
kubectl get pods -n istio-system
kubectl get sidecar --all-namespaces

# Linkerd
kubectl get pods -n linkerd
kubectl get pods -n cloudzero-agent -o jsonpath='{.items[*].spec.containers[*].name}' | grep linkerd

# OPA Gatekeeper
kubectl get pods -n gatekeeper-system
kubectl get constraints

# Kyverno
kubectl get pods -n kyverno
kubectl get cpol,pol
```

**Connectivity tests:**
```bash
# CloudZero API
kubectl run test-api --image=curlimages/curl --rm -it -- \
  curl -v https://api.cloudzero.com/healthz

# DNS
kubectl run test-dns --image=busybox --rm -it -- \
  nslookup api.cloudzero.com

# Internal services
kubectl run test-internal --image=curlimages/curl --rm -it -n cloudzero-agent -- \
  curl -v http://cloudzero-agent-aggregator.cloudzero-agent.svc.cluster.local:8080/healthz
```

**Events:**
```bash
kubectl get events -n cloudzero-agent --sort-by='.lastTimestamp'
```

### 7.4 Quick Collection Script

Provide this script to customers:
```bash
#!/bin/bash
# CloudZero Agent Diagnostics Collection

NAMESPACE="cloudzero-agent"
OUTPUT_DIR="cloudzero-diagnostics-$(date +%Y%m%d-%H%M%S)"
mkdir -p "$OUTPUT_DIR"

echo "Collecting CloudZero Agent diagnostics..."

# Cluster info
kubectl cluster-info > "$OUTPUT_DIR/cluster-info.txt" 2>&1
kubectl version --short > "$OUTPUT_DIR/version.txt" 2>&1
kubectl get nodes -o wide > "$OUTPUT_DIR/nodes.txt" 2>&1

# CloudZero resources
kubectl get all -n $NAMESPACE -o wide > "$OUTPUT_DIR/resources.txt" 2>&1
kubectl get pods -n $NAMESPACE -o yaml > "$OUTPUT_DIR/pods.yaml" 2>&1
kubectl describe pods -n $NAMESPACE > "$OUTPUT_DIR/pods-describe.txt" 2>&1

# Helm info
helm list -n $NAMESPACE > "$OUTPUT_DIR/helm-list.txt" 2>&1
helm get values cloudzero-agent -n $NAMESPACE > "$OUTPUT_DIR/helm-values.txt" 2>&1

# Logs
for deployment in cloudzero-agent-aggregator cloudzero-agent-server cloudzero-agent-webhook-server cloudzero-agent-cloudzero-state-metrics; do
  kubectl logs -n $NAMESPACE deployment/$deployment --all-containers --tail=200 > "$OUTPUT_DIR/logs-${deployment}.txt" 2>&1
done

# Job logs
for job in $(kubectl get jobs -n $NAMESPACE -o name); do
  job_name=$(basename $job)
  kubectl logs -n $NAMESPACE $job --tail=200 > "$OUTPUT_DIR/logs-${job_name}.txt" 2>&1
done

# Events
kubectl get events -n $NAMESPACE --sort-by='.lastTimestamp' > "$OUTPUT_DIR/events.txt" 2>&1

# Network policies
kubectl get networkpolicies -n $NAMESPACE -o yaml > "$OUTPUT_DIR/networkpolicies.yaml" 2>&1

# Service mesh
kubectl get pods -n istio-system -o wide > "$OUTPUT_DIR/istio-pods.txt" 2>&1
kubectl get pods -n linkerd -o wide > "$OUTPUT_DIR/linkerd-pods.txt" 2>&1

# Secrets (metadata only)
kubectl get secrets -n $NAMESPACE > "$OUTPUT_DIR/secrets-list.txt" 2>&1

echo "Diagnostics collected in $OUTPUT_DIR/"
echo "Please redact any sensitive information before sharing"
tar -czf "${OUTPUT_DIR}.tar.gz" "$OUTPUT_DIR"
echo "Archive created: ${OUTPUT_DIR}.tar.gz"
```

### 7.5 Escalation Checklist

Before escalating to CloudZero Support:

- [ ] Verified all pods are running (or identified which are not)
- [ ] Collected logs from all components
- [ ] Checked recent events for errors
- [ ] Tested network connectivity to CloudZero API and S3
- [ ] Verified API key is correct and valid
- [ ] Reviewed values-override.yaml for issues
- [ ] Checked for service mesh interference
- [ ] Reviewed network policies
- [ ] Waited at least 15 minutes for initial data to appear (if applicable)
- [ ] Gathered diagnostic information from this section

**Contact Support with:**
- Organization ID
- Cluster name
- Agent chart version
- Diagnostic output from above
- Clear description of issue and symptoms

---

## 8. Appendices

### Appendix A: Quick Reference Commands

```bash
# Installation
helm repo add cloudzero https://cloudzero.github.io/cloudzero-charts/
helm repo update
helm install cloudzero-agent cloudzero/cloudzero-agent -n cloudzero-agent --create-namespace -f values-override.yaml

# Health check
kubectl get all -n cloudzero-agent
kubectl get pods -n cloudzero-agent -o wide

# Logs
kubectl logs -n cloudzero-agent deployment/cloudzero-agent-aggregator -c collector --tail=50
kubectl logs -n cloudzero-agent deployment/cloudzero-agent-aggregator -c shipper --tail=50
kubectl logs -n cloudzero-agent deployment/cloudzero-agent-server -c collector --tail=50
kubectl logs -n cloudzero-agent deployment/cloudzero-agent-webhook-server --tail=50

# Troubleshooting
kubectl describe pod -n cloudzero-agent <pod-name>
kubectl get events -n cloudzero-agent --sort-by='.lastTimestamp'
kubectl top pods -n cloudzero-agent

# Connectivity tests
kubectl run test-api --image=curlimages/curl --rm -it -- curl -v https://api.cloudzero.com/healthz
kubectl run test-internal --image=curlimages/curl --rm -it -n cloudzero-agent -- curl http://cloudzero-agent-aggregator.cloudzero-agent.svc.cluster.local:8080/healthz

# Upgrade
helm upgrade cloudzero-agent cloudzero/cloudzero-agent -n cloudzero-agent -f values-override.yaml

# Uninstall
helm uninstall cloudzero-agent -n cloudzero-agent
```

### Appendix B: Common Error Patterns

| Error Pattern | Likely Cause | Section |
|--------------|--------------|---------|
| `ImagePullBackOff` | Registry access or authentication | [4.1.2](#412-imagepullbackoff--errimagepull) |
| `CrashLoopBackOff` | Application error or OOMKilled | [4.1.3](#413-crashloopbackoff) |
| `OOMKilled` | Insufficient memory limits | [4.6.1](#461-high-memory-usage) |
| `Connection refused` | Service not ready or network policy | [4.4.3](#443-internal-component-communication-failures) |
| `TLS handshake` | Certificate issue or service mesh | [4.3](#43-certificate-and-webhook-issues) |
| `dial tcp: i/o timeout` | Network policy or firewall blocking | [4.4](#44-network-connectivity-issues) |
| `401 Unauthorized` | Invalid API key | [5.2](#52-secret-management-issues) |
| `403 Forbidden` | RBAC permissions insufficient | [4.2](#42-jobs-not-completing) |
| `admission webhook denied` | Policy engine blocking | [4.2](#42-jobs-not-completing) |
| `FailedScheduling` | Resource constraints or node selector | [4.1.1](#411-pods-in-pending-state) |

### Appendix C: Network Requirements

**Required egress endpoints:**
- `api.cloudzero.com` (443/TCP) - CloudZero API
- `cz-live-container-analysis-<ORGID>.s3.amazonaws.com` (443/TCP) - Customer S3 bucket
- `*.s3.amazonaws.com` (443/TCP) - S3 service endpoints (if using VPC endpoints)

**Required internal communication:**
- agent-server → aggregator (8080/TCP) - Remote write
- agent-server → kube-state-metrics (8080/TCP) - Metrics scraping
- backfill/webhook → webhook-server (443/TCP) - Resource validation

**DNS requirements:**
- Must be able to resolve external DNS (api.cloudzero.com, S3 endpoints)
- Must be able to resolve cluster internal DNS (.svc.cluster.local)

### Appendix D: Compatible Technologies

**Supported:**
- **Deployment Tools:** Helm, ArgoCD, Flux, Karpenter
- **Service Meshes:** Istio, Linkerd (with configuration)
- **Secret Managers:** Kubernetes Secrets, AWS Secrets Manager, HashiCorp Vault, others
- **Policy Engines:** OPA Gatekeeper, Kyverno (with configuration)
- **CNI:** Calico, Cilium, Flannel, others

**Limitations:**
- **Air-gapped:** Not supported - requires external connectivity
- **Service mesh:** May require exclusion annotations and appProtocol configuration
- **Policy engines:** May require security context adjustments or exceptions

### Appendix E: Related Documentation

**CloudZero Agent Documentation:**
- [Operational Troubleshooting Guide](troubleshooting-guide.md)
- [Certificate Troubleshooting](cert-trouble-shooting.md)
- [Helm Chart README](../../helm/README.md)
- [Sizing Guide](sizing-guide.md)
- [AWS Secrets Manager Guide](aws-secrets-manager-guide.md)

**External Resources:**
- [CloudZero Agent GitHub](https://github.com/Cloudzero/cloudzero-agent)
- [CloudZero Charts Repository](https://github.com/Cloudzero/cloudzero-charts)
- [CloudZero Documentation](https://docs.cloudzero.com)

**Kubernetes Resources:**
- [Kubernetes Debugging Pods](https://kubernetes.io/docs/tasks/debug/debug-application/debug-pods/)
- [Troubleshoot Applications](https://kubernetes.io/docs/tasks/debug/debug-application/)
- [Debug Services](https://kubernetes.io/docs/tasks/debug/debug-application/debug-service/)
