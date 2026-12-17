<!-- Adapted for the Nextflow plugin: generic host tools and OAuth MCP. -->
# Kubernetes Compute Environment Setup

**Prerequisites:** cluster admin access, `kubectl` connected (`kubectl
cluster-info` succeeds), and `ReadWriteMany` storage (NFS, GlusterFS, CephFS, ...).

## 1. Create Namespace and Service Account

Apply the Seqera launcher manifest, taking its current URL from
https://github.com/seqeralabs/nf-tower-k8s/releases (e.g. `tower-launcher.yml`):

```bash
kubectl apply -f <manifest_url_from_latest_release>
```

It creates namespace `tower-nf`, service account `tower-launcher-sa`, a role for
pods, jobs, PVCs, configmaps and secrets, and the binding. Manual equivalent:

```bash
kubectl create namespace tower-nf
kubectl create serviceaccount tower-launcher-sa -n tower-nf
kubectl create role tower-launcher-role -n tower-nf \
  --verb=create,get,list,watch,delete \
  --resource=pods,jobs,configmaps,secrets,persistentvolumeclaims
kubectl create rolebinding tower-launcher-binding -n tower-nf \
  --role=tower-launcher-role --serviceaccount=tower-nf:tower-launcher-sa
```

Required RBAC: pods and jobs (create, get, list, watch, delete); pods/log (get,
list); pods/status (get); configmaps, secrets, persistentvolumeclaims (create,
get, delete).

## 2. Get API Server URL

```bash
kubectl cluster-info | grep "Kubernetes control plane"   # e.g. https://1.2.3.4:6443
kubectl config view --minify -o jsonpath='{.clusters[0].cluster.server}'
```

## 3. Get Bearer Token

```bash
# Kubernetes >= 1.24: long-lived token (recommended)
kubectl create token tower-launcher-sa -n tower-nf --duration=87600h

# Kubernetes < 1.24: the manifest's tower-launcher-token secret
kubectl get secret tower-launcher-token -n tower-nf -o jsonpath='{.data.token}' | base64 -d
```

Verify the service account's permissions on the user-selected cluster with its
trusted certificate and current authentication. Follow the administrator's
token and certificate handling; never assume a certificate location or disable
verification to bypass a failure.

## 4. Get SSL Certificate

```bash
# From kubeconfig (most common)
kubectl config view --raw -o jsonpath='{.clusters[0].cluster.certificate-authority-data}' | base64 -d
# Kubernetes < 1.24, from the token secret
kubectl get secret tower-launcher-token -n tower-nf -o jsonpath='{.data.ca\.crt}' | base64 -d
```

If the kubeconfig references a certificate file, inspect that actual reference.

## 5. Set Up Persistent Storage

Nextflow needs a `ReadWriteMany` PVC for shared work directories. NFS example:

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: tower-scratch
  namespace: tower-nf
spec:
  accessModes:
    - ReadWriteMany
  resources:
    requests:
      storage: 100Gi
  storageClassName: nfs-client  # Adjust to your storage class
```

Apply the user's reviewed PVC definition and confirm `kubectl get pvc -n
tower-nf` shows it `Bound` with `RWX`. Validate read/write access with an
administrator-approved temporary pod using the actual PVC and the CE's mount
configuration; remove only the test artifacts you created.

## 6. Create Credentials and Compute Environment

Discover the operations with `search_seqera_api` and run them via
`call_seqera_api`; the field names below are illustrative, so use the returned schema.

```
platform_create_credentials(
    workspace_id=<ws_id>, name="k8s-<cluster-name>", provider="k8s",
    keys={"token": "<bearer_token_from_step_3>", "certificate": "<ca_cert_pem_from_step_4>"}
)

platform_create_compute_env(
    workspace_id=<ws_id>, name="k8s-<cluster-name>", platform="k8s",
    credentials_id="<cred_id>",
    config={
        "server": "<api_server_url_from_step_2>",
        "namespace": "tower-nf",
        "headServiceAccount": "tower-launcher-sa",
        "storageClaimName": "tower-scratch",
        "storageMountPath": "<user-provided mount location>",
        "workDir": "<user-provided work location>"
    }
)
```

## Troubleshooting

```bash
# Token
kubectl --token="<token>" get pods -n tower-nf 2>&1
kubectl get sa tower-launcher-sa -n tower-nf
kubectl get rolebinding -n tower-nf

# Storage
kubectl describe pvc tower-scratch -n tower-nf
kubectl get sc
kubectl get pv

# Network: API server reachability from inside the cluster
kubectl run test-net --rm -i --tty -n tower-nf --image=curlimages/curl \
  -- curl -k <api_server_url>/healthz
# Firewall rules — GKE: gcloud compute firewall-rules list; EKS: aws ec2 describe-security-groups; AKS: az network nsg list
```

SSL issues: check the user-supplied certificate's issuer, subject and validity,
confirm it matches the cluster, and verify the API server health endpoint with it.
