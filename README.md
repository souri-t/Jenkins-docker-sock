# Jenkins Container

Plain Jenkins setup with Docker Compose.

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

## Initial admin password

Get the initial admin password with:

```bash
docker compose exec jenkins cat /var/jenkins_home/secrets/initialAdminPassword
```
