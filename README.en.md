<p align="center"><a href="README.md">简体中文</a> · <strong>English</strong></p>

<h1 align="center">PDD CS Gateway</h1>

<p align="center">A Pinduoduo customer-service gateway for automated replies, human handoff, Feishu alerts, and OpenClaw integration.</p>

> [!IMPORTANT]
> Production deployments must use official Pinduoduo APIs and follow platform rules. Store credentials in environment variables or a secret manager. Never place real orders, identities, or chat content in logs or public issues.

## Features

- Official Pinduoduo API and webhook integration
- Intent classification for orders, logistics, products, after-sales, and complaints
- Rule-based and AI-assisted replies
- Keyword-triggered human handoff with Feishu notifications
- Optional OpenClaw Fleet processing
- Health endpoint and interactive FastAPI documentation

## Quick Start

```bash
git clone https://github.com/rfdiosuao/pdd-cs-gateway.git
cd pdd-cs-gateway
pip install -r requirements.txt
cp .env.example .env
```

Configure Pinduoduo, Feishu, and optional Fleet variables in `.env`, then run:

```bash
uvicorn app.main:app --reload
```

Production-style binding:

```bash
uvicorn app.main:app --host 0.0.0.0 --port 8000
```

Docker:

```bash
docker-compose up -d
```

## API

| Method | Endpoint | Purpose |
| --- | --- | --- |
| `POST` | `/api/webhook/pdd/message` | Receive Pinduoduo customer-service events |
| `GET` | `/health` | Service health |
| `GET` | `/docs` | FastAPI interactive documentation |

## Development

```bash
pytest
black app/
mypy app/
```

Read [`CONTRIBUTING.md`](CONTRIBUTING.md) and [`SECURITY.md`](SECURITY.md) before changing webhook, authentication, or customer-data behavior.

## License

[MIT](LICENSE)
