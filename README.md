# VLESS-REALITY 17-Client Compatibility Matrix & Deep-Link Reference
[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-breeznode-vless-reality-client-matrix-55fb159b/badge.svg)](https://www.tensorblock.co/mcp/servers/github-breeznode-vless-reality-client-matrix-55fb159b)


An engineer-maintained compatibility matrix, subscription deep-link URI scheme guide, and minimal config reference for **VLESS + XTLS-REALITY** (`xtls-rprx-vision`) across **17 clients** on iOS, Android, Windows, macOS, and Linux.

---

## 1. 17-Client Compatibility & Deep-Link URI Scheme Matrix

| # | Client | Core | OS Support | Price Model | REALITY Support | Subscription Deep-Link URI Template | Notes |
|---|---|---|---|---|---|---|---|
| 1 | **Happ** | Xray / sing-box | iOS, Android, Windows, macOS | Free | Full (`vision`, uTLS) | `happ://add/{SUB_URL}` | Cleanest one-tap UX; widely available on RU iOS App Store |
| 2 | **v2RayTun** | Xray-core | iOS, Android, Windows, macOS | Free | Full (`vision`, uTLS) | `v2raytun://import/{SUB_URL}` | Native Xray fidelity; strong RU iOS App Store availability |
| 3 | **Hiddify** | sing-box | iOS, Android, Windows, macOS, Linux | Free (OSS) | Full (`vision`, uTLS) | `hiddify://import/{SUB_URL}` | Cross-platform open-source; supports Sub-Profile headers |
| 4 | **Shadowrocket** | Custom / Xray | iOS, macOS (Apple Silicon) | Paid ($2.99) | Full (`vision`, uTLS) | `shadowrocket://add/sub://{BASE64_SUB_URL}?remark={NAME}` | Requires Base64-encoded sub URL; non-RU Apple ID required |
| 5 | **V2Box** | Xray-core | iOS, Android, macOS | Free (ads) | Full (`vision`, uTLS) | `v2box://install-sub?url={URL_ENCODED_SUB}&name={NAME}` | Easy fallback on iOS/Android; verify `flow=xtls-rprx-vision` |
| 6 | **Streisand** | Xray-core | iOS, macOS (Apple Silicon) | Free | Full (`vision`, uTLS) | `streisand://import/{SUB_URL}` | Lightweight iOS Xray client; good raw `vless://` import |
| 7 | **FoXray** | Xray-core | iOS, Android, macOS | Free | Full (`vision`, uTLS) | `foxray://yiguo.dev/sub/add/?url={BASE64_SUB_URL}` | Supports QR & Base64 subscription import |
| 8 | **v2rayNG** | Xray-core | Android | Free (OSS) | Full (`vision`, uTLS) | `v2rayng://install-sub?url={URL_ENCODED_SUB}` | De facto open-source Android standard (GitHub / Play) |
| 9 | **NekoBox** | sing-box / Xray | Android, Windows, Linux | Free (OSS) | Full (`vision`, uTLS) | `sn://subscription?url={URL_ENCODED_SUB}&name={NAME}` | Power-user routing rules; supports sing-box JSON |
| 10 | **FlClash** | Mihomo (Clash.Meta) | Android, Windows, macOS, Linux | Free (OSS) | Full (Clash YAML) | `clash://install-config?url={URL_ENCODED_SUB}` | Modern Flutter UI over Mihomo; expects Clash YAML sub |
| 11 | **Clash Verge Rev** | Mihomo (Clash.Meta) | Windows, macOS, Linux | Free (OSS) | Full (Clash YAML) | `clash://install-config?url={URL_ENCODED_SUB}` | Desktop TUN + rule-provider favorite; Mihomo YAML |
| 12 | **Mihomo Party** | Mihomo (Clash.Meta) | Windows, macOS, Linux | Free (OSS) | Full (Clash YAML) | `clash://install-config?url={URL_ENCODED_SUB}` | Built-in TUN, Sub-Store & override scripts; Mihomo YAML |
| 13 | **v2rayN** | Xray / sing-box / Mihomo | Windows, macOS, Linux | Free (OSS) | Full (`vision`, uTLS) | Clipboard / Sub UI (no universal URI) | Multi-core desktop powerhouse; imports raw `vless://` & subs |
| 14 | **Karing** | sing-box | iOS, Android, Windows, macOS, Linux | Free | Full (`vision`, uTLS) | `karing://install-config?url={URL_ENCODED_SUB}` | Unified rules across Clash/V2Ray/sing-box subscription formats |
| 15 | **sing-box** | sing-box | iOS, Android, Windows, macOS, Linux | Free (OSS) | Full (JSON profile) | `sing-box://import-remote-profile?url={URL_ENCODED_SUB}#{NAME}` | Official SFM/SFA/SFI apps require native sing-box JSON |
| 16 | **Xray-core** | Xray-core (CLI) | Windows, macOS, Linux, OpenWrt | Free (OSS) | Reference impl. | CLI (`xray run -c config.json`) | Reference VLESS-REALITY implementation for servers & routers |
| 17 | **Quantumult X** | Proprietary | iOS, macOS (Apple Silicon) | Paid ($7.99) | **No native REALITY** | `quantumult-x:///add-resource?remote-resource={JSON}` | Use Trojan/VMess/Shadowsocks or switch to Happ/v2RayTun/Shadowrocket for REALITY |

> **Encoding tip for subscription URLs**:
> - `{SUB_URL}`: raw `https://...` URL (used by Happ, v2RayTun, Hiddify, Streisand).
> - `{URL_ENCODED_SUB}`: RFC 3986 percent-encoded (`encodeURIComponent(subUrl)`).
> - `{BASE64_SUB_URL}`: standard Base64 (`btoa(subUrl)`), required by Shadowrocket (`sub://`) and FoXray.

---

## 2. Standard VLESS-REALITY Share URI Format

```text
vless://<UUID>@<HOST>:443?encryption=none&flow=xtls-rprx-vision&security=reality&sni=<SNI>&fp=chrome&pbk=<PUBLIC_KEY>&sid=<SHORT_ID>&type=tcp#<URL_ENCODED_REMARK>
```

### Minimal Outbound Snippets

#### Xray-core (`config.json` outbound)
```json
{
  "tag": "proxy",
  "protocol": "vless",
  "settings": {
    "vnext": [
      {
        "address": "edge.example.com",
        "port": 443,
        "users": [
          {
            "id": "<UUID>",
            "encryption": "none",
            "flow": "xtls-rprx-vision"
          }
        ]
      }
    ]
  },
  "streamSettings": {
    "network": "tcp",
    "security": "reality",
    "realitySettings": {
      "serverName": "<SNI>",
      "fingerprint": "chrome",
      "publicKey": "<PUBLIC_KEY>",
      "shortId": "<SHORT_ID>",
      "spiderX": "/"
    }
  }
}
```

#### sing-box (`outbounds[]` entry)
```json
{
  "type": "vless",
  "tag": "proxy",
  "server": "edge.example.com",
  "server_port": 443,
  "uuid": "<UUID>",
  "flow": "xtls-rprx-vision",
  "tls": {
    "enabled": true,
    "server_name": "<SNI>",
    "utls": { "enabled": true, "fingerprint": "chrome" },
    "reality": {
      "enabled": true,
      "public_key": "<PUBLIC_KEY>",
      "short_id": "<SHORT_ID>"
    }
  }
}
```

#### Mihomo / Clash Meta (`proxies:` entry)
```yaml
- name: "VLESS-REALITY"
  type: vless
  server: edge.example.com
  port: 443
  uuid: "<UUID>"
  network: tcp
  tls: true
  udp: true
  flow: xtls-rprx-vision
  servername: "<SNI>"
  reality-opts:
    public-key: "<PUBLIC_KEY>"
    short-id: "<SHORT_ID>"
  client-fingerprint: chrome
```

---

## 3. Field-Tested Troubleshooting Notes

### A. Russian iOS App Store Availability
- Several popular iOS proxy clients (including Shadowrocket and Potatso) have been removed from the **Russian Apple App Store**.
- Clients that remain easiest for users without a foreign Apple ID include **Happ**, **v2RayTun**, **V2Box**, and **FoXray** (availability can change without notice — always keep a copyable raw subscription URL and QR code on your setup page).
- For Clash/Mihomo users on desktop, **Clash Verge Rev**, **Mihomo Party**, and **FlClash** distribute direct installers via GitHub Releases.

### B. In-App Browser Custom URI Scheme Blocking
- Embedded WebViews (**Telegram in-app browser**, Instagram, X, WeChat) frequently block or silently swallow custom schemes like `happ://`, `v2raytun://`, `clash://`, and `hiddify://`.
- **Recommended UX pattern**:
  1. Attempt the deep link on click (`window.location.href = deepLink`).
  2. Prompt users in an in-app WebView to tap **"Open in Safari / Chrome"**.
  3. Always show a one-click **"Copy Subscription URL"** button and a scannable **QR code** right next to the deep-link button as a zero-failure fallback.

### C. TLS 1.3 REALITY `xtls-rprx-vision` Checklist
If a VLESS-REALITY node imports cleanly but fails to pass traffic:
1. **System Clock Skew**: REALITY rejects handshakes if client and server clocks differ by more than ~30–60 seconds. Enable automatic NTP time sync on the client device.
2. **Exact Parameter Match**: Confirm `pbk` (x25519 public key, base64url, no trailing padding mismatches), `sid` (hex string matching server `shortIds`), and `sni` (must be listed in server `serverNames`).
3. **Flow Rule**: Set `flow=xtls-rprx-vision` **only** for TCP/RAW REALITY. Omit `flow` if using gRPC, XHTTP, or WebSocket transports.
4. **uTLS Fingerprint**: Always specify a realistic browser fingerprint (`fp=chrome`, `firefox`, `safari`, or `random`). Leaving `fp` blank exposes the Go/Xray default TLS ClientHello.
5. **SNI Target Health**: Verify the camouflage `sni` domain supports **TLS 1.3 + H2/X25519** and is reachable from the server's own network without CDN redirect loops.
6. **Subscription Format Mismatch**: Mihomo clients (`Clash Verge Rev`, `FlClash`, `Mihomo Party`) need **Clash YAML**, official `sing-box` apps need **sing-box JSON**, while Xray clients (`Happ`, `v2RayTun`, `v2rayNG`, `Shadowrocket`) expect **Base64-encoded `vless://` URIs**. Use `User-Agent` negotiation on your subscription endpoint to serve the matching format automatically.

---

## 4. Free Browser Utilities & Public MCP Server

We maintain a small set of free, zero-login browser tools and an open MCP server for developers and network engineers:

- **Free Browser Utilities** (VLESS/URI parser, Base64/QR subscription helper, config formatters — runs client-side in your browser):
  [https://breeznode.com/tools/](https://breeznode.com/tools/?utm_source=github&utm_campaign=vless_matrix)
- **Public MCP Server** (Streamable HTTP endpoint for AI agents and IDE clients):
  [https://breeznode.com/mcp](https://breeznode.com/mcp)
- **Glama MCP Directory Listing**:
  [https://glama.ai/mcp/connectors/com.breeznode/breez-node-public-tools](https://glama.ai/mcp/connectors/com.breeznode/breez-node-public-tools)

---

## 5. Need a Quick EU/US VLESS-REALITY Test Route Without Maintaining a VPS?

If you just want to verify a client configuration or keep a backup VLESS-REALITY route on hand without managing a server or recurring monthly subscription:

- **Free 2 GB / 7-Day Trial & Pay-As-You-Go Data Packs** (no credit card, instant 1-click import across all 17 clients; paid packs from 50 GB never expire, direct USDT-TRC20 checkout):
  [https://breeznode.com/trial.html](https://breeznode.com/trial.html?utm_source=github&utm_campaign=vless_matrix)
- **Instant Zero-OTP Trial via Telegram Bot**:
  [@UseBreezBot](https://t.me/UseBreezBot)
- **Russian-Language Mirror**:
  [https://ru.breeznode.com/trial.html?lang=ru](https://ru.breeznode.com/trial.html?lang=ru&utm_source=github&utm_campaign=vless_matrix)

---

## Contributing

Found a changed URI scheme, new client version behavior, or App Store availability update? Open a pull request or issue with the client version, OS, and verified deep-link URI format.

## License

MIT License.
