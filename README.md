# Cangqiong Takeout (Node.js Edition)

> A Node.js full-stack takeout project based on Cangqiong Takeout, with Docker Compose bringing up MySQL, Redis and Nginx out of the box.

[![Node.js](https://img.shields.io/badge/Node.js-18+-339933?style=flat-square&logo=nodedotjs&logoColor=white)](https://nodejs.org/)
[![Express](https://img.shields.io/badge/Express-4-000000?style=flat-square&logo=express&logoColor=white)](https://expressjs.com/)
[![MySQL](https://img.shields.io/badge/MySQL-8.3-4479A1?style=flat-square&logo=mysql&logoColor=white)](https://www.mysql.com/)
[![Redis](https://img.shields.io/badge/Redis-Cache-DC382D?style=flat-square&logo=redis&logoColor=white)](https://redis.io/)
[![Docker](https://img.shields.io/badge/Docker_Compose-Ready-2496ED?style=flat-square&logo=docker&logoColor=white)](https://docs.docker.com/compose/)
[![License](https://img.shields.io/badge/license-MIT-blue?style=flat-square)](LICENSE)
[![Last Commit](https://img.shields.io/github/last-commit/Rson9/Demo?style=flat-square&logo=github)](https://github.com/Rson9/Demo/commits/master)
[![Stars](https://img.shields.io/github/stars/Rson9/Demo?style=flat-square&logo=github)](https://github.com/Rson9/Demo/stargazers)
[![Forks](https://img.shields.io/github/forks/Rson9/Demo?style=flat-square&logo=github)](https://github.com/Rson9/Demo/forks)

**English** | [简体中文](README.zh_CN.md)

## Overview

The project contains a WeChat mini-program client, a merchant admin console and a Node.js API service. The backend uses Express + Sequelize with MySQL, Redis caching, JWT authentication, WebSocket push and scheduled jobs. The admin console is prebuilt as static assets served by Nginx.

## Features

- **Client**: WeChat mini-program login, dish and set-meal browsing, shopping cart, address book, ordering and order history.
- **Admin console**: employee login, category / dish / set-meal management, order management, business statistics and file uploads.
- **API service**: Express REST endpoints, JWT auth, MySQL persistence and Redis caching.
- **WebSocket**: real-time order notifications and messages.
- **One-command setup**: Docker Compose orchestrates MySQL, Redis and Nginx, and imports the init SQL on first start.

## Tech Stack

| Module | Stack |
| --- | --- |
| API `api` | Node.js, Express, Sequelize, mysql2, ioredis, JWT, ws |
| Data stores | MySQL 8.3, Redis |
| Admin console | Prebuilt static assets (`nginx/html/bk`) |
| Client | WeChat mini-program (`mp-weixin`) |
| Deployment | Docker Compose, Nginx |

## Requirements

- Docker and Docker Compose
- Node.js 18+
- pnpm 9+
- WeChat DevTools (for running the mini-program)

## Quick Start

### 1. Start the infrastructure

```bash
docker compose up -d
```

The first start initializes MySQL from `mysql/init/init.sql`. Common commands:

```bash
docker compose start       # start
docker compose stop        # stop
docker compose restart     # restart
docker compose logs        # view logs
docker compose down        # remove containers
```

### 2. Start the API service

```bash
cd api
pnpm install
pnpm run dev
```

The API listens on `http://localhost:8080`.

### 3. Access each client

| Client | Address / entry |
| --- | --- |
| Admin console | `http://localhost` (served by Nginx; `/api/` proxies to admin APIs) |
| Mini-program | Import `mp-weixin` in WeChat DevTools |
| API service | `http://localhost:8080` |
| WebSocket | `ws://localhost:8080/ws/` |

## Configuration

Configure runtime parameters in `api/.env`:

```dotenv
SECRET=your-jwt-secret
APP_ID=your-wechat-app-id
APP_SECRET=your-wechat-app-secret
UPLOAD_URL=http://localhost:8080/uploads/
```

| Variable | Description |
| --- | --- |
| `SECRET` | JWT signing secret |
| `APP_ID` | WeChat mini-program AppID |
| `APP_SECRET` | WeChat mini-program AppSecret |
| `UPLOAD_URL` | URL prefix for uploaded files |

Database and Redis connections live in `api/config/mysql.js` and `api/config/redis.js`.

## Project Structure

```text
api/                  Express API service
  config/             MySQL and Redis config
  controllers/        Business logic
  middlewares/        Admin and client auth middleware
  models/             Sequelize models
  routes/             Admin, client and shop routes
  websocket/          WebSocket push
mysql/                MySQL data directory and init script
redis/                Redis config and data
nginx/                Nginx config and prebuilt admin assets
mp-weixin/            WeChat mini-program client
docker-compose.yml    Service orchestration
```

## Notes

> [!WARNING]
> The MySQL root password, Redis password and `api/.env` in `docker-compose.yml` are local demo values. Replace them with strong secrets before exposing the service to the public internet.

> [!NOTE]
> The admin console is prebuilt under `nginx/html/bk`; rebuild and replace it after changing frontend source. The MySQL init script only runs when the data directory is empty.

## License

Licensed under the [MIT License](LICENSE).
