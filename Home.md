### `Docker Compose`
```yaml
version: '3.8'

services:
  heimir:
    image: lxrbckl/project-heimir:latest
    environment:
      - owner=
      - users=
      - branch=
      - guildId=
      - filepath=
      - channelId=
      - repository=
      - tokenOctokit=
      - tokenDiscord=
      - applicationId=
```
*`What the following does`*

---

### [`Docker Hub`](https://hub.docker.com/repository/docker/lxrbckl/project-heimir/general)