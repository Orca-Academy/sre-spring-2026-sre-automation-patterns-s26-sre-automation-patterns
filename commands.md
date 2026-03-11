**Outputs the total yaml that would be applied to the cluster**

- `oc apply -k . --dry-run=server -oyaml`

**Outputs the yaml into Visual Studio Code**

- `oc apply -k . --dry-run=server -oyaml | code -`

**Output the difference between your local yaml config and the clusters**

- `oc diff -k . | code -`

**Create/Change the configuration in the cluster with what you have configured locally**

- `oc apply -k .`
> NOTE: the dot (.) means this directory that you're on in your terminal.

**Query the cluster for objects in your current namespace (or cluster wide if the object is not related to a namespace)**

- `oc get objectname (for example: deployment)`
> Add `-n` to specify a namespace
> Add `-w` to watch the resource (It will update when the resource's status updates)

**Reboot an environment in your current namespace**

- `oc rollout restart deploy`
> This is useful when you update a configmap!
