# Tailscale on Raspberry Pi 5
What this adds

- Secure remote access to the Raspberry Pi
- Pi-hole DNS and ad-blocking on my Tailscale-connected devices when away from home
- No router port forwarding or public exposure of the Pi required

## Prerequisites

- Raspberry Pi 5 running Raspberry Pi OS
- A working Pi-hole installation
- A free Tailscale account
- Tailscale installed on the phone and/or computer that will connect remotely

## Install Tailscale on the Pi

On the Raspberry Pi, install Tailscale:

```bash
curl -fsSL https://tailscale.com/install.sh | sh
```

Connect the Pi to the Tailscale network. The first time, the command prints a private login link; open it in a browser and sign in with the same account used on the other devices.

```bash
sudo tailscale up --accept-dns=false
```

`--accept-dns=false` is important here because this Pi is the DNS server. It prevents the Pi from trying to use its own Tailscale DNS configuration.

Verify the connection:

```bash
tailscale status
tailscale ip
```

The Pi receives a private Tailscale IP address in the `100.x.x.x` range. Do not post your login link or personal IP addresses publicly.

## Let Pi-hole accept Tailscale DNS requests

1. Open the Pi-hole admin dashboard.
2. Go to **Settings -> DNS**.
3. Change the view from **Basic** to **Expert**.
4. Under **Interface settings**, select **Permit all origins**.
5. Save.

Use a strong Pi-hole admin password. This setting allows Pi-hole to listen on Tailscale's network interface as well as the home network.

## Configure Tailscale DNS

1. Open the [Tailscale DNS settings](https://login.tailscale.com/admin/dns).
2. In **Nameservers**, choose **Add nameserver -> Custom**.
3. Enter the Pi's Tailscale IP from `tailscale ip`.
4. Leave **Restrict to domain** and **Use with exit node** turned off.
5. Save, then enable **Override DNS servers**.

This makes Tailscale-connected devices use Pi-hole for DNS. It does not change the home router's DNS configuration.

## Test from a phone

1. Install Tailscale and sign in with the same account.
2. Turn off Wi-Fi so the phone uses cellular data.
3. Turn Tailscale on.
4. Browse a website and open Pi-hole's **Query Log**.

If new DNS queries appear in the log, Pi-hole is working remotely over Tailscale.

## Notes

- Tailscale is not a replacement for a commercial VPN such as NordVPN. It securely connects my own devices and, by default, does not hide my public IP for normal web browsing.
- An exit node is optional and was not needed for this project. It would route all internet traffic through a selected device, such as the home Pi.
- Tailscale's Personal plan is free for this use.

## Useful commands

```bash
# Show connected devices
tailscale status

# Show the Pi's Tailscale IP address
tailscale ip

# Check the Tailscale service
sudo systemctl status tailscaled --no-pager

# Update Raspberry Pi OS packages
sudo apt update && sudo apt upgrade -y
```

## References

- [Tailscale: Block ads anywhere with a Raspberry Pi](https://tailscale.com/docs/solutions/block-ads-all-devices-anywhere-using-raspberry-pi)
- [Tailscale: Install on Linux](https://tailscale.com/docs/install/linux)
