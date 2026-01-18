# TLS 1.3 Setup Guide

## Overview

This NATS build includes TLS 1.3 support compiled with OpenSSL 3.2.2.

## Certificate Generation

### Self-Signed Certificates (Development)

```bash
# Generate private key and certificate
openssl req -x509 -newkey rsa:4096 -nodes \
  -keyout server-key.pem \
  -out server-cert.pem \
  -days 365 \
  -subj "/C=JP/ST=Tokyo/L=Tokyo/O=Magnus/CN=nats-server"

# Verify certificate
openssl x509 -in server-cert.pem -text -noout

# Verify certificate matches key
openssl x509 -noout -modulus -in server-cert.pem | openssl md5
openssl rsa -noout -modulus -in server-key.pem | openssl md5
```

### CA-Signed Certificates (Production)

```bash
# 1. Generate private key
openssl genrsa -out server-key.pem 4096

# 2. Create certificate signing request (CSR)
openssl req -new -key server-key.pem -out server.csr \
  -subj "/C=JP/ST=Tokyo/L=Tokyo/O=Magnus/CN=nats.internal"

# 3. Submit to your CA to get server-cert.pem

# 4. Install certificates
sudo cp server-cert.pem /etc/nats/certs/
sudo cp server-key.pem /etc/nats/certs/
sudo chmod 600 /etc/nats/certs/server-key.pem
sudo chmod 644 /etc/nats/certs/server-cert.pem
```

## Configuration

Update `/etc/nats/nats-server.conf`:

```conf
# TLS Configuration
tls {
  cert_file: "/etc/nats/certs/server-cert.pem"
  key_file: "/etc/nats/certs/server-key.pem"
  
  # Optional: Require client certificates
  # ca_file: "/etc/nats/certs/ca-cert.pem"
  
  # Optional: Handshake timeout
  # handshake_timeout: 5
  
  # Optional: Specific cipher suites (TLS 1.3)
  # cipher_suites: [
  #   "TLS_AES_256_GCM_SHA384",
  #   "TLS_CHACHA20_POLY1305_SHA256",
  #   "TLS_AES_128_GCM_SHA256"
  # ]
}
```

## Testing TLS Connection

```bash
# Test connection
openssl s_client -connect localhost:4223 -showcerts

# Verify TLS 1.3
openssl s_client -connect localhost:4223 -tls1_3 -showcerts

# Using NATS CLI
nats sub "test.subject" --tls --cert /etc/nats/certs/server-cert.pem
```

## Client Configuration

### Python

```python
import nats
import ssl

# Create SSL context for TLS 1.3
ssl_context = ssl.create_default_context(ssl.Purpose.SERVER_AUTH)
ssl_context.minimum_version = ssl.TLSVersion.TLSv1_3

async def main():
    nc = await nats.connect("tls://localhost:4223", 
                            user="feedserver_user",
                            password="your-password",
                            tls_options=ssl_context)
    # ... use connection
```

### Go

```go
package main

import (
	"crypto/tls"
	"github.com/nats-io/nats.go"
)

func main() {
	tlsConfig := &tls.Config{
		MinVersion: tls.VersionTLS13,
		ServerName: "nats-server",
	}
	
	nc, _ := nats.Connect("tls://localhost:4223",
		nats.UserInfo("feedserver_user", "password"),
		nats.Secure(tlsConfig))
	defer nc.Close()
}
```

## Certificate Rotation

### Zero-Downtime Rotation

```bash
# 1. Generate new certificate
openssl req -x509 -newkey rsa:4096 -nodes \
  -keyout /tmp/new-key.pem \
  -out /tmp/new-cert.pem \
  -days 365

# 2. Verify new certificate
openssl x509 -in /tmp/new-cert.pem -text -noout

# 3. Backup current certificates
sudo cp /etc/nats/certs/server-cert.pem /etc/nats/certs/server-cert.pem.bak
sudo cp /etc/nats/certs/server-key.pem /etc/nats/certs/server-key.pem.bak

# 4. Install new certificates
sudo cp /tmp/new-cert.pem /etc/nats/certs/server-cert.pem
sudo cp /tmp/new-key.pem /etc/nats/certs/server-key.pem
sudo chmod 600 /etc/nats/certs/server-key.pem

# 5. Reload NATS (most recent versions support reload)
sudo systemctl restart nats-server

# 6. Verify
sleep 5
openssl s_client -connect localhost:4223 -showcerts | grep -A 2 "Issuer:"
```

## Troubleshooting

### "Certificate Verification Failed"

```bash
# Check certificate expiration
openssl x509 -in server-cert.pem -noout -dates

# Check certificate is valid for the hostname
openssl x509 -in server-cert.pem -noout -text | grep -A 1 "Subject Alternative Name"
```

### "TLS Handshake Failed"

```bash
# Verify OpenSSL 3.2.2+ is available
openssl version

# Check NATS logs
journalctl -u nats-server -n 50

# Test with verbose output
openssl s_client -connect localhost:4223 -showcerts -tlsextdebug
```

## Security Best Practices

1. **Certificate Validity**: Rotate certificates every 12 months
2. **Key Protection**: Use strong file permissions (600 for private key)
3. **Algorithm Strength**: Use RSA 4096 minimum or ECDSA P-256
4. **Cipher Suites**: TLS 1.3 uses only secure ciphers by default
5. **Authentication**: Always use username/password in addition to TLS

## References

- NATS TLS Docs: https://docs.nats.io/running-a-nats-service/configuration/securing_nats
- OpenSSL Docs: https://www.openssl.org/docs/
- TLS 1.3 RFC: https://tools.ietf.org/html/rfc8446
