# Pikachu Chat

> A real-time chat application built with Node.js, PostgreSQL and Supabase.

[![Node.js](https://img.shields.io/badge/Node.js-22.5%2B-339933?logo=nodedotjs&logoColor=white)](https://nodejs.org/)
[![Docker](https://img.shields.io/badge/Docker-supported-2496ED?logo=docker&logoColor=white)](Dockerfile)
[![Render](https://img.shields.io/badge/Render-deployment%20config-000000)](render.yaml)

## Overview

Pikachu Chat is a messaging project with account registration, real-time communication and media features. The repository includes a Node.js server, browser client, Supabase database schema, storage integration and deployment instructions.

## Features

- Account registration, login and sessions
- Direct and general messaging
- Real-time updates using WebSocket connections
- Image and audio sharing
- Profile avatars and user presence
- Screen-sharing workflow (requires HTTPS in production)

Some features depend on the deployment environment and must be verified after setup.

## Technology

| Component | Stack |
| --- | --- |
| Backend | Node.js, JavaScript, native HTTP server |
| Real-time | WebSockets |
| Database | PostgreSQL (via `pg`) |
| Storage and integration | Supabase |
| Frontend | Browser JavaScript |
| Deployment | Docker, Render |

## Getting started

### Prerequisites

- Node.js **22.5+**
- A PostgreSQL database
- A Supabase project and storage bucket
- Required server-side environment variables

```bash
git clone https://github.com/JoaoMalkiewiez/pikachu-chat.git
cd pikachu-chat
npm install
```

Configure the following environment variables in your runtime or deployment provider:

| Variable | Purpose |
| --- | --- |
| `DATABASE_URL` | PostgreSQL connection string |
| `SUPABASE_URL` | Supabase project URL |
| `SUPABASE_SERVICE_ROLE_KEY` | Server-only Supabase service-role key |
| `APP_SECRET` | Application secret |
| `STORAGE_BUCKET` | Storage bucket; defaults to `chat-media` |
| `PORT` | HTTP port; defaults to `10000` |
| `HOST` | Bind address; defaults to `0.0.0.0` |

**Never commit real credentials or expose the Supabase service-role key to client-side code.**

Apply the database schema from [`supabase/schema.sql`](supabase/schema.sql) and create the appropriate private storage bucket before starting the app.

```bash
npm start
```

For a deployment configuration example, see [`render.yaml`](render.yaml). The application includes a health endpoint at `/api/health`.

## Validation

```bash
npm run check
```

This script checks JavaScript syntax in `server.js` and `public/app.js`. It is **not** a complete automated test suite.

Follow the [deployment verification checklist](DEPLOY-CHECK.md) to test messaging, uploads, avatars and screen sharing in a real environment.

## Project structure

```text
pikachu-chat/
├── server.js               # HTTP/WebSocket backend
├── public/                 # Browser client
├── supabase/               # Database schema and setup files
├── Dockerfile              # Container image
├── docker-compose.yml      # Container orchestration
├── render.yaml             # Render deployment configuration
├── package.json            # Scripts and dependencies
└── DEPLOY-CHECK.md         # Production verification checklist
```

## Documentation

- [Deployment checklist](DEPLOY-CHECK.md)
- [Render + Supabase deployment](DEPLOY-GRATIS-RENDER-SUPABASE.md)
- [Hosting notes](README-HOSPEDAR.md)

> Some older hosting notes describe a previous SQLite-based configuration. The current server source uses PostgreSQL and Supabase; follow the current code and Render configuration when deploying.

## Security considerations

This is a personal software project, not a security-certified messaging service. Review authentication, WebSocket access control, database policies, uploads, secret management and transport security before any production use with real users.

## Author

**João Vitor Soares Malkiewiez** · [GitHub](https://github.com/JoaoMalkiewiez) · [LinkedIn](https://www.linkedin.com/in/joao-malkiewiez-a24486297)
