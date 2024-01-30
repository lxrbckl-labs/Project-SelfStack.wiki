### `Installation`
```bash
git clone https://github.com/lxRbckl/Project-Heimir.git

cd Project-Heimir

echo -e '#!/bin/bash\n\nnode ./hook/pre-commit.js' > .git/hooks/pre-commit
chmod +x .git/hooks/pre-commit
```
*`What the following does; this installation for developer mode`*

---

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
        - name: owner
          value: 'lxRbckl'
        - name: filepath
          value: 'data.json'
        - name: branch
          value: 'Project-Heimir-2'
        - name: users
          value: 'ala2q6,lxRbckl'
        - name: repository
          value: 'Project-Heimir'
        - name: channelId
          value: '1199281939547435030'
        - name: tokenDiscord
          value: ""
        - name: tokenOctokit
          value: ""
```
*`What the following does`*

---

### [`Docker Hub`](https://hub.docker.com/repository/docker/lxrbckl/project-heimir/general)