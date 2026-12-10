# Cloud GPU (RunPod) setup

Scope AI needs a powerful GPU. If your PC doesn't have one (or you're on the CPU edition), you can rent a GPU by
the hour on **RunPod** and RoopNodeRTX will run Scope AI on it from any Windows PC. Everything goes over normal
HTTPS — no open ports or port-forwarding needed.

You have two choices:

- **Do it yourself** — rent a RunPod GPU (an RTX 4090 is roughly **$0.89/hour** at the time of writing) and follow
  the steps below.
- **We set it up for you** — a one-time **$10** setup fee; you still rent the RunPod server (you keep full control
  of it and its billing). Contact [@Nodertx007 on Telegram](https://t.me/Nodertx007).

## Do-it-yourself steps

1. **Make a RunPod account** at runpod.io and add a little credit.
2. **Deploy a GPU pod** with a 16 GB+ GPU (24 GB for Hand & body movement). Use the template/instructions provided
   with your RoopNodeRTX purchase.
3. **Open the pod** and note its public HTTPS address and the password you set.
4. In RoopNodeRTX, go to **Settings -> Scope AI -> Cloud GPU**, enter the address and password, and click
   **Test connection**.
5. When the test passes, Scope AI (and its finishing and lip-sync) runs on the cloud GPU.

**Tip:** stop or terminate the pod when you're done so you're not billed for idle time.
