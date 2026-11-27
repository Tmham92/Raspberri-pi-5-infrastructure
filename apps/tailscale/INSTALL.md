# Install and configure Tailscale

## 1. Prepare the Pi

Confirm that you have SSH access through the local network and that the Pi administrator can enroll a device in their own tailnet.

## 2. Install the host service

On the Pi, use the Raspberry Pi OS instructions in the [official Linux installation guide](https://tailscale.com/download/linux). After installation, check the service and version.

```bash
systemctl is-active tailscaled
tailscale version
```

## 3. Enroll the Pi

```bash
sudo tailscale up
```

Open the sign-in link in your browser and complete enrollment with the administrator's account. Check that the Pi appears in the correct tailnet and that access rules permit the administrator's intended connections. Use a unique device name if the tailnet contains several Pis.

## 4. Verify access

```bash
tailscale status
tailscale ip -4
```

From another device in the same tailnet, connect with `ssh admin@TAILSCALE_IP`, using the Pi's actual account and Tailscale IP. Keep your original local session open until the remote connection works. This test uses the Pi's existing OpenSSH service.
