# Installation Guide

This guide covers all methods of installing and deploying CertMate.

---

## Prerequisites

- Python 3.12 (six pinned packages require 3.10 or newer, and the image is built on 3.12)
- pip (Python package manager)
- Docker (optional, for containerized deployment)

---

## Method 1: Direct Installation

### 1. Clone the Repository

```bash
git clone https://github.com/fabriziosalmi/certmate.git
cd certmate
```

### 2. Create Virtual Environment

```bash
python3 -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Configure Environment

Create a `.env` file:

```bash
cp .env.example .env
# Edit .env with your settings
```

### 5. Start the Application

```bash
python app.py
```

---

## Method 2: Docker Installation

### Using Docker Compose (Recommended)

```bash
git clone https://github.com/fabriziosalmi/certmate.git
cd certmate
docker-compose up -d
```

### Using Docker Build

```bash
git clone https://github.com/fabriziosalmi/certmate.git
cd certmate
docker build -t certmate .
docker run -p 8000:8000 --env-file .env -v ./certificates:/app/certificates certmate
```

> For advanced Docker deployment including multi-platform builds, see the [Docker Guide](Docker).

---

## System Dependencies

### Ubuntu / Debian

```bash
sudo apt update
sudo apt install python3-dev python3-venv build-essential libssl-dev libffi-dev
```

### CentOS / RHEL / Rocky

```bash
sudo yum install python3-devel gcc openssl-devel libffi-devel
```

### macOS

```bash
brew install python3 openssl libffi
```

---

## DNS Provider Setup

After installation, configure your DNS provider credentials. See the [DNS Providers Guide](DNS-Providers) for detailed setup instructions for every supported provider.

Quick setup for common providers:

### Cloudflare

1. Go to [Cloudflare Dashboard](https://dash.cloudflare.com/profile/api-tokens)
2. Create a new API token with `Zone:DNS:Edit` permissions
3. Add the token in CertMate Settings

### AWS Route53

1. Create IAM user with Route53 permissions
2. Generate access keys
3. Add credentials in CertMate Settings

### Azure DNS

1. Create a Service Principal
2. Assign DNS Zone Contributor role
3. Configure subscription details in CertMate Settings

### Google Cloud DNS

1. Create a Service Account with DNS Administrator role
2. Download JSON key file
3. Upload in CertMate Settings

---

## Environment Variables

```bash
# API Authentication (auto-generated if neither is set)
# Option A: inline value
API_BEARER_TOKEN=your_secure_token_here
# Option B: path to a file containing the token (takes precedence over API_BEARER_TOKEN)
API_BEARER_TOKEN_FILE=/run/secrets/api_bearer_token

# Flask session secret key (auto-generated if neither is set)
# Option A: inline value
SECRET_KEY=your_flask_secret_key
# Option B: path to a file containing the key (takes precedence over SECRET_KEY)
SECRET_KEY_FILE=/run/secrets/secret_key

# DNS Providers (choose one or multiple)
CLOUDFLARE_TOKEN=your_cloudflare_token
AWS_ACCESS_KEY_ID=your_aws_access_key
AWS_SECRET_ACCESS_KEY=your_aws_secret_key
AZURE_SUBSCRIPTION_ID=your_azure_subscription
AZURE_TENANT_ID=your_azure_tenant
AZURE_CLIENT_ID=your_azure_client
AZURE_CLIENT_SECRET=your_azure_secret
GOOGLE_PROJECT_ID=your_gcp_project
POWERDNS_API_URL=https://your-powerdns:8081
POWERDNS_API_KEY=your_powerdns_key
```

### Resolution Order

| Variable | Precedence |
|----------|------------|
| `API_BEARER_TOKEN_FILE` | Highest — if set, `API_BEARER_TOKEN` is never read |
| `API_BEARER_TOKEN` | Used only when `API_BEARER_TOKEN_FILE` is absent |
| *(generated)* | Fallback when neither is set or the value fails validation |
| `SECRET_KEY_FILE` | Highest — if set, `SECRET_KEY` is never read |
| `SECRET_KEY` | Used only when `SECRET_KEY_FILE` is absent |
| *(generated + persisted)* | Written to `data/.secret_key` so sessions survive restarts |

> **Docker Secrets tip**: Use `API_BEARER_TOKEN_FILE=/run/secrets/api_bearer_token` and `SECRET_KEY_FILE=/run/secrets/secret_key` with Docker Swarm or Kubernetes secrets to avoid putting sensitive values in environment variables.

---

## Production Deployment

### Using Gunicorn

```bash
gunicorn --bind 0.0.0.0:8000 --workers 4 app:app
```

### Using systemd

Create `/etc/systemd/system/certmate.service`:

```ini
[Unit]
Description=CertMate SSL Certificate Manager
After=network.target

[Service]
Type=simple
User=certmate
WorkingDirectory=/opt/certmate
Environment=PATH=/opt/certmate/venv/bin
ExecStart=/opt/certmate/venv/bin/gunicorn --bind 0.0.0.0:8000 --workers 4 app:app
Restart=always

[Install]
WantedBy=multi-user.target
```

Enable and start:

```bash
sudo systemctl enable certmate
sudo systemctl start certmate
```

### Using Docker in Production

```yaml
version: '3.8'
services:
  certmate:
    build: .
    ports:
      - "8000:8000"
    environment:
      - API_BEARER_TOKEN=${API_BEARER_TOKEN}
      - CLOUDFLARE_TOKEN=${CLOUDFLARE_TOKEN}
    volumes:
      - ./certificates:/app/certificates
      - ./data:/app/data
    restart: unless-stopped
```

---

## Troubleshooting

### DNS Plugin Version Conflicts

If you encounter version conflicts, use these specific versions:

The versions CertMate is built and tested against live in
[`requirements.txt`](https://github.com/fabriziosalmi/certmate/blob/main/requirements.txt)
in the application repository. Install from there rather than from a list typed
into a wiki page:

```bash
pip install -r requirements.txt
```

> This page used to pin the versions inline. It said `certbot==4.1.1` while the
> application was pinned to `2.10.0`, and had done for months — so anyone
> following it built an environment that did not match the application. A
> version number written in two places is a version number that will disagree
> with itself; `requirements.txt` is the one that the build, the tests and the
> published image all use.

### Manual Dependency Installation

If automatic installation fails, install DNS providers individually:

```bash
# Everything CertMate needs, at the versions it is tested against
pip install -r requirements.txt

# The Cloudflare-only subset, for a smaller install
pip install -r requirements-minimal.txt

# Optional provider and storage sets are separate files in the repository root:
#   requirements-extended.txt, requirements-aws.txt, requirements-azure.txt,
#   requirements-gcp.txt, requirements-storage-all.txt
```

To install a single plugin, take its pin from `requirements.txt` rather than
from memory — the plugin versions are chosen to agree with the pinned certbot,
and mixing lines produces an environment the project does not test.

### Validation Commands

```bash
# Check certbot plugins
certbot plugins --text

# Verify service is running
curl -X GET http://localhost:8000/api/health
```

---

## Support

If you encounter issues:

1. Check the logs for specific errors
2. Verify your DNS provider credentials
3. See the [DNS Providers Guide](DNS-Providers) for provider-specific troubleshooting
4. See the [Testing Guide](Testing) for running diagnostics

---

<div align="center">

[← Back to Documentation](Home) • [DNS Providers →](DNS-Providers) • [Docker →](Docker)

</div>
