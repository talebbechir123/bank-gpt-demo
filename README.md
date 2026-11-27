# Private LLM demonstrator for a bank

Self-hosted open-weights LLM (gpt-oss-120b) served with vLLM on a single NVIDIA RTX PRO 6000 GPU (GCP G4 Spot VM), behind a branded Open WebUI and Caddy (automatic HTTPS).

## Stack
- vLLM: OpenAI-compatible API, internal only
- Open WebUI: custom branding, role-based access
- Caddy: TLS via Let's Encrypt, sslip.io domain
- Docker Compose on a GCP Compute Engine G4 VM

## Deploy
1. Create a G4 VM with the NVIDIA driver image
2. cp .env.example .env and fill in the values
3. bash setup.sh && sudo docker compose up -d --build

## Cost controls
Spot VM, nightly auto-shutdown (cron), demo-up.sh / demo-down.sh
