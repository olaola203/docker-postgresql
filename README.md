# Docker PostgreSQL Setup

A complete PostgreSQL setup with Docker Compose, including PostgreSQL database and pgAdmin for database management.

## Project Structure

```
docker-postgresql/
├── docker-compose.yml    # Docker Compose configuration file
├── .env                  # Environment variables file
├── env.example           # Environment variables example file
├── init-scripts/         # Directory containing database initialization scripts
├── data/                 # Data directory for PostgreSQL and pgAdmin
│   ├── postgres/         # PostgreSQL data files
│   └── pgadmin/          # pgAdmin data files
└── README.md            # This guide
```

## Installation and Usage

### 1. Prerequisites

Make sure you have installed:
- Docker
- Docker Compose

### 2. Environment Configuration

Copy `env.example` to `.env` and modify the values:

```bash
cp env.example .env
```

### 3. Start Services

```bash
# Start all services
docker compose up -d

# View logs
docker compose logs -f

# Start only PostgreSQL (without pgAdmin)
docker compose up -d postgres
```

### 4. Stop Services

```bash
# Stop all services
docker compose down

# Stop and remove volumes (WARNING: will lose data)
docker compose down -v
```

## Access Services

### PostgreSQL Database

- **Host**: localhost
- **Port**: 5432 (default)
- **Database**: mydatabase (default)
- **Username**: postgres (default)
- **Password**: password (default)

### pgAdmin (Web Interface)

- **URL**: http://localhost:8080
- **Email**: admin@example.com (default)
- **Password**: admin (default)

## Database Management

### Command Line Connection

```bash
# Connect to PostgreSQL container
docker compose exec postgres psql -U postgres -d mydatabase

# Or from host machine (if psql is installed)
psql -h localhost -p 5432 -U postgres -d mydatabase
```

### Backup and Restore

```bash
# Backup database
docker compose exec postgres pg_dump -U postgres mydatabase > backup.sql

# Restore database
docker compose exec -T postgres psql -U postgres mydatabase < backup.sql
```

### Initialization Scripts

Place SQL files in `init-scripts/` directory to automatically run when initializing database:

```bash
mkdir init-scripts
echo "CREATE TABLE users (id SERIAL PRIMARY KEY, name VARCHAR(100));" > init-scripts/01-create-tables.sql
```

## Troubleshooting

### Check Service Status

```bash
# View container status
docker compose ps

# View logs for specific service
docker compose logs postgres
docker compose logs pgadmin
```

### Reset Database

```bash
# Stop services and remove volumes
docker compose down -v

# Start again
docker compose up -d
```

### Change Port

If port 5432 is already in use, edit `.env` file:

```
POSTGRES_PORT=5433
```

## Environment Variables

| Variable | Default | Description |
|----------|---------|-------------|
| `POSTGRES_DB` | mydatabase | Database name |
| `POSTGRES_USER` | postgres | Username |
| `POSTGRES_PASSWORD` | password | Password |
| `POSTGRES_PORT` | 5432 | PostgreSQL port |
| `PGADMIN_EMAIL` | admin@example.com | pgAdmin email |
| `PGADMIN_PASSWORD` | admin | pgAdmin password |
| `PGADMIN_PORT` | 8080 | pgAdmin port |

## Security Notes

⚠️ **Warning**: This setup is for development only. For production:

1. Change all default passwords
2. Use secrets management
3. Configure firewall
4. Enable SSL/TLS
5. Use non-root user

## Support

If you encounter issues, check:
1. Docker and Docker Compose are installed
2. Ports are not conflicting
3. Container logs for detailed errors
