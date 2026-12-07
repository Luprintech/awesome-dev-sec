# Awesome Dev & Sec [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> A curated list of GitHub repositories for **web development**, **cybersecurity**, **DevOps** and more.

🌐 **Languages:** English · [Español](README.es.md) · 🔎 **[Website](https://luprintech.github.io/awesome-dev-sec/)**

Contributions are welcome! Please read the [contribution guidelines](CONTRIBUTING.md) first.

## Contents

- [Web Development](#web-development)
  - [Frameworks & Libraries](#frameworks--libraries)
  - [Backend](#backend)
  - [Tooling & Testing](#tooling--testing)
- [Cybersecurity](#cybersecurity)
  - [Pentesting & Offensive](#pentesting--offensive)
  - [Recon & OSINT](#recon--osint)
  - [Defense & Monitoring](#defense--monitoring)
  - [Reverse Engineering](#reverse-engineering)
  - [Practice Labs](#practice-labs)
  - [Knowledge Bases](#knowledge-bases)
- [DevOps & Infrastructure](#devops--infrastructure)
- [AI & LLMs](#ai--llms)
- [Agent Skills & MCP](#agent-skills--mcp)
  - [Essential Web Toolkit](#essential-web-toolkit)
  - [Core & Collections](#core--collections)
  - [Curated Lists](#curated-lists)
  - [Web Development Skills](#web-development-skills)
  - [Security Skills](#security-skills)
- [Learning Resources](#learning-resources)
- [Trending (auto)](#trending-auto)

---

## Web Development

### Frameworks & Libraries

- [Angular](https://github.com/angular/angular) - Full-featured TypeScript framework by Google.
- [Astro](https://github.com/withastro/astro) - Content-focused framework with minimal client-side JS.
- [Next.js](https://github.com/vercel/next.js) - The React framework for production.
- [React](https://github.com/facebook/react) - Library for building user interfaces.
- [shadcn/ui](https://github.com/shadcn-ui/ui) - Accessible, copy-and-paste components.
- [Svelte](https://github.com/sveltejs/svelte) - Compiler-based UI framework.
- [Tailwind CSS](https://github.com/tailwindlabs/tailwindcss) - Utility-first CSS framework.
- [Vue](https://github.com/vuejs/core) - Progressive JavaScript framework.

### Backend

- [Django](https://github.com/django/django) - Batteries-included Python web framework.
- [Drizzle ORM](https://github.com/drizzle-team/drizzle-orm) - Lightweight, type-safe TypeScript ORM.
- [Express](https://github.com/expressjs/express) - Minimal Node.js web framework.
- [FastAPI](https://github.com/fastapi/fastapi) - Modern, fast Python API framework.
- [Hono](https://github.com/honojs/hono) - Small, fast web framework for any JS runtime.
- [Laravel](https://github.com/laravel/laravel) - Elegant PHP framework.
- [NestJS](https://github.com/nestjs/nest) - Progressive, structured Node.js framework.
- [Prisma](https://github.com/prisma/prisma) - Next-generation TypeScript ORM.
- [Supabase](https://github.com/supabase/supabase) - Open-source Firebase alternative built on Postgres.

### Tooling & Testing

- [Biome](https://github.com/biomejs/biome) - Fast formatter and linter for web projects.
- [Cypress](https://github.com/cypress-io/cypress) - End-to-end testing for the browser.
- [Lighthouse](https://github.com/GoogleChrome/lighthouse) - Audits for performance, accessibility and SEO.
- [Playwright](https://github.com/microsoft/playwright) - Cross-browser automation and testing.
- [Vite](https://github.com/vitejs/vite) - Next-generation frontend build tool.
- [Vitest](https://github.com/vitest-dev/vitest) - Vite-native unit testing framework.

---

## Cybersecurity

### Pentesting & Offensive

- [ffuf](https://github.com/ffuf/ffuf) - Fast web fuzzer written in Go.
- [Gobuster](https://github.com/OJ/gobuster) - Directory, DNS and vhost brute-forcing.
- [Hashcat](https://github.com/hashcat/hashcat) - World's fastest password recovery tool.
- [John the Ripper](https://github.com/openwall/john) - Password cracker.
- [Metasploit Framework](https://github.com/rapid7/metasploit-framework) - Penetration testing framework.
- [Nmap](https://github.com/nmap/nmap) - Network discovery and security scanning.
- [Nuclei](https://github.com/projectdiscovery/nuclei) - Template-based vulnerability scanner.
- [OWASP ZAP](https://github.com/zaproxy/zaproxy) - Web application security scanner and proxy.
- [sqlmap](https://github.com/sqlmapproject/sqlmap) - Automatic SQL injection and DB takeover tool.
- [WPScan](https://github.com/wpscanteam/wpscan) - WordPress vulnerability scanner.

### Recon & OSINT

- [Amass](https://github.com/owasp-amass/amass) - Attack surface mapping and asset discovery.
- [CVEngine](https://github.com/hevnsnt/CVEngine) - Self-hosted attack surface assessment that validates which exploited CVEs actually affect you.
- [httpx](https://github.com/projectdiscovery/httpx) - Fast HTTP probing toolkit.
- [Recon-ng](https://github.com/lanmaster53/recon-ng) - Web reconnaissance framework.
- [Sherlock](https://github.com/sherlock-project/sherlock) - Hunt usernames across social networks.
- [SpiderFoot](https://github.com/smicallef/spiderfoot) - OSINT automation.
- [Subfinder](https://github.com/projectdiscovery/subfinder) - Passive subdomain discovery.
- [theHarvester](https://github.com/laramies/theHarvester) - Gather emails, subdomains and hosts.

### Defense & Monitoring

- [CrowdSec](https://github.com/crowdsecurity/crowdsec) - Collaborative, behavior-based IPS.
- [Falco](https://github.com/falcosecurity/falco) - Cloud-native runtime threat detection.
- [Gitleaks](https://github.com/gitleaks/gitleaks) - Detect secrets in git repos.
- [Semgrep](https://github.com/semgrep/semgrep) - Lightweight static analysis for many languages.
- [Sigma](https://github.com/SigmaHQ/sigma) - Generic signature format for SIEM detection rules.
- [Suricata](https://github.com/OISF/suricata) - Network IDS/IPS and security monitoring engine.
- [Trivy](https://github.com/aquasecurity/trivy) - Scanner for vulnerabilities, misconfigurations and secrets.
- [TruffleHog](https://github.com/trufflesecurity/trufflehog) - Find and verify leaked credentials.
- [Wazuh](https://github.com/wazuh/wazuh) - Open-source XDR and SIEM platform.
- [Zeek](https://github.com/zeek/zeek) - Network analysis framework.

### Reverse Engineering

- [Ghidra](https://github.com/NationalSecurityAgency/ghidra) - Software reverse engineering suite by the NSA.
- [Radare2](https://github.com/radareorg/radare2) - Reverse engineering framework.
- [x64dbg](https://github.com/x64dbg/x64dbg) - Open-source Windows debugger.

### Practice Labs

- [Clouds Against Humanity](https://github.com/ChiefGyk3D/Clouds-Against-Humanity) - Homelab that teaches cloud security, zero trust and DevSecOps by building it.
- [DVWA](https://github.com/digininja/DVWA) - Damn Vulnerable Web Application.
- [Juice Shop](https://github.com/juice-shop/juice-shop) - Intentionally insecure modern web app.
- [WebGoat](https://github.com/WebGoat/WebGoat) - Deliberately insecure app to learn web security.

### Knowledge Bases

- [Awesome Pentest](https://github.com/enaqx/awesome-pentest) - Curated pentesting resources.
- [Awesome REA](https://github.com/reacher-z/Awesome-REA) - Curated tools, case studies and papers for reverse engineering websites, apps, binaries and firmware.
- [Awesome Security](https://github.com/sbilly/awesome-security) - Curated security resources.
- [HackTricks](https://github.com/carlospolop/hacktricks) - Hacking techniques and tricks.
- [OWASP Cheat Sheet Series](https://github.com/OWASP/CheatSheetSeries) - Concise application security guidance.
- [OWASP Top 10](https://github.com/OWASP/Top10) - Most critical web application security risks.
- [OWASP WSTG](https://github.com/OWASP/wstg) - Web Security Testing Guide.
- [PayloadsAllTheThings](https://github.com/swisskyrepo/PayloadsAllTheThings) - Payloads and bypasses for web security.
- [SecLists](https://github.com/danielmiessler/SecLists) - Wordlists for security assessments.

---

## DevOps & Infrastructure

- [Ansible](https://github.com/ansible/ansible) - Simple IT automation.
- [Caddy](https://github.com/caddyserver/caddy) - Web server with automatic HTTPS.
- [Grafana](https://github.com/grafana/grafana) - Dashboards and observability.
- [Kubernetes](https://github.com/kubernetes/kubernetes) - Container orchestration.
- [Moby](https://github.com/moby/moby) - The open-source foundation of Docker.
- [Prometheus](https://github.com/prometheus/prometheus) - Monitoring and alerting toolkit.
- [Terraform](https://github.com/hashicorp/terraform) - Infrastructure as code.
- [Traefik](https://github.com/traefik/traefik) - Cloud-native reverse proxy and load balancer.

## AI & LLMs

- [llama.cpp](https://github.com/ggml-org/llama.cpp) - LLM inference in C/C++.
- [LangChain](https://github.com/langchain-ai/langchain) - Framework for LLM-powered applications.
- [Ollama](https://github.com/ollama/ollama) - Run LLMs locally.
- [TokenEconomizer](https://github.com/microsoft/TokenEconomizer) - Microsoft Research: experience-driven cost control for coding agents.
- [Vercel AI SDK](https://github.com/vercel/ai) - TypeScript toolkit for AI applications.

## Agent Skills & MCP

Reusable skills, agents and tool servers for AI coding agents (Claude Code, Cursor, Codex and others).

### Essential Web Toolkit

The minimum set of skills, plugins and MCP servers to build a professional web app with an AI coding agent, from idea to deploy.

#### Design

- [Anthropic Knowledge Work Plugins](https://github.com/anthropics/knowledge-work-plugins) - Includes the `design` plugin: critique, accessibility review, UX copy and handoff.
- [Claude Plugins (official)](https://github.com/anthropics/claude-plugins-official) - Anthropic-managed directory of plugins, including `frontend-design`.
- [Impeccable](https://github.com/pbakaus/impeccable) - Design vocabulary for your agent: steer, critique, polish and audit frontends.
- [UI UX Pro Max](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) - Design intelligence that generates a full design system per product type.

#### SEO

- [Claude SEO](https://github.com/AgriciDaniel/claude-seo) - SEO skill with sub-skills and agents for technical SEO, E-E-A-T, schema and GEO.

#### Build

- [Cloudflare Skills](https://github.com/cloudflare/skills) - Skills for building and deploying on Cloudflare.
- [Supabase Agent Skills](https://github.com/supabase/agent-skills) - Skills for working with Supabase: Postgres, RLS and auth.
- [Ultrapowers](https://github.com/ennio-datatide/ultrapowers) - Marketplace with `ultrapowers-dev`: 54 best-practice skills for languages and frameworks.
- [Vercel Plugin](https://github.com/vercel/vercel-plugin) - Vercel ecosystem plugin with skills for deploys, env vars and frameworks.

#### Connectors (MCP)

- [GitHub MCP Server](https://github.com/github/github-mcp-server) - GitHub's official MCP server for repos, issues, PRs and CI.
- [Playwright MCP](https://github.com/microsoft/playwright-mcp) - Browser control through accessibility snapshots.
- [Supabase MCP](https://github.com/supabase-community/supabase-mcp) - Connect Supabase projects to your AI assistant.

#### Verify

- [Axe MCP Server](https://github.com/dequelabs/axe-mcp-server-public) - Deque's MCP server for accessibility testing and remediation.
- [Claude Code Plugins (petrovicistefan)](https://github.com/petrovicistefan/claude-code-plugins) - Plugin bundle with `e2e-test-generator`, `ci-optimizer` and `i18n-sync`.

#### Data

- [Scrapling](https://github.com/D4Vinci/Scrapling) - Web scraping framework with fetchers, spiders, CLI and MCP server.

### Core & Collections

- [Agent Skills (Anthropic)](https://github.com/anthropics/skills) - Official public repository of Agent Skills.
- [Claude Code](https://github.com/anthropics/claude-code) - Agentic coding tool that lives in your terminal.
- [MCP Reference Servers](https://github.com/modelcontextprotocol/servers) - Reference Model Context Protocol servers.
- [Skills CLI](https://github.com/vercel-labs/skills) - The open agent skills tool (`npx skills`).
- [Superpowers](https://github.com/obra/superpowers) - Agentic skills framework and development methodology.
- [wshobson/agents](https://github.com/wshobson/agents) - Plugins, agents, skills and commands for coding agents.

### Curated Lists

- [Awesome Agent Skills](https://github.com/VoltAgent/awesome-agent-skills) - 1000+ agent skills from official teams and the community.
- [Awesome Claude Code](https://github.com/hesreallyhim/awesome-claude-code) - Hand-picked resources for Claude Code.
- [Awesome Claude Code Subagents](https://github.com/VoltAgent/awesome-claude-code-subagents) - 100+ specialized subagents for development.
- [Awesome Claude Skills (ComposioHQ)](https://github.com/ComposioHQ/awesome-claude-skills) - Curated Claude Skills, resources and tools.
- [Awesome Claude Skills (travisvn)](https://github.com/travisvn/awesome-claude-skills) - Curated list of Claude Skills and tools.
- [Awesome MCP Servers](https://github.com/punkpeye/awesome-mcp-servers) - A collection of MCP servers.

### Web Development Skills

- [Reanimate](https://github.com/NiazMorshed2007/reanimate) - Agent skill that reverse-engineers web animations frame by frame and verifies the copy.
- [Vercel Agent Skills](https://github.com/vercel-labs/agent-skills) - Vercel's official collection of agent skills.

### Security Skills

- [Anthropic-Cybersecurity-Skills](https://github.com/mukul975/Anthropic-Cybersecurity-Skills) - 800+ community cybersecurity skills mapped to MITRE ATT&CK and NIST.
- [Claude-Code-CyberSecurity-Skill](https://github.com/Masriyan/Claude-Code-CyberSecurity-Skill) - 22 skills for offensive and defensive security work.
- [Community Tools](https://github.com/transilienceai/communitytools) - Skills and agents for penetration testing and bug bounty.
- [Trail of Bits Skills](https://github.com/trailofbits/skills) - Skills for security research, vulnerability detection and audits.

## Learning Resources

- [Awesome](https://github.com/sindresorhus/awesome) - The original list of awesome lists.
- [Developer Roadmaps](https://github.com/kamranahmedse/developer-roadmap) - Step-by-step guides to becoming a developer.
- [Free Programming Books](https://github.com/EbookFoundation/free-programming-books) - Freely available programming books.
- [freeCodeCamp](https://github.com/freeCodeCamp/freeCodeCamp) - Learn to code for free.
- [MDN Web Docs](https://github.com/mdn/content) - The web platform reference.
- [Public APIs](https://github.com/public-apis/public-apis) - A collective list of free APIs.

## Trending (auto)

<!-- TRENDING:START -->
_Auto-detected weekly (new repos from the last 30 days, ≥ 500 ⭐). Not reviewed: promote the good ones to a proper section. Last update: 2026-12-07._

**Web Development**

- [erkamyaman/unslop-anything](https://github.com/erkamyaman/unslop-anything) - Your app looks AI-generated. Vincent Van Gogh noticed. An agent skill that finds and fixes AI-looking UI and…. ⭐ 3.3k
- [opencoredev/islandcn](https://github.com/opencoredev/islandcn) - The open-source Dynamic Island for React, installed with shadcn. ⭐ 891
- [scrolltide/ai-studio-skill](https://github.com/scrolltide/ai-studio-skill) - Free Claude skill for websites that move when you scroll: scroll films, layered parallax, self-drawing paths.…. ⭐ 745

**Cybersecurity**

- [failsafe-security/artex](https://github.com/failsafe-security/artex) - Autonomous multi-agent AI pentester that proves real exploits — the leading audited, source-built English…. ⭐ 1.2k
- [erkamyaman/safe-anything](https://github.com/erkamyaman/safe-anything) - Find the holes before someone else does. A security reviewer for your code and your AI agent: 110 rules · 9…. ⭐ 1.1k
- [lizTheDeveloper/flyover-scrub](https://github.com/lizTheDeveloper/flyover-scrub) - Remove aircraft Doppler signatures from audio/video so recordings can't be geolocated from flyovers. Includes…. ⭐ 517

**AI & LLMs**

- [wrong-nebula/sculta](https://github.com/wrong-nebula/sculta) - A 1.2 MB pure-Rust rewrite of headless Blender built for AI agents — 3D B-rep modeling engine, CLI, and MCP…. ⭐ 12.6k
- [EL4CTEO/fast-anything](https://github.com/EL4CTEO/fast-anything) - Don't rewrite it in Rust. Rewrite the 5% that's slow: profile your app, port the hot functions with your…. ⭐ 6.9k
- [alesha-pro/llm.asm](https://github.com/alesha-pro/llm.asm) - Beyond Linux, CUDA, and the OS: bare-metal UEFI Ring-0 self-evolving AI OS running Qwen4-35B-A3B on a single…. ⭐ 6.6k
- [microsoft/FreeHand](https://github.com/microsoft/FreeHand) - An agent harness that leaves the decisions to the model: one bash tool, a ~200-word prompt, a context the…. ⭐ 5.6k
- [DeadInternetStudios/100x-engineer-skill](https://github.com/DeadInternetStudios/100x-engineer-skill) - 100x is a skill by a former Cursor engineer that turns prompts into formally verified, production-ready code. ⭐ 5.2k
- [opensetlabs/openset-llm](https://github.com/opensetlabs/openset-llm) - Fast local LLM inference on plain CPUs. No GPU, 8 GB of RAM. OpenAI-compatible server. ⭐ 3.6k
- [sybil-solutions/inference-optimisation-skill](https://github.com/sybil-solutions/inference-optimisation-skill) - Agent skill for hill-climbing local LLM serving speed (decode, speculative decoding, prefill, KV, startup,…. ⭐ 3.3k

**Agent Skills & MCP**

- [XinaTian/MROffice](https://github.com/XinaTian/MROffice) - MR Office is now part of MRNote → github.com/mrnote-ai/MRNote. The open-source editors closest to Microsoft…. ⭐ 5.1k
- [INK-Q/agy-fast](https://github.com/INK-Q/agy-fast) - Non-invasive MCP accelerator plugin for Google Antigravity (CLI/Desktop/IDE): cuts LLM turns (-34%), token…. ⭐ 4.6k
- [fengyiqicoder/awesome-fable-5.2](https://github.com/fengyiqicoder/awesome-fable-5.2) - Games, 3D worlds and web pages built with Claude Fable 5.2 that you can actually open — 297 live works (every…. ⭐ 2.1k
- [mankidev/antialgorithm](https://github.com/mankidev/antialgorithm) - Agent skill that steers the model away from its first, most average pick in creative work: names, ideas,…. ⭐ 1.3k
<!-- TRENDING:END -->

---

## License

[![CC0](https://licensebuttons.net/p/zero/1.0/88x31.png)](https://creativecommons.org/publicdomain/zero/1.0/)

To the extent possible under law, the contributors have waived all copyright and related rights to this work.
