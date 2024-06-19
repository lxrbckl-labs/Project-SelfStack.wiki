## Docker Compose

*`docker-compose.yml`*
> `variable` **`required?`** `variable purpose`
```yml
version: '3.8'

services:
  heimir:
    image: lxrbckl/project-heimir:latest
    environment:
      - owner=
      - tokenOctokit=
      - linkGithubUsers=
      - linkOctokitConfig=

x-global:
  pull: always
```
*`What the following does`*

### [`Docker Hub`](https://hub.docker.com/repository/docker/lxrbckl/project-heimir/general)