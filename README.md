# express-docker-app-jenkins

> A TypeScript Express API in a multi-stage Docker image, with a basic Jenkins pipeline that builds, pushes and deploys it, built as a workshop exercise.

## Overview

A TypeScript Express API in a multi-stage Docker image, with a basic Jenkins pipeline that builds, pushes and deploys it.

This is a workshop exercise. The Jenkinsfile comments are teaching notes in Thai.

## Objectives

- Practise a basic Jenkins pipeline: test, build a Docker image, push it to Docker Hub, and run it on the Jenkins agent.
- Practise a multi-stage Dockerfile for a TypeScript app.

## Key Features

- Three GET routes: `/`, `/api/hello` and `/api/health`.
- Multi-stage Dockerfile: a `builder` stage and a `production` stage.
- A six-stage Jenkins pipeline from checkout to a local deploy.
- Image tags: the Jenkins build number and `latest`.

## Architecture

The app is one Express process in `src/app.ts`. It listens on port 3000. It has no database.

```text
Jenkins agent
  -> npm ci and npm test
  -> docker build --target production -> DOCKER_REPO:<build number> and DOCKER_REPO:latest
  -> docker push to Docker Hub
  -> docker pull DOCKER_REPO:latest -> container APP_NAME on port 3000 (same agent)
```

## System Workflow

The `Jenkinsfile` runs these stages:

1. **Checkout**: `checkout scm`.
2. **Install & Test**: `npm ci` and `npm test` directly on the Jenkins agent.
3. **Build Docker Image**: builds the `production` target, tagged with the build number and `latest`.
4. **Push Docker Image**: logs in to Docker Hub and pushes both tags.
5. **Cleanup Docker**: removes the local images and prunes the build cache.
6. **Deploy Local**: pulls `latest` and runs it as a container on port 3000.

The `post` section only prints the result. There are no notifications.

## Tech Stack

- Node.js 22 (`node:22-alpine` image)
- TypeScript 5
- Express 5
- Jest 30, ts-jest and Supertest for tests
- Docker
- Jenkins

## Quick Start

Install, test, build and run the app, then build and run the Docker image:

```bash
npm ci && npm test
npm run build && npm start      # or: npm run start:ts
docker build --target production -t express-docker-app .
docker run -d -p 3000:3000 express-docker-app
```

## Configuration

The app reads no environment variables. The port is fixed at 3000 in `src/app.ts`.

For Jenkins, create the credential `dockerhub-cred` (username and password). The agent needs Node.js, npm and Docker.

`DOCKER_REPO` and `APP_NAME` in the `Jenkinsfile` are hard-coded. Replace them with your own Docker Hub repository and container name.

## Usage

Call the routes with `curl`:

```bash
curl http://localhost:3000/
# {"message":"Hello Express + TypeScript!"}

curl http://localhost:3000/api/health
# {"status":"UP"}
```

## Project Structure

| File | Purpose |
| --- | --- |
| `src/app.ts` | Express app and routes. |
| `tests/app.test.ts` | Jest and Supertest test for `GET /api/hello`. |
| `Dockerfile` | `builder` stage compiles TypeScript; `production` stage installs only production dependencies and runs `dist/app.js`. |
| `Jenkinsfile` | Jenkins pipeline described in [System Workflow](#system-workflow). |
| `package.json` | Scripts: `build`, `start`, `start:ts`, `test`. |
| `tsconfig.json`, `jest.config.js` | TypeScript and Jest settings. |
| `.dockerignore`, `.gitignore` | Files left out of the Docker build context and of Git. |

## Testing & Evaluation

```bash
npm test
```

`tests/app.test.ts` has one test for `GET /api/hello`. The test builds its own Express app. It does not import `src/app.ts`, so it does not test the real routes.

The **Install & Test** stage runs `npm test` before the image is built. `npm test` runs `jest` without `--coverage`, so it writes no coverage report.

## Deployment

The **Deploy Local** stage runs the container on the Jenkins agent itself. It stops and removes the old `APP_NAME` container, then runs `DOCKER_REPO:latest` on port 3000.

## Monitoring & Observability

- `GET /api/health` returns `{"status":"UP"}`. It does not check anything else.
- The app logs one line at start-up: `Application is running on port 3000`.
- The Dockerfile has no `HEALTHCHECK`.
- The pipeline prints the result in its `post` section. There are no notifications.

## Security

- The Docker Hub login comes from the Jenkins credential `dockerhub-cred`. The pipeline passes the password with `--password-stdin` and runs `docker logout` after the push.
- `.gitignore` and `.dockerignore` exclude `.env` files.
- The API has no authentication.
- The Dockerfile has no `USER` line, so the app runs as root inside the container.

## Troubleshooting

- **The Install & Test stage cannot find `npm`.** This stage runs on the agent, not in a container. Install Node.js and npm on the Jenkins agent.
- **The push fails at `docker login`.** Create the Jenkins credential `dockerhub-cred` (username and password).
- **The push is denied.** Set `DOCKER_REPO` in the `Jenkinsfile` to a Docker Hub repository you can push to.

## Known Limitations

- This is a workshop exercise, not a production service.
- The test builds its own Express app. It does not import `src/app.ts`, so it does not test the real routes.
- `DOCKER_REPO` and `APP_NAME` in the `Jenkinsfile` are hard-coded. Replace them with your own Docker Hub repository and container name.
- The deploy stage runs the container on the Jenkins agent itself.
- The **Cleanup Docker** stage runs `docker image prune -af` and `docker builder prune -af`. These remove all unused images and the build cache on the agent, not only this project's.

## Contributing

This is a workshop exercise. Open an issue to report a bug or suggest a change.

## Documentation

Portfolio: https://suphanut.pages.dev

This README is the only documentation in the repository.

## License & Ownership

No licence file; all rights reserved by the author. `package.json` sets `"license": "UNLICENSED"` and `"private": true` to match.

Maintained by fluke-suphanut.
