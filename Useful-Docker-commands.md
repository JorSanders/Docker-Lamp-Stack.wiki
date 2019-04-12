## Useful Docker commands

- Start docker compose on the foreground

```docker-compose up```

- Start docker compose on the background

```docker-compose up -d```

- Execute a shell command in the container

```docker-compose up {service} ls```

- Open an interactive shell in a container

```docker-compose up {service} /bin/sh```

- Stop and remove the containers and network of the docker compose stack

```docker-compose down```

- Recreate the containers

```docker-compose up --force-recreate```

- Recreate the containers and rebuild the docker images

```docker-compose up --force-recreate --build```

- List the active docker containers

```docker container ps```

- List all docker containers

```docker container ps -a```

- Remove all stopped containers 

```docker container prune```

- Stop all containers

```docker container stop $(docker container ps aq)```

- List all docker images

```docker container image ls```

- List all docker networks

```docker container network ls```

- Or just like any other person

```docker-compose --help```

```docker --help```
