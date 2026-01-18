# NATS Credentials Management

⚠️ **IMPORTANT**: This file is a template. Actual credentials are NOT stored in this repository for security reasons.

## Environment Variables

Set these credentials via environment variables or AWS Secrets Manager:

```bash
export FEEDSERVER_NATS_PASSWORD="your-secure-password-here"
export SIGNALENGINE_NATS_PASSWORD="your-secure-password-here"
export TRADESERVER_NATS_PASSWORD="your-secure-password-here"
export MLOPTIMIZER_NATS_PASSWORD="your-secure-password-here"
export MAGNUSWEB_NATS_PASSWORD="your-secure-password-here"
```

## AWS Secrets Manager

Store credentials in AWS Secrets Manager:

```bash
aws secretsmanager create-secret \
  --name magnus/nats/feedserver-password \
  --secret-string "your-secure-password" \
  --region ap-northeast-1
```

## Deployment

Update `/etc/nats/nats-server.conf` with actual credentials before starting the service.

### Using Terraform

```hcl
data "aws_secretsmanager_secret_version" "nats_passwords" {
  secret_id = "magnus/nats/credentials"
}

locals {
  nats_creds = jsondecode(data.aws_secretsmanager_secret_version.nats_passwords.secret_string)
}
```

### Using Docker

```bash
docker run --env-file .env nats-server
```

Where `.env` contains the above credentials (never commit to git).

## Password Requirements

- Minimum 24 characters
- Mix of uppercase, lowercase, numbers, special characters
- Rotate every 90 days
- Use unique passwords for each service

## Accessing Credentials

**Team Members Only:**
1. Request access to AWS Secrets Manager
2. Use `aws secretsmanager get-secret-value` command
3. Never commit credentials to Git
4. Never share via email or Slack

---

For security inquiries, contact the Platform Security team.
