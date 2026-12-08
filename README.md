# Dockerized Django Notes App

A full-stack Notes application containerized using my own Docker implementation.

## Tech Stack
- Django
- React
- Docker
- Docker Compose (if implemented)
- Linux

## Docker Implementation
- Custom Dockerfile
- Image building and container management
- Port mapping
- Container networking (if configured)
- Environment variable management

## Run Locally

```bash
git clone YOUR_REPOSITORY_URL
cd dockerized-django-notes-app

docker build -t notes-app .
docker run -d -p 8000:8000 notes-app
```

## What I Learned
- Docker image creation
- Container lifecycle management
- Docker networking
- Application containerization
- Debugging container issues

## Credits
Original application source:
https://github.com/LondheShubham153/django-notes-app

Docker configuration and implementation: My own work.
