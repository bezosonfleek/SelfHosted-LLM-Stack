# SelfHosted-LLM-Stack

Journey with on-prem LLMs

Prerequisites: Ubuntu server

[ Local Subnet Devices ]
│
▼ (Port 11434)
┌─────────────────────────────────────────────────
┐
│ Proxmox VE Type-1 Hypervisor Host               │
│└─► Headless Ubuntu Server VM (ID: 676767)       │
│├─► Compute Engine: Intel UHD 630 iGPU + CPU     │
│├─► Orchestration Runtime: Ollama Daemon         │
│└─► Foundation Model: Qwen2.5-Coder:7b (4.7 GB)  │
└─────────────────────────────────────────────────
┘

## Step 1: Install Ollama
```bash
curl -fsSL https://ollama.com/install.sh | sh
```

### Step 3: Network Sockets Decoupling & API Exposure
By default, the engine limits communication exclusively to localhost (`127.0.0.1:11434`). To allow peer laptops on the local subnet to connect their code editors, a systemd override was created to bind the socket to all network interfaces:

1. Open the service modifier drop-in:
   ```bash
   sudo systemctl edit ollama.service
   ```
2. Inject these exact configuration lines at the top of the file:
   ```ini
   [Service]
   Environment="OLLAMA_HOST=0.0.0.0"
   ```
3. Push the configurations live and restart the background daemon:
   ```bash
   sudo systemctl daemon-reload
   sudo systemctl restart ollama
   ```

---

## 🔍 Verification & Handshake Benchmarks

Verify that the sockets are successfully unbound and listening across the entire local network:
```bash
ubuntu@ubu-ollama:~\$ ss -tulnp | grep 11434
tcp   LISTEN   0        4096            *:11434            *:*
```

Verify the external interface API responds cleanly to network requests:
```bash
ubuntu@ubu-ollama:~\$ curl 192.168.2.250:11434
Ollama is running
```

---

## 🚀 Active Coding Environment

To initialize the 100% private coding workspace directly from the terminal console, run:
```bash
ollama run qwen2.5-coder:7b
```
