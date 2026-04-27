# Paperclip AI Setup Guide

This document describes the setup and configuration of Paperclip AI in this environment.

## Overview

Paperclip AI has been successfully onboarded and configured to run with an external PostgreSQL database.

## Prerequisites

- Node.js 22.x or later
- PostgreSQL 16+ (installed and running)
- npm

## Quick Start

### 1. Ensure PostgreSQL is Running

```bash
sudo service postgresql start
pg_isready
```

### 2. Start the Paperclip Server

```bash
export DATABASE_URL="postgresql://paperclip:paperclip@localhost/paperclip"
npx paperclipai run
```

The server will:
- Apply any pending migrations
- Start listening on `http://127.0.0.1:3100`
- Display the API endpoint and UI URL

### 3. Access Paperclip

- **Web UI**: http://127.0.0.1:3100
- **API**: http://127.0.0.1:3100/api
- **Health Check**: http://127.0.0.1:3100/api/health

## Configuration

### Environment Variables

- **DATABASE_URL**: PostgreSQL connection string (required)
  - Default: `postgresql://paperclip:paperclip@localhost/paperclip`

### Database Setup

The database has been pre-configured with:
- **Database**: `paperclip`
- **User**: `paperclip`
- **Password**: `paperclip`

If you need to reset the database:

```bash
sudo -u postgres dropdb paperclip
sudo -u postgres createdb paperclip
sudo -u postgres psql -c "ALTER DATABASE paperclip OWNER TO paperclip; GRANT ALL PRIVILEGES ON DATABASE paperclip TO paperclip;"
```

## Features

- Mode: `external-postgres`
- Deployment: `local_trusted` (private, loopback only)
- Auth: Ready with JWT support
- Storage: Local disk
- Secrets: Local encrypted
- Backups: Enabled (hourly, 30-day retention)
- Backup Directory: `/root/.paperclip/instances/default/data/backups`

## Configuration Files

- Config: `/root/.paperclip/instances/default/config.json`
- Logs: `/root/.paperclip/instances/default/logs/`
- Data: `/root/.paperclip/instances/default/data/`

## Troubleshooting

### Server won't start

1. Verify PostgreSQL is running: `pg_isready`
2. Check database permissions: `sudo -u postgres psql -l`
3. Verify DATABASE_URL is set correctly
4. Check logs: `tail -f /root/.paperclip/instances/default/logs/*.log`

### Database connection errors

- Ensure PostgreSQL service is running
- Verify credentials in DATABASE_URL
- Check that the `paperclip` database exists and user has permissions

### Port 3100 in use

The server is configured for `localhost:3100`. If the port is in use, you can reconfigure in:
`/root/.paperclip/instances/default/config.json`

## Onboarding Summary

The onboarding was completed with `npx paperclipai onboard --yes` which:
- Created configuration files
- Set up JWT secrets for agent authentication
- Configured local encrypted secrets storage
- Enabled automatic database backups
- Initialized all required settings
