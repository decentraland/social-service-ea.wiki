# 🧪 Testing

The project uses Jest for testing with comprehensive test coverage for both unit and integration tests.

## Running Tests

### All Tests
```bash
yarn test
```
Runs both unit and integration tests with coverage reporting. **Note:** This automatically runs `test:integration:before` first to ensure services are ready.

### Unit Tests Only
```bash
yarn test:unit
```

Runs unit tests with coverage reporting. Fast execution with mocked dependencies.

For watch mode:

```bash
yarn test:unit --watch

#or

yarn test:unit:watch
```

### Integration Tests Only
```bash
yarn test:integration
```
Runs integration tests with coverage reporting. **Automatically runs `test:integration:before` first** to ensure Docker services are ready.

For watch mode:

```bash
yarn test:integration --watch

#or

yarn test:integration:watch
```

#### The `test:integration:before` script

npm automatically runs this script before running the `test:integration` command.

The `test:integration:before` script:
- Stops any existing containers and removes volumes (`docker compose down -v`)
- Starts fresh services (`docker compose up -d --wait redis nats localstack postgres`)
- Waits for all services to be healthy before proceeding

This ensures you always have a clean, fresh database state for integration tests.

## Test Coverage

Coverage reports are generated in the `/coverage` directory and automatically uploaded to Coveralls.

## Test Configuration

- **Unit Tests**: `jest.config.js` - Fast unit tests with mocked dependencies
- **Integration Tests**: `jest.integration.config.js` - Tests that require real services
- **All Tests**: `jest.config.all.js` - Runs both test suites

## Writing Tests

- Unit tests are located in `test/unit/`
- Integration tests are located in `test/integration/`
- Test mocks and helpers are in `test/mocks/` and `test/helpers/`

[Back to Home](Home)
