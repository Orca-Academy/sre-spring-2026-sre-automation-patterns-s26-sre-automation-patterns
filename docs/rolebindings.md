# RoleBindings
In OpenShift we syncronize the AD Groups via KeyCloak, that means that almost all R-FUN and R-TEA groups are available!
You can see all the groups available here: https://console-openshift-console.apps.weu-onboarding-1.westeurope.aroapp.io/k8s/cluster/user.openshift.io~v1~Group. We prefer to always link a Rolebinding to a group, instead of directly to a user.


This is an example of how you configure a Rolebinding:
```yaml
kind: RoleBinding
apiVersion: rbac.authorization.k8s.io/v1
metadata:
  name: devops-engineer
subjects:
  - kind: Group
    apiGroup: rbac.authorization.k8s.io
    name: R-FUN-IP-TL-ET-WEB
  - kind: Group
    apiGroup: rbac.authorization.k8s.io
    name: R-FUN-IP-TL-ET-CK
  - kind: Group
    apiGroup: rbac.authorization.k8s.io
    name: R-FUN-Chapter-Member
  - kind: Group
    apiGroup: rbac.authorization.k8s.io
    name: R-FUN-CLIMATE-SoftwareDeveloper
  - kind: Group
    apiGroup: rbac.authorization.k8s.io
    name: R-FUN-GBP-SoftwareDeveloper
  - kind: Group
    apiGroup: rbac.authorization.k8s.io
    name: R-FUN-INS-SoftwareDeveloper
  - kind: Group
    apiGroup: rbac.authorization.k8s.io
    name: R-FUN-IP-SoftwareDeveloper
  - kind: Group
    apiGroup: rbac.authorization.k8s.io
    name: R-TEA-CN-ONBOARDING
  - kind: Group
    apiGroup: rbac.authorization.k8s.io
    name: R-FUN-OPS-PlatformServices
  - kind: Group
    apiGroup: rbac.authorization.k8s.io
    name: R-FUN-OPS-CSS
  - kind: Group
    apiGroup: rbac.authorization.k8s.io
    name: R-FUN-GPR-SoftwareDeveloper
  - kind: Group
    apiGroup: rbac.authorization.k8s.io
    name: R-FUN-RDlabs-Intern
  - kind: Group
    apiGroup: rbac.authorization.k8s.io
    name: R-FUN-REM-SoftwareDeveloper
  - kind: Group
    apiGroup: rbac.authorization.k8s.io
    name: R-FUN-REV-SoftwareDeveloper
  - kind: Group
    apiGroup: rbac.authorization.k8s.io
    name: R-FUN-SAV-SoftwareDeveloper
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: ClusterRole
  name: admin
```

For an optional deep-dive into how RBAC works in Kubernetes/OpenShift, check this out: https://docs.openshift.com/container-platform/4.14/authentication/using-rbac.html