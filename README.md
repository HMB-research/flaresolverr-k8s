# FlareSolverr Kubernetes Deployment

FlareSolverr is a proxy server that helps bypass Cloudflare protection for web scraping.

## Overview

This repository contains Kubernetes manifests for deploying FlareSolverr to support the MAR Scraper's MarketBeat ticker fetching.

## Quick Start

### Deploy to Cluster

```bash
kubectl apply -f k8s/
```

### Verify Deployment

```bash
kubectl get pods -n mar-scraper-rust -l app=flaresolverr
kubectl logs -n mar-scraper-rust -l app=flaresolverr
```

### Test the Service

```bash
# Port forward for local testing
kubectl port-forward svc/flaresolverr 8191:8191 -n mar-scraper-rust

# Test with curl
curl -X POST http://localhost:8191/v1 \
  -H "Content-Type: application/json" \
  -d '{"cmd": "request.get", "url": "https://www.google.com", "maxTimeout": 60000}'
```

## Configuration

### Environment Variables

| Variable | Default | Description |
|----------|---------|-------------|
| `LOG_LEVEL` | `info` | Logging level (debug, info, warn, error) |
| `LOG_HTML` | `false` | Log HTML responses |
| `CAPTCHA_SOLVER` | `none` | CAPTCHA solver to use |
| `TZ` | `America/New_York` | Timezone |

### Resource Limits

- CPU: 100m request, 1000m limit
- Memory: 256Mi request, 1Gi limit

FlareSolverr can be memory-intensive when solving challenges. Adjust limits based on usage.

## Integration with MAR Scraper

The MAR Scraper automatically uses FlareSolverr when the `FLARESOLVERR_URL` environment variable is set:

```yaml
env:
  - name: FLARESOLVERR_URL
    value: "http://flaresolverr.mar-scraper-rust.svc.cluster.local:8191/v1"
```

## Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                    mar-scraper-rust namespace                │
│                                                              │
│  ┌──────────────┐         ┌──────────────────┐              │
│  │ mar-scheduler│ ──────► │   flaresolverr   │              │
│  │              │  HTTP   │   (8191)         │              │
│  └──────────────┘         └────────┬─────────┘              │
│                                    │                         │
└────────────────────────────────────│─────────────────────────┘
                                     │
                                     ▼
                          ┌──────────────────┐
                          │  Cloudflare      │
                          │  Protected Sites │
                          │  (MarketBeat)    │
                          └──────────────────┘
```

## Troubleshooting

### Pod Not Starting

Check logs:
```bash
kubectl logs -n mar-scraper-rust -l app=flaresolverr
```

### Out of Memory

FlareSolverr spawns headless Chrome instances. Increase memory limits if OOM occurs:
```yaml
resources:
  limits:
    memory: "2Gi"
```

### Challenge Not Solved

Some Cloudflare challenges require CAPTCHAs which FlareSolverr cannot solve automatically.
Check logs for challenge type.

## Links

- [FlareSolverr GitHub](https://github.com/FlareSolverr/FlareSolverr)
- [FlareSolverr Docker Hub](https://hub.docker.com/r/flaresolverr/flaresolverr)
