<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/henryj-dev/.github/main/profile/assets/banner-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/henryj-dev/.github/main/profile/assets/banner-light.svg">
  <img alt="henryj-dev — describe it once, apply it safely, roll it back" src="https://raw.githubusercontent.com/henryj-dev/.github/main/profile/assets/banner-light.svg" width="100%">
</picture>

<br>

**Tools for running systems, built so the risky change is the hard one to make by accident.**

<a href="https://github.com/orgs/henryj-dev/repositories"><img alt="Repositories" src="https://img.shields.io/badge/repositories-browse-0969da?style=flat-square&logo=github&logoColor=white"></a>
<a href="https://www.typescriptlang.org/"><img alt="TypeScript in selected projects" src="https://img.shields.io/badge/TypeScript-selected%20projects-3178c6?style=flat-square&logo=typescript&logoColor=white"></a>
<a href="https://github.com/orgs/henryj-dev/repositories"><img alt="Licenses vary by repository" src="https://img.shields.io/badge/license-per%20repository-8250df?style=flat-square"></a>
<a href="#getting-involved"><img alt="PRs Welcome" src="https://img.shields.io/badge/PRs-welcome-2da44e?style=flat-square"></a>

<br>

<sub>
<a href="#how-things-here-are-built">Philosophy</a> ·
<a href="#about">About</a> ·
<a href="#projects">Projects</a> ·
<a href="#also-here">Also here</a> ·
<a href="#upstream-contributions">Contributions</a> ·
<a href="#getting-involved">Get involved</a>
</sub>

<br><br>

<b>English</b> · <a href="https://github.com/henryj-dev/.github/blob/main/profile/README.ko.md">한국어</a>

</div>

---

> Most of what we work on starts the same way: something important is configured by
> hand, on a box, and the only record of why it looks like that is the person who
> did it. These projects turn that into something you can read, review, and undo.
>
> For infrastructure control planes, the design goal is to declare the desired state,
> preview changes, and apply them in a way you can back out of. Actual support varies
> by project; each repository's README describes its scope and current stage.

## About

<table>
<tr>
<td width="88" align="center"><img src="https://avatars.githubusercontent.com/u/9063075?v=4" width="72" height="72" alt="mack-erel"></td>
<td>

**Henry Jang (장효찬)** · [@mack-erel](https://github.com/mack-erel)

Backend / infrastructure engineer. This org publishes infrastructure tools and
independent projects. Each repository's README describes its scope and development
stage.

[![Email](https://img.shields.io/badge/email-github%2Bh--profile%40yrneh.dev-24292f?style=flat-square&logo=gmail&logoColor=white)](mailto:github+h-profile@yrneh.dev)
[![Blog](https://img.shields.io/badge/blog-hyochan.site-8250df?style=flat-square&logo=rss&logoColor=white)](https://hyochan.site)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-yrneh--jang-0a66c2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/yrneh-jang/)
[![GitHub](https://img.shields.io/badge/personal-@mack--erel-0969da?style=flat-square&logo=github&logoColor=white)](https://github.com/mack-erel?tab=repositories)

<sub>**Day job**</sub>  
![PHP](https://img.shields.io/badge/PHP-777BB4?style=flat-square&logo=php&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)

<sub>**Side projects** (what's below)</sub>  
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![Cloudflare Workers](https://img.shields.io/badge/Cloudflare_Workers-F38020?style=flat-square&logo=cloudflare&logoColor=white)
![SvelteKit](https://img.shields.io/badge/SvelteKit-FF3E00?style=flat-square&logo=svelte&logoColor=white)

<img alt="GitHub contribution graph" src="https://ghchart.rshah.org/0969da/mack-erel" width="100%">

</td>
</tr>
</table>

## How things here are built

These principles guide the infrastructure control planes; implementation varies by project.

| Principle | What it means |
|---|---|
| **Desired state, not commands** | Declare what should be true; tools reconcile only what they manage. |
| **Plan before apply** | Preview changes before applying them. |
| **Safe by construction** | Design for rollback, commit/confirm, and post-change verification. |
| **Equal-power surfaces** | Keep GUI, API, and CLI as equivalent interfaces where offered. |
| **Light on dependencies** | Prefer small dependency sets and familiar runtimes. |
| **Open by default** | Public issue trackers and READMEs that are clear about what is not finished yet. Check each repository for its license. |

## Projects

<table>
<tr><td width="290">

**[parallax](https://github.com/henryj-dev/parallax)**  
[![build](https://github.com/henryj-dev/parallax/actions/workflows/check.yml/badge.svg)](https://github.com/henryj-dev/parallax/actions/workflows/check.yml)
![Top language](https://img.shields.io/github/languages/top/henryj-dev/parallax?style=flat-square&color=0969da&label=)
![License](https://img.shields.io/github/license/henryj-dev/parallax?style=flat-square&color=8250df&label=)

</td><td>

Split-horizon DNS control plane — one desired state for internal DNS and Cloudflare

</td></tr>
<tr><td>

**[barycenter](https://github.com/henryj-dev/barycenter)**  
[![build](https://github.com/henryj-dev/barycenter/actions/workflows/verify.yml/badge.svg)](https://github.com/henryj-dev/barycenter/actions/workflows/verify.yml)
![TypeScript](https://img.shields.io/github/languages/top/henryj-dev/barycenter?style=flat-square&color=0969da&label=)
![License](https://img.shields.io/github/license/henryj-dev/barycenter?style=flat-square&color=8250df&label=)

</td><td>

A control plane for nginx — HTTP, TCP, and UDP reverse proxying and load balancing

</td></tr>
<tr><td>

**[heliopause](https://github.com/henryj-dev/heliopause)**  
[![build](https://github.com/henryj-dev/heliopause/actions/workflows/ci.yml/badge.svg)](https://github.com/henryj-dev/heliopause/actions/workflows/ci.yml)
![TypeScript](https://img.shields.io/github/languages/top/henryj-dev/heliopause?style=flat-square&color=0969da&label=)
![License](https://img.shields.io/github/license/henryj-dev/heliopause?style=flat-square&color=8250df&label=)

</td><td>

A host firewall you can't lock yourself out of — declarative nftables with auto-rollback

</td></tr>
<tr><td>

**[lodestar](https://github.com/henryj-dev/lodestar)**  
[![build](https://github.com/henryj-dev/lodestar/actions/workflows/ci.yml/badge.svg)](https://github.com/henryj-dev/lodestar/actions/workflows/ci.yml)
![TypeScript](https://img.shields.io/github/languages/top/henryj-dev/lodestar?style=flat-square&color=0969da&label=)
![License](https://img.shields.io/github/license/henryj-dev/lodestar?style=flat-square&color=8250df&label=)

</td><td>

An open-source identity provider — one SvelteKit app, deployable to Cloudflare Workers or Node; OIDC, SAML 2.0, WebAuthn/Passkey, TOTP, LDAP

</td></tr>
<tr><td>

**[ionosphere](https://github.com/henryj-dev/ionosphere)**  
[![build](https://github.com/henryj-dev/ionosphere/actions/workflows/ci.yml/badge.svg)](https://github.com/henryj-dev/ionosphere/actions/workflows/ci.yml)
![TypeScript](https://img.shields.io/github/languages/top/henryj-dev/ionosphere?style=flat-square&color=0969da&label=)
![License](https://img.shields.io/github/license/henryj-dev/ionosphere?style=flat-square&color=8250df&label=)

</td><td>

A mail server built from scratch — SMTP, IMAP, POP3, JMAP, ManageSieve, LMTP, zero runtime dependencies

</td></tr>
<tr><td>

**[magnetosphere](https://github.com/henryj-dev/magnetosphere)**<br>
[![build](https://github.com/henryj-dev/magnetosphere/actions/workflows/ci.yml/badge.svg)](https://github.com/henryj-dev/magnetosphere/actions/workflows/ci.yml)
![TypeScript](https://img.shields.io/github/languages/top/henryj-dev/magnetosphere?style=flat-square&color=0969da&label=)
![License](https://img.shields.io/github/license/henryj-dev/magnetosphere?style=flat-square&color=8250df&label=)

</td><td>

OmniRoute member and usage layer — in development

</td></tr>
</table>

More are on their way here. Each repository's own README is the source of truth
for what it does and how finished it is.

**[→ Browse all repositories](https://github.com/orgs/henryj-dev/repositories)**

## Also here

Smaller, standalone tools that don't need a control plane of their own:

<table>
<tr><td width="290">

**[d1-jdbc](https://github.com/henryj-dev/d1-jdbc)**  
[![build](https://github.com/henryj-dev/d1-jdbc/actions/workflows/ci.yml/badge.svg)](https://github.com/henryj-dev/d1-jdbc/actions/workflows/ci.yml)
![Java](https://img.shields.io/github/languages/top/henryj-dev/d1-jdbc?style=flat-square&color=0969da&label=)
![License](https://img.shields.io/github/license/henryj-dev/d1-jdbc?style=flat-square&color=8250df&label=)

</td><td>

A JDBC driver for Cloudflare D1 — zero-dependency, REST API or self-deployed Worker proxy

</td></tr>
<tr><td>

**[whois2rdap](https://github.com/henryj-dev/whois2rdap)**  
[![build](https://github.com/henryj-dev/whois2rdap/actions/workflows/ci.yml/badge.svg)](https://github.com/henryj-dev/whois2rdap/actions/workflows/ci.yml)
![TypeScript](https://img.shields.io/github/languages/top/henryj-dev/whois2rdap?style=flat-square&color=0969da&label=)
![License](https://img.shields.io/github/license/henryj-dev/whois2rdap?style=flat-square&color=8250df&label=)

</td><td>

Converts WHOIS responses into RFC 9083 RDAP-shaped JSON

</td></tr>
<tr><td>

**[dji-cellular-dongle-mac](https://github.com/henryj-dev/dji-cellular-dongle-mac)**<br>![Top language](https://img.shields.io/github/languages/top/henryj-dev/dji-cellular-dongle-mac?style=flat-square&color=0969da&label=)
![License](https://img.shields.io/github/license/henryj-dev/dji-cellular-dongle-mac?style=flat-square&color=8250df&label=)

</td><td>

Unofficial experimental project to use the DJI Cellular Dongle 2 as a macOS LTE modem

</td></tr>
</table>

## Upstream contributions

Work in other people's projects, kept here as forks — all listed pull requests have been merged:

<table>
<tr><th width="230">Repository</th><th>Pull requests</th></tr>
<tr><td>

**[cloudflare/workers-sdk](https://github.com/cloudflare/workers-sdk)**  
[![fork](https://img.shields.io/badge/fork-here-24292f?style=flat-square&logo=github&logoColor=white)](https://github.com/henryj-dev/contribute_cloudflare_workers-sdk)

</td><td>

- [#14712](https://github.com/cloudflare/workers-sdk/pull/14712): miniflare — support `connect()` on remote VPC Network bindings in local dev
- [#14900](https://github.com/cloudflare/workers-sdk/pull/14900): miniflare — support remote Hyperdrive bindings in local dev
- [#15541](https://github.com/cloudflare/workers-sdk/pull/15541): remote bindings — retry the proactive preview token refresh after a transient failure

</td></tr>
<tr><td>

**[soulduse/ai-token-monitor](https://github.com/soulduse/ai-token-monitor)**  
[![fork](https://img.shields.io/badge/fork-here-24292f?style=flat-square&logo=github&logoColor=white)](https://github.com/henryj-dev/contribute_soulduse_ai-token-monitor)

</td><td>

- [#189](https://github.com/soulduse/ai-token-monitor/pull/189): Grok 4.6 pricing, SuperGrok credits, Linux/Windows support
- [#181](https://github.com/soulduse/ai-token-monitor/pull/181): Price and aggregate gateway-rewritten model IDs correctly
- [#180](https://github.com/soulduse/ai-token-monitor/pull/180): Add Kiro provider with credit-based usage tracking
- [#179](https://github.com/soulduse/ai-token-monitor/pull/179): Call the Kiro API directly instead of shelling out to kiro-cli
- [#154](https://github.com/soulduse/ai-token-monitor/pull/154): Tolerate null `resets_at` in OAuth usage response
- [#143](https://github.com/soulduse/ai-token-monitor/pull/143): Add Kiro CLI as an API-key-based translation provider

</td></tr>
<tr><td>

**[AnimMouse/wgcf-connector](https://github.com/AnimMouse/wgcf-connector)**  
[![fork](https://img.shields.io/badge/fork-here-24292f?style=flat-square&logo=github&logoColor=white)](https://github.com/henryj-dev/contribute_AnimMouse_wgcf-connector)

</td><td>

- [#10](https://github.com/AnimMouse/wgcf-connector/pull/10): Default IPv4 address prefix `/12` → `/32` (rely on `AllowedIPs` for routing)

</td></tr>
<tr><td>

**[dbmail/dbmail](https://github.com/dbmail/dbmail)**  
[![fork](https://img.shields.io/badge/fork-here-24292f?style=flat-square&logo=github&logoColor=white)](https://github.com/henryj-dev/contribute_dbmail_dbmail)

</td><td>

- [#348](https://github.com/dbmail/dbmail/pull/348): Update RPM spec files for dbmail, libsieve, and libzdb

</td></tr>
</table>

<div align="center">
<sub>· · ·</sub>
</div>

## Getting involved

Issues and pull requests are welcome on any repository. If you are running one of
these in anger and something is missing, an issue describing your setup is more
useful than a feature request in the abstract.

<div align="center">
<sub>Licenses vary by repository · <a href="https://github.com/orgs/henryj-dev/repositories">all repositories</a></sub>
</div>
