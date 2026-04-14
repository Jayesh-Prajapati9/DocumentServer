# OnlyOffice Document Server - DevOps & Local Setup Guide

## Table of Contents
1. [Overview](#overview)
2. [System Requirements](#system-requirements)
3. [Docker Installation](#docker-installation)
4. [Local Development Setup](#local-development-setup)
5. [Building from Source](#building-from-source)
6. [Configuration](#configuration)
7. [Deployment](#deployment)
8. [Monitoring and Maintenance](#monitoring-and-maintenance)

---

## Overview

This guide covers everything needed to run OnlyOffice Document Server locally for development, testing, and production deployment. The recommended approach is using Docker for quick setup, but we also cover building from source for development.

### Deployment Options

1. **Docker (Recommended)**: Fastest way to get started
2. **Docker Compose**: For multi-container setups with database and cache
3. **From Source**: For development and customization
4. **Package Installation**: For production Linux servers

---

## System Requirements

### Minimum Requirements

| Component | Specification |
|-----------|---------------|
| **RAM** | 4 GB |
| **CPU** | Dual-core 2 GHz |
| **Swap** | 2 GB |
| **Disk Space** | 2 GB free |
| **OS** | 64-bit Linux (Ubuntu 20.04+, CentOS 7+, Debian 10+) |
| **Docker** | Version 20.10.21+ |

### Recommended for Production

| Component | Specification |
|-----------|---------------|
| **RAM** | 8 GB+ |
| **CPU** | Quad-core 2.5 GHz+ |
| **Disk Space** | 10 GB+ SSD |
| **Network** | 100 Mbps+ |

### Software Dependencies

- **Node.js**: v8.0.0 or later (v18+ recommended)
- **PostgreSQL**: 9.1+ or **MySQL**: 5.5+ or **MSSQL** or **Oracle**
- **Redis**: 5.0+
- **RabbitMQ**: 3.5.4+
- **Erlang**: Required for RabbitMQ
- **Python**: 2.7 (for build tools)
- **Java**: JDK 8+ (for SDK build)

---

## Docker Installation

### Quick Start (Single Command)

The fastest way to run OnlyOffice Document Server:

```bash
docker run -i -t -d -p 80:80 --name documentserver onlyoffice/documentserver
```

Access the editor at: `http://localhost`

### With Persistent Data

Mount volumes to persist data:

```bash
docker run -i -t -d -p 80:80 --name documentserver \
    -v /app/onlyoffice/DocumentServer/logs:/var/log/onlyoffice \
    -v /app/onlyoffice/DocumentServer/data:/var/www/onlyoffice/Data \
    -v /app/onlyoffice/DocumentServer/lib:/var/lib/onlyoffice \
    -v /app/onlyoffice/DocumentServer/db:/var/lib/postgresql \
    onlyoffice/documentserver
```

**Data Volumes**:
- `/var/log/onlyoffice` - Server logs
- `/var/www/onlyoffice/Data` - Certificates and configuration
- `/var/lib/onlyoffice` - File cache
- `/var/lib/postgresql` - Database

### Custom Port

Run on a different port (e.g., 8080):

```bash
docker run -i -t -d -p 8080:80 --name documentserver \
    onlyoffice/documentserver
```

Access at: `http://localhost:8080`

### With HTTPS

#### Using Let's Encrypt

```bash
docker run -i -t -d -p 443:443 -p 80:80 --name documentserver \
    -e LETS_ENCRYPT_DOMAIN=docs.example.com \
    -e LETS_ENCRYPT_MAIL=admin@example.com \
    -v /app/onlyoffice/DocumentServer/data:/var/www/onlyoffice/Data \
    onlyoffice/documentserver
```

#### Using Custom SSL Certificates

1. Generate or obtain SSL certificates:

```bash
# Self-signed certificate (for testing)
openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
    -keyout onlyoffice.key -out onlyoffice.crt
```

2. Create certificate directory:

```bash
mkdir -p /app/onlyoffice/DocumentServer/data/certs
cp onlyoffice.key /app/onlyoffice/DocumentServer/data/certs/
cp onlyoffice.crt /app/onlyoffice/DocumentServer/data/certs/
```

3. Run container with HTTPS:

```bash
docker run -i -t -d -p 443:443 --name documentserver \
    -v /app/onlyoffice/DocumentServer/data:/var/www/onlyoffice/Data \
    onlyoffice/documentserver
```

### Environment Variables

Configure the container using environment variables:

```bash
docker run -i -t -d -p 80:80 --name documentserver \
    -e DB_TYPE=postgres \
    -e DB_HOST=postgres \
    -e DB_PORT=5432 \
    -e DB_NAME=onlyoffice \
    -e DB_USER=onlyoffice \
    -e DB_PWD=onlyoffice \
    -e AMQP_URI=amqp://rabbitmq \
    -e REDIS_SERVER_HOST=redis \
    -e REDIS_SERVER_PORT=6379 \
    onlyoffice/documentserver
```

**Available Variables**:

| Variable | Description | Default |
|----------|-------------|---------|
| `DB_TYPE` | Database type (postgres/mysql/mariadb/mssql) | postgres |
| `DB_HOST` | Database host | localhost |
| `DB_PORT` | Database port | 5432 |
| `DB_NAME` | Database name | onlyoffice |
| `DB_USER` | Database user | onlyoffice |
| `DB_PWD` | Database password | onlyoffice |
| `AMQP_URI` | RabbitMQ connection URI | amqp://localhost |
| `REDIS_SERVER_HOST` | Redis host | localhost |
| `REDIS_SERVER_PORT` | Redis port | 6379 |
| `JWT_ENABLED` | Enable JWT | false |
| `JWT_SECRET` | JWT secret key | secret |
| `JWT_HEADER` | JWT header name | Authorization |

---

## Docker Compose Setup

For a complete stack with database and cache:

### docker-compose.yml

Create `docker-compose.yml`:

```yaml
version: '3.8'

services:
  onlyoffice-documentserver:
    image: onlyoffice/documentserver:latest
    container_name: onlyoffice-documentserver
    depends_on:
      - onlyoffice-postgresql
      - onlyoffice-rabbitmq
      - onlyoffice-redis
    environment:
      - DB_TYPE=postgres
      - DB_HOST=onlyoffice-postgresql
      - DB_PORT=5432
      - DB_NAME=onlyoffice
      - DB_USER=onlyoffice
      - DB_PWD=onlyoffice
      - AMQP_URI=amqp://guest:guest@onlyoffice-rabbitmq
      - REDIS_SERVER_HOST=onlyoffice-redis
      - REDIS_SERVER_PORT=6379
      - JWT_ENABLED=true
      - JWT_SECRET=your-secret-key-here
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - document_data:/var/www/onlyoffice/Data
      - document_log:/var/log/onlyoffice
      - document_cache:/var/lib/onlyoffice
    networks:
      - onlyoffice
    restart: unless-stopped

  onlyoffice-postgresql:
    image: postgres:15
    container_name: onlyoffice-postgresql
    environment:
      - POSTGRES_DB=onlyoffice
      - POSTGRES_USER=onlyoffice
      - POSTGRES_PASSWORD=onlyoffice
    volumes:
      - postgresql_data:/var/lib/postgresql/data
    networks:
      - onlyoffice
    restart: unless-stopped

  onlyoffice-rabbitmq:
    image: rabbitmq:3-management
    container_name: onlyoffice-rabbitmq
    ports:
      - "15672:15672"  # Management UI
    volumes:
      - rabbitmq_data:/var/lib/rabbitmq
    networks:
      - onlyoffice
    restart: unless-stopped

  onlyoffice-redis:
    image: redis:7-alpine
    container_name: onlyoffice-redis
    volumes:
      - redis_data:/data
    networks:
      - onlyoffice
    restart: unless-stopped

volumes:
  document_data:
  document_log:
  document_cache:
  postgresql_data:
  rabbitmq_data:
  redis_data:

networks:
  onlyoffice:
    driver: bridge
```

### Start the Stack

```bash
# Start all services
docker-compose up -d

# View logs
docker-compose logs -f onlyoffice-documentserver

# Stop all services
docker-compose down

# Stop and remove volumes
docker-compose down -v
```

### Access Services

- **Document Server**: http://localhost
- **RabbitMQ Management**: http://localhost:15672 (guest/guest)
- **PostgreSQL**: localhost:5432

---

## Local Development Setup

### Prerequisites Installation

#### Ubuntu/Debian

```bash
# Update system
sudo apt-get update
sudo apt-get upgrade -y

# Install Node.js 18
curl -fsSL https://deb.nodesource.com/setup_18.x | sudo -E bash -
sudo apt-get install -y nodejs

# Install PostgreSQL
sudo apt-get install -y postgresql postgresql-contrib

# Install Redis
sudo apt-get install -y redis-server

# Install RabbitMQ
sudo apt-get install -y rabbitmq-server

# Install build tools
sudo apt-get install -y build-essential git python3 python3-pip

# Install Java (for SDK build)
sudo apt-get install -y default-jdk
```

#### macOS

```bash
# Install Homebrew if not installed
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# Install dependencies
brew install node@18
brew install postgresql@15
brew install redis
brew install rabbitmq
brew install python@3.11
brew install openjdk@11

# Start services
brew services start postgresql@15
brew services start redis
brew services start rabbitmq
```

### Clone Repository

```bash
# Clone main repository
git clone --recursive https://github.com/ONLYOFFICE/DocumentServer.git
cd DocumentServer

# Initialize submodules
git submodule update --init --recursive
```

**Repository Structure**:
```
DocumentServer/
├── core/           # C++ core libraries (submodule)
├── sdkjs/          # JavaScript SDK (submodule)
├── web-apps/       # Frontend applications (submodule)
├── server/         # Node.js backend server (submodule)
├── dictionaries/   # Spell-check dictionaries (submodule)
└── document-templates/  # Default templates (submodule)
```

### Database Setup

#### PostgreSQL

```bash
# Switch to postgres user
sudo -u postgres psql

# Create database and user
CREATE USER onlyoffice WITH PASSWORD 'onlyoffice';
CREATE DATABASE onlyoffice OWNER onlyoffice;
\c onlyoffice

# Run schema
\i server/schema/postgresql/createdb.sql

# Exit
\q
```

#### MySQL (Alternative)

```bash
# Login to MySQL
mysql -u root -p

# Create database and user
CREATE DATABASE onlyoffice;
CREATE USER 'onlyoffice'@'localhost' IDENTIFIED BY 'onlyoffice';
GRANT ALL PRIVILEGES ON onlyoffice.* TO 'onlyoffice'@'localhost';
FLUSH PRIVILEGES;

# Run schema
USE onlyoffice;
SOURCE server/schema/mysql/createdb.sql;

# Exit
EXIT;
```

### RabbitMQ Setup

```bash
# Enable management plugin
sudo rabbitmq-plugins enable rabbitmq_management

# Restart RabbitMQ
sudo systemctl restart rabbitmq-server

# Access management UI
# http://localhost:15672 (guest/guest)
```

### Redis Configuration

Edit `/etc/redis/redis.conf`:

```conf
# Set max memory
maxmemory 256mb
maxmemory-policy allkeys-lru

# Enable persistence
save 900 1
save 300 10
save 60 10000
```

Restart Redis:
```bash
sudo systemctl restart redis-server
```

---

## Building from Source

### Build Core Libraries

```bash
cd core

# Install dependencies
sudo apt-get install -y \
    libxml2-dev \
    libssl-dev \
    libcurl4-openssl-dev \
    libboost-all-dev \
    qt5-default

# Build
mkdir build
cd build
cmake ..
make -j$(nproc)
```

### Build Server

```bash
cd server

# Install Node.js dependencies
npm install

# Build
npm run build

# Or for specific services
npm run install:Common
npm run install:DocService
npm run install:FileConverter
```

### Build Web Apps

```bash
cd web-apps

# Install dependencies
npm install

# Build
npm run build

# Or build specific app
cd apps/documenteditor/main
npm install
npm run build
```

### Build SDK

```bash
cd sdkjs

# Install dependencies
npm install

# Build
npm run build

# Build specific editor
npm run build:word
npm run build:cell
npm run build:slide
```

### Generate Fonts

```bash
cd server

# Run font generator
./tools/allfontsgen \
    --input=../core-fonts \
    --allfonts-web=../web-apps/vendor/sdkjs/common/AllFonts.js \
    --allfonts=./FileConverter/bin/AllFonts.js \
    --images=../web-apps/vendor/sdkjs/common/Images \
    --selection=./FileConverter/bin/font_selection.bin \
    --output-web=../web-apps/fonts \
    --use-system=true
```

### Generate Themes

```bash
cd server

# Run theme generator
./tools/allthemesgen \
    --converter-dir=./FileConverter/bin \
    --src=../sdkjs/slide/themes \
    --output=../web-apps/vendor/sdkjs/common/Images
```

---

## Configuration

### Server Configuration

**File**: `server/Common/config/local.json`

Create local configuration (overrides default.json):

```json
{
  "services": {
    "CoAuthoring": {
      "server": {
        "port": 8000,
        "mode": "development"
      },
      "sql": {
        "type": "postgres",
        "dbHost": "localhost",
        "dbPort": 5432,
        "dbName": "onlyoffice",
        "dbUser": "onlyoffice",
        "dbPass": "onlyoffice"
      },
      "redis": {
        "host": "127.0.0.1",
        "port": 6379
      },
      "token": {
        "enable": {
          "browser": true,
          "request": {
            "inbox": true,
            "outbox": true
          }
        }
      },
      "secret": {
        "browser": {
          "string": "your-secret-key"
        },
        "inbox": {
          "string": "your-secret-key"
        },
        "outbox": {
          "string": "your-secret-key"
        }
      }
    }
  },
  "storage": {
    "name": "storage-fs",
    "fs": {
      "folderPath": "/var/www/onlyoffice/Data"
    }
  },
  "rabbitmq": {
    "url": "amqp://localhost:5672"
  }
}
```

### Environment-Specific Configs

- `default.json` - Base configuration
- `production-linux.json` - Production on Linux
- `production-windows.json` - Production on Windows
- `development-windows.json` - Development on Windows
- `local.json` - Local overrides (not committed)

### Configuration Priority

```
local.json > {environment}.json > default.json
```

---

## Running Locally

### Start Services

#### 1. Start Dependencies

```bash
# PostgreSQL
sudo systemctl start postgresql

# Redis
sudo systemctl start redis-server

# RabbitMQ
sudo systemctl start rabbitmq-server
```

#### 2. Start Document Service

```bash
cd server/DocService

# Development mode
NODE_ENV=development-windows node sources/server.js

# Or using npm script
npm start
```

#### 3. Start File Converter

```bash
cd server/FileConverter

# Start converter
node sources/convertermaster.js
```

#### 4. Serve Web Apps

```bash
cd web-apps

# Using simple HTTP server
npx http-server -p 8080

# Or using Express
node server.js
```

### Access the Application

- **Document Server API**: http://localhost:8000
- **Web Apps**: http://localhost:8080
- **Test Page**: http://localhost:8080/apps/documenteditor/main/index.html

### Development Scripts

**File**: `server/package.json`

```bash
# Run tests
npm test

# Run unit tests
npm run "unit tests"

# Run integration tests
npm run "integration tests with server instance"

# Lint code
npm run lint:check

# Fix linting issues
npm run lint:fix

# Format code
npm run format:fix
```

---

## Deployment

### Production Build

```bash
# Build all components
cd server
npm run build

# Set production environment
export NODE_ENV=production

# Start services
node DocService/sources/server.js &
node FileConverter/sources/convertermaster.js &
```

### Using PM2 (Process Manager)

```bash
# Install PM2
npm install -g pm2

# Start services
pm2 start server/DocService/sources/server.js --name "doc-service"
pm2 start server/FileConverter/sources/convertermaster.js --name "converter"

# Save configuration
pm2 save

# Setup startup script
pm2 startup

# Monitor
pm2 monit

# View logs
pm2 logs

# Restart
pm2 restart all
```

### Nginx Reverse Proxy

**File**: `/etc/nginx/sites-available/onlyoffice`

```nginx
upstream docservice {
    server localhost:8000;
}

server {
    listen 80;
    server_name docs.example.com;

    # Redirect to HTTPS
    return 301 https://$server_name$request_uri;
}

server {
    listen 443 ssl http2;
    server_name docs.example.com;

    ssl_certificate /path/to/cert.pem;
    ssl_certificate_key /path/to/key.pem;

    # Security headers
    add_header X-Content-Type-Options nosniff;
    add_header X-Frame-Options SAMEORIGIN;
    add_header X-XSS-Protection "1; mode=block";

    # Increase upload size
    client_max_body_size 100M;

    location / {
        proxy_pass http://docservice;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        
        # Timeouts
        proxy_connect_timeout 600;
        proxy_send_timeout 600;
        proxy_read_timeout 600;
        send_timeout 600;
    }

    # WebSocket support
    location /doc/ {
        proxy_pass http://docservice;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
        proxy_set_header Host $host;
        proxy_read_timeout 86400;
    }
}
```

Enable site:
```bash
sudo ln -s /etc/nginx/sites-available/onlyoffice /etc/nginx/sites-enabled/
sudo nginx -t
sudo systemctl reload nginx
```

### Systemd Service

**File**: `/etc/systemd/system/onlyoffice-docservice.service`

```ini
[Unit]
Description=OnlyOffice Document Service
After=network.target postgresql.service redis.service rabbitmq-server.service

[Service]
Type=simple
User=onlyoffice
WorkingDirectory=/var/www/onlyoffice/documentserver/server/DocService
Environment="NODE_ENV=production"
ExecStart=/usr/bin/node sources/server.js
Restart=always
RestartSec=10

[Install]
WantedBy=multi-user.target
```

Enable and start:
```bash
sudo systemctl daemon-reload
sudo systemctl enable onlyoffice-docservice
sudo systemctl start onlyoffice-docservice
sudo systemctl status onlyoffice-docservice
```

---

## Monitoring and Maintenance

### Health Check

```bash
# Check service health
curl http://localhost:8000/healthcheck

# Expected response: HTTP 200 OK
```

### Logs

**Log Locations**:
- Document Service: `/var/log/onlyoffice/documentserver/docservice/*.log`
- Converter: `/var/log/onlyoffice/documentserver/converter/*.log`
- Nginx: `/var/log/nginx/access.log`, `/var/log/nginx/error.log`

**View logs**:
```bash
# Real-time logs
tail -f /var/log/onlyoffice/documentserver/docservice/out.log

# Search for errors
grep -i error /var/log/onlyoffice/documentserver/docservice/*.log

# Docker logs
docker logs -f documentserver
```

### Database Maintenance

```bash
# PostgreSQL vacuum
sudo -u postgres psql onlyoffice -c "VACUUM ANALYZE;"

# Check database size
sudo -u postgres psql onlyoffice -c "SELECT pg_size_pretty(pg_database_size('onlyoffice'));"

# Backup database
sudo -u postgres pg_dump onlyoffice > onlyoffice_backup.sql

# Restore database
sudo -u postgres psql onlyoffice < onlyoffice_backup.sql
```

### Redis Maintenance

```bash
# Check memory usage
redis-cli INFO memory

# Clear cache (use with caution)
redis-cli FLUSHDB

# Backup
redis-cli SAVE
```

### Cleanup Old Files

```bash
# Clean forgotten files (older than 24 hours)
find /var/lib/onlyoffice/documentserver/App_Data/cache/files/forgotten \
    -type f -mtime +1 -delete

# Clean temp files
find /tmp -name "onlyoffice*" -type f -mtime +1 -delete
```

### Performance Monitoring

#### Using Metrics Service

Enable metrics in configuration:

```json
{
    "statsd": {
        "useMetrics": true,
        "host": "localhost",
        "port": "8125",
        "prefix": "ds."
    }
}
```

#### Monitor with Prometheus

Install Prometheus and configure scraping:

```yaml
scrape_configs:
  - job_name: 'onlyoffice'
    static_configs:
      - targets: ['localhost:8000']
```

### Backup Strategy

#### Full Backup Script

```bash
#!/bin/bash
BACKUP_DIR="/backup/onlyoffice/$(date +%Y%m%d)"
mkdir -p $BACKUP_DIR

# Backup database
sudo -u postgres pg_dump onlyoffice > $BACKUP_DIR/database.sql

# Backup files
tar -czf $BACKUP_DIR/data.tar.gz /var/www/onlyoffice/Data
tar -czf $BACKUP_DIR/cache.tar.gz /var/lib/onlyoffice

# Backup configuration
cp -r /etc/onlyoffice $BACKUP_DIR/config

# Remove old backups (keep 7 days)
find /backup/onlyoffice -type d -mtime +7 -exec rm -rf {} +
```

### Troubleshooting

#### Service Won't Start

```bash
# Check logs
journalctl -u onlyoffice-docservice -n 50

# Check port availability
sudo netstat -tulpn | grep 8000

# Check dependencies
systemctl status postgresql
systemctl status redis
systemctl status rabbitmq-server
```

#### High Memory Usage

```bash
# Check memory
free -h

# Check process memory
ps aux --sort=-%mem | head

# Restart services
sudo systemctl restart onlyoffice-docservice
```

#### Database Connection Issues

```bash
# Test connection
psql -h localhost -U onlyoffice -d onlyoffice

# Check PostgreSQL logs
sudo tail -f /var/log/postgresql/postgresql-*.log

# Restart PostgreSQL
sudo systemctl restart postgresql
```

---

## Conclusion

This guide covered:

1. **Docker Setup**: Quick deployment using containers
2. **Local Development**: Building and running from source
3. **Configuration**: Customizing server settings
4. **Deployment**: Production setup with Nginx and systemd
5. **Monitoring**: Health checks, logs, and performance monitoring
6. **Maintenance**: Backups, cleanup, and troubleshooting

For production deployments, Docker is recommended for ease of management. For development and customization, building from source provides full control over the codebase.

**Next Steps**:
- Configure JWT authentication for security
- Set up SSL certificates for HTTPS
- Implement backup automation
- Configure monitoring and alerting
- Integrate with your application using the callback mechanism

For integration details, refer to the Frontend and Backend Architecture documentation.
