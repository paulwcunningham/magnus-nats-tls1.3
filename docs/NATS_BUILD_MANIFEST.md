# NATS Server Build Manifest

**Build Date:** January 18, 2026  
**Platform:** Tokyo Production (ap-northeast-1)  
**Status:** Production Ready

## Version Information

- **NATS Version:** v2.10.21
- **Binary Architecture:** 64-bit x86-64 (ELF executable)
- **Binary Location:** `/usr/local/bin/nats-server`
- **Binary Size:** 14.8 MB (statically linked)
- **Build Type:** Production (not stripped)

## Security Features

### TLS Configuration
- **Protocol Version:** TLS 1.3 (Minimum)
- **Server Certificate:** `/etc/nats/certs/server-cert.pem`
- **Private Key:** `/etc/nats/certs/server-key.pem`
- **OpenSSL Version:** 3.2.2 (4 Jun 2024)

### Authentication
- **Method:** Username/Password
- **Configured Users:** 5
  - `feedserver_user` - Market data ingestion
  - `signalengine_user` - Trading strategy evaluation
  - `tradeserver_user` - Order execution
  - `mloptimizer_user` - ML optimization
  - `magnusweb_user` - REST API access

## Deployment Information

### Configuration
- **Server Name:** tokyo-nats-core
- **Listen Port:** 4223 (with TLS)
- **HTTP Port:** 8222 (Monitoring API)
- **Configuration File:** `/etc/nats/nats-server.conf` (886 bytes)

### System Service
- **Service File:** `/etc/systemd/system/nats-server.service`
- **Init System:** systemd
- **Service Name:** nats-server

### JetStream (Optional)
- **Status:** Optional configuration included
- **Default Store:** `/var/lib/nats/jetstream`
- **Memory Limit:** 1GB
- **File Limit:** 10GB

## Build Flags & Options

### Binary Compilation
- **Build ID:** 7OlENvQw2J-v-tM18PIw/NX42iqiR-obfqW5YgNN9/UYddYkZxmVKXhgGN3GTf/rQKfNDnyDNItEeeGV4Mk
- **Linking:** Statically linked (no external libc dependencies)
- **Stripping:** Not stripped (debug symbols retained)

### TLS Build Configuration
- TLS 1.3 support compiled into binary
- OpenSSL 3.2.2 compatible
- ALPN support included
- Certificate validation enabled

## Archive Contents

```
nats-backup/
├── etc/
│   ├── nats/
│   │   ├── nats-server.conf (production config - SANITIZED)
│   │   └── certs/
│   │       ├── server-cert.pem
│   │       └── server-key.pem
│   └── systemd/
│       └── system/
│           └── nats-server.service
├── usr/
│   └── local/
│       └── bin/
│           └── nats-server (v2.10.21 binary)
├── CREDENTIALS.md (placeholder for credentials)
└── BUILD.md (Build instructions)
```

## Deployment Prerequisites

1. **Operating System:** Linux (x86-64)
2. **Dependencies:** None (statically linked)
3. **OpenSSL:** 3.2.2+ (system library)
4. **systemd:** Required for service management
5. **Ports:** 4223 (TLS), 8222 (HTTP monitoring)
6. **Firewall:** Must allow inbound 4223 from clients
7. **Storage:** 50GB minimum recommended for JetStream store

## Installation Instructions

### 1. Extract Archive
```bash
tar xzf nats-backup.tar.gz
```

### 2. Generate TLS Certificates
```bash
# Create cert directory
mkdir -p /etc/nats/certs

# Generate self-signed certificate (production should use CA-signed)
openssl req -x509 -newkey rsa:4096 -nodes \
  -keyout /etc/nats/certs/server-key.pem \
  -out /etc/nats/certs/server-cert.pem \
  -days 365 -subj "/CN=nats-server"

chmod 600 /etc/nats/certs/server-key.pem
chmod 644 /etc/nats/certs/server-cert.pem
```

### 3. Install Binary
```bash
sudo cp nats-backup/usr/local/bin/nats-server /usr/local/bin/nats-server
sudo chmod +x /usr/local/bin/nats-server
```

### 4. Install Configuration
```bash
sudo mkdir -p /etc/nats
sudo cp nats-backup/etc/nats/nats-server.conf /etc/nats/nats-server.conf
sudo chown root:root /etc/nats/nats-server.conf
sudo chmod 644 /etc/nats/nats-server.conf
```

### 5. Install Systemd Service
```bash
sudo cp nats-backup/etc/systemd/system/nats-server.service /etc/systemd/system/
sudo systemctl daemon-reload
sudo systemctl enable nats-server
sudo systemctl start nats-server
```

### 6. Verify Installation
```bash
# Check service status
sudo systemctl status nats-server

# Check NATS version
nats-server -v

# Verify TLS on port 4223
openssl s_client -connect localhost:4223 -showcerts

# Check HTTP API
curl http://localhost:8222/varz
```

## Troubleshooting

### TLS Certificate Errors
```bash
# Verify certificate validity
openssl x509 -in /etc/nats/certs/server-cert.pem -text -noout

# Verify certificate matches key
openssl x509 -noout -modulus -in /etc/nats/certs/server-cert.pem | openssl md5
openssl rsa -noout -modulus -in /etc/nats/certs/server-key.pem | openssl md5
```

### Connection Issues
```bash
# Test TLS connection
nats sub "test.subject" --tls --cert /etc/nats/certs/server-cert.pem

# Check firewall
sudo iptables -L -n | grep 4223
```

### Performance Monitoring
```bash
# CPU and Memory usage
systemctl show -p MemoryCurrent nats-server

# Monitor connections
curl http://localhost:8222/connz

# Monitor JetStream stats
curl http://localhost:8222/jsz
```

## Security Considerations

1. **Certificate Rotation:** Rotate TLS certificates every 12 months
2. **Password Rotation:** Rotate NATS user passwords every 90 days
3. **Firewall:** Restrict access to port 4223 to authorized clients only
4. **Backup:** Back up TLS certificates and configuration regularly
5. **Logging:** Enable debug logging only when troubleshooting

## Rollback Procedure

If issues occur after deployment:

```bash
# Stop service
sudo systemctl stop nats-server

# Restore previous binary
sudo cp /usr/local/bin/nats-server.backup /usr/local/bin/nats-server

# Restore previous config
sudo cp /etc/nats/nats-server.conf.backup /etc/nats/nats-server.conf

# Restart
sudo systemctl start nats-server
```

## Support & References

- **NATS Documentation:** https://docs.nats.io
- **TLS Configuration:** https://docs.nats.io/running-a-nats-service/configuration/securing_nats
- **Server Configuration:** https://docs.nats.io/running-a-nats-service/configuration
- **Clustering:** https://docs.nats.io/running-a-nats-service/high-availability/clustering

## Maintainer Notes

- Built for Magnus Platform trading infrastructure
- TLS 1.3 enforced for security
- Statically linked for portability across Linux distributions
- Monitor memory usage if JetStream is enabled
- CPU typically <2% idle, <10% under load

---

**Archive Created:** 2026-01-18  
**Checksum:** See S3 metadata for integrity verification  
**License:** NATS Server (Mozilla Public License 2.0)
