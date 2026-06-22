# Backend Service - Deployment Guide

## Quick Deployment

### Option 1: Docker Compose (Easiest)

```bash
cd backend-service

# Copy environment file
cp .env.example .env

# Edit .env with your values
nano .env

# Start services
docker-compose up -d --build

# View logs
docker-compose logs -f
```

Access API at: `http://localhost:8080`

### Option 2: Local Development

```bash
cd backend-service

# Install dependencies
npm install

# Create .env file
cp .env.example .env

# Run development server
npm run dev
```

The server will start at `http://localhost:8080` with auto-reload enabled.

### Option 3: Manual Production Build

```bash
cd backend-service

# Build Docker image
docker build -t reporting-backend:latest .

# Run container
docker run -p 8080:8080 \
  -e DATABASE_URL=postgresql://user:pass@host:5432/db \
  -e REDIS_URL=redis://host:6379 \
  -e JWT_SECRET=your-secret \
  reporting-backend:latest
```

## Database Setup

If running locally without Docker, you need:
- PostgreSQL 15+
- Redis 7+
- RabbitMQ 3.12+

```bash
# Run migrations
npm run db:migrate

# Seed data
npm run db:seed
```

## Environment Setup

1. Copy `.env.example` to `.env`
2. Update values:
   ```bash
   DATABASE_PASSWORD=strong-password
   JWT_SECRET=your-very-secret-key
   NODE_ENV=production
   ```

3. For production:
   - Use external PostgreSQL, Redis, RabbitMQ services
   - Set JWT_SECRET to secure random value
   - Update CORS_ORIGIN to your frontend domain
   - Set LOG_LEVEL=info

## Production Checklist

- [ ] Change `JWT_SECRET` to random value
- [ ] Change `DATABASE_PASSWORD` to strong password
- [ ] Set `NODE_ENV=production`
- [ ] Update `CORS_ORIGIN` to frontend URL
- [ ] Use external databases (not local containers)
- [ ] Setup SSL/TLS on load balancer
- [ ] Configure error monitoring
- [ ] Setup log aggregation
- [ ] Test health endpoint

## Common Issues

### Database connection fails
- Check `DATABASE_URL` is correct
- Verify PostgreSQL is running
- Check network connectivity

### Redis connection fails
- Check `REDIS_URL` is correct
- Verify Redis is running

### Migrations fail
- Ensure database user has create table permissions
- Run: `npm run db:migrate:dev` for development

## Support

See README.md for more details.
