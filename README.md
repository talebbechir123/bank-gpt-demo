# Private LLM Demonstrator

A self-hosted, ChatGPT-style assistant running an **open-weights LLM on a dedicated GPU** inside the client's own cloud project. No prompt or document is sent to a third-party AI provider.

Built as a demonstrator for a client organisation of ~500 employees: one GPU VM, a branded chat interface, automatic HTTPS and strict cost controls.

---

## Architecture

```
  Users (browser)
         │  HTTPS
         ▼
 ┌─────────────────────── GCP G4 VM (Spot) ───────────────────────┐
 │                                                                 │
 │   Caddy :443  ──►  Open WebUI :8080  ──►  vLLM :8000 (internal) │
 │   (TLS, Let's     (branded chat UI,       (gpt-oss-120b on      │
 │    Encrypt)        accounts, roles)        RTX PRO 6000 96 GB)  │
 │                                                                 │
 └─────────────────────────────────────────────────────────────────┘
```

- **vLLM** serves the model through an OpenAI-compatible API, bound to `127.0.0.1` (never exposed).
- **Open WebUI** provides the chat interface, user accounts and roles, rebranded with the client's name and logo.
- **Caddy** terminates TLS with an automatic Let's Encrypt certificate on an `sslip.io` hostname.
- Everything runs with **Docker Compose** on a single GCP G4 VM.

## Stack

| Component | Version | Role |
|---|---|---|
| Model | `openai/gpt-oss-120b` | open-weights MoE model, fits on one 96 GB GPU |
| vLLM | 0.34.0 | inference server, continuous batching |
| Open WebUI | v0.11.4 | chat UI, authentication, RBAC |
| Caddy | 2 | reverse proxy, automatic HTTPS |
| GPU | NVIDIA RTX PRO 6000 Blackwell (96 GB) | `g4-standard-48` on GCP |
| OS image | `common-cu129-ubuntu-2404-nvidia-580` | Deep Learning VM with NVIDIA driver 580 |

## Repository layout

```
.
├── docker-compose.yml   # vLLM + Open WebUI + Caddy
├── Caddyfile            # HTTPS reverse proxy
├── .env.example         # configuration template (copy to .env)
├── setup.sh             # VM bootstrap: Docker, NVIDIA Container Toolkit, auto-shutdown
├── demo-up.sh           # start the VM
├── demo-down.sh         # stop the VM
└── webui/
    ├── Dockerfile       # branded Open WebUI image
    └── assets/
        ├── custom.css   # UI tweaks (logo size)
        ├── icon.png     # not versioned: square emblem
        └── logo.png     # not versioned: full logo
```

---

## Deployment

### Prerequisites

- A GCP project with billing enabled
- GPU quota: **GPUs (all regions) ≥ 1** and **NVIDIA RTX PRO 6000 GPUs** (or the Preemptible variant for Spot) ≥ 1 in the target region
- `gcloud` CLI installed and authenticated

### 1. Variables

```bash
export PROJECT=your-project-id REGION=europe-west4 VM=llm-demo
export IMAGE_FAMILY=common-cu129-ubuntu-2404-nvidia-580
gcloud config set project $PROJECT
gcloud services enable compute.googleapis.com
```

### 2. Fixed IP and firewall

```bash
gcloud compute addresses create $VM-ip --region=$REGION
export IP=$(gcloud compute addresses describe $VM-ip --region=$REGION --format="value(address)")
gcloud compute firewall-rules create allow-llm-demo-web \
  --allow=tcp:80,tcp:443 --target-tags=llm-demo --source-ranges=0.0.0.0/0
```

### 3. GPU VM (tries each zone until one has capacity)

```bash
for z in europe-west4-a europe-west4-b europe-west4-c europe-west4-ai1a; do
  gcloud compute instances create $VM --zone=$z \
    --machine-type=g4-standard-48 --maintenance-policy=TERMINATE \
    --provisioning-model=SPOT --instance-termination-action=STOP \
    --image-family=$IMAGE_FAMILY --image-project=deeplearning-platform-release \
    --boot-disk-size=200GB --boot-disk-type=hyperdisk-balanced \
    --metadata=install-nvidia-driver=True \
    --address=$IP --tags=llm-demo && export ZONE=$z && break
done
```

### 4. Configuration

```bash
cp .env.example .env
```

| Variable | Description |
|---|---|
| `DOMAIN` | public hostname: the VM's IP with dashes + `.sslip.io`, e.g. `203-0-113-10.sslip.io` |
| `MODEL` | Hugging Face model ID served by vLLM |
| `VLLM_API_KEY` | shared secret between Open WebUI and vLLM (`openssl rand -hex 24`) |
| `WEBUI_SECRET_KEY` | session signing key (`openssl rand -hex 32`) |
| `APP_NAME` | name displayed in the interface, e.g. `Client Assistant` |

Update the VM name and zone in `demo-up.sh` / `demo-down.sh`.

### 5. Branding assets (not versioned)

The client's logos are not stored in this repository. Before building, add:

- `webui/assets/icon.png`: square emblem, ≥ 512×512 px (favicon, sidebar, model avatar)
- `webui/assets/logo.png`: full logo (splash screen)

The `webui` image build fails without these two files. A wide logo gets squashed in square spots, so always provide a square `icon.png`.

### 6. Deploy

Wait about 5 minutes after VM creation for the NVIDIA driver to install, then:

```bash
gcloud compute scp --recurse --zone=$ZONE . $VM:~/llm-demo
gcloud compute ssh $VM --zone=$ZONE -- \
  'cd llm-demo && bash setup.sh && sudo docker compose up -d --build && sudo docker compose logs -f vllm'
```

The first start downloads ~65 GB of weights (10–30 min). Wait for `Application startup complete`, then open `https://<DOMAIN>`.

### 7. First-time setup in the UI

1. Create the first account: it becomes the **admin**.
2. **Admin Panel → Settings → Models → assistant-llm**: display name, icon, system prompt, **Access: Public**, reasoning effort `low`, temperature `0.4`, Vision off.
3. **Admin Panel → Users → Add user** for each tester (role: User).
4. Replace the default prompt suggestions with the client's own use cases.

---

## Operations and costs

| | |
|---|---|
| Start | `./demo-up.sh` (model reloads from disk in ~3 min) |
| Stop | `./demo-down.sh` |
| Auto-shutdown | cron on the VM at 20:00 UTC every day |
| Running cost (Spot) | ~€2 / hour (measured) |
| Stopped cost | ~€1 / day (disk + reserved IP) |
| Rebuild branding only | `sudo docker compose up -d --build webui` (vLLM keeps running) |
| Tear down everything | delete the VM (`--delete-disks=all`), the address and the firewall rule → €0 |

Spot VMs can be reclaimed by GCP at any time; use on-demand for live demos.

### Capacity (measured at startup)

- Model weights: **66 GB** of GPU memory
- KV cache: **~255,000 tokens** (`--gpu-memory-utilization 0.90`)
- About 7.8 concurrent requests at the full 32k context; typical chats (2–4k tokens) allow roughly **60–120 concurrent conversations**. To be confirmed by load testing.

---

## Troubleshooting

| Symptom | Cause / fix |
|---|---|
| `Must specify either [--image] or [--image-family]` | `$IMAGE_FAMILY` empty in this shell → re-export the variables |
| `Quota 'GPUS_ALL_REGIONS' exceeded. Limit: 0.0` | new projects start at 0 → request 1 (usually approved within minutes) |
| `ZONE_RESOURCE_POOL_EXHAUSTED` | GPU stockout in that zone → try another zone (the loop above does this) |
| `nvidia-container-toolkit : Depends ... but 1.20.1-1 is to be installed` | the image ships held packages → `sudo apt-mark unhold` the 4 toolkit packages, then install them together |
| "Incorrect password" on the first visit | no account exists yet → use "Sign up"; the first account becomes admin |
| Logo tiny or squashed | use a **square** `icon.png`; wide logos only fit the splash screen |

---

## Security notes

- `.env` holds secrets and is excluded by `.gitignore`. Never commit it.
- vLLM listens on `127.0.0.1` only; the only public entry point is Caddy on 443.
- New sign-ups land as **pending** until an admin approves them.
- Demonstrator only: use fictitious data, no real customer information.
- For production: restrict the firewall to the client's IP ranges or use a VPN, plus SSO with the client's directory.

## Licensing note

Open WebUI's licence allows removing its branding only for deployments of **50 users or fewer** in a rolling 30-day window, or with an enterprise licence. This demonstrator stays under that limit. A larger production rollout requires an Open WebUI enterprise licence, or a UI with a permissive licence such as LibreChat (MIT).

---

## Roadmap

- [ ] Load test (20 / 50 / 100 concurrent users) with latency report
- [ ] Production on GKE: autoscaling GPU node pool, high availability
- [ ] LiteLLM gateway: per-team quotas, usage logs
- [ ] RAG over internal documents (pgvector, multilingual embeddings)
- [ ] SSO with the client's directory
- [ ] Agents with read-only access to internal APIs
