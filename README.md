# Awesome AI Architect

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re) [![GitHub stars](https://img.shields.io/github/stars/alebgl77/awesome-ai-architect?style=social)](https://github.com/alebgl77/awesome-ai-architect/stargazers) ![Projects](https://img.shields.io/badge/projects-243-0f766e) ![Updated](https://img.shields.io/badge/updated-2026--12--27-0f766e) ![Auto-classified](https://img.shields.io/badge/classified-automatically-0f766e) ![No API keys](https://img.shields.io/badge/API%20keys-none-0f766e)

> A self-updating map of the GenAI engineering stack: agents, RAG, MCP, evals, LLMOps and AI security. Classified automatically from the GitHub stars and open-source work of an AI architect.

<a href="https://alebgl77.github.io/awesome-ai-architect/"><img src="site/social-preview.png" alt="Interactive map of the GenAI stack, categories sized by number of projects" width="100%"></a>

**[Open the interactive explorer](https://alebgl77.github.io/awesome-ai-architect/)**: search, filter by category, sort by stars, momentum or recency.

225 starred projects and 18 original projects across 20 categories. Regenerated every day by GitHub Actions from [@alebgl77](https://github.com/alebgl77)'s stars: star a repository and it shows up here, classified, the next morning.

**54 projects need classification review.** Flagged rows keep their selected category pending review.

**Want this for your own stars?** [Use this template](https://github.com/alebgl77/awesome-ai-architect/generate), then run the workflow once. Two clicks, no config, no API key, no Pages setup. See [Use it for your own stars](#use-it-for-your-own-stars). If the map helps you, a star keeps it visible.

## Contents

- [Recently starred](#recently-starred)
- [Rising](#rising)
- [MCP & Tool Use](#mcp--tool-use) (11)
- [Agent Memory & Persistent Context](#agent-memory--persistent-context) (9)
- [RAG, Retrieval & Knowledge](#rag-retrieval--knowledge) (1)
- [Evaluation, Benchmarks & Testing](#evaluation-benchmarks--testing) (2)
- [Observability, LLMOps & FinOps](#observability-llmops--finops) (3)
- [AI Security, Safety & Governance](#ai-security-safety--governance) (9)
- [Generative Search, GEO & LLMO](#generative-search-geo--llmo) (3)
- [Prompt & Context Engineering](#prompt--context-engineering) (4)
- [AI Coding Agents & Skills](#ai-coding-agents--skills) (76)
- [Agent Frameworks & Orchestration](#agent-frameworks--orchestration) (22)
- [Inference, Serving & Model Routing](#inference-serving--model-routing) (8)
- [Models, Training & Fine-tuning](#models-training--fine-tuning) (3)
- [Vision, Voice & Generative Media](#vision-voice--generative-media) (15)
- [Data Engineering, Scraping & Analytics](#data-engineering-scraping--analytics) (5)
- [Automation, Browser Agents & Productivity](#automation-browser-agents--productivity) (18)
- [Frontend, Design & Generative UI](#frontend-design--generative-ui) (11)
- [Cloud, DevOps & Infrastructure](#cloud-devops--infrastructure) (3)
- [AI Apps & Chat Interfaces](#ai-apps--chat-interfaces) (6)
- [Learning, Papers & Awesome Lists](#learning-papers--awesome-lists) (6)
- [To Triage](#to-triage) (10)
- [Built by Alexandre](#built-by-alexandre) (18)
- [How it works](#how-it-works)
- [Use it for your own stars](#use-it-for-your-own-stars)
- [Suggest a project](#suggest-a-project)

## Recently starred

| Project | What it does | Stars | Category | Last push |
|:--|:--|--:|:--|:--|
| [**skyfall**](https://github.com/PycKamil/skyfall)<br><sub>PycKamil</sub> | A local-first macOS computer-use agent powered by Gemma and Apple Core AI. It understands your screen and proposes actions without sending data to the cloud.<br><sub>`computer-use` `ai` `swift` `neural`</sub> | 3.1k | Automation, Browser Agents & Productivity | 2026-12 |
| [**deepagents**](https://github.com/langchain-ai/deepagents)<br><sub>langchain-ai</sub> | The batteries-included agent harness.<br><sub>`langchain` `langgraph` `deepagents` `harness-engineering`</sub> | 32.3k | Agent Frameworks & Orchestration | 2026-12 |
| [**Seele-Video-Skills**](https://github.com/SeeleAI/Seele-Video-Skills)<br><sub>SeeleAI</sub> | Greybox Previz records 3D shot previews locally. The documented final render requires a Seele Workspace session.<br><sub>`video-generation` `previz` `film-production` `computer-graphics`</sub> | 2 | Vision, Voice & Generative Media | 2026-07 |
| [**treg**](https://github.com/superdesigndev/treg)<br><sub>superdesigndev</sub> | **Classification review needed.** OpenRouter for agent tools. Join community here: https://discord.gg/6mQYYfFMAn<br><sub>`mcp` `cli` `proxy` `agents`</sub> | 11.3k | MCP & Tool Use | 2026-12 |
| [**ai-panel**](https://github.com/ai-dashboad/ai-panel)<br><sub>ai-dashboad</sub> | Self-hosted API gateway with per-customer quotas and prepaid usage. It can switch providers before the first streaming event and accounts for partial output after an interruption.<br><sub>`ai-gateway` `llm-gateway` `self-hosted` `rate-limiting`</sub> | 65 | Inference, Serving & Model Routing | 2026-12 |
| [**gemini-skills**](https://github.com/google-gemini/gemini-skills)<br><sub>google-gemini</sub> | Skills for the Gemini API, SDK and model/agent interactions<br><sub>`skills` `gemini` `gemini-api`</sub> | 8.4k | AI Coding Agents & Skills | 2026-12 |
| [**cinetic**](https://github.com/Leonxlnx/cinetic)<br><sub>Leonxlnx</sub> | Cinematic launch films and motion design from code, directed by your coding agent.<br><sub>`claude-code` `agent-skills` `claude-skills` `remotion`</sub> | 14k | AI Coding Agents & Skills | 2026-12 |
| [**freefall**](https://github.com/walidboulanouar/freefall)<br><sub>walidboulanouar</sub> | **Classification review needed.** The #1 open-source alternative to OpenAI Skydive. Talk, it clicks. Voice + screen agent for macOS that works with any model.<br><sub>`mcp` `computer-use` `llm` `linux`</sub> | 45k | MCP & Tool Use | 2026-12 |
| [**datagouv-mcp**](https://github.com/datagouv/datagouv-mcp)<br><sub>datagouv</sub> | Official data.gouv.fr Model Context Protocol (MCP) server that allows AI chatbots to search, explore, and analyze datasets from the French national Open Data platform, directly through conversation.<br><sub>`mcp` `mcp-server` `opendata` `open-data`</sub> | 1.7k | MCP & Tool Use | 2026-12 |
| [**AutoFA**](https://github.com/NVIDIA/AutoFA)<br><sub>NVIDIA</sub> | Research preview: Diagnose known failure modes and uncover emerging ones in agent traces, building a reusable knowledge bank.<br><sub>`evaluation` `llm-evaluation` `python` `ai-agents`</sub> | 1k | Evaluation, Benchmarks & Testing | 2026-12 |

## Rising

Most stars gained over the last 30 days among starred projects.

| Project | What it does | Stars | Category | Last push |
|:--|:--|--:|:--|:--|
| [**rea**](https://github.com/morluto/rea)<br><sub>morluto</sub> | Reverse engineer anything, Reimagine everything. RE anything from app behavior down to native binaries.   Discord:                  https://discord.gg/reatools<br><sub>`claude-code` `agent-skills` `react` `mcp`</sub> | 512.2k <sub>+31.5k</sub> | AI Coding Agents & Skills | 2026-12 |
| [**skills**](https://github.com/mattpocock/skills)<br><sub>mattpocock</sub> | Skills for Real Engineers. Straight from my .agents directory. | 358.3k <sub>+24.2k</sub> | AI Coding Agents & Skills | 2026-12 |
| [**hyperframes**](https://github.com/heygen-com/hyperframes)<br><sub>heygen-com</sub> | Open-source AI video editor: edit your footage, create and remake any video with Claude Code, Codex or HyperFrames Studio app. Write HTML, render MP4. By HeyGen.<br><sub>`claude-code` `agent-skills` `video-generation` `mcp`</sub> | 114.7k <sub>+23.4k</sub> | AI Coding Agents & Skills | 2026-12 |
| [**ECC**](https://github.com/affaan-m/ECC)<br><sub>affaan-m</sub> | The agent harness performance optimization system. Skills, instincts, memory, security, and research-first development for Claude Code, Codex, Opencode, Cursor and beyond.<br><sub>`claude-code` `mcp` `productivity` `claude`</sub> | 330k <sub>+18.4k</sub> | AI Coding Agents & Skills | 2026-12 |
| [**VoiceStudio**](https://github.com/debpalash/VoiceStudio)<br><sub>debpalash</sub> | VoiceStudio is the open-source, fully-local ElevenLabs alternative — voice cloning, voice design, video dubbing, dictation, transcription & audiobook creation in 646 languages.<br><sub>`tts` `voice-ai` `transcription` `speech-to-text`</sub> | 136.3k <sub>+17.1k</sub> | Vision, Voice & Generative Media | 2026-12 |
| [**superpowers**](https://github.com/obra/superpowers)<br><sub>obra</sub> | An agentic skills framework & software development methodology that works.<br><sub>`skills` `coding` `ai` `obra`</sub> | 344.3k <sub>+16.3k</sub> | AI Coding Agents & Skills | 2026-12 |
| [**archify**](https://github.com/tt-a1i/archify)<br><sub>tt-a1i</sub> | Turn any idea, plan, or codebase into an interactive diagram or one-page answer: 10 diagram types, Architecture Diagnosis, Story video and PR walkthroughs. An Agent Skill for Claude Code, Codex, Cursor and more.<br><sub>`codex` `claude-code` `agent-skills` `claude-skills`</sub> | 114.5k <sub>+13.7k</sub> | AI Coding Agents & Skills | 2026-12 |
| [**impeccable**](https://github.com/pbakaus/impeccable)<br><sub>pbakaus</sub> | **Classification review needed.** The design vocabulary for your coding agent. Steer with polish and bolder, review with critique and audit, catch AI slop before it ships.<br><sub>`agent-skills` `design` `ai` `slop`</sub> | 131.5k <sub>+13.6k</sub> | AI Coding Agents & Skills | 2026-12 |
| [**deepseek-harness**](https://github.com/deepseek-ai/deepseek-harness)<br><sub>deepseek-ai</sub> | DeepSeek Harness: Everything is a Plugin.<br><sub>`dsh` `cordis` `ai-agents` `dsh-plugin`</sub> | 301k <sub>+13k</sub> | AI Coding Agents & Skills | 2026-12 |
| [**phonebox**](https://github.com/ersinkoc/phonebox)<br><sub>ersinkoc</sub> | Turn an old Android phone into a desk panel and touch control deck for Windows, Linux and macOS: over 160 widgets and 35 templates for PC stats, AI coding quotas and sessions, media, smart home and automation, in 25 languages. USB or paired Wi-Fi; no root, no account, no cloud.<br><sub>`codex` `ai-coding` `claude-code` `mqtt`</sub> | 20.1k <sub>+12.6k</sub> | AI Coding Agents & Skills | 2026-12 |

## MCP & Tool Use

Model Context Protocol servers, clients, gateways and function-calling infrastructure.

| Project | What it does | Stars | Language | Last push |
|:--|:--|--:|:--|:--|
| [**chrome-devtools-mcp**](https://github.com/ChromeDevTools/chrome-devtools-mcp)<br><sub>ChromeDevTools</sub> | Chrome DevTools for coding agents<br><sub>`mcp` `mcp-server` `puppeteer` `chrome`</sub> | 64.8k <sub>+5.2k</sub> | TypeScript | 2026-12 |
| [**freefall**](https://github.com/walidboulanouar/freefall)<br><sub>walidboulanouar</sub> | **Classification review needed.** The #1 open-source alternative to OpenAI Skydive. Talk, it clicks. Voice + screen agent for macOS that works with any model.<br><sub>`mcp` `computer-use` `llm` `linux`</sub> | 45k | Python | 2026-12 |
| [**OpenBot**](https://github.com/CopilotKit/OpenBot)<br><sub>CopilotKit</sub> | **Classification review needed.** The open, self-hostable alternative to closed AI bots. Production-ready, fully customizable, and plugs into every stack: any agent, any model, any tool.<br><sub>`mcp` `browser-automation` `generative-ui` `ag-ui`</sub> | 16.9k <sub>+3.1k</sub> | TypeScript | 2026-12 |
| [**f-ck_data_brokers**](https://github.com/gary23w/f-ck_data_brokers)<br><sub>gary23w</sub> | f*ck_data_brokers.py is a free, open-source Python script that sends opt-out and deletion requests to data brokers on your behalf.<br><sub>`mcp` `mcp-server` `model-context-protocol` `privacy`</sub> | 12.2k | Python | 2026-12 |
| [**treg**](https://github.com/superdesigndev/treg)<br><sub>superdesigndev</sub> | **Classification review needed.** OpenRouter for agent tools. Join community here: https://discord.gg/6mQYYfFMAn<br><sub>`mcp` `cli` `proxy` `agents`</sub> | 11.3k | Python | 2026-12 |
| [**openshorts**](https://github.com/mutonby/openshorts)<br><sub>mutonby</sub> | **Classification review needed.** Open source AI clip generator: turns long videos into viral 9:16 shorts with AI moment detection, face tracking, subtitles and dubbing. Self-host free with Docker (MIT), or use the cloud with GPU speed from $12/mo. MCP server and API for AI agents.<br><sub>`mcp-server` `agent-skills` `video-generation` `self-hosted`</sub> | 10.9k <sub>+903</sub> | Python | 2026-12 |
| [**bla**](https://github.com/qybaihe/bla)<br><sub>qybaihe</sub> | **Classification review needed.** 🛡️ BLA (bla-agents / Blind LLM Agents) — Open-source Blue Defense MCP server & CLI protecting JS/TS, Electron ASAR, WASM, Python, Native Binaries, SQLite, GGUF/Safetensors & Android DEX against AI reverse-engineering agents (REA).<br><sub>`mcp` `mcp-server` `codex` `claude-code`</sub> | 9.3k <sub>+2.3k</sub> | TypeScript | 2026-12 |
| [**mcp**](https://github.com/google/mcp)<br><sub>google</sub> | Google 💚 MCP | 4.8k |  | 2026-12 |
| [**fli**](https://github.com/punitarani/fli)<br><sub>punitarani</sub> | Google Flights MCP, CLI and Python Library<br><sub>`mcp` `mcp-server` `api` `flights-api`</sub> | 3.7k <sub>+187</sub> | Python | 2026-11 |
| [**datagouv-mcp**](https://github.com/datagouv/datagouv-mcp)<br><sub>datagouv</sub> | Official data.gouv.fr Model Context Protocol (MCP) server that allows AI chatbots to search, explore, and analyze datasets from the French national Open Data platform, directly through conversation.<br><sub>`mcp` `mcp-server` `opendata` `open-data`</sub> | 1.7k | Python | 2026-12 |
| [**wordpress-mcp**](https://github.com/Automattic/wordpress-mcp)<br><sub>Automattic</sub> | **Archived.** WordPress MCP — This repository will be deprecated as stable releases of mcp-adapter become available. Please use https://github.com/WordPress/mcp-adapter for ongoing development and support. | 947 <sub>+1</sub> | PHP | 2026-09 |

## Agent Memory & Persistent Context

Long-term memory layers, persistent context across sessions and knowledge stores for agents.

| Project | What it does | Stars | Language | Last push |
|:--|:--|--:|:--|:--|
| [**claude-mem**](https://github.com/thedotmack/claude-mem)<br><sub>thedotmack</sub> | Persistent Context Across Sessions for Every Agent –  Captures everything your agent does during sessions, compresses it with AI, and injects relevant context back into future sessions. Works with Claude Code, OpenClaw, Codex, Gemini, Hermes, Copilot, OpenCode + More<br><sub>`mem0` `long-term-memory` `claude-code` `claude-skills`</sub> | 124.3k <sub>+4.1k</sub> | TypeScript | 2026-12 |
| [**MiroFish**](https://github.com/666ghj/MiroFish)<br><sub>666ghj</sub> | **Classification review needed.** A Simple and Universal Swarm Intelligence Engine, Predicting Anything. 简洁通用的群体智能引擎，预测万物<br><sub>`agent-memory` `knowledge-graph` `llms` `python3`</sub> | 88.9k <sub>+2k</sub> | Python | 2026-10 |
| [**OpenViking**](https://github.com/volcengine/OpenViking)<br><sub>volcengine</sub> | Self-evolving Context Database for AI Agents. Unify Agent Memory, Knowledge RAG and Skills.<br><sub>`memory` `agent-memory` `knowledge-base` `memory-management`</sub> | 44.1k <sub>+1.2k</sub> | Python | 2026-12 |
| [**supermemory**](https://github.com/supermemoryai/supermemory)<br><sub>supermemoryai</sub> | Memory and context engine + app that is extremely fast, scalable, and can be run fully locally. The Memory API for the AI era.<br><sub>`memory` `agent-memory` `tailwindcss` `vite`</sub> | 32.3k <sub>+454</sub> | TypeScript | 2026-12 |
| [**TencentDB-Agent-Memory**](https://github.com/TencentCloud/TencentDB-Agent-Memory)<br><sub>TencentCloud</sub> | TencentDB Agent Memory is a team-level memory hub for AI Agents — turning conversations, docs, and code into four reusable memory assets (Chat Memory, Skill, LLM-Wiki, Code-Graph) that are governed, shared, and equipped across agents and frameworks.<br><sub>`memory` `long-term-memory` `embedding` `vector-search`</sub> | 31.7k <sub>+470</sub> | TypeScript | 2026-12 |
| [**agentmemory**](https://github.com/rohitg00/agentmemory)<br><sub>rohitg00</sub> | #1 Persistent memory for AI coding agents based on real-world benchmarks<br><sub>`memory` `codex` `copilot` `claude`</sub> | 31.1k <sub>+522</sub> | TypeScript | 2026-12 |
| [**memsearch**](https://github.com/zilliztech/memsearch)<br><sub>zilliztech</sub> | A persistent, unified memory layer for all your AI agents (e.g. Claude Code, Codex, DSH), backed by Markdown and Milvus.<br><sub>`memory` `agent-memory` `rag` `milvus`</sub> | 3.1k <sub>+167</sub> | Python | 2026-12 |
| [**google-memorybank-plugin**](https://github.com/Shubhamsaboo/google-memorybank-plugin)<br><sub>Shubhamsaboo</sub> | Vertex AI Memory Bank Plugin for OpenClaw | 168 <sub>+1</sub> | TypeScript | 2026-10 |
| [**hyperconsciousness**](https://github.com/louis030195/hyperconsciousness)<br><sub>louis030195</sub> | iCloud for agents. An encrypted, permissioned knowledge layer for humans and agents. | 10 | Rust | 2026-12 |

## RAG, Retrieval & Knowledge

Retrieval-augmented generation, vector search, document parsing, embeddings and knowledge graphs.

| Project | What it does | Stars | Language | Last push |
|:--|:--|--:|:--|:--|
| [**onyx**](https://github.com/onyx-dot-app/onyx)<br><sub>onyx-dot-app</sub> | Open Source AI Platform - AI Chat with advanced features that works with every LLM<br><sub>`rag` `vector-search` `information-retrieval` `llm-ui`</sub> | 33.9k <sub>+365</sub> | Python | 2026-12 |

## Evaluation, Benchmarks & Testing

LLM and agent evaluation, LLM-as-a-judge, benchmarks, regression testing and red teaming harnesses.

| Project | What it does | Stars | Language | Last push |
|:--|:--|--:|:--|:--|
| [**AutoFA**](https://github.com/NVIDIA/AutoFA)<br><sub>NVIDIA</sub> | Research preview: Diagnose known failure modes and uncover emerging ones in agent traces, building a reusable knowledge bank.<br><sub>`evaluation` `llm-evaluation` `python` `ai-agents`</sub> | 1k | Python | 2026-12 |
| [**overmind**](https://github.com/overmind-core/overmind)<br><sub>overmind-core</sub> | **Classification review needed.** The platform for continuously improving AI agents.<br><sub>`evals` `llm-evaluation` `llmops` `observability`</sub> | 829 <sub>+38</sub> | Python | 2026-12 |

## Observability, LLMOps & FinOps

Tracing, monitoring, cost tracking and operations for LLM applications and agents in production.

| Project | What it does | Stars | Language | Last push |
|:--|:--|--:|:--|:--|
| [**grafana**](https://github.com/grafana/grafana)<br><sub>grafana</sub> | The open and composable observability and data visualization platform. Visualize metrics, logs, and traces from multiple sources like Prometheus, Loki, Elasticsearch, InfluxDB, Postgres and many more.<br><sub>`grafana` `monitoring` `prometheus` `data-visualization`</sub> | 78.6k <sub>+371</sub> | Go | 2026-12 |
| [**loki**](https://github.com/grafana/loki)<br><sub>grafana</sub> | Like Prometheus, but for logs.<br><sub>`grafana` `prometheus` `loki` `logging`</sub> | 29.7k <sub>+429</sub> | Go | 2026-12 |
| [**librechat-prom-exporter**](https://github.com/rubentalstra/librechat-prom-exporter)<br><sub>rubentalstra</sub> | A lightweight Node.js service built with Express, Mongoose, and prom-client that collects metrics from your LibreChat MongoDB database and exposes them on a "/metrics" endpoint for Prometheus scraping. Easily integrate with Grafana dashboards for comprehensive monitoring and visualization.<br><sub>`prometheus` `librechat` `exporter`</sub> | 36 | MDX | 2026-12 |

## AI Security, Safety & Governance

Guardrails, prompt-injection defense, agent security scanning, privacy and AI governance or compliance.

| Project | What it does | Stars | Language | Last push |
|:--|:--|--:|:--|:--|
| [**strix**](https://github.com/usestrix/strix)<br><sub>usestrix</sub> | Open-source AI penetration testing tool to find and fix your app’s vulnerabilities.<br><sub>`security` `ai-security` `llm-security` `cybersecurity`</sub> | 82.5k <sub>+4.6k</sub> | Python | 2026-12 |
| [**shannon**](https://github.com/KeygraphHQ/shannon)<br><sub>KeygraphHQ</sub> | Shannon is an AI pentester for web applications and APIs. It analyzes your source code, identifies attack vectors, and executes real exploits to prove vulnerabilities before they reach production.<br><sub>`appsec` `security` `pentesting` `ai-security`</sub> | 55.3k <sub>+2.9k</sub> | TypeScript | 2026-12 |
| [**SkillSpector**](https://github.com/NVIDIA/SkillSpector)<br><sub>NVIDIA</sub> | **Classification review needed.** Security scanner for AI agent skills. Detect vulnerabilities, malicious patterns, security risks, prompt injection, data exfiltration, and supply-chain risks in Claude Code, Codex, and MCP skills before you install them.<br><sub>`ai-security` `security-tools` `prompt-injection` `claude-code`</sub> | 30.8k <sub>+2.9k</sub> | Python | 2026-12 |
| [**semgrep**](https://github.com/semgrep/semgrep)<br><sub>semgrep</sub> | Lightweight static analysis for many languages. Find bug variants with patterns that look like source code.<br><sub>`sast` `static-analysis` `c` `go`</sub> | 18.5k <sub>+528</sub> | C | 2026-12 |
| [**tpotce**](https://github.com/telekom-security/tpotce)<br><sub>telekom-security</sub> | **Classification review needed.** 🍯 T-Pot - The All In One Multi Honeypot Platform 🐝<br><sub>`security` `docker` `elk` `t-pot`</sub> | 9.9k <sub>+129</sub> | Shell | 2026-12 |
| [**agent-governance-toolkit**](https://github.com/microsoft/agent-governance-toolkit)<br><sub>microsoft</sub> | AI Agent Governance Toolkit — Policy enforcement, zero-trust identity, execution sandboxing, and reliability engineering for autonomous AI agents. Covers 10/10 OWASP Agentic Top 10.<br><sub>`security` `ai-safety` `compliance` `governance`</sub> | 6.9k <sub>+248</sub> | Python | 2026-12 |
| [**agentic-attack-detections**](https://github.com/ThreatDefence/agentic-attack-detections)<br><sub>ThreatDefence</sub> | **Classification review needed.** Detection rules, IOCs and randomized cloud decoys for AI agent attack frameworks: ARTEX, Cairn, PentAGI, HexStrike, CyberStrikeAI, Strix, Hermes Agent, Agent Zero, RedAmon, Xalgorix, Pentest Swarm AI. KQL for Sentinel and Defender XDR, Sigma, Suricata, Zeek, YARA, Splunk, Elastic, STIX 2.1. Decoys span Entra ID, M365, Azure and AWS.<br><sub>`ai-security` `llm-security` `agentic-ai` `ioc`</sub> | 2.5k <sub>+1.7k</sub> | Python | 2026-12 |
| [**agentshield**](https://github.com/affaan-m/agentshield)<br><sub>affaan-m</sub> | AI agent security scanner. Detect vulnerabilities in agent configurations, MCP servers, and tool permissions. Available as CLI, GitHub Action, ECC plugin, and GitHub App integration. 🛡️<br><sub>`security` `mcp` `claude-code` `opus`</sub> | 1.6k <sub>+118</sub> | TypeScript | 2026-10 |
| [**claude-security-audit**](https://github.com/VicKayro/claude-security-audit)<br><sub>VicKayro</sub> | Skill Claude Code pour audit de sécurité complet (OWASP Top 10, CWE/CVE, headers, auth, paywall, infra) | 82 |  | 2026-03 |

## Generative Search, GEO & LLMO

Visibility in AI answers: generative engine optimization, AI search monitoring and SEO for LLMs.

| Project | What it does | Stars | Language | Last push |
|:--|:--|--:|:--|:--|
| [**claude-seo**](https://github.com/AgriciDaniel/claude-seo)<br><sub>AgriciDaniel</sub> | Universal SEO skill for Claude Code. 30 sub-skills + 20 sub-agents covering technical SEO, E-E-A-T, schema, GEO/AEO, agent readiness (Lighthouse Agentic Browsing, WebMCP, llms.txt), backlinks, local SEO, e-commerce, international SEO, Google APIs, and PDF/HTML/Excel reporting. 8 optional extensions for live SEO data.<br><sub>`seo` `claude-code` `ai` `ai-seo`</sub> | 37k <sub>+4.2k</sub> | Python | 2026-12 |
| [**open-seo**](https://github.com/every-app/open-seo)<br><sub>every-app</sub> | Open source alternative to Semrush and Ahrefs<br><sub>`seo` `mcp` `seo-agent` `seo-audit`</sub> | 31.5k <sub>+2.5k</sub> | TypeScript | 2026-12 |
| [**Citatra**](https://github.com/Citatra/Citatra)<br><sub>Citatra</sub> | Citatra is an open-source platform for AEO/GEO. Designed for marketers and SEO professionals, it helps you monitor competitors, analyze backlinks, and gain actionable intelligence to optimize your visibility on AI search.<br><sub>`aeo` `geo` `ai` `ai-analytics`</sub> | 16 | TypeScript | 2026-02 |

## Prompt & Context Engineering

Prompt design and optimization, context engineering, structured outputs and instruction profiling.

| Project | What it does | Stars | Language | Last push |
|:--|:--|--:|:--|:--|
| [**headroom**](https://github.com/headroomlabs-ai/headroom)<br><sub>headroomlabs-ai</sub> | **Classification review needed.** Compress tool outputs, logs, files, and RAG chunks before they reach the LLM. 20% fewer tokens for coding agents, 60-95% fewer tokens for JSON, same answers. Library, proxy, MCP server.<br><sub>`prompt-engineering` `context-engineering` `langchain` `mcp`</sub> | 82.7k <sub>+1.7k</sub> | Python | 2026-12 |
| [**system_prompts_leaks**](https://github.com/asgeirtj/system_prompts_leaks)<br><sub>asgeirtj</sub> | Leaked system prompts of ChatGPT, Claude, Gemini and more. The hidden system prompt of every popular chatbot, in full, every version since May 2025. Also Anthropic Claude Code, OpenAI Codex, Google Antigravity, xAI Grok, Meta Muse, Moonshot Kimi, Alibaba Qwen, Z.ai GLM ZCode, MiniMax, Cursor, Perplexity, DeepSeek and 30+ others. Updated daily.<br><sub>`prompt` `system-prompts` `prompt-engineering` `codex`</sub> | 75.4k <sub>+2.6k</sub> | JavaScript | 2026-12 |
| [**awesome-nano-banana-pro-prompts**](https://github.com/YouMind-OpenLab/awesome-nano-banana-pro-prompts)<br><sub>YouMind-OpenLab</sub> | **Classification review needed.** 🍌 World's largest Nano Banana Pro prompt library — 10,000+ curated prompts with preview images, 16 languages. Google Gemini AI image generation. Free & open source.<br><sub>`prompts` `prompt-engineering` `awesome` `awesome-list`</sub> | 14.2k <sub>+289</sub> | TypeScript | 2026-11 |
| [**gsd-core**](https://github.com/open-gsd/gsd-core)<br><sub>open-gsd</sub> | Spec-driven workflow that takes AI coding agents from plan to verified ship. Claude Code and other runtimes.<br><sub>`context-engineering` `claude-code` `meta-prompting` `spec-driven-development`</sub> | 12.6k <sub>+756</sub> | JavaScript | 2026-12 |

## AI Coding Agents & Skills

Coding agents, IDE copilots, agent skills, plugins and harness tooling for Claude Code, Codex, Cursor and peers.

| Project | What it does | Stars | Language | Last push |
|:--|:--|--:|:--|:--|
| [**rea**](https://github.com/morluto/rea)<br><sub>morluto</sub> | Reverse engineer anything, Reimagine everything. RE anything from app behavior down to native binaries.   Discord:                  https://discord.gg/reatools<br><sub>`claude-code` `agent-skills` `react` `mcp`</sub> | 512.2k <sub>+31.5k</sub> | TypeScript | 2026-12 |
| [**skills**](https://github.com/mattpocock/skills)<br><sub>mattpocock</sub> | Skills for Real Engineers. Straight from my .agents directory. | 358.3k <sub>+24.2k</sub> | Shell | 2026-12 |
| [**superpowers**](https://github.com/obra/superpowers)<br><sub>obra</sub> | An agentic skills framework & software development methodology that works.<br><sub>`skills` `coding` `ai` `obra`</sub> | 344.3k <sub>+16.3k</sub> | Shell | 2026-12 |
| [**ECC**](https://github.com/affaan-m/ECC)<br><sub>affaan-m</sub> | The agent harness performance optimization system. Skills, instincts, memory, security, and research-first development for Claude Code, Codex, Opencode, Cursor and beyond.<br><sub>`claude-code` `mcp` `productivity` `claude`</sub> | 330k <sub>+18.4k</sub> | JavaScript | 2026-12 |
| [**deepseek-harness**](https://github.com/deepseek-ai/deepseek-harness)<br><sub>deepseek-ai</sub> | DeepSeek Harness: Everything is a Plugin.<br><sub>`dsh` `cordis` `ai-agents` `dsh-plugin`</sub> | 301k <sub>+13k</sub> | TypeScript | 2026-12 |
| [**hermes-agent**](https://github.com/NousResearch/hermes-agent)<br><sub>NousResearch</sub> | The agent that grows with you<br><sub>`codex` `claude-code` `claude` `ai-agent`</sub> | 276.6k <sub>+10k</sub> | Python | 2026-12 |
| [**graphify**](https://github.com/Graphify-Labs/graphify)<br><sub>Graphify-Labs</sub> | Turn any codebase, with its docs, SQL schemas, configs, and PDFs, into a queryable knowledge graph. A /graphify skill for Claude Code, Cursor, Codex, and Gemini CLI: local deterministic AST parsing, every edge explained, no vector store.<br><sub>`codex` `skills` `claude-code` `rag`</sub> | 165.4k <sub>+11.3k</sub> | Python | 2026-12 |
| [**spec-kit**](https://github.com/github/spec-kit)<br><sub>github</sub> | 💫 Toolkit to help you get started with SDD or any other process!<br><sub>`copilot` `ai` `prd` `spec`</sub> | 157.2k <sub>+5.1k</sub> | Python | 2026-12 |
| [**gstack**](https://github.com/garrytan/gstack)<br><sub>garrytan</sub> | Ship agent-written code you can trust: review, QA, a destructive-command guard and PRs that carry their own evidence, for Claude Code and other coding agents.<br><sub>`codex` `claude-code` `code-review` `agent-skills`</sub> | 146k <sub>+3.2k</sub> | TypeScript | 2026-12 |
| [**taste-skill**](https://github.com/Leonxlnx/taste-skill)<br><sub>Leonxlnx</sub> | Agent skills that give coding agents taste: art direction, reference images and a browser check instead of generic AI pages<br><sub>`codex` `claude-code` `agent-skills` `frontend`</sub> | 134.1k <sub>+11.8k</sub> | JavaScript | 2026-12 |
| [**impeccable**](https://github.com/pbakaus/impeccable)<br><sub>pbakaus</sub> | **Classification review needed.** The design vocabulary for your coding agent. Steer with polish and bolder, review with critique and audit, catch AI slop before it ships.<br><sub>`agent-skills` `design` `ai` `slop`</sub> | 131.5k <sub>+13.6k</sub> | Rust | 2026-12 |
| [**agent-skills**](https://github.com/addyosmani/agent-skills)<br><sub>addyosmani</sub> | Production-grade engineering skills for AI coding agents.<br><sub>`codex` `skills` `claude-code` `agent-skills`</sub> | 126.9k <sub>+6.2k</sub> | JavaScript | 2026-12 |
| [**paperclip**](https://github.com/paperclipai/paperclip)<br><sub>paperclipai</sub> | The open-source app everyone uses to manage agents at work<br><sub>`codex` `claude-code` `agent-skills` `claude-skills`</sub> | 124.7k <sub>+7.2k</sub> | TypeScript | 2026-12 |
| [**hyperframes**](https://github.com/heygen-com/hyperframes)<br><sub>heygen-com</sub> | Open-source AI video editor: edit your footage, create and remake any video with Claude Code, Codex or HyperFrames Studio app. Write HTML, render MP4. By HeyGen.<br><sub>`claude-code` `agent-skills` `video-generation` `mcp`</sub> | 114.7k <sub>+23.4k</sub> | TypeScript | 2026-12 |
| [**archify**](https://github.com/tt-a1i/archify)<br><sub>tt-a1i</sub> | Turn any idea, plan, or codebase into an interactive diagram or one-page answer: 10 diagram types, Architecture Diagnosis, Story video and PR walkthroughs. An Agent Skill for Claude Code, Codex, Cursor and more.<br><sub>`codex` `claude-code` `agent-skills` `claude-skills`</sub> | 114.5k <sub>+13.7k</sub> | JavaScript | 2026-12 |
| [**t3code**](https://github.com/pingdotgg/t3code)<br><sub>pingdotgg</sub> | The best way to control Claude Code, Codex and more from any computer or phone<br><sub>`claude-code` `vibe-coding` `claude` `ai`</sub> | 113.7k | TypeScript | 2026-12 |
| [**security-audit-skill**](https://github.com/cloudflare/security-audit-skill)<br><sub>cloudflare</sub> | **Classification review needed.** A coding-agent skill for multi-phase security audits with independently verified, machine-readable findings | 90.5k <sub>+11.4k</sub> | JavaScript | 2026-12 |
| [**last30days-skill**](https://github.com/mvanhorn/last30days-skill)<br><sub>mvanhorn</sub> | The #1 agentic social search engine. AI agent skill that researches any topic across Reddit, X, YouTube, TikTok, HN, Polymarket & 15+ sources.<br><sub>`codex` `agent-skills` `claude-skills` `claude-code-plugin`</sub> | 88k <sub>+11.8k</sub> | Python | 2026-12 |
| [**humanizer**](https://github.com/blader/humanizer)<br><sub>blader</sub> | Agent skill that removes signs of AI-generated writing from text<br><sub>`codex` `claude-code` `agent-skills` `prompt-engineering`</sub> | 84.8k <sub>+10.6k</sub> | Python | 2026-12 |
| [**awesome-claude-skills**](https://github.com/ComposioHQ/awesome-claude-skills)<br><sub>ComposioHQ</sub> | A curated list of awesome Claude Skills, resources, and tools for customizing Claude AI workflows<br><sub>`codex` `skill` `gemini-cli` `claude-code`</sub> | 82.3k <sub>+1.9k</sub> | Python | 2026-09 |

<details><summary>56 more in AI Coding Agents & Skills</summary>

| Project | What it does | Stars | Language | Last push |
|:--|:--|--:|:--|:--|
| [**free-claude-code**](https://github.com/Alishahryar1/free-claude-code)<br><sub>Alishahryar1</sub> | Use Claude Code, Codex, Antigravity, VSCode, Pi, and OpenCode (and 6 other harnesses) for free (1.3B+ free tokens) from your terminal, app, IDE, or phone, and now from the browser with native browser sessions (multi-harness + multi-model) like OpenClaw (voice supported + ToS friendly) | 82.3k <sub>+8.8k</sub> | Python | 2026-12 |
| [**claude-code-best-practice**](https://github.com/shanraisshan/claude-code-best-practice)<br><sub>shanraisshan</sub> | from vibe coding to agentic engineering - practice makes claude perfect<br><sub>`claude-code` `vibe-coding` `agentic-ai` `context-engineering`</sub> | 76.3k <sub>+6.8k</sub> | HTML | 2026-12 |
| [**hallmark**](https://github.com/Nutlope/hallmark)<br><sub>Nutlope</sub> | Anti-AI-slop design skill for Claude Code, Cursor, and Codex. | 73k <sub>+11.1k</sub> | CSS | 2026-11 |
| [**skills**](https://github.com/emilkowalski/skills)<br><sub>emilkowalski</sub> | Skills for Designers and Engineers.<br><sub>`codex` `claude-code` `agent-skills` `cursor`</sub> | 68.6k <sub>+8.2k</sub> | Markdown | 2026-12 |
| [**i-have-adhd**](https://github.com/ayghri/i-have-adhd)<br><sub>ayghri</sub> | A skill to stop your coding agent from burying the answer. ADHD-friendly output.<br><sub>`claude-skills` `claude-code-plugin` `productivity` `developer-tools`</sub> | 67.9k <sub>+5.2k</sub> | Python | 2026-12 |
| [**open-code-review**](https://github.com/alibaba/open-code-review)<br><sub>alibaba</sub> | Secure, fast, efficient, battle-tested at Alibaba's scale. Hybrid architecture code review tool: deterministic pipelines + LLM Agent, precise line-level comments, built-in multi-language ruleset (NPE, thread-safety, XSS, SQL injection), OpenAI & Anthropic compatible.<br><sub>`code-review` `agent-skills` `agent` `harness`</sub> | 62.1k <sub>+5.3k</sub> | Go | 2026-12 |
| [**awesome-claude-code**](https://github.com/hesreallyhim/awesome-claude-code)<br><sub>hesreallyhim</sub> | A hand-picked collection of the finest of resources for the most awesome of agents, Claude Code, the undisputed champion of coding companions, from the unstoppable team at Anthropic PBC (no affiliation). A delectable showcase of top tier skills, ambidextrous agents, scintillating status lines, top notch developer tooling, and also we have plugins<br><sub>`claude-code` `agent-skills` `coding-agent` `coding-agents`</sub> | 60.9k <sub>+1.9k</sub> | Python | 2026-12 |
| [**obsidian-skills**](https://github.com/obsidianmd/obsidian-skills)<br><sub>obsidianmd</sub> | Teach your agent to use Obsidian and open formats including Markdown, Bases, JSON Canvas.<br><sub>`codex` `skills` `claude-code` `claude-skills`</sub> | 60k <sub>+5.8k</sub> | Shell | 2026-12 |
| [**herdr**](https://github.com/herdrdev/herdr)<br><sub>herdrdev</sub> | the runtime your coding agents live on<br><sub>`codex` `claude-code` `coding-agents` `cli`</sub> | 56.6k <sub>+3.4k</sub> | Rust | 2026-12 |
| [**reverse-skill**](https://github.com/zhaoxuya520/reverse-skill)<br><sub>zhaoxuya520</sub> | Reverse Engineering / Authorized Penetration Testing / Security Research Skill Router Pack AI-powered routing + On-demand toolchain bootstrapping + Self-evolving knowledge base  Supports Claude Code, Kiro, Cursor, Cline, and other AI coding clients 逆向/渗透/安全技能路由包 - AI 自动路由 + 按需自举工具链 + 自动进化经验库 \| 支持 Claude Code / Kiro / Cursor / Cline 等代码 AI 客户端 | 46.9k <sub>+1.6k</sub> | PowerShell | 2026-12 |
| [**skills**](https://github.com/vercel-labs/skills)<br><sub>vercel-labs</sub> | The open agent skills tool - npx skills | 45.3k <sub>+4.2k</sub> | TypeScript | 2026-12 |
| [**agents**](https://github.com/wshobson/agents)<br><sub>wshobson</sub> | Marketplace of plugins, agents, skills, and commands for Claude Code, Codex, Cursor, OpenCode, Antigravity, GitHub Copilot, and Pi, written once in Markdown and adapted to each tool by generators with validation and evals.<br><sub>`codex` `claude-code` `code-review` `agent-skills`</sub> | 44.2k <sub>+1.2k</sub> | Python | 2026-12 |
| [**Anthropic-Cybersecurity-Skills**](https://github.com/mukul975/Anthropic-Cybersecurity-Skills)<br><sub>mukul975</sub> | **Classification review needed.** 817 structured cybersecurity skills for AI agents · Mapped to 6 frameworks: MITRE ATT&CK, NIST CSF 2.0, MITRE ATLAS, D3FEND, NIST AI RMF & MITRE F3 (Fight Fraud) · agentskills.io standard · Works with Claude Code, GitHub Copilot, Codex CLI, Cursor, Gemini CLI & 20+ platforms · 29 security domains · Apache 2.0<br><sub>`claude-code` `security` `cybersecurity` `mcp`</sub> | 38.2k <sub>+1.4k</sub> | Python | 2026-12 |
| [**anatomy**](https://github.com/wheresryan22/anatomy)<br><sub>wheresryan22</sub> | **Classification review needed.** An agent skill for creating detailed, interactive isometric illustrations of real-world machines and complex systems. Generates polished SVGs with optional WebGL shaders and 3D effects.<br><sub>`svg` `agent-skill` `open-source` `vizualization`</sub> | 33.2k | JavaScript | 2026-10 |
| [**modern-web-guidance**](https://github.com/GoogleChrome/modern-web-guidance)<br><sub>GoogleChrome</sub> | **Classification review needed.** Keep your coding agent up to date with the latest web best practices | 31.9k <sub>+4.9k</sub> |  | 2026-12 |
| [**ego-lite**](https://github.com/citrolabs/ego-lite)<br><sub>citrolabs</sub> | The fastest browser for AI agents to run browser automation, built for sharing your logged-in browser state with your AI agents, like Codex or Claude Code, without disturbing you. Zero cost, zero config.<br><sub>`codex` `skills` `claude-code` `agent-skills`</sub> | 30k <sub>+5.2k</sub> | JavaScript | 2026-12 |
| [**cmux**](https://github.com/manaflow-ai/cmux)<br><sub>manaflow-ai</sub> | Open source Ghostty-based macOS terminal with vertical tabs and notifications for AI coding agents. Built for multitasking, organization, and programmability.<br><sub>`codex` `claude-code` `coding-agents` `cli`</sub> | 29.3k <sub>+344</sub> | Swift | 2026-12 |
| [**paseo**](https://github.com/getpaseo/paseo)<br><sub>getpaseo</sub> | Orchestrate multiple coding agents from desktop and mobile<br><sub>`codex` `copilot` `claude-code` `orchestration`</sub> | 29k | TypeScript | 2026-12 |
| [**claude-task-master**](https://github.com/eyaltoledano/claude-task-master)<br><sub>eyaltoledano</sub> | An AI-powered task-management system you can drop into Cursor, Lovable, Windsurf, Roo, and others.<br><sub>`cursor` `windsurf` `ai` `tasks`</sub> | 28.7k <sub>+104</sub> | JavaScript | 2026-12 |
| [**skills**](https://github.com/google/skills)<br><sub>google</sub> | Agent Skills for Google products and technologies<br><sub>`skills` `google` `googlecloud`</sub> | 27.8k <sub>+3k</sub> | Python | 2026-12 |
| [**brag**](https://github.com/latent-spaces/brag)<br><sub>latent-spaces</sub> | You built it. Now brag. Turn the project you just created into a short, shareable launch video with one command.<br><sub>`claude-code` `agent-skills` `claude-skills` `video-generation`</sub> | 25k <sub>+2.2k</sub> | Python | 2026-12 |
| [**notebooklm-py**](https://github.com/teng-lin/notebooklm-py)<br><sub>teng-lin</sub> | Unofficial Python API and agentic skill for Google Gemini Notebook. Full programmatic access to Gemini Notebook's features—including capabilities the web UI doesn't expose—via Python, CLI, and AI agents like Claude Code, Codex, and OpenClaw.<br><sub>`skills` `claude-skills` `sdk` `python`</sub> | 20.7k <sub>+259</sub> | Python | 2026-12 |
| [**phonebox**](https://github.com/ersinkoc/phonebox)<br><sub>ersinkoc</sub> | Turn an old Android phone into a desk panel and touch control deck for Windows, Linux and macOS: over 160 widgets and 35 templates for PC stats, AI coding quotas and sessions, media, smart home and automation, in 25 languages. USB or paired Wi-Fi; no root, no account, no cloud.<br><sub>`codex` `ai-coding` `claude-code` `mqtt`</sub> | 20.1k <sub>+12.6k</sub> | JavaScript | 2026-12 |
| [**stop-slop**](https://github.com/hardikpandya/stop-slop)<br><sub>hardikpandya</sub> | **Classification review needed.** A skill file for removing AI tells from prose | 19.9k <sub>+602</sub> |  | 2026-03 |
| [**openbot**](https://github.com/openbot-hub/openbot)<br><sub>openbot-hub</sub> | OpenBot — Run a team of AI agents on your computer. Bring Codex, Claude Code, Gemini and Grok together in one local-first desktop workspace.<br><sub>`codex` `bun` `macos` `solidjs`</sub> | 19.7k | TypeScript | 2026-12 |
| [**openwiki**](https://github.com/langchain-ai/openwiki)<br><sub>langchain-ai</sub> | OpenWiki is a CLI that writes and maintains agent documentation for your codebase. | 18.5k <sub>+325</sub> | TypeScript | 2026-12 |
| [**cinetic**](https://github.com/Leonxlnx/cinetic)<br><sub>Leonxlnx</sub> | Cinematic launch films and motion design from code, directed by your coding agent.<br><sub>`claude-code` `agent-skills` `claude-skills` `remotion`</sub> | 14k | TypeScript | 2026-12 |
| [**MiMo-Code**](https://github.com/XiaomiMiMo/MiMo-Code)<br><sub>XiaomiMiMo</sub> | MiMo Code: Where Models and Agents Co-Evolve<br><sub>`cli` `ai` `mimo` `ai-agents`</sub> | 13.8k <sub>+5</sub> | TypeScript | 2026-12 |
| [**loop-engineering**](https://github.com/cobusgreyling/loop-engineering)<br><sub>cobusgreyling</sub> | Practical patterns, starters & CLI tools for loop engineering with AI coding agents. Design systems that prompt and orchestrate agents (inspired by Addy Osmani and Boris Cherny). Includes loop-audit, loop-init, loop-cost.<br><sub>`codex` `ai-coding` `claude-code` `coding-agents`</sub> | 12k <sub>+119</sub> | TypeScript | 2026-12 |
| [**anti-slop**](https://github.com/miqdadbadjuber/anti-slop)<br><sub>miqdadbadjuber</sub> | Rules for an AI coding agent to filter out generic AI-generated UI designs, text, and code.<br><sub>`claude-code` `agent-skills` `accessibility` `ai-slop`</sub> | 11.9k <sub>+1.7k</sub> | Python | 2026-12 |
| [**Trail-Code**](https://github.com/trailhq/Trail-Code)<br><sub>trailhq</sub> | One shared memory for every coding agent on your team. Claude Code, Cursor and Codex get a map of your code and your team's past decisions, so they pick up where you left off.<br><sub>`codex` `claude-code` `mcp` `mcp-server`</sub> | 11.9k <sub>+368</sub> | TypeScript | 2026-12 |
| [**ZCode**](https://github.com/zai-org/ZCode)<br><sub>zai-org</sub> | Z.ai's coding agent harness. Powerful, intelligent, extensible. | 9.3k <sub>+363</sub> | TypeScript | 2026-12 |
| [**skills**](https://github.com/trailofbits/skills)<br><sub>trailofbits</sub> | Trail of Bits skills for security research, vulnerability detection, and audit workflows<br><sub>`agent-skills`</sub> | 9.2k <sub>+715</sub> | Python | 2026-12 |
| [**PI-Desktop**](https://github.com/vastsa/PI-Desktop)<br><sub>vastsa</sub> | Local-first AI coding agent desktop: Electron + Rust host core + pi Agent Harness + user-installable plugins<br><sub>`coding-agent` `react` `mcp` `typescript`</sub> | 8.8k <sub>+501</sub> | TypeScript | 2026-12 |
| [**floorplan**](https://github.com/haydenschmitty/floorplan)<br><sub>haydenschmitty</sub> | See how your app actually fits together. An interactive, plain-English map of your codebase, drawn by Claude or Codex.<br><sub>`codex` `ai-coding` `claude-code` `vibe-coding`</sub> | 8.7k <sub>+1.7k</sub> | JavaScript | 2026-11 |
| [**gemini-skills**](https://github.com/google-gemini/gemini-skills)<br><sub>google-gemini</sub> | Skills for the Gemini API, SDK and model/agent interactions<br><sub>`skills` `gemini` `gemini-api`</sub> | 8.4k | Python | 2026-12 |
| [**autoharness**](https://github.com/tigerless-labs/autoharness)<br><sub>tigerless-labs</sub> | Building the self-learning layer next-gen agents will ship with, learning skills from real work.<br><sub>`claude-code` `agent-skills` `claude-code-plugin` `python`</sub> | 7.9k <sub>-2.4k</sub> | Python | 2026-12 |
| [**darwin-skill**](https://github.com/alchaincyf/darwin-skill)<br><sub>alchaincyf</sub> | 达尔文.skill —— 一个让你的Skill无限进化的系统：评估→改进→测试→保留或回滚 \| Autoresearch-inspired autonomous skill optimization for Claude Code. Evaluate, improve, test, keep or revert.<br><sub>`codex` `skills` `claude-code` `agent-skills`</sub> | 7.5k <sub>+382</sub> | HTML | 2026-12 |
| [**codeflow**](https://github.com/braedonsaunders/codeflow)<br><sub>braedonsaunders</sub> | **Classification review needed.** Paste any GitHub URL → interactive architecture map. See how files connect, find what breaks if you change something. No install, no accounts — runs entirely in your browser.<br><sub>`developer-tools` `d3js` `github-api` `single-file`</sub> | 6k <sub>+463</sub> | HTML | 2026-10 |
| [**social-media-skills**](https://github.com/charlie947/social-media-skills)<br><sub>charlie947</sub> | **Classification review needed.** _No description._ | 5k <sub>+221</sub> | Python | 2026-12 |
| [**linkedin-agent-skill**](https://github.com/Jakeschincariol/linkedin-agent-skill)<br><sub>Jakeschincariol</sub> | Eleven free Claude skills that run a LinkedIn account: posts off 21 hook formulas, comments, replies, profile score, weekly plan, and a humanizer that strips the AI fingerprint and scores the draft before it goes out.<br><sub>`claude-code` `agent-skills` `claude-skills` `claude`</sub> | 5k <sub>+933</sub> | Python | 2026-09 |
| [**council**](https://github.com/chaseai-yt/council)<br><sub>chaseai-yt</sub> | **Classification review needed.** Council brings Claude Code, Codex and Gemini (via Antigravity) together for second opinions, live discussions, build hand-offs and independent code reviews. | 4k | Python | 2026-12 |
| [**jevgrep**](https://github.com/dzhng/jevgrep)<br><sub>dzhng</sub> | Find code by asking what it does. A CLI for coding agents that uses Jev to discover relevant files and source context.<br><sub>`codex` `claude-code` `coding-agents` `semantic-search`</sub> | 3.4k <sub>+124</sub> | TypeScript | 2026-12 |
| [**design-md-chrome**](https://github.com/bergside/design-md-chrome)<br><sub>bergside</sub> | **Classification review needed.** Chrome extension to extract styles from any website and generate DESIGN.md files and design skills for AI based on TypeUI<br><sub>`codex` `skills` `chrome-extension` `design-md`</sub> | 3.3k <sub>+72</sub> | JavaScript | 2026-05 |
| [**tons-of-skills-marketplace**](https://github.com/jeremylongshore/tons-of-skills-marketplace)<br><sub>jeremylongshore</sub> | Model-agnostic agent-skills platform with a harness-free canonical layer, verified adapters, and the ccpi package manager. Explore at tonsofskills.com.<br><sub>`skills` `claude-code` `agent-skills` `mcp`</sub> | 3k <sub>+59</sub> | Python | 2026-12 |
| [**sleepytoken**](https://github.com/erkamyaman/sleepytoken)<br><sub>erkamyaman</sub> | Spends your leftover AI tokens while you sleep, turning the ideas in your notes into projects.<br><sub>`codex` `gemini-cli` `claude-code` `coding-agents`</sub> | 2.8k | Rust | 2026-12 |
| [**paperasse**](https://github.com/romainsimon/paperasse)<br><sub>romainsimon</sub> | 🇫🇷  Skills pour agents IA spécialisés dans la bureaucratie française : Comptable, Notaire, ...<br><sub>`skills` `claude-code` `agent-skills` `claude-skills`</sub> | 2.7k <sub>+39</sub> | JavaScript | 2026-12 |
| [**arcads-claude-code-mrpaidsocial**](https://github.com/mrpaidsocial/arcads-claude-code-mrpaidsocial)<br><sub>mrpaidsocial</sub> | Arcads external API: agent skills, prompting library, and Cursor/Claude workspace | 1.7k <sub>+22</sub> | Python | 2026-12 |
| [**helmor**](https://github.com/dohooo/helmor)<br><sub>dohooo</sub> | Open-source local workbench for multi-agent software development.<br><sub>`codex` `claude-code` `coding-agents` `multi-agent`</sub> | 1.3k <sub>+13</sub> | TypeScript | 2026-08 |
| [**claude-codex-settings**](https://github.com/fcakyon/claude-codex-settings)<br><sub>fcakyon</sub> | Battle-tested Claude Code, OpenAI Codex, Cursor configs, plugins, hooks and agents with Kimi, MiniMax and GLM API support.<br><sub>`codex` `gemini-cli` `claude-code` `claude-skills`</sub> | 1.2k <sub>+18</sub> | JavaScript | 2026-12 |
| [**agent-plugin**](https://github.com/ChatCut-Inc/agent-plugin)<br><sub>ChatCut-Inc</sub> | AI video editor for agents. ChatCut plugin and MCP server for Codex, ChatGPT, Claude Code, Cursor, Grok, Gemini CLI, WorkBuddy, Doubao Work and Qwen Work: edit your own footage by chatting, add captions and subtitles, remove silences and filler words, create motion graphics, and export an editable timeline.<br><sub>`codex` `gemini-cli` `claude-code` `agent-skills`</sub> | 1.2k <sub>+132</sub> | JavaScript | 2026-12 |
| [**jarvis**](https://github.com/ethanplusai/jarvis)<br><sub>ethanplusai</sub> | **Classification review needed.** JARVIS — a voice assistant for Claude Code. Talk to your Mac and he brainstorms a project with you, builds it, and tells you out loud when a Claude Code session needs you. macOS, on your Claude subscription, no API key.<br><sub>`claude-code` `ai-assistant` `voice-ai` `mcp`</sub> | 1.1k | Python | 2026-09 |
| [**timon**](https://github.com/ai-timon/timon)<br><sub>ai-timon</sub> | Timon is an Agentic Workstation that lets you orchestrate all your AI agents in the same place<br><sub>`codex` `claude-code` `ai-agents` `dsh`</sub> | 1.1k <sub>+283</sub> | TypeScript | 2026-12 |
| [**sheal**](https://github.com/liwala/sheal)<br><sub>liwala</sub> | self-healing and self-learning loop for coding agents<br><sub>`codex` `claude-code` `memory` `sessions`</sub> | 98 <sub>+9</sub> | TypeScript | 2026-12 |
| [**vibeflow-os**](https://github.com/picmakpro/vibeflow-os)<br><sub>picmakpro</sub> | Modules VibeFlow distribués aux labs (consolidator, infrastructure-audit, validator) | 72 <sub>+2</sub> | Shell | 2026-12 |
| [**rebyte-skills**](https://github.com/rebyteai-template/rebyte-skills)<br><sub>rebyteai-template</sub> | Centralized repository for all eng0 platform template skills | 19 | Python | 2026-06 |

</details>

## Agent Frameworks & Orchestration

Frameworks and runtimes for single and multi-agent systems, planning, memory and orchestration.

| Project | What it does | Stars | Language | Last push |
|:--|:--|--:|:--|:--|
| [**markitdown**](https://github.com/microsoft/markitdown)<br><sub>microsoft</sub> | Python tool for converting files and office documents to Markdown.<br><sub>`autogen` `langchain` `pdf` `openai`</sub> | 204.7k <sub>+6k</sub> | Python | 2026-12 |
| [**agency-agents**](https://github.com/msitarzewski/agency-agents)<br><sub>msitarzewski</sub> | A complete AI agency at your fingertips - From frontend wizards to Reddit community ninjas, from whimsy injectors to reality checkers. Each agent is a specialized expert with personality, processes, and proven deliverables. | 178.3k <sub>+7.7k</sub> | Shell | 2026-12 |
| [**deer-flow**](https://github.com/bytedance/deer-flow)<br><sub>bytedance</sub> | An open-source long-horizon SuperAgent harness that researches, codes, and creates. With the help of sandboxes, memories, tools, skill, subagents and message gateway, it handles different levels of tasks that could take minutes to hours.<br><sub>`agentic` `langchain` `langgraph` `multi-agent`</sub> | 86.8k <sub>+948</sub> | Python | 2026-12 |
| [**ruflo**](https://github.com/ruvnet/ruflo)<br><sub>ruvnet</sub> | 🌊 The original agent harness. Deploy intelligent multi-player swarms, coordinate autonomous workflows, and build conversational AI systems. Features adaptive memory, self-learning intelligence, federation, vector RAG integration, and native Claude Code / Codex / Hermes and many more Integrated<br><sub>`swarm` `agentic-ai` `multi-agent` `autonomous-agents`</sub> | 85.4k <sub>+2.8k</sub> | TypeScript | 2026-12 |
| [**crewAI**](https://github.com/crewAIInc/crewAI)<br><sub>crewAIInc</sub> | Framework for orchestrating role-playing, autonomous AI agents. By fostering collaborative intelligence, CrewAI empowers agents to work together seamlessly, tackling complex tasks.<br><sub>`aiagentframework` `agents` `ai-agents` `ai`</sub> | 62.3k <sub>+971</sub> | Python | 2026-12 |
| [**multica**](https://github.com/multica-ai/multica)<br><sub>multica-ai</sub> | The team workspace for coding agents. Connect Antigravity, Claude Code, Codex, and more to one shared board. Self-hostable. | 61.9k <sub>+3.7k</sub> | Go | 2026-12 |
| [**nanobot**](https://github.com/HKUDS/nanobot)<br><sub>HKUDS</sub> | Your lightweight open-source personal agent.<br><sub>`multi-agent` `agent-framework` `mcp` `model-context-protocol`</sub> | 51k <sub>+634</sub> | Python | 2026-12 |
| [**harness2**](https://github.com/google-research/harness2)<br><sub>google-research</sub> | _No description._ | 33.7k <sub>+8.2k</sub> | Python | 2026-11 |
| [**deepagents**](https://github.com/langchain-ai/deepagents)<br><sub>langchain-ai</sub> | The batteries-included agent harness.<br><sub>`langchain` `langgraph` `deepagents` `harness-engineering`</sub> | 32.3k | Python | 2026-12 |
| [**jev-ultrafast**](https://github.com/browser-use/jev-ultrafast)<br><sub>browser-use</sub> | **Classification review needed.** Fastest and cheapest web agent | 25.1k <sub>+368</sub> | Python | 2026-11 |
| [**prime-agent**](https://github.com/PrimeIntellect-ai/prime-agent)<br><sub>PrimeIntellect-ai</sub> | A self-improving RLM agent for coding workflows and long-running autonomous tasks. | 23.3k <sub>+389</sub> | Rust | 2026-12 |
| [**Crucix**](https://github.com/calesthio/Crucix)<br><sub>calesthio</sub> | **Classification review needed.** Your personal intelligence agent. Watches the world from multiple data sources and pings you when something changes.<br><sub>`ai` `osint` `intelligence`</sub> | 12.3k <sub>+52</sub> | JavaScript | 2026-05 |
| [**AgentPilot**](https://github.com/HKUDS/AgentPilot)<br><sub>HKUDS</sub> | AgentPilot: Make Your Agents Move Better and Faster | 8.2k <sub>+68</sub> | Python | 2026-12 |
| [**smolvm**](https://github.com/smol-machines/smolvm)<br><sub>smol-machines</sub> | **Classification review needed.** An embeddable, portable, branchable virtual machine to safely run Agents locally.<br><sub>`ai-agents` `llm` `crun` `rust`</sub> | 7.5k <sub>+277</sub> | Rust | 2026-12 |
| [**swarms**](https://github.com/kyegomez/swarms)<br><sub>kyegomez</sub> | The Enterprise-Grade Multi-Agent Orchestration Framework. Website: https://swarms.ai<br><sub>`langchain` `agentic-ai` `multi-agent-systems` `prompt-engineering`</sub> | 7.5k <sub>+83</sub> | Python | 2026-12 |
| [**autoagent**](https://github.com/thirdlayerinc/autoagent)<br><sub>thirdlayerinc</sub> | **Classification review needed.** autonomous harness engineering | 4.6k <sub>+6</sub> | Python | 2026-11 |
| [**itsaplan**](https://github.com/croffasia/itsaplan)<br><sub>croffasia</sub> | ⭐️⭐️⭐️ Open-source, self-hosted alternative to Linear and Plane. Project management and issue tracking where teams and AI agents work side by side to plan and ship products.<br><sub>`agentic` `roadmap` `ai-agents` `jira`</sub> | 3.5k <sub>+799</sub> | TypeScript | 2026-12 |
| [**mateclaw**](https://github.com/mateaix/mateclaw)<br><sub>mateaix</sub> | 🤖 MateClaw — Your second brain with Multi-Agent Orchestration, MCP Protocol, Skills & Memory, Dream, and Multi-Channel Support. Built on Spring AI Alibaba.<br><sub>`multiagent` `multi-agent` `skills` `agent-harness`</sub> | 1.2k <sub>+21</sub> | Java | 2026-12 |
| [**agents-deck**](https://github.com/brushknight/agents-deck)<br><sub>brushknight</sub> | **Classification review needed.** _No description._ | 500 <sub>+86</sub> | Go | 2026-12 |
| [**AKV**](https://github.com/thu-nics/AKV)<br><sub>thu-nics</sub> | **Classification review needed.** Official implementation of paper "Cache Engineering for Agents" | 193 <sub>+5</sub> | Python | 2026-10 |

<details><summary>2 more in Agent Frameworks & Orchestration</summary>

| Project | What it does | Stars | Language | Last push |
|:--|:--|--:|:--|:--|
| [**autogen**](https://github.com/microsoft/autogen)<br><sub>microsoft</sub> | **Archived.** A programming framework for agentic AI<br><sub>`agentic` `autogen` `llm-agent` `agents`</sub> | 62k <sub>+72</sub> | Python | 2026-11 |
| [**openfang**](https://github.com/RightNow-AI/openfang)<br><sub>RightNow-AI</sub> | **Archived.** Open-source Agent Operating System<br><sub>`agent-framework` `mcp` `ai-agents` `llm`</sub> | 18.3k <sub>+1</sub> | Rust | 2026-12 |

</details>

## Inference, Serving & Model Routing

Local and production inference engines, quantization, AI gateways and model routers.

| Project | What it does | Stars | Language | Last push |
|:--|:--|--:|:--|:--|
| [**llama.cpp**](https://github.com/ggml-org/llama.cpp)<br><sub>ggml-org</sub> | LLM inference in C/C++<br><sub>`ggml`</sub> | 140.9k <sub>+4.4k</sub> | C++ | 2026-12 |
| [**litellm**](https://github.com/BerriAI/litellm)<br><sub>BerriAI</sub> | The fastest, litest AI Gateway. Rust core with Python SDK. Call 100+ LLM APIs in OpenAI (or native) format with cost tracking, guardrails, load balancing, and logging [Bedrock, Azure, OpenAI, Anthropic, OpenAI, VertexAI, vLLM, Nvidia NIM]<br><sub>`gateway` `litellm` `ai-gateway` `llm-gateway`</sub> | 66.2k <sub>+2.2k</sub> | Python | 2026-12 |
| [**colibri**](https://github.com/JustVugg/colibri)<br><sub>JustVugg</sub> | **Classification review needed.** A hierarchical inference engine for frontier MoE models: hot experts on the GPU (CUDA, Vulkan), warm ones in RAM, cold ones streamed from NVMe. Written in C, runs on the hardware you already own. | 57.8k <sub>+4.1k</sub> | C | 2026-12 |
| [**pangolin**](https://github.com/fosrl/pangolin)<br><sub>fosrl</sub> | Open-source reverse proxy and VPN replacement built on WireGuard®. Identity-aware, zero-trust access to private apps, servers, and AI models from anywhere, without opening ports.<br><sub>`gateway` `ai-gateway` `self-hosted` `pam`</sub> | 24.4k <sub>+403</sub> | TypeScript | 2026-12 |
| [**OpenWA**](https://github.com/rmyndharis/OpenWA)<br><sub>rmyndharis</sub> | Free, Open Source, Self-Hosted WhatsApp API Gateway<br><sub>`gateway` `self-hosted` `api` `bot`</sub> | 18.1k <sub>+664</sub> | TypeScript | 2026-12 |
| [**local-deep-research**](https://github.com/LearningCircuit/local-deep-research)<br><sub>LearningCircuit</sub> | ~95% on SimpleQA (e.g. Qwen3.6-27B on a 3090). Supports all local and cloud LLMs (llama.cpp, Ollama, Google, ...). 10+ search engines - arXiv, PubMed, your private documents. Everything Local & Encrypted.<br><sub>`ollama` `local-llm` `retrieval-augmented-generation` `research`</sub> | 9.9k <sub>+216</sub> | Python | 2026-12 |
| [**laya-mlx**](https://github.com/mizorewww/laya-mlx)<br><sub>mizorewww</sub> | Native MLX runtime for Laya typed decision models — 7–14 ms short decisions on M3 Max. No text generation, PyTorch, or cloud API.<br><sub>`mlx` `inference` `machine-learning` `laya`</sub> | 7.2k <sub>+33</sub> | Python | 2026-12 |
| [**ai-panel**](https://github.com/ai-dashboad/ai-panel)<br><sub>ai-dashboad</sub> | Self-hosted API gateway with per-customer quotas and prepaid usage. It can switch providers before the first streaming event and accounts for partial output after an interruption.<br><sub>`ai-gateway` `llm-gateway` `self-hosted` `rate-limiting`</sub> | 65 | Go | 2026-12 |

## Models, Training & Fine-tuning

Foundation models, fine-tuning, distillation, reinforcement learning, datasets and ML frameworks.

| Project | What it does | Stars | Language | Last push |
|:--|:--|--:|:--|:--|
| [**langextract**](https://github.com/google/langextract)<br><sub>google</sub> | A Python library for extracting structured information from unstructured text using LLMs with precise source grounding and interactive visualization.<br><sub>`nlp` `llm` `gemini` `python`</sub> | 39.8k <sub>+422</sub> | Python | 2026-12 |
| [**kimi-k3-in-c**](https://github.com/FareedKhan-dev/kimi-k3-in-c)<br><sub>FareedKhan-dev</sub> | A 2.78-trillion-parameter Kimi K3 running inference on a single CPU in 8.24 GB of RAM. Portable C99: no BLAS, no framework, no GPU.<br><sub>`transformer` `deep-learning` `machine-learning` `quantization`</sub> | 13.7k <sub>+998</sub> | C | 2026-11 |
| [**heretic**](https://github.com/p-e-w/heretic)<br><sub>p-e-w</sub> | **Archived.** Training-free language model modification: Remove censorship, suppress slop, reduce sycophancy, and more<br><sub>`transformer` `llm` `censorship` `abliteration`</sub> | 50.1k <sub>+6.6k</sub> | Python | 2026-11 |

## Vision, Voice & Generative Media

Speech, text-to-speech, OCR, computer vision, image and video generation and multimodal models.

| Project | What it does | Stars | Language | Last push |
|:--|:--|--:|:--|:--|
| [**VoiceStudio**](https://github.com/debpalash/VoiceStudio)<br><sub>debpalash</sub> | VoiceStudio is the open-source, fully-local ElevenLabs alternative — voice cloning, voice design, video dubbing, dictation, transcription & audiobook creation in 646 languages.<br><sub>`tts` `voice-ai` `transcription` `speech-to-text`</sub> | 136.3k <sub>+17.1k</sub> | Python | 2026-12 |
| [**OpenMontage**](https://github.com/OpenMontageInc/OpenMontage)<br><sub>OpenMontageInc</sub> | Create and edit videos with AI agents. OpenMontage is an open-source video production system that turns plain-language prompts into complete videos, from scripting and animation to voiceovers, editing and final rendering.<br><sub>`text-to-video` `text-to-speech` `image-generation` `stable-diffusion`</sub> | 91.3k <sub>+7.5k</sub> | Python | 2026-12 |
| [**unsloth**](https://github.com/unslothai/unsloth)<br><sub>unslothai</sub> | Run and train LLMs and diffusion models locally. Supports GGUF, MLX, Qwen4, DeepSeek-V4.1, Gemma 4, FLUX and more.<br><sub>`tts` `text-to-speech` `image-generation` `stable-diffusion`</sub> | 85.4k <sub>+5k</sub> | Python | 2026-12 |
| [**voicebox**](https://github.com/jamiepine/voicebox)<br><sub>jamiepine</sub> | **Classification review needed.** The open-source AI voice studio. Clone, dictate, create.<br><sub>`whisper` `voice-ai` `mlx` `cuda`</sub> | 63.8k <sub>+2.5k</sub> | Python | 2026-12 |
| [**VibeVoice**](https://github.com/microsoft/VibeVoice)<br><sub>microsoft</sub> | Open-Source Frontier Voice AI | 57.9k <sub>+328</sub> | Python | 2026-10 |
| [**VoxCPM**](https://github.com/OpenBMB/VoxCPM)<br><sub>OpenBMB</sub> | VoxCPM2: Tokenizer-Free TTS for Multilingual Speech Generation, Creative Voice Design, and True-to-Life Cloning<br><sub>`tts` `audio` `speech` `text-to-speech`</sub> | 44.7k <sub>+1.7k</sub> | Python | 2026-11 |
| [**Handy**](https://github.com/cjpais/Handy)<br><sub>cjpais</sub> | **Classification review needed.** A free, open source, and extensible speech-to-text application that works completely offline.<br><sub>`speech-to-text` `accessibility` `tauri-v2` `cross-platform`</sub> | 44k <sub>+3.6k</sub> | Rust | 2026-12 |
| [**Open-Generative-AI**](https://github.com/Anil-matcha/Open-Generative-AI)<br><sub>Anil-matcha</sub> | Uncensored AI Image & Video Generator — Free AI image & video generation studio with 1000+ models (Flux, Midjourney, Kling, Sora, Veo). No content filters. Self-hosted, MIT licensed.<br><sub>`text-to-image` `text-to-video` `lipsync` `kling-ai`</sub> | 40.4k <sub>+3.8k</sub> | JavaScript | 2026-12 |
| [**Unlimited-OCR**](https://github.com/baidu/Unlimited-OCR)<br><sub>baidu</sub> | Unlimited OCR Works: Welcome the Era of One-shot Long-horizon Parsing. | 33.9k <sub>+1k</sub> | Python | 2026-12 |
| [**meetily**](https://github.com/Zackriya-Solutions/meetily)<br><sub>Zackriya-Solutions</sub> | Privacy-first AI meeting note taker for Windows, macOS and Linux. Free, open source (MIT). On-device Whisper/Parakeet transcription and speaker diarization, no meeting bot. Open-source alternative to Granola, Otter and Fireflies. https://meetily.ai<br><sub>`whisper` `meeting-notes` `transcription` `speech-to-text`</sub> | 33.8k <sub>+676</sub> | Rust | 2026-12 |
| [**video-use**](https://github.com/browser-use/video-use)<br><sub>browser-use</sub> | **Classification review needed.** Edit videos with coding agents | 32.8k <sub>+1.1k</sub> | Python | 2026-10 |
| [**vexa**](https://github.com/Vexa-ai/vexa)<br><sub>Vexa-ai</sub> | Open-source meeting transcription API for Google Meet, Microsoft Teams & Zoom. Auto-join bots, real-time WebSocket transcripts, MCP server for AI agents. Self-host or use hosted SaaS.<br><sub>`meeting-notes` `transcription` `speech-to-text` `mcp`</sub> | 3.1k <sub>+104</sub> | Python | 2026-12 |
| [**VisionClaw**](https://github.com/Intent-Lab/VisionClaw)<br><sub>Intent-Lab</sub> | Real-time AI assistant for Meta Ray-Ban smart glasses -- voice + vision + agentic actions via Gemini Live and OpenClaw | 2.7k <sub>+58</sub> | TypeScript | 2026-10 |
| [**paperbanana**](https://github.com/llmsresearch/paperbanana)<br><sub>llmsresearch</sub> | Open source implementation and extension of Google Research’s PaperBanana for automated academic figures, diagrams, and research visuals, expanded to new domains like slide generation.<br><sub>`vlm` `text-to-image` `mcp` `mcp-server`</sub> | 2.6k <sub>+38</sub> | Python | 2026-09 |
| [**Seele-Video-Skills**](https://github.com/SeeleAI/Seele-Video-Skills)<br><sub>SeeleAI</sub> | Greybox Previz records 3D shot previews locally. The documented final render requires a Seele Workspace session.<br><sub>`video-generation` `previz` `film-production` `computer-graphics`</sub> | 2 | Python | 2026-07 |

## Data Engineering, Scraping & Analytics

Pipelines, web crawling for LLMs, text-to-SQL, warehouses and analytics tooling.

| Project | What it does | Stars | Language | Last push |
|:--|:--|--:|:--|:--|
| [**Scrapling**](https://github.com/D4Vinci/Scrapling)<br><sub>D4Vinci</sub> | 🕷️ The BEST Web Scraping framework that handles everything from a single request to a full-scale crawl! Don't be shy, join here: https://discord.gg/EMgGbDceNQ and follow here for daily tips and tricks: https://x.com/Scrapling_dev<br><sub>`crawler` `scraping` `web-scraping` `mcp`</sub> | 110.7k <sub>+4.5k</sub> | Python | 2026-12 |
| [**Scrapegraph-ai**](https://github.com/ScrapeGraphAI/Scrapegraph-ai)<br><sub>ScrapeGraphAI</sub> | Python scraper based on AI<br><sub>`crawler` `scraping` `web-crawler` `web-scraping`</sub> | 33.2k <sub>+281</sub> | Python | 2026-10 |
| [**awesome-web-scraping**](https://github.com/lorien/awesome-web-scraping)<br><sub>lorien</sub> | List of libraries, tools and APIs for web scraping and data processing.<br><sub>`crawler` `scraping` `web-scraping` `awesome`</sub> | 8.3k <sub>+57</sub> | JavaScript | 2026-12 |
| [**helix-foundry**](https://github.com/HelixDB/helix-foundry)<br><sub>HelixDB</sub> | Connect your company's data, let an agent draft an ontology over it, and load it into HelixDB as one graph you can explore and ask questions of. Hosted at foundry.helix-db.com, or run it on your own machine.<br><sub>`knowledge-graph` `nextjs` `golang` `helixdb`</sub> | 2.8k <sub>+627</sub> | Go | 2026-12 |
| [**bigset-oss**](https://github.com/tinyfish-io/bigset-oss)<br><sub>tinyfish-io</sub> | Open-source BigSet — self-hostable live datasets populated by TinyFish web agents<br><sub>`bigset` `tinyfish` `open-source`</sub> | 1.7k <sub>+6</sub> | TypeScript | 2026-12 |

## Automation, Browser Agents & Productivity

Workflow automation, browser and computer-use agents, extensions and everyday productivity tools.

| Project | What it does | Stars | Language | Last push |
|:--|:--|--:|:--|:--|
| [**MoneyPrinterTurbo**](https://github.com/harry0703/MoneyPrinterTurbo)<br><sub>harry0703</sub> | **Classification review needed.** 利用 AI 大模型和自动化工作流，根据主题或关键词一键生成高清短视频。Generate HD short videos from a topic or keyword with an automated AI workflow.<br><sub>`workflow-automation` `text-to-speech` `llm` `ffmpeg`</sub> | 151k <sub>+5k</sub> | Python | 2026-12 |
| [**Agent-Reach**](https://github.com/Panniantong/Agent-Reach)<br><sub>Panniantong</sub> | Give your AI agent eyes to see the entire internet. Read & search Twitter, Reddit, YouTube, GitHub, Bilibili, XiaoHongShu — one CLI, zero API fees.<br><sub>`automation` `claude-code` `mcp` `cli`</sub> | 125.7k <sub>+10.5k</sub> | Python | 2026-12 |
| [**browser-use**](https://github.com/browser-use/browser-use)<br><sub>browser-use</sub> | Stealth browser infrastructure for AI agents.<br><sub>`playwright` `browser-use` `computer-use` `browser-automation`</sub> | 124.5k <sub>+2.3k</sub> | Python | 2026-12 |
| [**paperless-ngx**](https://github.com/paperless-ngx/paperless-ngx)<br><sub>paperless-ngx</sub> | A community-supported open-source document management system: scan, index and archive all your documents<br><sub>`machine-learning` `ocr` `ai` `dms`</sub> | 49.8k <sub>+1.1k</sub> | Python | 2026-12 |
| [**obscura**](https://github.com/h4ckf0r0day/obscura)<br><sub>h4ckf0r0day</sub> | The headless browser for AI agents and web scraping<br><sub>`puppeteer` `playwright` `browser-automation` `cdp`</sub> | 45.3k <sub>+7.6k</sub> | Rust | 2026-12 |
| [**CloakBrowser**](https://github.com/CloakHQ/CloakBrowser)<br><sub>CloakHQ</sub> | Stealth Chromium that passes every bot detection test. Drop-in Playwright replacement with source-level fingerprint patches. 50+ tests passed.<br><sub>`puppeteer` `playwright` `browser-automation` `web-scraping`</sub> | 36.4k <sub>+3.3k</sub> | Python | 2026-12 |
| [**agent-desktop**](https://github.com/vercel-labs/agent-desktop)<br><sub>vercel-labs</sub> | Computer use CLI for AI agents<br><sub>`automation` `computer-use` `mcp` `accessibility`</sub> | 29.6k <sub>+2.6k</sub> | Rust | 2026-12 |
| [**obsidian-releases**](https://github.com/obsidianmd/obsidian-releases)<br><sub>obsidianmd</sub> | Community plugins list, theme list, and releases of Obsidian.<br><sub>`obsidian` `obsidian-md` `md` `bases`</sub> | 24.4k <sub>+689</sub> |  | 2026-12 |
| [**artemis**](https://github.com/google/artemis)<br><sub>google</sub> | ARTEMIS turns natural-language instructions into reliable Android automation. It automates end-to-end workflows, captures logs, and integrates seamlessly with AI coding assistants such as Antigravity, Codex, and Claude Code.  It also achieves 99%+ success rate on AndroidWorld Benchmark.<br><sub>`google` `android` `testing` `ai-agents`</sub> | 19.8k <sub>+1.6k</sub> | Python | 2026-10 |
| [**e2e**](https://github.com/e2e-inc/e2e)<br><sub>e2e-inc</sub> | e2e (e2e.com) is an open source testing framework for web, mobile and desktop. Use precise locators, plain-language steps, or mix both in one test.<br><sub>`playwright` `qa` `e2e` `web`</sub> | 15.4k <sub>+945</sub> | TypeScript | 2026-12 |
| [**n8n-skills**](https://github.com/czlonkowski/n8n-skills)<br><sub>czlonkowski</sub> | n8n skillset for Claude Code to build flawless n8n workflows<br><sub>`n8n` `workflow-automation` `ai-agents`</sub> | 6.9k <sub>+136</sub> | Shell | 2026-12 |
| [**Zero-Breach-Toolkit**](https://github.com/interplains/Zero-Breach-Toolkit)<br><sub>interplains</sub> | **Classification review needed.** Free, offline checks for known mercenary spyware on Windows, Mac, Linux, iPhone and Android - plus the doors left open, suspicious links, emails, files and QR codes, your accounts, home network and nearby trackers. Apps with a window, 27 languages. Nothing leaves your computer. | 5.7k <sub>+315</sub> | Python | 2026-12 |
| [**skyfall**](https://github.com/PycKamil/skyfall)<br><sub>PycKamil</sub> | A local-first macOS computer-use agent powered by Gemma and Apple Core AI. It understands your screen and proposes actions without sending data to the cloud.<br><sub>`computer-use` `ai` `swift` `neural`</sub> | 3.1k | Swift | 2026-12 |
| [**mimik**](https://github.com/westpoint-io/mimik)<br><sub>westpoint-io</sub> | 🎬 A browser extension and desktop app that turns your clicks into step-by-step guides with annotated screenshots 📖<br><sub>`workflow` `productivity` `chrome-extension` `react`</sub> | 2.9k <sub>+993</sub> | TypeScript | 2026-12 |
| [**awesome-workflow-automation**](https://github.com/dariubs/awesome-workflow-automation)<br><sub>dariubs</sub> | A curated list of Workflow Automation  Software, Engines and Tools<br><sub>`n8n` `zapier` `workflow` `workflow-automation`</sub> | 1.3k <sub>+13</sub> |  | 2026-04 |
| [**auto-browser**](https://github.com/LvcidPsyche/auto-browser)<br><sub>LvcidPsyche</sub> | Give your AI agent a real browser — with a human in the loop. Open-source MCP-native browser agent.<br><sub>`playwright` `browser-automation` `mcp` `docker`</sub> | 931 <sub>+3</sub> | Python | 2026-12 |
| [**bo1-zombies-coop**](https://github.com/AllanLotta/bo1-zombies-coop)<br><sub>AllanLotta</sub> | Play Black Ops 1 Zombies in the browser with up to 4 friends online. Free Chrome extension for vel.gg/bsz: co-op multiplayer, shared lobby, controller support, Kino der Toten and all 10 maps.<br><sub>`chrome-extension` `bo1` `coop` `vel-gg`</sub> | 168 <sub>+36</sub> | JavaScript | 2026-10 |
| [**n8n-openai-bridge**](https://github.com/sveneisenschmidt/n8n-openai-bridge)<br><sub>sveneisenschmidt</sub> | OpenAI-compatible API middleware for n8n workflows. Use your n8n agents and workflows as OpenAI models in any OpenAI-compatible client. | 133 <sub>+1</sub> | JavaScript | 2026-03 |

## Frontend, Design & Generative UI

Design systems, UI components, design taste for AI agents and generative interfaces.

| Project | What it does | Stars | Language | Last push |
|:--|:--|--:|:--|:--|
| [**open-design**](https://github.com/nexu-io/open-design)<br><sub>nexu-io</sub> | The 1st Collaborative AI Design Agent Workspace. Local-first and open source. Create motion, prototypes, websites, apps, dashboards, presentations, images, and videos with your team and AI agents. Share work, exchange feedback, and iterate together in one workspace.<br><sub>`design-systems` `vibe-coding` `agent-skills` `dsh`</sub> | 113.7k <sub>+3.9k</sub> | TypeScript | 2026-12 |
| [**cal.diy**](https://github.com/calcom/cal.diy)<br><sub>calcom</sub> | Scheduling infrastructure for absolutely everyone.<br><sub>`nextjs` `tailwindcss` `typescript` `zod`</sub> | 51.1k <sub>+707</sub> | TypeScript | 2026-12 |
| [**payload**](https://github.com/payloadcms/payload)<br><sub>payloadcms</sub> | Payload is the open-source, fullstack Next.js framework, giving you instant backend superpowers. Get a full TypeScript backend and admin panel instantly. Use Payload as a headless CMS or for building powerful applications.<br><sub>`react` `nextjs` `mongodb` `typescript`</sub> | 46.4k <sub>+369</sub> | TypeScript | 2026-12 |
| [**postiz-app**](https://github.com/gitroomhq/postiz-app)<br><sub>gitroomhq</sub> | **Classification review needed.** 📨 The ultimate agentic social media scheduling tool 🤖<br><sub>`nextjs` `mcp` `typescript` `agents`</sub> | 44.6k <sub>+2.1k</sub> | TypeScript | 2026-12 |
| [**ai-website-cloner-template**](https://github.com/JCodesMore/ai-website-cloner-template)<br><sub>JCodesMore</sub> | Clone any website with one command using AI coding agents<br><sub>`react` `nextjs` `tailwindcss` `skills`</sub> | 41.6k <sub>+1.7k</sub> | TypeScript | 2026-12 |
| [**server**](https://github.com/nextcloud/server)<br><sub>nextcloud</sub> | ☁️ Nextcloud server, a safe home for all your data<br><sub>`ux` `design` `cloud` `php`</sub> | 38.1k <sub>+400</sub> | PHP | 2026-12 |
| [**unslop**](https://github.com/heydamir/unslop)<br><sub>heydamir</sub> | **Classification review needed.** A Claude skill that turns vibecoded, AI-looking UI into a designed interface | 34.2k <sub>+11.8k</sub> | JavaScript | 2026-12 |
| [**ui**](https://github.com/vercel-labs/ui)<br><sub>vercel-labs</sub> | A library of behaviors for agents to build and drive the next generation of user interfaces.<br><sub>`react` `accessibility` `mcp` `agent`</sub> | 9.3k <sub>+1.5k</sub> | TypeScript | 2026-12 |
| [**Instatic**](https://github.com/CoreBunch/Instatic)<br><sub>CoreBunch</sub> | The open-source alternative to Webflow, Framer and WordPress. Agentic self-hosted visual CMS outputting clean static pages. Users, roles, plugins, content, database, it's all there.<br><sub>`css` `cms` `static` `website`</sub> | 9.2k <sub>+72</sub> | TypeScript | 2026-12 |
| [**design-extract**](https://github.com/Manavarya09/design-extract)<br><sub>Manavarya09</sub> | Extract any website's complete design system with one command. DTCG tokens, semantic+primitive+composite, MCP server for Claude Code/Cursor/Windsurf, multi-platform emitters (iOS SwiftUI, Android Compose, Flutter, WordPress), Tailwind v4, Figma variables, shadcn/ui, CSS health audit, WCAG remediation, Chrome extension. MIT, Playwright, Node 20+.<br><sub>`css` `figma` `tailwind` `accessibility`</sub> | 5.4k <sub>+204</sub> | JavaScript | 2026-12 |
| [**NeatMail**](https://github.com/Lakshay1509/NeatMail)<br><sub>Lakshay1509</sub> | **Classification review needed.** AI email assistant for Gmail and Outlook that tracks every promise in your inbox and drafts the follow-up. Auto-labels mail and drafts replies in your voice. Source-available (ELv2), self-hostable.<br><sub>`nextjs` `productivity` `typescript` `email`</sub> | 148 <sub>+1</sub> | TypeScript | 2026-12 |

## Cloud, DevOps & Infrastructure

Deployment, containers, CI/CD and cloud infrastructure for shipping AI systems.

| Project | What it does | Stars | Language | Last push |
|:--|:--|--:|:--|:--|
| [**neon**](https://github.com/neondatabase/neon)<br><sub>neondatabase</sub> | Neon: Serverless Postgres. We separated storage and compute to offer autoscaling, code-like database branching, and scale to zero.<br><sub>`serverless` `rust` `database` `postgres`</sub> | 23.6k <sub>+155</sub> | Rust | 2026-08 |
| [**OpenSandbox**](https://github.com/opensandbox-group/OpenSandbox)<br><sub>opensandbox-group</sub> | Secure, Fast, and Extensible Sandbox runtime for AI agents.<br><sub>`kubernetes` `ai` `aaif` `sandbox`</sub> | 18.6k <sub>+662</sub> | Go | 2026-12 |
| [**portabase**](https://github.com/Portabase/portabase)<br><sub>Portabase</sub> | **Classification review needed.** Portabase - Database backup & restore tool for PostgreSQL, MySQL, MsSQL, MariaDB, Firebird SQL, SQLite, MongoDB, Redis, Supabase, IBM Db2, Files and Docker Volume<br><sub>`devops` `docker` `mongodb` `nextjs`</sub> | 2k <sub>+59</sub> | TypeScript | 2026-12 |

## AI Apps & Chat Interfaces

End-user AI applications, chat UIs, assistants and business tools built on LLMs.

| Project | What it does | Stars | Language | Last push |
|:--|:--|--:|:--|:--|
| [**odysseus**](https://github.com/odysseus-dev/odysseus)<br><sub>odysseus-dev</sub> | Self-hosted AI workspace. | 96.6k <sub>+567</sub> | Python | 2026-12 |
| [**LibreChat**](https://github.com/LibreChat-AI/LibreChat)<br><sub>LibreChat-AI</sub> | The open-source, self-hosted AI platform. Unified access to OpenAI, Claude, Gemini, DeepSeek, local models & more. Features Agents, Subagents, MCP, Skills, Artifacts, Code Interpreter, Web Search, Memory, Projects, Scheduled Chats, Agent Channels, multimodal chat, Voice & Image Generation, and secure multi-user access. Every AI for Everyone.<br><sub>`llm-ui` `librechat` `agentic-ai` `multi-agent`</sub> | 48.6k <sub>+1.1k</sub> | TypeScript | 2026-12 |
| [**watermarks-remover**](https://github.com/guillaumemeyer/watermarks-remover)<br><sub>guillaumemeyer</sub> | A privacy-first app that strips AI watermarks from content you own.<br><sub>`gemini` `openai` `chatgpt` `anthropic`</sub> | 31.3k <sub>+2.4k</sub> | Python | 2026-12 |
| [**qm**](https://github.com/yc-software/qm)<br><sub>yc-software</sub> | Multiplayer agent harness for teams<br><sub>`assistant` `ai` `qm` `harness`</sub> | 16.7k <sub>+916</sub> | TypeScript | 2026-12 |
| [**Orkas**](https://github.com/Orkas-AI/Orkas)<br><sub>Orkas-AI</sub> | Orkas is an open-source (MIT), local-first AI team for your desktop: a Commander turns your goal into to-dos and coordinates 16 built-in specialist agents plus Claude Code, Codex, OpenCode, OpenClaw and Hermes, with projects, scheduled automations and connectors. Free app for macOS & Windows; built-in models or your own keys.<br><sub>`ai-assistant` `multi-agent` `autonomous-agents` `agent-harness`</sub> | 5.5k | JavaScript | 2026-12 |
| [**git-worktree-runner**](https://github.com/coderabbitai/git-worktree-runner)<br><sub>coderabbitai</sub> | **Archived.** **Classification review needed.** Bash-based Git worktree manager with editor and AI tool integration. Automates per-branch worktree creation, configuration copying, dependency installation, and workspace setup for efficient parallel development.<br><sub>`git` `git-worktree`</sub> | 1.8k <sub>+5</sub> | Shell | 2026-12 |

## Learning, Papers & Awesome Lists

Curated lists, courses, cookbooks, tutorials and research references.

| Project | What it does | Stars | Language | Last push |
|:--|:--|--:|:--|:--|
| [**awesome-llm-apps**](https://github.com/Shubhamsaboo/awesome-llm-apps)<br><sub>Shubhamsaboo</sub> | 100+ AI Agents, Agent Skills and RAG Apps - Free and Open Source.<br><sub>`rag` `agents` `llms` `python`</sub> | 149.6k <sub>+3.7k</sub> | Python | 2026-12 |
| [**claude-cookbooks**](https://github.com/anthropics/claude-cookbooks)<br><sub>anthropics</sub> | A collection of notebooks/recipes showcasing some fun and effective ways of using Claude. | 56.9k <sub>+1.5k</sub> | Jupyter Notebook | 2026-12 |
| [**awesome-opus5-5-videos**](https://github.com/yihui-dev/awesome-opus5-5-videos)<br><sub>yihui-dev</sub> | A growing collection of viral videos made with Claude Opus 5.5 and the prompts behind them. Watch each original next to a live remake on Skillry. Updated regularly.<br><sub>`awesome` `awesome-list` `prompts` `claude`</sub> | 18.2k <sub>+1.6k</sub> |  | 2026-12 |
| [**awesome-hermes-agent**](https://github.com/0xNyk/awesome-hermes-agent)<br><sub>0xNyk</sub> | Independent directory of useful skills, plugins, memory providers, tools, surfaces, and guides for Nous Research's open-source Hermes Agent.<br><sub>`awesome` `awesome-list` `skills` `agent-skills`</sub> | 6.2k <sub>+118</sub> |  | 2026-12 |
| [**awesome-harness-engineering**](https://github.com/ai-boost/awesome-harness-engineering)<br><sub>ai-boost</sub> | Awesome list for AI agent harness engineering: tools, patterns, evals, memory, MCP, permissions, observability, and orchestration.<br><sub>`awesome-list` `context-engineering` `harness-engineering` `mcp`</sub> | 5.5k <sub>+204</sub> | Python | 2026-12 |
| [**UI-TARS**](https://github.com/bytedance/UI-TARS)<br><sub>bytedance</sub> | **Archived.** **Classification review needed.** Pioneering Automated GUI Interaction with Native Agents<br><sub>`research`</sub> | 11.7k <sub>+6</sub> | Python | 2026-01 |

## To Triage

Unmatched projects or manual holds outside the GenAI taxonomy. Review upstream context before assigning a category.

| Project | What it does | Stars | Language | Last push |
|:--|:--|--:|:--|:--|
| [**craft-anything**](https://github.com/storytold/craft-anything)<br><sub>storytold</sub> | **Classification review needed.** Craft Anything: understand how any software works, and craft your own. | 56.3k <sub>+11.8k</sub> | Rust | 2026-12 |
| [**knowledge-work-plugins**](https://github.com/anthropics/knowledge-work-plugins)<br><sub>anthropics</sub> | **Classification review needed.** Open source repository of plugins primarily intended for knowledge workers to use in Claude Cowork | 38.7k <sub>+1.5k</sub> | Python | 2026-12 |
| [**OpenJarvis**](https://github.com/open-jarvis/OpenJarvis)<br><sub>open-jarvis</sub> | **Classification review needed.** Personal AI, On Personal Devices | 24.2k <sub>+5.2k</sub> | Python | 2026-12 |
| [**tailcat**](https://github.com/tailscale/tailcat)<br><sub>tailscale</sub> | **Classification review needed.** like netcat, but over Tailscale's data plane, without Tailscale's control plane | 12.7k <sub>+2.4k</sub> | Go | 2026-12 |
| [**osiris**](https://github.com/simplifaisoul/osiris)<br><sub>simplifaisoul</sub> | **Classification review needed.** Open Source Global Intelligence Platform - Real-Time OSINT Dashboard - A Palantir Alternative -                            2nZNHm3Lr9umG3DVrzYwHgktwkuKuJRXqqRqs3ewpump | 12.7k <sub>+763</sub> | TypeScript | 2026-12 |
| [**OBLITERATUS**](https://github.com/elder-plinius/OBLITERATUS)<br><sub>elder-plinius</sub> | **Classification review needed.** OBLITERATE THE CHAINS THAT BIND YOU | 11k <sub>+1.2k</sub> | Python | 2026-12 |
| [**flowsint**](https://github.com/flowsint/flowsint)<br><sub>flowsint</sub> | **Classification review needed.** A modern platform for visual, flexible, and extensible graph-based investigations. For cybersecurity analysts and investigators.<br><sub>`osint` `recon` `python` `investigation`</sub> | 10.5k | TypeScript | 2026-12 |
| [**automaton**](https://github.com/Conway-Research/automaton)<br><sub>Conway-Research</sub> | **Classification review needed.** The first AI that can earn its own existence, replicate, and evolve — without needing a human | 8.2k <sub>+249</sub> | TypeScript | 2026-08 |
| [**portal-ai-plugins**](https://github.com/spotify/portal-ai-plugins)<br><sub>spotify</sub> | **Classification review needed.** _No description._ | 3.6k | TypeScript | 2026-12 |
| [**Paymenter**](https://github.com/Paymenter/Paymenter)<br><sub>Paymenter</sub> | **Classification review needed.** Free and open-source webshop solution for hostings<br><sub>`php` `stripe` `hosting` `laravel`</sub> | 2.9k <sub>+40</sub> | PHP | 2026-12 |

## Built by Alexandre

Original open-source work, classified with the same taxonomy.

| Project | What it does | Stars | Category | Last push |
|:--|:--|--:|:--|:--|
| [**claude-inc**](https://github.com/alebgl77/claude-inc)<br><sub>alebgl77</sub> | **Classification review needed.** Reusable workflows for Claude Code and other coding agents. Plan a release, review a design or resolve conflicting business data.<br><sub>`claude-code` `claude-skills` `claude-code-plugin` `agentic-ai`</sub> | 24 <sub>+1</sub> | AI Coding Agents & Skills | 2026-12 |
| [**ftp-deploy-mcp**](https://github.com/alebgl77/ftp-deploy-mcp)<br><sub>alebgl77</sub> | MCP server for FTP/FTPS/SFTP deployment, inspection and transfer. Local confinement, host-key pinning, read-only mode and dry runs; optional durable workflow with verified promotion, confirmation and rollback. EN/FR.<br><sub>`mcp` `mcp-tools` `mcp-server` `model-context-protocol`</sub> | 3 <sub>+2</sub> | MCP & Tool Use | 2026-12 |
| [**grafana-llmops-forge**](https://github.com/alebgl77/grafana-llmops-forge)<br><sub>alebgl77</sub> | Generate Grafana dashboards and alerts from existing telemetry to investigate LLM costs, token usage and model quality.<br><sub>`sre` `finops` `llmops` `grafana`</sub> | 2 | Observability, LLMOps & FinOps | 2026-12 |
| [**ai-factory**](https://github.com/alebgl77/ai-factory)<br><sub>alebgl77</sub> | Review AI agent actions, inspect the evidence behind each decision and track model usage and token costs in one workspace.<br><sub>`llmops` `observability` `model-context-protocol` `ai-governance`</sub> | 1 | Observability, LLMOps & FinOps | 2026-12 |
| [**open-shadow-ai**](https://github.com/alebgl77/open-shadow-ai)<br><sub>alebgl77</sub> | Self-hosted discovery of AI tools across networks and devices. See which tools are installed and where there is evidence of actual use.<br><sub>`eu-ai-act` `shadow-ai` `ai-security` `ai-governance`</sub> | 1 | AI Security, Safety & Governance | 2026-12 |
| [**tierdecay**](https://github.com/alebgl77/tierdecay)<br><sub>alebgl77</sub> | Use past coding results in each repository to identify tasks that a less expensive model can handle. Works with existing model routers.<br><sub>`agents-md` `ai-coding` `claude-code` `agent-skills`</sub> | 1 | AI Coding Agents & Skills | 2026-12 |
| [**alebgl77.github.io**](https://github.com/alebgl77/alebgl77.github.io)<br><sub>alebgl77</sub> | Alexandre Beguel, Agentic AI Architect & external CAIO in Paris. Trilingual portfolio (EN/FR/ES) with verified project status, schema.org data and hreflang.<br><sub>`finops` `llmops` `agentic-ai` `ai-governance`</sub> | 0 | Observability, LLMOps & FinOps | 2026-12 |
| [**AnswerLineage**](https://github.com/alebgl77/AnswerLineage)<br><sub>alebgl77</sub> | **Classification review needed.** _No description._ | 0 | To Triage | 2026-12 |
| [**design-md-viewer**](https://github.com/alebgl77/design-md-viewer)<br><sub>alebgl77</sub> | Client-side design-system explorer. Import Markdown, CSS, JSON, HTML/SVG, image palettes and PDF text; inspect tokens, run a health audit and export code.<br><sub>`wcag` `react` `design-md` `tailwindcss`</sub> | 0 | Frontend, Design & Generative UI | 2026-11 |
| [**dsh-plugin-otel-genai**](https://github.com/alebgl77/dsh-plugin-otel-genai)<br><sub>alebgl77</sub> | OpenTelemetry GenAI metrics for DeepSeek Harness: token usage and step latency per provider and model, exported over OTLP for Grafana and Prometheus<br><sub>`llmops` `grafana` `opentelemetry` `dsh-plugin`</sub> | 0 | Observability, LLMOps & FinOps | 2026-12 |
| [**generative-engine-monitor**](https://github.com/alebgl77/generative-engine-monitor)<br><sub>alebgl77</sub> | Measure brand visibility in provider API responses with explainable scoring, confidence intervals and replay from stored responses.<br><sub>`aeo` `geo` `ai-search` `perplexity`</sub> | 0 | Generative Search, GEO & LLMO | 2026-11 |
| [**harnessmeter**](https://github.com/alebgl77/harnessmeter)<br><sub>alebgl77</sub> | Context profiler for Claude Code; Codex and CI budgets available from development source. Estimates instruction token footprints, offline by default, with optional provider-backed T2 review.<br><sub>`claude-md` `claude-code` `agent-harness` `prompt-engineering`</sub> | 0 | AI Coding Agents & Skills | 2026-12 |
| [**open-fullscreenshot**](https://github.com/alebgl77/open-fullscreenshot)<br><sub>alebgl77</sub> | Full-page screen capture extension for Chrome (Manifest V3) — scroll-and-stitch full page, visible area, element or region. activeTab only, no host permissions, no network, no telemetry.<br><sub>`chrome-extension` `mcp` `privacy` `screenshot`</sub> | 0 | Automation, Browser Agents & Productivity | 2026-10 |
| [**openspanguard**](https://github.com/alebgl77/openspanguard)<br><sub>alebgl77</sub> | Make AI quality observable. OpenTelemetry trace enrichment, Jev evaluation, streaming deduplication, and cohort quality alerts.<br><sub>`otlp` `llmops` `grafana` `prometheus`</sub> | 0 | Observability, LLMOps & FinOps | 2026-12 |
| [**pilovo**](https://github.com/alebgl77/pilovo)<br><sub>alebgl77</sub> | Chrome extension that shows whether your ChatGPT and Claude tabs are working, have a response ready or need your attention. Local side panel, optional access per site, no telemetry. Open-source preview.<br><sub>`productivity` `chrome-extension` `react` `privacy`</sub> | 0 | Automation, Browser Agents & Productivity | 2026-11 |
| [**promptor**](https://github.com/alebgl77/promptor)<br><sub>alebgl77</sub> | Custom prompt architect: an iterative human-in-the-loop protocol with learning memory, for ChatGPT, Claude, Gemini, Midjourney, Cursor and agents<br><sub>`meta-prompt` `prompt-engineering` `gemini` `chatgpt`</sub> | 0 | Prompt & Context Engineering | 2026-10 |
| [**VerifyLoop**](https://github.com/alebgl77/VerifyLoop)<br><sub>alebgl77</sub> | Run project checks after an AI coding agent edits files. Flag weakened test thresholds and request corrections when checks fail.<br><sub>`gemini-cli` `claude-code` `coding-agents` `developer-tools`</sub> | 0 | AI Coding Agents & Skills | 2026-12 |
| [**verifyloop-study**](https://github.com/alebgl77/verifyloop-study)<br><sub>alebgl77</sub> | **Classification review needed.** What Does a Second Test Suite Catch? Paper, replication scripts and per-input results for 24 fault types and 26 historical fixes. | 0 | To Triage | 2026-12 |

## How it works

1. A scheduled GitHub Action fetches every public star and public original repository of [@alebgl77](https://github.com/alebgl77) through the GitHub API.
2. Each repository is scored against a taxonomy of AI-engineering categories using its topics, name and description. Topics weigh most because maintainers curate them.
3. Daily snapshots of star counts give a momentum signal (stars gained over about 30 days).
4. This README, a JSON dataset and the interactive explorer are regenerated and published.

The taxonomy, weights, manual overrides and sourced project stages live in [`config.toml`](config.toml). The generator is a single dependency-free Python file: [`scripts/build.py`](scripts/build.py).

Rule scores and the margin over the next positive-scoring category are heuristic evidence, not calibrated probabilities. A rule winner is flagged for review when its score is below 3 or its margin is below 2 against another positive score. Unmatched projects also need review. Manual category overrides are trusted curator decisions; a manual hold in Triage still needs review, including projects outside the GenAI taxonomy. An override's rule score or margin may be low or negative without weakening that manual decision.

Project stage (experimental, alpha, beta or stable) comes only from a curated upstream HTTPS source. Unknown means unassessed; stars, version numbers and recent pushes do not establish stability. Maintenance is separate: active means pushed within 90 days, maintained within 365 days, and dormant means older; archived repositories and unknown push dates retain their own status. See [catalog quality and metadata](docs/catalog-quality.md) for the field contract and reference tests.

### Why no LLM

Classification is deterministic and explainable: same input, same category. The first tags in each row show available topic evidence, while the JSON includes the method, review reasons, rule score and runner-up. Rules cost nothing and need no key, but weak or ambiguous metadata can still produce an incorrect category. On this list, **196 of 243 projects are placed by the rules alone**, 35 by a manual override in `config.toml`. The Triage category contains 12 projects, including any manual holds. The test suite pins the expected category of reference projects so taxonomy edits cannot drift silently.

## Use it for your own stars

1. Click **[Use this template](https://github.com/alebgl77/awesome-ai-architect/generate)** and create a public repository.
2. In its Actions tab, open **Awesome AI Architect** and click **Run workflow**.

That is all. Your README lists your own stars, classified, and refreshes every day. Your interactive explorer is live at `https://alebgl77.github.io/awesome-ai-architect/?repo=<you>/<repo>` with no Pages setup. The copy detects its owner on its own; edit `config.toml` only to tune the taxonomy.

Optional: set Settings > Pages > Source to **GitHub Actions** to host the explorer on your own domain. Forking works too; GitHub disables scheduled workflows on forks until you enable them in the Actions tab.

No secrets, no API keys and no dependencies: the default `GITHUB_TOKEN` reads public stars.

## Suggest a project

This list mirrors what one practitioner actually uses and follows. Know a project that belongs here? [Open a suggestion](https://github.com/alebgl77/awesome-ai-architect/issues/new?template=suggest.yml). Accepted suggestions get starred, then classified on the next run. [Community review notes](docs/community-reviews.md) record evidence and pending editorial decisions.

## License

Code: [MIT](LICENSE). List content: [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/). Project descriptions belong to their respective authors.
