# ExpressJS TypeScript API Starter

[🇺🇸 English](README.md) | [🇧🇷 Português](README.pt-BR.md)

A minimal Express 4 API starter written in TypeScript. It exposes a health-check route and a versioned example endpoint.

## Endpoints

- `GET /` — returns `{ "status": "ok" }`
- `GET /api/v1/hello` — returns a simple hello-world JSON response

## Technologies

- Node.js
- Express 4
- TypeScript
- CORS
- dotenv
- Nodemon

## Install and run

```bash
yarn
yarn dev
```

The server listens on port 3333 by default, or the port supplied through the `PORT` environment variable.

## Build

```bash
yarn build
yarn start
```

The build uses the repository's TypeScript configuration and the production start script runs the compiled output.

## Configuration

A sample `.env.example` is included. Copy it to `.env` and configure the required values. Do not commit real secrets.

## Project status

This is a small starter/template API rather than a complete business application. It is closely related to the `expressjs` repository but does not include that repository's legacy MySQL event-tracking module.

## License

The package metadata declares MIT. See the repository's license terms before redistribution.
