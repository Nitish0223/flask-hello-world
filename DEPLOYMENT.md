# Deploying a Flask App with Docker

Fork of [render-examples/flask-hello-world](https://github.com/render-examples/flask-hello-world), containerised and run locally with Docker.

## Steps and commands

```bash
# 1. Fork and clone
gh repo fork render-examples/flask-hello-world --clone
cd flask-hello-world

# 2. Build the image
docker build -t flask-hello-world:1.0 .

# 3. Run the container
docker run -d --name flask-app -p 5000:5000 flask-hello-world:1.0

# 4. Check it is running
docker ps --filter name=flask-app
docker logs flask-app
curl -i http://localhost:5000/
docker exec flask-app whoami

# Stop and clean up
docker rm -f flask-app
```

Then open http://localhost:5000 in a browser. The page shows `Hello, World!` (HTTP 200, served by Gunicorn).

## Dockerfile

```dockerfile
FROM python:3.12-slim

ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1

WORKDIR /app

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY app.py .

RUN useradd --create-home appuser
USER appuser

EXPOSE 5000

CMD ["gunicorn", "--bind", "0.0.0.0:5000", "--workers", "2", "app:app"]
```

Design choices:

- `python:3.12-slim` keeps the image small (about 188 MB).
- `requirements.txt` is copied before `app.py`, so the dependency layer is cached and code changes rebuild in seconds.
- Gunicorn is used instead of the Flask development server, which is not meant for production.
- The app runs as a non-root user (`appuser`), so a compromised process does not have root inside the container.
- `.dockerignore` keeps `.git`, caches and docs out of the build context.

## Problems faced and how I resolved them

| Problem | Cause | Fix |
|---|---|---|
| `docker build` failed with `failed to connect to the docker API at npipe:////./pipe/dockerDesktopLinuxEngine` | The Docker daemon (Docker Desktop) was not running | Started Docker Desktop and confirmed the engine with `docker version` |
| Starting Docker Desktop from `C:\Program Files\Docker\...` failed with "file not found" | Docker Desktop was installed per-user, not system-wide | Found the real path with `where docker` (`%LOCALAPPDATA%\Programs\DockerDesktop`) and started it from there |
| `requirements.txt` had unpinned `Flask` and `Gunicorn` | Every build could pull a different version, so builds were not reproducible | Checked the installed versions with `docker exec flask-app pip freeze` and pinned them (`Flask==3.1.3`, `gunicorn==27.0.1`) |
| The app would be unreachable if bound to `127.0.0.1` inside the container | Inside a container, localhost only accepts connections from the container itself | Gunicorn binds to `0.0.0.0:5000`, and `-p 5000:5000` publishes it to the host |
| Containers run as root by default | The base image's default user is root | Added `appuser` and switched to it with `USER`; verified with `docker exec flask-app whoami` |
