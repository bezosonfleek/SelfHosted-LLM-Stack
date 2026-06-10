# SelfHosted-LLM-Stack

Journey with on-prem LLMs

Prerequisites: Ubuntu server

## Step 1: Install Ollama
```bash
curl -fsSL https://ollama.com/install.sh | sh
```

[ Local Subnet Devices ]
│
▼ (Port 11434)
┌────────────────────────────────────────────────────────
┐│ Proxmox VE Type-1 Hypervisor Host                     │
│└─► Headless Ubuntu Server VM (ID: 676767)              │
│       ├─► Compute Engine: Intel UHD 630 iGPU + CPU     │
│       ├─► Orchestration Runtime: Ollama Daemon         │
│       └─► Foundation Model: Qwen2.5-Coder:7b (4.7 GB)  │
└────────────────────────────────────────────────────────┘
