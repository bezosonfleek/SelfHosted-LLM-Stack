# SelfHosted-LLM-Stack
> A fully on-premises LLM deployment stack running inside a Proxmox-hosted Ubuntu Server VM — no cloud dependencies, no data leaving the local subnet.

---

## Architecture Overview

```
[ Local Subnet Devices ]
         │
         ▼ (Port 11434)
┌─────────────────────────────────────────────────┐
│       Proxmox VE — Type-1 Hypervisor Host       │
│                                                 │
│  └─► Headless Ubuntu Server VM (ID: 676767)     │
│       ├─► Compute: Intel UHD 630 iGPU + CPU     │
│       ├─► Orchestration Runtime: Ollama Daemon  │
│       └─► Foundation Model: qwen2.5-coder:0.5b  │
└─────────────────────────────────────────────────┘
```

---

## Step 1: Install Ollama

```bash
curl -fsSL https://ollama.com/install.sh | sh
```

---

## Step 2: Network Socket Decoupling & API Exposure

By default, the engine limits communication exclusively to localhost (`127.0.0.1:11434`). To allow peer devices on the local subnet to connect their code editors, a systemd override was created to bind the socket to all network interfaces:

**1. Open the service modifier drop-in:**
```bash
sudo systemctl edit ollama.service
```

**2. Inject these exact configuration lines at the top of the file:**
```ini
[Service]
Environment="OLLAMA_HOST=0.0.0.0"
```

**3. Push the configurations live and restart the background daemon:**
```bash
sudo systemctl daemon-reload
sudo systemctl restart ollama
```

---

## 🔍 Verification & Handshake Benchmarks

Verify that the socket is successfully unbound and listening across the entire local network:
```bash
ss -tulnp | grep 11434
```

Verify the external interface API responds cleanly to network requests:
```bash
curl <server-ip>:11434
```

---

## Step 3: Deploy Private Web Browser Chatbot (Open WebUI)

To transition from raw terminal communication to a visual, multi-user dashboard resembling ChatGPT/Claude, deploy the Open WebUI container ecosystem.

**1. Initialize Container Runtime**

Ensure the Docker runtime engine is active and enabled within the virtual machine instance:
```bash
sudo apt update && sudo apt install -y docker.io
sudo systemctl enable --now docker
```

**2. Launch Open WebUI Stack**

Execute the following container blueprint to stand up the web interface, mapping it to local network port 3000 and establishing a bridge loopback to the underlying Ollama instance:
```bash
sudo docker run -d -p 3000:8080 \
  --add-host=host.docker.internal:host-gateway \
  -e OLLAMA_BASE_URL=http://host.docker.internal:11434 \
  -e HF_HUB_OFFLINE=1
  -v open-webui:/app/backend/data \
  --name open-webui \
  --restart always \
  ghcr.io/open-webui/open-webui:main
```

**3. Interface Verification**

Once the container layer completes its asset downloads and establishes internal database structures, access the visual workspace via a standard desktop web browser:

`http://<server-ip>:3000`

- **Account Provisioning:** Create a primary administrative account via the sign-up splash screen. All authentication configurations and session logs are saved locally on the on-prem disk volumes.
- **Model Selection:** Use the drop-down menu at the top-left to attach the active chat space to the pre-pulled `qwen2.5-coder:0.5b` foundation model.

---

## 🚀 Active Coding Environment

To initialize the 100% private coding workspace directly from the terminal console, run:
```bash
ollama run qwen2.5-coder:0.5b
```
