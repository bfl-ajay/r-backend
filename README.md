# Reporting Engine - Backend Service

Standalone backend service for the Reporting Engine. Provides REST API for report generation, scheduling, and analytics.

## Quick Start

### Prerequisites
- Node.js 20+
- Docker & Docker Compose (for containerized deployment)

### Development

```bash
# Install dependencies
npm install

# Setup environment
cp .env.example .env

# Development server (with auto-reload)
npm run dev

# TypeScript compilation
npm run build

# Production start
npm start
```

### Docker Deployment

```bash
# Build and start with Docker Compose
docker-compose up -d --build

# View logs
docker-compose logs -f backend

# Stop services
docker-compose down
```

## Environment Variables

See `.env.example` for all available options.

Key variables:
- `DATABASE_URL` - PostgreSQL connection string
- `REDIS_URL` - Redis connection URL
- `RABBITMQ_URL` - RabbitMQ connection URL
- `JWT_SECRET` - JWT signing secret (change in production!)
- `NODE_ENV` - production or development

## API Endpoints

- Base URL: `http://localhost:8080/api/v1`
- Health check: `GET /health`

## Database

Uses Prisma ORM with PostgreSQL.

```bash
# Run migrations
npm run db:migrate

# Seed database
npm run db:seed

# Open Prisma Studio
npm run db:studio
```

## Available Scripts

- `npm run dev` - Start development server
- `npm run build` - Compile TypeScript
- `npm start` - Run production build
- `npm run lint` - Check code quality
- `npm run test` - Run tests
- `npm run db:migrate` - Run database migrations

## Deployment

### Docker Compose (Recommended)

```bash
docker-compose up -d --build
```

Services included:
- Backend API (Node.js) - port 8080
- PostgreSQL - port 5432
- Redis - port 6379
- RabbitMQ - port 5672 (admin: 15672)

### Kubernetes

```bash
# Build and push image
docker build -t your-registry/reporting-backend:latest .
docker push your-registry/reporting-backend:latest

# Deploy with kubectl
kubectl apply -f k8s/backend.yaml
```

## Security

- Always set `JWT_SECRET` to a strong random value in production
- Use environment variables for sensitive data
- Update dependencies regularly: `npm audit fix`
- Run with `NODE_ENV=production`

## Support

For issues or questions, check the main project documentation.
