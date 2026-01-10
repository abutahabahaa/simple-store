## Biggest Docker problem I faced

The main issue I faced was Docker not working inside WSL because it was using Windows Docker credentials (`docker-credential-desktop.exe`).
This caused Docker builds to fail inside Ubuntu.

I solved it by enabling WSL integration in Docker Desktop and resetting the Docker credentials so WSL could access Docker correctly.

---

## What I learned from this assignment

- How Docker builds images from a Dockerfile
- How Docker Compose simplifies running containers
- How WSL2 integrates with Docker Desktop
- How to create a professional GitHub repository
- How to write clean commit messages and documentation
