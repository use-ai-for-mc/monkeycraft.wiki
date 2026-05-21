There are three ways to connect to MonkeyCraft from outside your local network. **Tailscale is recommended** — _Recommended by [ImagineFun](https://www.imaginefun.net/)._

## Tailscale (recommended)

[Tailscale](https://tailscale.com/) is a WireGuard-based mesh VPN. Once you install it on your PC and your phone, the two devices get stable private addresses (in the `100.64.0.0/10` range) and can reach each other over an end-to-end-encrypted tunnel — no port-forwarding, no public exposure of MonkeyCraft.

1. Install Tailscale on your PC and sign in: <https://tailscale.com/download>.
2. Install the Tailscale app on your phone and sign in to the same account.
3. On the PC, run `tailscale ip -4` (or open the Tailscale menubar / system tray) to find your PC's address — it looks like `100.x.y.z`. MonkeyCraft also labels any address in this range as `(tailscale like)` when you run `/monkey` in-game.
4. In Minecraft, open `/monkey config` and set **Allow Connections From** to **Anywhere**. Tailscale addresses sit outside the RFC1918 "Local Network" range, so the stricter setting blocks them.
5. Start the WebSocket server with `/monkey start`, or enable **Start Server at Launch** in the config so it's running at the title screen.
6. In the MonkeyCraft app, enter the `100.x.y.z` address with port `9600`, and scan the in-game QR code for the password.

**Tip:** turn on [MagicDNS](https://tailscale.com/kb/1081/magicdns) in the Tailscale admin console and you can use a name like `my-pc.tail1234.ts.net` instead of the raw IP.

## Cloudflare Tunnel

Cloudflare Tunnel also works, but it requires a domain name (Cloudflare sells cheap ones — do check the renewal price). You only need a free Cloudflare plan.

Follow [Create a tunnel (dashboard)](https://developers.cloudflare.com/cloudflare-one/networks/connectors/cloudflare-tunnel/get-started/create-remote-tunnel/) to set up the tunnel, and publish your application at `localhost:9600` as a "Published Application".

<img width="1524" height="659" alt="image" src="https://github.com/user-attachments/assets/36eea4a5-df4e-4a26-b5cf-33f820f9b218" />

**Do not use trycloudflare** — it is very slow.

## Ngrok

The simplest one-off option. Create a free account at <https://ngrok.com/> and run:

```
ngrok http 9600
```

Ngrok prints a public URL that forwards to MonkeyCraft. Easy, but each restart gives you a new URL unless you have a paid plan.
