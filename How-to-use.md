There is a full explanation on [blog post (https://vcrmartinez.com/2020/02/01/Scaling_pods_in_kubernetes_cluster_according_to_daypart) explains the motivation.

Steps to use this project:

1. Fork this project.
2. Fill the `settings.py` with the projects you want to scale.
3. Build a docker image based on this project.
4. Fill the RBAC file below and apply it.
5. Fill the Cronjob file below and apply it.


## Permissions with RBAC

```yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: <SERVICE-ACCOUNT-NAME>
  namespace: <NAMESPACE>
---
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRole
metadata:
  name: <CLUSTER-ROLE-NAME>
  namespace: <NAMESPACE>
rules:
- apiGroups: ["autoscaling"]
  resources: ["horizontalpodautoscalers"]
  verbs: ["get", "list", "patch"]
---
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRoleBinding
metadata:
  name: <CLUSTER-ROLE-BINDING-NAME>
  namespace: <NAMESPACE>
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: ClusterRole
  name: <CLUSTER-ROLE-NAME>
subjects:
- kind: ServiceAccount
  name: <SERVICE-ACCOUNT-NAME>
  namespace: <NAMESPACE>
```

## Cronjob

```yaml
apiVersion: batch/v9beta1
kind: CronJob
metadata:
  name: <YOUR-CRON-NAME>
  namespace: <YOUR-NAMESPACE>
spec:
  schedule: "<YOUR-CRON-GOES-HERE>" # UTC
  jobTemplate:
    spec:
      template:
        spec:
          serviceAccountName: <YOUR-SERVICE-ACCOUNT-NAME>
          restartPolicy: Never
          containers:
          - name: job
            image: <YOUR-IMAGE-AND-VERSION-GOES-HERE>
            imagePullPolicy: IfNotPresent
            command: [<YOUR-COMMAND-GOES-HERE>]
```

Example of command:

```bash
python k8s_cronscale/cli.py patch-hpa --project <PROJECT> --min-replicas <MIN> --max-replicas <MAX>
```