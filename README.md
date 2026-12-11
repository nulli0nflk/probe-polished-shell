# probe-polished-shell

![CI](https://img.shields.io/github/actions/workflow/status/nulli0nflk/probe-polished-shell/ci.yml?branch=main&label=CI) ![TypeScript](https://img.shields.io/badge/TypeScript-5.0+-3178C6) ![License](https://img.shields.io/github/license/nulli0nflk/probe-polished-shell?color=blue) ![Version](https://img.shields.io/badge/version-2.1.1-green)

probe-polished-shell is a fully typed TypeScript SDK with automatic retry, exponential backoff, and zero runtime dependencies. It provides a Client class with get/post/put/delete methods, configurable base URL, max retries, and typed request/response interfaces. Uses native fetch, works in Node.js and browsers, and ships with a Vitest test suite.

## Table of Contents

- [Features](#features)
- [Prerequisites](#prerequisites)
- [Installation](#installation)
- [Usage](#usage)
- [Project Structure](#project-structure)
- [Running Tests](#running-tests)
- [Contributing](#contributing)
- [Changelog](#changelog)
- [License](#license)

## Features

- Zero runtime dependencies -- uses native fetch
- Configurable base URL and API key
- Client class with get/post/put/delete method wrappers
- Vitest test suite with mocked responses
- Built with tsup for CJS + ESM dual output with .d.ts files
- Automatic retry with exponential backoff (configurable maxRetries, default 3)

## Prerequisites

- Node.js 16 or higher
- TypeScript 5.0 or higher
- npm, yarn, or pnpm

## Installation

```bash
npm install probe-polished-shell
# or
yarn add probe-polished-shell
# or
pnpm add probe-polished-shell
```

## Usage

```typescript
import { Client } from 'probe-polished-shell';
import type { ApiResponse } from 'probe-polished-shell';

const client = new Client({
  apiKey: process.env.API_KEY!,
  baseUrl: 'https://api.example.com',
  maxRetries: 3,
});

// GET request with typed response
const data = await client.get<ApiResponse<{ id: string; name: string }>>('/items/1');
console.log(data.data.name);

// POST request
const created = await client.post('/items', { name: 'New Item', value: 42 });

// Automatic retry with exponential backoff on failure
// The client retries up to maxRetries times with 2^attempt * 1000ms delay
```

## Project Structure

```
probe-polished-shell/
├── src/
│   ├── client.ts
│   └── index.ts
├── tests/client.test.ts
├── package.json  tsconfig.json  tsup.config.ts
├── README.md  LICENSE  CHANGELOG.md  CONTRIBUTING.md  CODE_OF_CONDUCT.md
├── .github/
│   ├── workflows/ci.yml
│   ├── ISSUE_TEMPLATE/
│   │   ├── bug_report.md
│   │   └── feature_request.md
│   └── PULL_REQUEST_TEMPLATE.md
└── .gitignore
```

## Running Tests

```bash
npm test
# watch mode
npm test -- --watch
```

## Contributing

Contributions are welcome! Please read [CONTRIBUTING.md](CONTRIBUTING.md) for detailed guidelines.

Quick start:

1. Fork the repository
2. Create a feature branch: `git checkout -b feature/my-feature`
3. Make your changes and run tests (see [Running Tests](#running-tests) above)
4. Commit with a clear message: `git commit -am 'Add: my feature'`
5. Push to your fork: `git push origin feature/my-feature`
6. Open a Pull Request

Please ensure all tests pass before submitting a pull request.

## Changelog

See [CHANGELOG.md](CHANGELOG.md) for a list of changes and version history.

## License

This project is licensed under the GPL-3.0 -- see the [LICENSE](LICENSE) file for details.

Copyright (c) 2026 kenji dubois.

## Acknowledgements

- Built with TypeScript, tsup, and Vitest
- CI/CD powered by [GitHub Actions](https://github.com/features/actions)
- Badges by [shields.io](https://shields.io)
- Inspired by best practices from the open-source community
