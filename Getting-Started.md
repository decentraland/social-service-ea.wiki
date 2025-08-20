# 🚀 Getting Started

## Prerequisites

- Node.js v20.x.x
- Docker and Docker Compose

### Extra pre-requisites (optional when not using Docker Compose)

- PostgreSQL 14
- Redis 6
- NATS 2
- LocalStack (for AWS services emulation)

## Local Development

1. Clone the repository
2. Install dependencies:

```bash
yarn install
```

3. Create environment file:

```bash
cp .env.default .env
# Edit .env file with your configuration if needed
```

4. Start the development environment using Docker Compose:

```bash
docker compose up -d --wait
```

You can see the logs of the services with:

```bash
docker compose logs -f
```

5. (Optional) Run the service in development mode if preferred rather than using Docker Compose:

```bash
yarn dev
```

## Environment Variables

Check `.env.default` for the list of available and required environment variables.

## Available Scripts

- `yarn dev` - Start development server with hot reload
- `yarn build` - Build the project
- `yarn start` - Start production server
- `yarn test:unit` - Run unit tests
- `yarn test:integration` - Run integration tests
- `yarn test` - Run all tests
- `yarn migrate up` - Run database migrations

[Back to Home](Home)
