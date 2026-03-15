# PROJECT KNOWLEDGE BASE

**Generated:** 2026-03-15
**Project:** OpenClaw-Docker-ZH

## OVERVIEW

Docker containerized deployment of OpenClaw (AI agent gateway) optimized for Chinese IM integrations. Lightweight orchestration with smart .env → openclaw.json sync.

## STRUCTURE

```
./
├── Dockerfile              # Node.js 22-slim container build
├── docker-compose.yml     # Service orchestration (gateway + installer)
├── init.sh               # 73KB init script with Python config sync
├── .env.example          # Minimal env template
├── .env.full.example    # Full env template (100+ vars)
├── openclaw.json.example
├── README.md
└── .sisyphus/          # Internal planning files
```

## WHERE TO LOOK

| Task | Location | Notes |
|------|----------|-------|
| Modify container deps | `Dockerfile` | Add npm packages, system libs |
| Change orchestration | `docker-compose.yml` | Services, ports, volumes |
| Add new IM channel | `init.sh` | Python config sync logic |
| Add env variable | `.env.full.example` | Then document in README |
| Config reference | `openclaw.json.example` | OpenClaw native format |

## COMMANDS

```bash
# Build and start
docker compose up -d --build

# View logs
docker compose logs -f openclaw-gateway

# Stop
docker compose down

# Validate config
docker compose config
```

## CONVENTIONS

- **Entry point**: `init.sh` (shell + embedded Python)
- **Config sync**: Python in init.sh reads .env → generates openclaw.json at runtime
- **Plugins**: Pre-installed at build time via `git clone` / `npm install -g` in Dockerfile
- **Data persistence**: Single mount at `/home/node/.openclaw` → `${OPENCLAW_DATA_DIR}`
- **Ports**: 18789 (gateway), 18790 (bridge)

## ANTI-PATTERNS (THIS PROJECT)

- DO NOT add external databases (MySQL/Redis) — designed lightweight
- DO NOT modify running container — rebuild instead
- DO NOT skip `--build` on first run — plugins need installation

## NOTES

- No test infrastructure (manual verification only)
- No CI/CD pipelines (manual deploy)
- init.sh uses `|| true` for optional plugin clones — failures are silent
- Reference project: `justlovemaki/openclaw-docker-cn-im`
