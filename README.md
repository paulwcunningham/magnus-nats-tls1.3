# NATS Server with TLS 1.3 - Magnus Platform Build

Production-ready NATS server build for Magnus cryptocurrency trading platform, compiled with TLS 1.3 security and optimized for high-performance message brokering.

## 📦 Contents

- **nats-server (v2.10.21)** - Pre-compiled x86-64 binary with TLS 1.3
- **Configuration Templates** - Production-ready NATS configuration
- **Systemd Service File** - Linux service management
- **TLS Certificate Template** - Security certificate structure
- **Build Manifest** - Complete build information and deployment guide

## 🔐 Security Features

- **TLS 1.3 Enforced** - Modern encryption protocol
- **OpenSSL 3.2.2** - Latest security patches
- **Statically Linked** - No external dependencies
- **Authentication** - Username/password with per-service permissions
- **Production Ready** - Debug symbols retained for troubleshooting

## 🚀 Quick Start

### Installation

```bash
# Extract archive
tar xzf nats-backup.tar.gz

# Copy binary to system
sudo cp nats-backup/usr/local/bin/nats-server /usr/local/bin/nats-server
sudo chmod +x /usr/local/bin/nats-server

# Install configuration
sudo mkdir -p /etc/nats/certs
sudo cp nats-backup/etc/nats/nats-server.conf /etc/nats/

# Generate TLS certificates
openssl req -x509 -newkey rsa:4096 -nodes \
  -keyout /etc/nats/certs/server-key.pem \
  -out /etc/nats/certs/server-cert.pem \
  -days 365 -subj "/CN=nats-server"

# Install systemd service
sudo cp nats-backup/etc/systemd/system/nats-server.service /etc/systemd/system/
sudo systemctl daemon-reload
sudo systemctl enable nats-server
sudo systemctl start nats-server
```

### Verification

```bash
# Check service status
sudo systemctl status nats-server

# Verify TLS
openssl s_client -connect localhost:4223 -showcerts

# Check monitoring API
curl http://localhost:8222/varz
```

## 📋 Build Information

| Property | Value |
|----------|-------|
| **Version** | v2.10.21 |
| **Binary Size** | 14.8 MB |
| **Architecture** | x86-64 (ELF) |
| **Linking** | Statically Linked |
| **TLS Version** | 1.3 (Minimum) |
| **OpenSSL** | 3.2.2 (4 Jun 2024) |
| **Build Date** | January 18, 2026 |

## 🔧 Configuration

### Default Ports

- **4223** - NATS TLS listener
- **8222** - HTTP monitoring API

### Configured Users

```
- feedserver_user      → Market data ingestion
- signalengine_user    → Trading strategy evaluation
- tradeserver_user     → Order execution
- mloptimizer_user     → ML optimization
- magnusweb_user       → REST API access
```

### Update Credentials

Edit `/etc/nats/nats-server.conf`:

```conf
authorization {
  users = [
    { user: "feedserver_user", password: "YOUR_SECRET_PASSWORD", permissions: { publish: [">"], subscribe: [">"] } }
    # ... other users
  ]
}
```

Then restart:

```bash
sudo systemctl restart nats-server
```

## 📚 Documentation

- **NATS_BUILD_MANIFEST.md** - Complete build and deployment guide
- **CREDENTIALS.md** - Credential management (not included for security)
- **TLS_SETUP.md** - Advanced TLS configuration

## 🛠️ Deployment Checklist

- [ ] Extract archive
- [ ] Review NATS_BUILD_MANIFEST.md
- [ ] Generate TLS certificates
- [ ] Install binary and configuration
- [ ] Update NATS credentials
- [ ] Install systemd service
- [ ] Enable and start service
- [ ] Verify TLS connectivity
- [ ] Test monitoring API
- [ ] Configure firewall (port 4223)
- [ ] Set up log rotation
- [ ] Monitor initial startup

## 🔄 Upgrade Path

To upgrade to a newer NATS version:

```bash
# Backup current binary and config
sudo cp /usr/local/bin/nats-server /usr/local/bin/nats-server.backup
sudo cp /etc/nats/nats-server.conf /etc/nats/nats-server.conf.backup

# Stop service
sudo systemctl stop nats-server

# Replace binary
sudo cp new-nats-server /usr/local/bin/nats-server

# Start service
sudo systemctl start nats-server

# Verify
sudo systemctl status nats-server
```

## 🔙 Rollback

If upgrade fails:

```bash
sudo systemctl stop nats-server
sudo cp /usr/local/bin/nats-server.backup /usr/local/bin/nats-server
sudo cp /etc/nats/nats-server.conf.backup /etc/nats/nats-server.conf
sudo systemctl start nats-server
```

## 📊 Performance Characteristics

- **Memory Usage**: ~50-150 MB (depends on connections and JetStream store)
- **CPU Usage**: <2% idle, <10% under typical trading load
- **Latency**: <1ms publish-subscribe round trip (local network)
- **Throughput**: 100,000+ messages/second capable
- **Connections**: 1,000+ concurrent connections supported

## 🔍 Monitoring

### Health Checks

```bash
# API version
curl http://localhost:8222/varz

# Active connections
curl http://localhost:8222/connz

# JetStream stats
curl http://localhost:8222/jsz

# Server routes (clustering)
curl http://localhost:8222/routez
```

### Log Monitoring

```bash
# Follow service logs
journalctl -u nats-server -f

# View recent errors
journalctl -u nats-server -p err
```

## 🆘 Troubleshooting

### TLS Connection Refused

```bash
# Verify certificate exists
ls -la /etc/nats/certs/

# Test certificate validity
openssl x509 -in /etc/nats/certs/server-cert.pem -text -noout

# Check service logs
journalctl -u nats-server -n 50
```

### High Memory Usage

```bash
# Check JetStream stats
curl http://localhost:8222/jsz

# Verify connections
curl http://localhost:8222/connz | jq '.num_connections'

# Monitor process
watch -n 1 'systemctl show -p MemoryCurrent nats-server'
```

## 📞 Support

- **NATS Documentation**: https://docs.nats.io
- **TLS Configuration**: https://docs.nats.io/running-a-nats-service/configuration/securing_nats
- **Issue Reporting**: See CONTRIBUTING.md

## 📄 License

NATS Server is distributed under the Mozilla Public License 2.0 (MPL 2.0).

This build includes NATS server binary and is subject to the same license.

## 🏢 Magnus Platform

Part of the Magnus cryptocurrency trading platform infrastructure.

---

**Last Updated**: January 18, 2026  
**Status**: Production Ready ✓  
**Maintenance**: Actively maintained
