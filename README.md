# Assignment Submission Portal

Flask app where students submit assignment links. It runs in Docker and is tested and deployed by Jenkins.

## Settings
| Variable | Meaning | Value in the container |
|---|---|---|
| DATA_DIR | Folder where submissions.json is saved | /data |
| PORT | Port the app listens on | 5000 |

## Method 1: Dockerfile
```
docker build -t portal:latest .
docker volume create portal-data
docker run -d --name portal-run -p 5000:5000 -v portal-data:/data portal:latest
docker run --rm portal:latest python -m pytest -v
docker rm -f portal-run
```

## Method 2: Docker Compose
```
docker compose up -d --build
docker compose run --rm test
docker compose down
```
`docker compose down` keeps the submissions. `docker compose down -v` also deletes the volume and all submissions.

Open http://localhost:5000

## Jenkins pipeline
The `Jenkinsfile` runs on every push (GitHub webhook): Check Docker, Build, Test with Docker, Test with Compose, Deploy, Push to Docker Hub, Health Check.

Docker Hub image: https://hub.docker.com/r/zainabzafar06/portal

## Screenshots
Add the webhook delivery, passing build, failing build, corrected build, persistence checks and health check here.
