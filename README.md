# SynapseMCP

**Multi-tenant Model Context Protocol (MCP) hosting platform and zero-port-forward private network agent.**

SynapseMCP lets teams and developers connect cloud AI clients (Claude, ChatGPT, Cursor, and custom MCP clients) to both managed cloud connectors and self-hosted internal infrastructure - without exposing inbound firewall ports or running heavy MCP runtimes on local hardware.

---

## Architecture

- **Hosted MCP Connectors** - Run curated, hardened MCP servers in isolated `/29` container networks with per-server access keys, tool-level policy controls, and audit logging.
- **Outbound Private Network Agent (`synapsemcp-agent`)** - A lightweight, distroless container that opens an outbound WebSocket (`wss://api.synapsemcp.com/agent/connect`) from behind your firewall to bridge private LAN services safely:
  - **`http-tunnel` mode** - Multiplexes HTTP/HTTPS traffic from hosted cloud connectors to explicitly mapped internal origins (such as internal MediaWiki, Jira, or REST APIs) with `Host` header rewriting, custom internal CA trust (`NODE_EXTRA_CA_CERTS`), and optional outbound mTLS client certificates.
  - **`http` / SSE relay mode** - Bridges existing local MCP SSE endpoints directly to your SynapseMCP workspace.
- **Cryptographic Tenant Isolation** - Internal gateway proxy traffic is authenticated via host-issued ECDSA mutual TLS (mTLS) certificates bound to each hosted server's identity and isolated subnet.

---

## Quick Start: Private Network Agent

Pull the public agent image from GitHub Container Registry:

```bash
docker pull ghcr.io/synapsemcp/synapsemcp-agent:1.1.0

```

1. Create a **Private Network Agent** or **Network Tunnel** in the [SynapseMCP Console](https://console.synapsemcp.com) and copy your agent token.
2. Configure `agent.json` with your local targets and add your token to `agent.env`.
3. Run the container on any Docker host inside your network-no inbound firewall rules or port forwarding required.

---

## Links & Support

* **Platform:** [synapsemcp.com](https://synapsemcp.com)
* **Console:** [console.synapsemcp.com](https://console.synapsemcp.com)
* **Container Registry:** [ghcr.io/synapsemcp](https://www.google.com/search?q=https://github.com/orgs/synapsemcp/packages)
* **Support:** [support@synapsemcp.com](https://www.google.com/search?q=mailto%3Asupport%40synapsemcp.com)
