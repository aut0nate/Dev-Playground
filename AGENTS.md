# Dev Playground

This Express dashboard teaches Git, containers and delivery workflows.
Keep the exercises small and preserve the learning sequence in [README.md](README.md).
The routes and mock service data live in `src/server.js`. Keep Helmet
enabled and use fictional services and incidents.

## Local Checks

Use Node.js 22 or newer. Run `npm ci` from the repository root, then
`npm run check` for ESLint and the Node tests in `tests/`.
Use `npm run dev` on a trusted development network. Open
[the dashboard](http://localhost:3000/) and check `/api/health`,
`/api/version` and `/api/status`. The server does not restrict listening
to loopback. Set `PORT` if the default port is busy.

## Deployment

Pushes run checks only. Obtain separate approval to publish and deploy.
Run **Release Dev Playground** on the tested tip of `main` and confirm.
Keep VPS credentials in GitHub secrets. Verify health and the deployed
commit via `/api/version`. Preserve the server Compose file and settings.

## Source Control

Use an isolated branch and worktree. Preserve unrelated edits and history.
Keep secrets, private notes, live data and generated logs out of Git.
Review the full diff and run `git diff --cached --check` after staging.
Obtain explicit approval before merging into `main` and separate approval
before pushing, publishing or deploying.
