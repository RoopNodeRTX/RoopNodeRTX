# Troubleshooting

**The installer stopped partway.**
Run the installer again — finished steps are skipped and it continues where it stopped. Keep the PC plugged in and
online, and use a simple folder path like `C:\RoopNodeRTX`.

**RoopNodeRTX doesn't appear as a camera in Zoom/Meet/Teams.**
Turn on **OBS Virtual Camera** in RoopNodeRTX Settings, then in the other app pick **"OBS Virtual Camera"** as the
camera. Restart the other app if it was open before you turned the virtual camera on.

**My camera isn't detected.**
Allow camera access when Windows asks, close other apps that might be using the camera, and pick the right camera
in Settings.

**Scope AI is slow or won't start.**
Scope AI needs a 16 GB+ NVIDIA GPU. On a smaller or non-NVIDIA PC, use the **Cloud GPU** option
(see [cloud-gpu.md](cloud-gpu.md)) — Scope AI then runs on a rented GPU.

**"Try free for 1 day" / activation says it can't reach the server.**
Check your internet connection and try again. The trial and licence checks need to reach the licence server.

**I have an AMD or Intel PC.**
Install the **CPU edition** (choose CPU in the installer). The live engines run on your processor; use the Cloud
GPU option for smooth Scope AI.

Still stuck? Message [@Nodertx007 on Telegram](https://t.me/Nodertx007).
