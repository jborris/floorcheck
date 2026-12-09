# Floorcheck

A browser practice club for DJs: a 3D crowd that reacts to your set, level calls, listen-back timeline, report, visuals, club view and clips. One static page served by nginx.

## Run on Cosmos Cloud

1. Push this repo to GitHub. The **Build image** workflow publishes `ghcr.io/jborris/floorcheck:latest` (amd64 + arm64).
2. In GitHub, open the `floorcheck` package settings and set visibility to **Public** (or add a GHCR login in Cosmos).
3. In Cosmos: **ServApps → Import Docker Compose**, paste `docker-compose.yml`, run it.
4. On the new ServApp, add a **URL** (e.g. `floorcheck.yourdomain.com`, target port 80). Cosmos serves it over HTTPS, which the browser needs for live audio input.

## Run anywhere else

    docker build -t floorcheck . && docker run -p 8080:80 floorcheck

Then open http://localhost:8080 (localhost counts as secure, so live input works).
