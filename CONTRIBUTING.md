# Contributing

This NATS build is maintained as part of the Magnus Platform infrastructure.

## Reporting Issues

Report bugs or issues through the Magnus internal system or via email to platform-team@magnus.io.

## Building from Source

To build NATS server from source with TLS 1.3 support:

```bash
# Prerequisites
- Go 1.20+
- OpenSSL development libraries

# Clone NATS repo
git clone https://github.com/nats-io/nats-server.git
cd nats-server

# Build with TLS support
CGO_ENABLED=1 go build -o nats-server ./cmd/nats-server

# Verify TLS
./nats-server -v
```

## Deployment

For deployment procedures, see NATS_BUILD_MANIFEST.md.

## Security

For security issues, contact: security@magnus.io

Do not report security vulnerabilities publicly.

---

**Last Updated**: January 18, 2026
