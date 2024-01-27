### `Using Kubernetes`
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: heimir
spec:
  restartPolicy: Always
  containers:
    - name: heimir
      image: lxrbckl/project-heimir:latest
      env:
        - name: tokendiscord
          value: ""
        - name: tokenGitHub
          value: ""
```
*`What the following does`*