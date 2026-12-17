# CoreDNS and AWS Load Balancer Controller Deadlock

## What Happened

During the initial EKS setup, CoreDNS and kube-proxy were missing from the cluster.

This meant:

- Kubernetes pod DNS resolution was unavailable.
- Kubernetes Service networking was incomplete.
- Pods could not reliably resolve internal names such as `postgres`, `redis`, or `api`.
- The AWS Load Balancer Controller could not start correctly.
- The Load Balancer Controller admission webhooks remained registered even though the controller was unhealthy.

The result was a circular dependency that prevented normal cluster recovery.

## The Dependency Loop

The cluster was stuck in the following dependency chain:

```mermaid
flowchart TD
    A[CoreDNS and kube-proxy are missing] --> B[Cluster DNS and Service networking are unhealthy]
    B --> C[AWS Load Balancer Controller cannot become healthy]
    C --> D[LBC admission webhook endpoints are unavailable]
    D --> E[Webhook admission requests fail]
    E --> F[Kubernetes resources cannot be restored normally]
    F --> A
```

## Why Kubernetes Could Not Recover Normally

The AWS Load Balancer Controller installs admission webhooks. These webhooks receive requests from the Kubernetes API server when Kubernetes creates or updates matching resources.

The expected flow is:

```text
Kubernetes API server
        |
        | Admission request
        v
AWS Load Balancer Controller webhook
        |
        | Validation or mutation result
        v
Allow or reject the resource
```

If the controller is running, it can answer the webhook request.

In this cluster, however:

1. CoreDNS and kube-proxy were missing.
2. Pod networking and cluster DNS were unavailable or incomplete.
3. The LBC pods could not start in a healthy state.
4. The LBC webhook services were registered but had no healthy controller endpoints.
5. Kubernetes admission requests to those webhooks failed.
6. Kubernetes could not create or update resources normally while the broken webhook remained active.

With a `failurePolicy: Fail` configuration, a failed webhook call can block resource admission until the webhook becomes available again.

## The Chicken-and-Egg Situation

The deadlock can be summarized as:

```text
CoreDNS needs Kubernetes resources to start.

LBC needs working cluster networking to start.

Kubernetes may require working LBC webhooks to admit resources.

Therefore, CoreDNS and networking are blocked until LBC becomes healthy,
but LBC cannot become healthy until networking is restored.
```

This is more precisely a controller-bootstrap dependency, not a loop built into CoreDNS itself.

### Important Clarification

The Kubernetes API server does not require CoreDNS to create a CoreDNS Service. CoreDNS only provides DNS once its Pods are running.

The complete issue also involved:

- Missing CoreDNS and kube-proxy addons
- Incomplete pod networking
- An unhealthy AWS Load Balancer Controller
- Registered admission webhooks with no healthy endpoints
- Fail-close admission behavior

That combination created the recovery cycle.

## What We Missed Initially

The Terraform EKS configuration enabled the VPC CNI addon:

```hcl
addons = {
  vpc-cni = { before_compute = true }
}
```

It did not explicitly ensure that the following addons were installed:

- CoreDNS
- kube-proxy

The cluster therefore did not have a complete networking baseline before application workloads and the Load Balancer Controller were installed.

The AWS Load Balancer Controller should be installed after essential cluster networking is healthy:

```text
1. Create the EKS cluster
2. Wait for managed nodes
3. Install VPC CNI
4. Install kube-proxy
5. Install CoreDNS
6. Verify cluster DNS
7. Install the AWS Load Balancer Controller
8. Verify admission webhooks
9. Install application workloads and Ingress resources
```

## The Mitigation

### 1. Temporarily Remove the Blocking LBC Webhooks

We deleted the registered Load Balancer Controller admission webhooks:

```bash
kubectl delete mutatingwebhookconfiguration aws-load-balancer-webhook
kubectl delete validatingwebhookconfiguration aws-load-balancer-webhook
```

This temporarily removed LBC from the Kubernetes admission path.

It was a recovery step, not a permanent workaround:

- The Kubernetes API server no longer waited for the broken LBC webhooks.
- Kubernetes resources needed to restore the cluster could be admitted.
- CoreDNS and kube-proxy could be restored.

### 2. Recreate the Missing EKS Addons

We created CoreDNS:

```bash
aws eks create-addon \
  --cluster-name github-event-system-eks \
  --addon-name coredns
```

We created kube-proxy:

```bash
aws eks create-addon \
  --cluster-name github-event-system-eks \
  --addon-name kube-proxy
```

CoreDNS restored cluster DNS. Kube-proxy restored Kubernetes Service traffic routing.

### 3. Verify Cluster Networking

We checked addon status:

```bash
aws eks describe-addon \
  --cluster-name github-event-system-eks \
  --addon-name coredns

aws eks describe-addon \
  --cluster-name github-event-system-eks \
  --addon-name kube-proxy
```

We confirmed that both addons were `ACTIVE` and that CoreDNS Pods were running:

```bash
kubectl get pods -n kube-system
kubectl get pods -n kube-system -l k8s-app=kube-dns
```

We also tested DNS recovery:

```bash
kubectl run dns-test \
  --image=busybox:1.36 \
  --restart=Never \
  --rm -it \
  -- nslookup kubernetes.default
```

### 4. Reinstall the Load Balancer Controller

Once DNS and Service networking were restored, we upgraded the LBC Helm release:

```bash
./helm-bin upgrade aws-load-balancer-controller eks/aws-load-balancer-controller \
  -n kube-system \
  --set clusterName=github-event-system-eks \
  --set serviceAccount.create=false \
  --set serviceAccount.name=aws-load-balancer-controller \
  --set vpcId=vpc-02fdf7f95e17849ff
```

This:

- Started the LBC pods correctly.
- Restored communication with Kubernetes and AWS APIs.
- Recreated the LBC admission webhook configurations.
- Returned cluster admission behavior to normal.

## Result

After recovery:

- CoreDNS Pods were running.
- kube-proxy Pods were running.
- Pod DNS resolution worked.
- Kubernetes Service routing worked.
- LBC Pods became `1/1 READY`.
- LBC webhook endpoints were available again.
- The Ingress resource could be created and reconciled.
- The application pods remained healthy.

## Prevention for Future Clusters

CoreDNS and kube-proxy should be explicitly managed in Terraform:

```hcl
addons = {
  vpc-cni = {
    before_compute = true
  }

  kube-proxy = {
    most_recent = true
  }

  coredns = {
    most_recent = true
  }
}
```

Terraform should also wait for:

- Node readiness
- Addon status `ACTIVE`
- CoreDNS Pods in `Running` state
- kube-proxy Pods in `Running` state
- Successful DNS resolution

The AWS Load Balancer Controller should be installed only after those checks pass.

## Simple Analogy

```text
CoreDNS is locked inside a Kubernetes building.

The Load Balancer Controller is a security system that blocks requests to enter the building.

The Load Balancer Controller cannot become available because it needs the building's network.

The solution is to temporarily remove the broken security system,
restore networking and DNS,
then reinstall the security system.
```

## Interview Explanation

> The cluster had a bootstrap dependency problem. CoreDNS and kube-proxy were missing, so cluster DNS and Service networking were unhealthy. The AWS Load Balancer Controller could not become healthy, but its admission webhooks were still registered. Kubernetes resource admission therefore depended on a webhook that could not respond. We temporarily deleted the blocking LBC webhook configurations, recreated CoreDNS and kube-proxy, verified DNS recovery, and upgraded LBC so it could recreate and operate the webhooks correctly. The root fix was to provision and validate the essential networking addons before installing cluster-level controllers. 
