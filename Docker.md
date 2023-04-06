## Как проверить наличие контейнера

docker inspect --format '{{.Name}}' docker-xqueue-app

## Как запустить чистую убунту в докере (с SSH)

docker run -it --entrypoint "/bin/bash" -p 2230:22 --hostname myhost  ubuntu:20.04
