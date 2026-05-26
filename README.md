# Jenkins Container

Jenkins setup with Docker Compose.

## Start

```bash
docker compose up -d
```

## Stop

```bash
docker compose down
```

## Open Jenkins

After startup, open:

```text
http://localhost:28080
```

## Use Docker In Jenkins Container

This setup mounts the host Docker socket into the Jenkins container and
installs the Docker CLI in the image.

Jenkins workspaces are stored in `./jenkins-workspace` and mounted at the
same absolute path inside Jenkins. This lets containers started from Jenkins
jobs resolve relative bind mounts such as `./workspace:/workspace`.

Check that Docker is available inside the container:

```bash
docker compose exec jenkins docker version
```

Check that Docker Compose is also available inside the container:

```bash
docker compose exec jenkins docker compose version
```

## Initial admin password

Get the initial admin password with:

```bash
docker compose exec jenkins cat /var/jenkins_home/secrets/initialAdminPassword
```
