# Tailscale

Gives the administrator private access to the Pi through their own tailnet. Running Tailscale as a host service keeps it available when Docker is stopped.

[Step-by-step installation guide](INSTALL.md)

## Install and verify

Install Tailscale on the Pi using the official Linux guide. Run `sudo tailscale up` and complete enrollment with the administrator's account. Check `tailscale status` and test SSH from another device on the same tailnet. The Pi's SSH service must be enabled for this test. Set access rules for the individual Pi. [Official Linux guide](https://tailscale.com/download/linux)

## Update

Update Tailscale through the package manager and test connectivity again. Keep node identity data on the Pi and enroll each new device separately.
