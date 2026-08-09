# Cloudflare GHCR.io Proxy

A simple ghcr.io proxy on cloudflare worker

[中文版README](README_zh.md)

## Setup

1. Deploy the `worker.js` to your Cloudflare Workers
2. Update the domain constants in `worker.js` with your domains
3. Bind custom domains to your Worker:
   - `your-domain.com` (base registry domain)

## Usage

Configure your Docker client to use your proxy domains instead of GHCR.io directly.

## Configuration
```javascript
const BASE_DOMAIN = "your-domain.com";
```

## License

This project is open-sourced under the `Apache-2.0 license`.