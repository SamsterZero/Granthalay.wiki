# Deployment and PWA

## Current static deployment

```sh
bun install --frozen-lockfile
bun run build
```

Serve `build/` over HTTPS. For the official GitHub Pages path, build with
`DEPLOY_TARGET=github-pages`. The Dockerfile builds with Bun and serves the static output through
nginx:

```sh
docker build -t granthalay:local .
docker run --rm -p 8080:80 granthalay:local
```

The manifest and service worker currently contain explicit `/Granthalay/` paths. Root-path or
renamed deployments must verify installation and offline navigation.

## Future server deployment

The planned modular-monolith bookstore will require a server adapter, relational database,
migrations, secret management, object storage, background work, backups, health checks, and
operational documentation. Static GitHub Pages will remain useful for the anonymous reader only if
the architecture preserves a separately deployable static shell.
