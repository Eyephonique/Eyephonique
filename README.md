<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/eyedia-header-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./assets/eyedia-header-light.svg" />
  <img alt="EYEDIA — Engineering the Agentic Web" src="./assets/eyedia-header-dark.svg" width="100%" />
</picture>

<br />

<p align="center">
  <a href="https://eyedia.de"><strong>eyedia.de</strong></a>
  &nbsp;&nbsp;·&nbsp;&nbsp;
  <a href="https://eyedia.de/mcp-registry">MCP Registry</a>
  &nbsp;&nbsp;·&nbsp;&nbsp;
  <a href="https://eyedia.de/en/mcp-gateway">MCP Gateway</a>
  &nbsp;&nbsp;·&nbsp;&nbsp;
  <a href="https://eyedia.de/en/intelligence">Agent Intelligence</a>
  &nbsp;&nbsp;·&nbsp;&nbsp;
  <a href="https://eyedia.de/en/mcp-website-checker">Website Checker</a>
  &nbsp;&nbsp;·&nbsp;&nbsp;
  <a href="https://eyedia.de/en/a2a-playground">A2A Playground</a>
</p>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/divider-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./assets/divider-light.svg" />
  <img alt="" src="./assets/divider-dark.svg" width="100%" />
</picture>

## About Me

I'm **Menasse Gebregzi**, founder of **EYEDIA**, based in Cologne, Germany.

My professional journey began in photography in 1995 and evolved through media design, digital filmmaking, and web development into cloud engineering, AI infrastructure, and agent interoperability.

Today, I focus on building reliable digital systems and exploring how AI agents discover, connect with, and interact with the web. My work brings together creative thinking, software engineering, and technical research — with a particular focus on the **Model Context Protocol (MCP)**, **Agent-to-Agent communication (A2A)**, **AI observability**, and **secure enterprise AI integration**.

Through EYEDIA, I build products and infrastructure for the emerging Agentic Web.

<br />

## About EYEDIA

**EYEDIA** is an owner-led AI Engineering and Software Studio based in Cologne, Germany. We design and engineer production-grade AI systems, open-protocol infrastructure, and high-performance web platforms built for both human users and autonomous agents.

Our work spans **MCP**, **A2A**, **AI Readiness**, **Observability**, and **Cloud Engineering** — structured across three specialized units: **Digital · Intelligence · Labs**.

<br />

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/divisions-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./assets/divisions-light.svg" />
  <img alt="EYEDIA Divisions: Digital, Intelligence, and Labs" src="./assets/divisions-dark.svg" width="100%" />
</picture>

<br />

## Products & Public Platforms

| Platform | Focus | Overview |
| --- | --- | --- |
| [**EYEDIA MCP Registry**](https://eyedia.de/mcp-registry) | Discovery & Search | Curated catalog and hybrid semantic DE/EN search for Model Context Protocol servers, with hosting, DACH, and compliance-context filters. |
| [**EYEDIA MCP Gateway**](https://eyedia.de/en/mcp-gateway) | Access Control & Routing | Managed control plane for MCP-based systems featuring centralized routing, explicit tool policies, and EU-hosted operation. |
| [**EYEDIA Agent Intelligence**](https://eyedia.de/en/intelligence) | Observability & Telemetry | End-to-end visibility across HTTP, MCP, A2A, and WebMCP traffic with W3C Trace Context tracing and GDPR-aware audit pipelines. |
| [**EYEDIA Website Checker**](https://eyedia.de/en/mcp-website-checker) | AI Readiness Audit | Public Streamable HTTP MCP server (`de.eyedia/website-checker`) that checks websites for ARD discovery, `llms.txt`, `robots.txt`, and Schema.org JSON-LD. |
| [**A2A Discovery Playground**](https://eyedia.de/en/a2a-playground) | Agent2Agent Protocol | Interactive read-only explorer for inspecting public A2A Agent Cards and declared agent capabilities. |

<br />

## Public Ecosystem Overview

A high-level view of how AI clients and autonomous agents connect with EYEDIA's public discovery, routing, and observability layers.

```mermaid
flowchart LR
    Clients["AI Clients & Agents<br/>(MCP / A2A / HTTP)"]
    Registry["EYEDIA MCP Registry<br/>Discovery & Metadata"]
    Checker["EYEDIA Website Checker<br/>AI Readiness Audit"]
    Gateway["EYEDIA MCP Gateway<br/>Policy & Routing Layer"]
    Intel["EYEDIA Agent Intelligence<br/>Observability & Tracing"]
    Web["Web Platforms & Tools<br/>ARD · llms.txt · Schema.org"]

    Clients --> Registry
    Clients --> Checker
    Clients --> Gateway
    Gateway --> Intel
    Gateway --> Web
    Checker --> Web
```

<br />

## Engineering Focus

| Domain | Scope |
| --- | --- |
| **MCP** | Model Context Protocol servers, Streamable HTTP transport, server discovery, and client integration. |
| **A2A** | Agent2Agent protocol interoperability, public Agent Cards, and structured capability discovery. |
| **AI Readiness** | Machine-readable web standards including `llms.txt`, `ard.json`, `ai-catalog.json`, `robots.txt`, and Schema.org JSON-LD. |
| **Observability** | Cross-protocol telemetry, W3C Trace Context propagation, and transparent runtime governance. |
| **Cloud Engineering** | EU-hosted, GDPR-first infrastructure, modern TypeScript/Next.js and Python engineering, and maintainable API architectures. |

<br />

## Quick Start — Website Checker MCP

Connect any MCP-compatible client to the public **EYEDIA Website Checker** endpoint ([source repository](https://github.com/Eyephonique/eyedia-mcp)):

```json
{
  "mcpServers": {
    "eyedia-checker": {
      "type": "streamable-http",
      "url": "https://mcp.eyedia.de/mcp"
    }
  }
}
```

Or add it via Claude Code:

```bash
claude mcp add eyedia-checker --transport streamable-http https://mcp.eyedia.de/mcp
```

> Public endpoint: `https://mcp.eyedia.de/mcp` · Available tools: `check_ai_readiness`, `check_ard`, `check_llms_txt` · Documentation: [eyedia.de/en/mcp-website-checker](https://eyedia.de/en/mcp-website-checker)

<br />

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/divider-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./assets/divider-light.svg" />
  <img alt="" src="./assets/divider-dark.svg" width="100%" />
</picture>

## Links & Contact

- **Website:** [eyedia.de](https://eyedia.de) · [English Overview](https://eyedia.de/en)
- **Projects & Production Systems:** [eyedia.de/en/projects](https://eyedia.de/en/projects)
- **Services:** [eyedia.de/en/services](https://eyedia.de/en/services)
- **About:** [eyedia.de/en/about](https://eyedia.de/en/about)
- **Contact:** [eyedia.de/en/contact](https://eyedia.de/en/contact) · [hallo@eyedia.de](mailto:hallo@eyedia.de)
- **GitHub Organization:** [@EYEDIA-Labs](https://github.com/EYEDIA-Labs)
- **LinkedIn:** [EYEDIA (Company)](https://www.linkedin.com/company/eyedia-de) · [Menasse Gebregzi (Founder)](https://www.linkedin.com/in/menasse-gebregzi-8a42aa4a/)

<br />

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/footer-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./assets/footer-light.svg" />
  <img alt="EYEDIA — Engineering the Agentic Web · Cologne, Germany · EU-Sovereign · eyedia.de" src="./assets/footer-dark.svg" width="100%" />
</picture>
