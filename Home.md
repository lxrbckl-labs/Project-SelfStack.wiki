### `Docker Compose`
```yaml
version: '3.8'

services:
  heimir:
    image: lxrbckl/project-heimir:latest
    restart: always
    environment:
      - owner=
      - users=
      - branch=
      - filepath=
      - channelId=
      - repository=
      - tokenDiscord=
      - tokenOctokit=
```
*`What the following does`*

---

### [`Docker Hub`](https://hub.docker.com/repository/docker/lxrbckl/project-heimir/general)