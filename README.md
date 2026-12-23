<a name="top"></a>

# Dev Playground

[![CI](https://github.com/aut0nate/dev-playground/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/aut0nate/dev-playground/actions/workflows/ci.yml)
![Node.js 22 or newer](https://img.shields.io/badge/Node.js-22%2B-397543?logo=nodedotjs&logoColor=white)
![Docker Compose](https://img.shields.io/badge/Docker-Compose-1769AA?logo=docker&logoColor=white)
[![MIT licence](https://img.shields.io/badge/License-MIT-625598)](LICENSE)

Practise a pull request from first edit to passing build. This Express dashboard uses fictional services, incidents and deployments, so you can break a status check without taking a real service offline.

## Contents

[Run Locally](#run-locally) · [Try Docker](#try-docker) · [Practise a Pull Request](#practise-a-pull-request) · [Release and Recovery](#release-and-recovery)

## Run Locally

Use Node.js 22 or newer on a trusted network. The server can listen beyond your own computer. Use fictional data only.

```bash
npm ci
npm run check
npm run dev
```

Once lint and tests pass, open the [dashboard](http://localhost:3000/). On a feature branch, try changing a mock service in [src/server.js](src/server.js), then refresh the page.

| Endpoint | What to Look For |
| --- | --- |
| [Health](http://localhost:3000/api/health) | Whether the app is responding |
| [Status](http://localhost:3000/api/status) | Service and incident data |
| [Version](http://localhost:3000/api/version) | The running build’s identity |

Press **Ctrl+C** to stop. If port 3000 is busy, use `PORT=3001 npm run dev` and adjust the links above.

[↑ Back to Top](#top)

## Try Docker

Stop the local server first to free port 3000. From the repository root, run the following with Docker Compose installed.

```bash
docker compose up --build
```

In another terminal, check that both endpoints return JSON.

```bash
curl http://localhost:3000/api/health
curl http://localhost:3000/api/status
```

Stop the exercise from the same repository folder.

```bash
docker compose down
```

[↑ Back to Top](#top)

## Practise a Pull Request

1. Start with the local checks above, then repeat the exercise in Docker.
2. For a new practice repository, create it on GitHub, agree the initial baseline and protect `main`. This repository is already set up.
3. Create a feature branch from the current `main` before editing. Make one small change and run `npm run check`.
4. With approval, push the feature branch and open a pull request. Watch GitHub Actions lint, test and build the image.
5. Review the diff and checks. Merge only with approval. The resulting checks on `main` leave publication and deployment for a separate decision.

[↑ Back to Top](#top)

## Release and Recovery

> [!WARNING]
> This is a live operation. Stop after CI unless both image publication and VPS deployment have been approved.

1. Record the previous image tag and retain the image for rollback. Check that CI passed on the exact approved tip of `main`.
2. In Actions, select **Release Dev Playground**, choose `main` and tick the confirmation. The workflow publishes the commit and `latest` tags to GHCR, then rechecks the commit and CI before SSH.
3. Keep credentials in GitHub secrets. Preserve the VPS Compose configuration in `/opt/stacks/dev-playground`. The release changes only `IMAGE_TAG` in its environment file.
4. Check container health and compare `/api/version` with the approved commit. A failed release may have published an image without updating the VPS.
5. If recovery is authorised, restore the previous tag, recreate only this stack and verify health and version again. Practise any source reversal through a separate Git revert PR.

[↑ Back to Top](#top)
