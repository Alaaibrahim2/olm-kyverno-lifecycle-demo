# olm-kyverno-lifecycle-demo   
# Kyverno Operator Lifecycle Manager (OLM) Demo

## Overview

This project demonstrates how Operator Lifecycle Manager (OLM) installs and manages Kubernetes Operators using the Kyverno Operator as a real-world example.

The project covers:

* CatalogSource
* Subscription
* ClusterServiceVersion (CSV)
* InstallPlan
* CRDs
* Deployments
* Admission Controller
* ClusterPolicy testing

---

# OLM Installation Flow

```text
CatalogSource
    ↓
Subscription
    ↓
CSV
    ↓
InstallPlan
    ↓
Deployments + CRDs + RBAC
    ↓
Operator Pods
```

---

# Environment

* Kubernetes v1.30
* OLM v0.32.0
* Kyverno Operator v1.13.1

---

# Install OLM

```bash
curl -sL https://github.com/operator-framework/operator-lifecycle-manager/releases/download/v0.32.0/install.sh | bash -s v0.32.0
```

Verify:

```bash
kubectl get pods -n olm
```

---

# Install Kyverno Operator using OLM

Apply Subscription:

```bash
kubectl apply -f 01-subscription/subscription.yaml
```

Verify CSV:

```bash
kubectl get csv -A
```

Verify InstallPlan:

```bash
kubectl get installplan -A
```

---

# Verify CRDs

```bash
kubectl get crd | grep kyverno
```

Expected CRDs:

* clusterpolicies.kyverno.io
* policies.kyverno.io
* policyexceptions.kyverno.io

---

# Create ClusterPolicy

```bash
kubectl apply -f 02-clusterpolicy/require-team-label.yaml
```

Verify:

```bash
kubectl get clusterpolicy
```

---

# Test Policy Enforcement

## Bad Pod (Should Fail)

```bash
kubectl apply -f 03-test-pods/bad-pod.yaml
```

## Good Pod (Should Pass)

```bash
kubectl apply -f 03-test-pods/good-pod.yaml
```

---

# Important Learning Points

## Difference Between CSV and InstallPlan

### CSV

The CSV defines:

* Operator metadata
* Deployments
* CRDs
* RBAC
* Desired operator state

The CSV continuously monitors operator health.

---

### InstallPlan

The InstallPlan is generated from the CSV and executes:

* CRD creation
* RBAC creation
* Deployment creation
* ServiceAccount creation

---

# Real Observation from This Lab

The InstallPlan successfully created resources, but the CSV eventually entered the `Failed` phase because the `kyverno-admission-controller` deployment did not become healthy.

This demonstrates that:

```text
InstallPlan Success != CSV Success
```

---

# Key Commands Used

```bash
kubectl get packagemanifest
kubectl get csv -A
kubectl get installplan -A
kubectl describe csv
kubectl get crd
kubectl get pods -A
```

---

# Screenshots

Add screenshots for:

* CSV Installing
* InstallPlan creation
* CSV Failed state
* Kyverno CRDs
* Kyverno Pods
* ClusterPolicy

---

# Author

Alaa Ibrahim
DevOps / MLOps Engineer
