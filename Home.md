### `Docker Compose`
```yaml
version: '3.8'

services:
  heimir:
    image: lxrbckl/project-heimir:latest
    environment:
      - tokenDiscord=
      - tokenOctokit=

      - owner=
      - configLink=
      - filepath=data.json
      - users=
      - branch=
      - repository=

      - guildId=
      - channelId=
      - applicationId=

x-global:
  pull: always
```
*`What the following does`*

### `Bootstrap Data`
```json
{}
```
*` `*

---

### [`Docker Hub`](https://hub.docker.com/repository/docker/lxrbckl/project-heimir/general)