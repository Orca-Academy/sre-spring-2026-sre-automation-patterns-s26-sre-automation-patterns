# Producation Landscape Lab - Learning essential automation patterns

In this lab you will learn how to interact with Platform Landing Zone by learning common ArgoCD patterns. You'll work with **ArgoCD Applications** and **ApplicationSets** to deploy and manage applications on OpenShift using GitOps principles.

## Prerequisites

- Access to the OpenShift cluster
- `oc` CLI configured
- Git installed
- Access to fork/clone this repository

## Repository Structure

```
sre-<yourname>-of/
├── deployments/
│   ├── base/                    # Base Kubernetes manifests
│   │   └── college-tour-app/    # Simple nginx-based website
│   └── overlays/                # Environment-specific configurations
│       ├── dev/
│       ├── test/
│       ├── acc/
│       └── prod/
└── landing-zone/
    ├── applications/            # ArgoCD Application manifests
    └── application-sets/        # ArgoCD ApplicationSet manifests
```

## What You'll Deploy

A simple customizable website that:
- Runs on nginx (lightweight, no auth required)
- Displays a greeting message and background color
- Can be configured via ConfigMap parameters
- No database dependency

---

# Assignment 1 - ArgoCD Applications

## Learning Objectives
- Understand ArgoCD Application structure
- Learn how to point Applications to different Git branches/tags
- Understand the difference between automated and manual sync
- Learn when ConfigMap changes require pod restarts

---

## Exercise 1.1 - Setup an Application

In this exercise, you'll create your first ArgoCD Application that deploys to the `dev` environment.

### Task

Create an ArgoCD Application that:
1. Points to the `dev` overlay in this repository
2. Deploys to namespace `oa-<yourname>-ct-dev`
3. Uses automated sync with `prune` and `selfHeal` enabled
4. Creates the namespace automatically if it doesn't exist

### Solution File Location

Create your Application manifest at:
```
landing-zone/applications/oa-<yourname>-ct-dev-application.yaml
```

### Application Manifest Structure

An ArgoCD Application should include:

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: <your-app-name>
spec:
  project: labs                              # ArgoCD project name
  source:
    repoURL: "<your-git-repo-url>"          # Git repository URL
    path: deployments/overlays/dev           # Path to Kubernetes manifests
    targetRevision: main                     # Git branch, tag, or commit
  destination:
    server: "https://kubernetes.default.svc" # Target cluster
    namespace: <target-namespace>            # Namespace to deploy to
  syncPolicy:
    automated:
      prune: true        # Delete resources when removed from Git
      selfHeal: true     # Auto-sync when cluster state differs from Git
    syncOptions:
      - CreateNamespace=true  # Create namespace if it doesn't exist
    managedNamespaceMetadata:
      labels:
        argocd.argoproj.io/managed-by: orca-academy
```

### Key Concepts

**Automated Sync Policy:**
- `prune: true` - ArgoCD will delete resources that are removed from Git
- `selfHeal: true` - ArgoCD will revert manual changes made to the cluster

**Sync Options:**
- `CreateNamespace=true` - ArgoCD creates the namespace if it doesn't exist
- `RespectIgnoreDifferences=true` - Respects ignore differences in sync
---

## Exercise 1.2 - Point to a Git Tag

In this exercise, you'll learn how to use Git tags for version control and create an Application that points to a specific version.

### Background

Using Git tags is a common pattern for:
- Deploying specific versions to production
- Rolling back to known-good versions
- Testing changes before promoting to main branch

### ⚠️ What Could Go Wrong?

Imagine your production application points directly to the `main` branch. A developer pushes an experimental change in `base` to test a new feature in dev, and within seconds, ArgoCD auto-syncs it to production—breaking your live application for thousands of users. Without Git tags, you have no version control, no approval gate, and no easy way to rollback to the last known-good state. This is why production should point to immutable Git tags.

### Task

1. **Create a feature branch** and make a change
2. **Tag that branch** with a version number
3. **Create a new Application** that points to that tag
4. **Learn about ConfigMap updates** and pod restarts

### Step-by-Step Instructions

#### Step 1: Create a Feature Branch

#### Step 2: Modify the ConfigMap

Edit `configmap.yaml` and change the color:

#### Step 3: Commit and Tag

```bash
# Commit your changes
git add .
git commit -m "feat: update colors for v1.0.0"

# Create a Git tag
git tag v1.0.0

# Push the branch and tag
git push origin feature/custom-colors
git push origin v1.0.0
```

#### Step 4: Create Application Pointing to Tag

Checkout back to **main** and create a new Application:

```bash
git checkout main
```

Create `landing-zone/applications/oa-<yourname>-ct-dev-v1-application.yaml`:

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: oa-<yourname>-ct-dev-v1-application
spec:
  project: labs
  source:
    repoURL: "https://github.com/Orca-Academy/argocd-<yourname>-of"
    path: deployments/overlays/dev
    targetRevision: v1.0.0  # 👈 Points to the Git tag!
  destination:
    server: "https://kubernetes.default.svc"
    namespace: oa-<yourname>-ct-dev-v1
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
    syncOptions:
      - CreateNamespace=true
    managedNamespaceMetadata:
      labels:
        argocd.argoproj.io/managed-by: orca-academy
```
### 🎉 Congrats — now changes in `base` won't break production!  
Your ArgoCD Application points to a Git tag, so production is locked to a specific version.

### 🔴 Important Note: ConfigMap Changes and Pod Restarts

**ConfigMap changes do NOT automatically restart pods!**

When you update a ConfigMap, the change is applied to the cluster, but:
- Running pods still use the old ConfigMap values
- New pods created after the change will use new values

**To apply ConfigMap changes to running pods, you must restart them**


**ArgoCD and ConfigMaps:**
- ArgoCD will sync the ConfigMap to Git
- ArgoCD does NOT automatically restart pods when ConfigMaps change
- You must manually trigger a pod restart or use a tool like [Reloader](https://github.com/stakater/Reloader)

### 💡 Best Practice: Kustomize ConfigMap Generators

**Problem:** When you update a ConfigMap, pods don't automatically restart to pick up the new values.

**Solution:** Use Kustomize's ConfigMap generators instead of static ConfigMap manifests.

Kustomize ConfigMap generators automatically append a hash suffix to ConfigMap names whenever their content changes. This forces pods to restart because the ConfigMap reference changes.

**Example:**

In your `kustomization.yaml`:
```yaml
configMapGenerator:
  - name: env-college-tour-app
    literals:
      - greeting.message=Hello World!
      - background.color=#4A90E2
```

When you change a value, Kustomize generates a new ConfigMap name like:
- `env-college-tour-app-abc123` → `env-college-tour-app-xyz789`

This triggers a rolling update of your pods automatically!

**Benefits:**
- ✅ Automatic pod restarts when ConfigMap changes
- ✅ Immutable ConfigMaps (safer deployments)
- ✅ Easy rollback (old ConfigMaps remain in cluster)
- ✅ No need for external tools like Reloader

**Learn more:** [Kustomize ConfigMap Generators Guide](https://devopscube.com/kustomize-configmap-generators/)

---

# Assignment 2 - ArgoCD ApplicationSets

## Learning Objectives
- Understand ApplicationSets and their benefits
- Learn the List Generator pattern
- Deploy multiple environments dynamically
- Use Kustomize patches for environment-specific changes

---

## Exercise 2.1 - Setup a List-Based ApplicationSet

ApplicationSets allow you to create multiple Applications from a single template. This is extremely useful for:
- Deploying to multiple environments (dev1, dev2, dev3, etc.)
- Multi-cluster deployments
- Multi-tenant applications

### Task

Create an ApplicationSet that dynamically deploys to three namespaces:
- `oa-<yourname>-ct-dev1`
- `oa-<yourname>-ct-dev2`
- `oa-<yourname>-ct-dev10`

Each deployment should have a unique route hostname.

### ApplicationSet Structure

Create your ApplicationSet at:
```
landing-zone/application-sets/oa-<yourname>-ct-appset.yaml
```

### ApplicationSet Manifest Explanation

```yaml
apiVersion: argoproj.io/v1alpha1
kind: ApplicationSet
metadata:
  name: oa-<yourname>-ct-appset
spec:
  generators:
    - list:
        elements:
          # Each element creates one Application
          - env: dev1
            namespace: oa-<yourname>-ct-dev1
          - env: dev2
            namespace: oa-<yourname>-ct-dev2
          - env: dev10
            namespace: oa-<yourname>-ct-dev10
  
  template:
    metadata:
      # Use template variables with {{variable}}
      name: 'oa-<yourname>-ct-{{env}}-application'
      finalizers:
        - resources-finalizer.argocd.argoproj.io/background
    
    spec:
      project: labs
      source:
        repoURL: "https://github.com/Orca-Academy/argocd-<yourname>-of"
        path: deployments/overlays/dev
        targetRevision: main
      destination:
        server: "https://kubernetes.default.svc"
        namespace: '{{namespace}}'  # Template variable
      
      syncPolicy:
        automated:
          prune: true
          selfHeal: true
        syncOptions:
          - CreateNamespace=true
        managedNamespaceMetadata:
          labels:
            argocd.argoproj.io/managed-by: orca-academy
```

### Key Concepts

**List Generator:**
- Defines a static list of parameters
- Each element generates one Application
- Variables can be used in the template with `{{variable}}`

**Template Variables:**
- `{{env}}` - Replaced with the `env` value from each list element
- `{{namespace}}` - Replaced with the `namespace` value from each list element

### Expected Result

The ApplicationSet should create 3 Applications:
- `oa-<yourname>-ct-dev1-application`
- `oa-<yourname>-ct-dev2-application`
- `oa-<yourname>-ct-dev10-application`

### Advanced: Adding More Environments

To add more environments, simply add more elements to the list:

```yaml
generators:
  - list:
      elements:
        - env: dev1
          namespace: oa-<yourname>-ct-dev1
        - env: dev2
          namespace: oa-<yourname>-ct-dev2
        - env: dev10
          namespace: oa-<yourname>-ct-dev10
        - env: qa1      # 👈 New environment!
          namespace: oa-<yourname>-ct-qa1
```

ArgoCD will automatically create the new Application!

---

## Useful Commands Reference

### Kustomize Commands

```bash
# Preview the final YAML that would be applied
oc apply -k . --dry-run=server -o yaml

# Preview in VS Code
oc apply -k . --dry-run=server -o yaml | code -

# Show differences between local and cluster
oc diff -k . | code -

# Apply Kustomize configuration
oc apply -k .
```

### ArgoCD Commands

```bash
# List all Applications
oc get applications -n argocd

# List all ApplicationSets
oc get applicationsets -n argocd

# Describe an Application
oc describe application <app-name> -n argocd

# Force sync an Application
oc patch application <app-name> -n argocd --type merge -p '{"operation":{"sync":{}}}'
```

### Debugging Commands

```bash
# Get all resources in a namespace
oc get all -n <namespace>

# Watch pods in real-time
oc get pods -n <namespace> -w

# View pod logs
oc logs <pod-name> -n <namespace>

# View events in a namespace
oc get events -n <namespace> --sort-by='.lastTimestamp'

# Restart deployment (for ConfigMap changes!)
oc rollout restart deploy/<deployment-name> -n <namespace>
```

---

## Summary

You've learned:

✅ **Assignment 1:**
- How to create ArgoCD Applications
- How to point Applications to Git branches and tags
- The importance of pod restarts when ConfigMaps change
- Automated sync policies and their behaviors

✅ **Assignment 2:**
- How to create ApplicationSets with List Generators
- How to use template variables for dynamic deployments
- How to use Kustomize patches for environment-specific changes
- How to scale deployments across multiple environments

## Next Steps

- Explore other ApplicationSet generators (Git, Matrix, Cluster)
- Learn about ArgoCD App of Apps pattern
- Implement progressive delivery with Argo Rollouts
- Add monitoring and alerting for your deployments

## Additional Resources

- [ArgoCD Documentation](https://argo-cd.readthedocs.io/)
- [ApplicationSet Documentation](https://argocd-applicationset.readthedocs.io/)
- [Kustomize Documentation](https://kustomize.io/)
- [OpenShift GitOps](https://docs.openshift.com/container-platform/latest/cicd/gitops/understanding-openshift-gitops.html)

---

## Troubleshooting

### Application is OutOfSync
- Check if the Git repository is accessible
- Verify the `targetRevision` (branch/tag) exists
- Check ArgoCD Application events: `oc describe application <app-name> -n argocd`

### Pods are CrashLooping
- Check pod logs: `oc logs <pod-name> -n <namespace>`
- Check events: `oc get events -n <namespace>`
- Verify ConfigMap values are correct

### ConfigMap changes not reflected
- Remember: **ConfigMap changes require pod restart!**
- Run: `oc rollout restart deployment/<deployment-name> -n <namespace>`

### Route not accessible
- Verify route exists: `oc get route -n <namespace>`
- Check route hostname is correct
- Ensure pods are running and healthy

---

**Happy Learning! 🚀**





