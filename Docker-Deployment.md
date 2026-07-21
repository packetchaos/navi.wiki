# Docker Deployment

Because navi downloads sensitive data, running it in a disposable container limits unintentional
exposure and makes automation easy. For the AI-facing MCP server image, see [[MCP Server]].

## Pull and run navi

```bash
docker pull packetchaos/navi:latest
docker run -it -p 8000:8000 packetchaos/navi:latest /bin/bash

# inside the container:
navi config keys --a <ACCESS> --s <SECRET>
navi config update full
```

### Detach / attach

```bash
# detach:  CTRL+P then CTRL+Q
docker attach <container id>   # then press enter
```

## Persist navi.db to the host

Mount your working directory so `navi.db` and exports survive the container:

```bash
docker run -it -p 8000:8000 \
  --mount type=bind,source="$(pwd)",target=/usr/src/app \
  packetchaos/navi:latest /bin/bash
```

## Extract reports from the container

navi's CSV exports land in the working directory. To pull them out, serve the directory over HTTP
and download from your browser:

```bash
python3 -m http.server
# then open http://127.0.0.1:8000
```

> The older built-in `navi http` command was removed in 7.0.0 — use `python3 -m http.server`.

## Next steps

- [[Getting Started]] · [[MCP Server]] · [[Troubleshooting]]
