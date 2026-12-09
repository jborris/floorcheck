# Floorcheck

Browser DJ practice app: a 3D club whose crowd reacts to a DJ set, with level calls, a listen-back timeline, reports, visuals, club view and clips.

- `site/index.html` is the whole app (one file: HTML, CSS, JS; Three.js r128 from cdnjs; Web Audio). Keep it self-contained.
- `Dockerfile` + `nginx.conf` serve it; `.github/workflows/docker.yml` builds `ghcr.io/jborris/floorcheck:latest` on push to `main`; `docker-compose.yml` is imported into Cosmos Cloud.
- Live audio input needs HTTPS or localhost.
- Test listen-back with the built-in demo set: it should mark Drop landed ~0:40, New track +5 dB ~1:10, Clipping ~1:24.

The history of how this was built and why is in `docs/CONVERSATION.md`. Read it before making changes.
